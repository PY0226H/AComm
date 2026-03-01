# http_client.hpp + .cpp 模块详解 (Part 1)

> **模块位置**: Core Layer (核心层)  
> **头文件路径**: `a2a/include/a2a/core/http_client.hpp` (79行)  
> **实现文件路径**: `a2a/src/core/http_client.cpp` (386行)

---

## 第一部分：模块概述

### 1.1 模块定位和作用

`http_client` 模块是A2A协议的**HTTP传输层封装**，基于libcurl实现，提供了同步请求和流式（SSE）请求两种模式。

**核心职责:**

- 封装libcurl的C API为现代C++接口
- 支持GET和POST请求
- **支持Server-Sent Events (SSE)流式响应**
- 处理UTF-8边界和SSE事件边界问题
- 使用PIMPL模式隐藏libcurl依赖
- 管理libcurl全局初始化（单例模式）

**解决的问题:**

- libcurl的C API不友好，需要封装
- SSE流式数据可能在UTF-8字符中间切断
- 网络数据包边界与应用层事件边界不匹配
- HTTP请求的自定义Header管理
- 超时策略：同步vs流式的不同需求

**架构位置:**

```
┌─────────────────────────────────────────┐
│      Client/Server (业务逻辑)           │
│      ↓                                  │
│  A2AClient (使用HttpClient发送RPC)      │
├─────────────────────────────────────────┤
│         Core (核心协议)                  │
│  jsonrpc_request/response (已讲)        │
│          ↓                              │
│  ┌──────────────┐  ← 你在这里            │
│  │ http_client  │ (传输层)               │
│  │ .hpp + .cpp  │                       │
│  └──────────────┘                      │
│          ↓                              │
│      libcurl (底层库)                    │
└─────────────────────────────────────────┘
```

**重要性级别:** ⭐⭐⭐⭐⭐ (核心)  
所有网络通信的基础设施。

---

### 1.2 前置知识要求

**必须掌握:**

- HTTP协议基础（GET/POST、Headers、Status Code）
- C++智能指针（`std::unique_ptr`）
- 函数对象和回调（`std::function`）

**推荐了解:**

- **PIMPL模式** (Pointer to Implementation)
- **Server-Sent Events (SSE)** 协议
- libcurl库的基本概念
- UTF-8编码规则
- 单例模式

**无需了解:**

- libcurl的所有API细节（已封装）
- 复杂的网络编程

---

### 1.3 模块依赖关系

**依赖关系:**

```
标准库 (string, map, memory, functional)
    ↓
libcurl (外部库)
    ↓
http_client.hpp (本模块头文件)
    ↓
http_client.cpp (实现)
    ↓
exception.hpp (错误处理)
```

**下游使用:**

```
http_client
    ↓
├─ a2a_client.cpp (RPC请求发送)
└─ 任何需要HTTP通信的模块
```

---

## 第二部分：核心概念和术语

### 2.1 HTTP请求和响应

**HttpResponse结构:**

```cpp
struct HttpResponse {
    int status_code;                            // HTTP状态码
    std::string body;                           // 响应体
    std::map<std::string, std::string> headers; // 响应头

    bool is_success() const {
        return status_code >= 200 && status_code < 300;
    }
};
```

**典型HTTP响应:**

```
HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 42

{"jsonrpc":"2.0","id":"req-001","result":{}}
```

---

### 2.2 Server-Sent Events (SSE)

**什么是SSE?**

Server-Sent Events 是一种服务器向客户端推送实时数据的技术，基于HTTP长连接。

**SSE vs WebSocket:**

| 特性     | SSE                   | WebSocket         |
| -------- | --------------------- | ----------------- |
| 方向     | 单向（服务器→客户端） | 双向              |
| 协议     | HTTP                  | 专用协议（ws://） |
| 复杂度   | 简单                  | 复杂              |
| 适用场景 | 服务器推送、实时更新  | 实时双向通信      |

**SSE格式:**

```
data: {"event": "thinking", "message": "正在思考..."}\n
\n
data: {"event": "content", "text": "答案是"}\n
\n
data: {"event": "content", "text": " 42"}\n
\n
data: {"event": "done", "task_id": "task-123"}\n
\n
```

**关键特点:**

- 每个事件以`data: `开头
- 事件以双换行符`\n\n`结束
- 可持续推送多个事件
- 基于HTTP长连接

---

### 2.3 PIMPL模式

**PIMPL = Pointer to Implementation**

**定义:** 将类的实现细节隐藏在指向实现类的指针中。

**目的:**

1. **隐藏实现细节**: 头文件不暴露libcurl类型
2. **减少编译依赖**: 修改实现不需要重新编译使用者
3. **ABI稳定性**: 二进制接口保持稳定

**结构:**

```
HttpClient (公开接口)
    ↓ 持有指针
HttpClient::Impl (内部实现，包含libcurl细节)
```

**示例:**

```cpp
// 头文件 (http_client.hpp)
class HttpClient {
public:
    HttpClient();
    ~HttpClient();

    HttpResponse get(const std::string& url);

private:
    class Impl;  // 前向声明
    std::unique_ptr<Impl> impl_;  // 隐藏实现
};

// 实现文件 (http_client.cpp)
class HttpClient::Impl {
public:
    long timeout_;
    std::map<std::string, std::string> headers_;
    // libcurl相关变量
};
```

---

### 2.4 UTF-8边界问题

**问题:** 网络数据按TCP包边界切分，可能在UTF-8多字节字符中间切断。

**UTF-8编码规则:**

```
单字节: 0xxxxxxx (ASCII)
双字节: 110xxxxx 10xxxxxx
三字节: 1110xxxx 10xxxxxx 10xxxxxx
四字节: 11110xxx 10xxxxxx 10xxxxxx 10xxxxxx
```

**示例问题:**

```
TCP包1: "你好世" (完整)
TCP包2: [0xE7][0x95][0x8C]... (界的UTF-8，3字节)
        ↑ 如果在这里切断，会解析失败
```

**解决方案:**

- 使用缓冲区累积数据
- 检测UTF-8字节序列的完整性
- 只传递完整的字符给回调

---

### 2.5 SSE事件边界问题

**问题:** CURL按网络包返回数据，而SSE事件以`\n\n`分隔。

**示例:**

```
网络包1: "data: {\"event\": \"thi"
网络包2: "nking\"}\n\ndata: {\"event\":"
网络包3: " \"done\"}\n\n"
```

**解决方案:**

- 按`\n\n`（双换行符）切分事件
- 缓冲不完整的事件
- 确保每次回调传递完整的SSE事件

---

### 2.6 关键术语表

| 术语      | 英文                      | 定义               | 使用场景        |
| --------- | ------------------------- | ------------------ | --------------- |
| PIMPL     | Pointer to Implementation | 实现隐藏模式       | 隐藏libcurl依赖 |
| SSE       | Server-Sent Events        | 服务器推送事件流   | 流式响应        |
| 回调      | Callback                  | 异步事件处理函数   | 处理流式数据    |
| 超时      | Timeout                   | 请求最大等待时间   | 避免无限等待    |
| UTF-8边界 | UTF-8 Boundary            | 多字节字符的切分点 | 确保字符完整    |
| 单例      | Singleton                 | 全局唯一实例       | libcurl初始化   |

---

## 第三部分：数据结构详解

### 3.1 结构体: HttpResponse

**完整定义:**

```cpp
struct HttpResponse {
    int status_code;                            // HTTP状态码 (200, 404, 500...)
    std::string body;                           // 响应体（JSON字符串）
    std::map<std::string, std::string> headers; // 响应头

    bool is_success() const {
        return status_code >= 200 && status_code < 300;
    }
};
```

---

#### 成员变量详解

**成员1: status_code**

- **类型**: `int`
- **作用**: HTTP状态码
- **常见值**:
  - 200 OK - 成功
  - 400 Bad Request - 请求错误
  - 404 Not Found - 资源不存在
  - 500 Internal Server Error - 服务器错误

**成员2: body**

- **类型**: `std::string`
- **作用**: 响应体内容
- **A2A场景**: 通常是JSON-RPC响应的JSON字符串

**成员3: headers**

- **类型**: `std::map<std::string, std::string>`
- **作用**: HTTP响应头（键值对）
- **示例**:

```cpp
headers["Content-Type"] = "application/json";
headers["Content-Length"] = "123";
```

---

#### 成员函数: is_success()

**实现:**

```cpp
bool is_success() const {
    return status_code >= 200 && status_code < 300;
}
```

**逻辑:** HTTP 2xx状态码表示成功

**使用示例:**

```cpp
HttpResponse response = client.get(url);
if (response.is_success()) {
    process_body(response.body);
} else {
    log_error("HTTP error: " + std::to_string(response.status_code));
}
```

---

### 3.2 类: HttpClient

**完整定义:**

```cpp
class HttpClient {
public:
    HttpClient();
    ~HttpClient();

    // 禁用拷贝，启用移动
    HttpClient(const HttpClient&) = delete;
    HttpClient& operator=(const HttpClient&) = delete;
    HttpClient(HttpClient&&) noexcept;
    HttpClient& operator=(HttpClient&&) noexcept;

    // HTTP请求
    HttpResponse get(const std::string& url);
    HttpResponse post(const std::string& url,
                     const std::string& body,
                     const std::string& content_type = "application/json");

    // 流式请求 (SSE)
    void post_stream(const std::string& url,
                    const std::string& body,
                    const std::string& content_type,
                    std::function<void(const std::string&)> callback);

    // 配置
    void set_timeout(long seconds);
    void add_header(const std::string& key, const std::string& value);
    void clear_headers();

private:
    class Impl;
    std::unique_ptr<Impl> impl_;
};
```

---

### 3.3 PIMPL实现: HttpClient::Impl

**定义 (在.cpp文件中):**

```cpp
class HttpClient::Impl {
public:
    Impl() : timeout_(120L) {  // 默认120秒超时
        CurlGlobalInit::getInstance();
    }

    long timeout_;                              // 超时时间（秒）
    std::map<std::string, std::string> headers_; // 自定义HTTP头
};
```

**成员详解:**

**timeout\_**

- **默认值**: 120秒
- **原因**: 流式AI响应可能很慢，需要较长超时

**headers\_**

- **作用**: 存储用户自定义的HTTP头
- **使用**: 通过`add_header()`添加

---

### 3.4 StreamContext结构 (内部)

**定义:**

```cpp
struct StreamContext {
    std::function<void(const std::string&)>* callback; // 用户回调
    std::string buffer;                                // 累积缓冲区
    std::string last_error;                            // 最后的错误

    static size_t find_valid_utf8_end(const std::string& str);
    void safe_callback(const std::string& data);
    void process_chunk(const char* data, size_t size);
    void flush();
};
```

**作用:** 处理SSE流式数据的上下文，解决UTF-8边界和SSE事件边界问题。

---

## 第四部分：API接口详解

### 4.1 构造和析构

#### 构造函数

```cpp
HttpClient::HttpClient() : impl_(std::make_unique<Impl>()) {}
```

- 创建PIMPL实现对象
- 通过单例确保libcurl已初始化

#### 析构函数

```cpp
HttpClient::~HttpClient() = default;
```

- 自动销毁`impl_`（RAII）
- libcurl清理由单例管理

---

### 4.2 移动语义

```cpp
HttpClient(HttpClient&&) noexcept = default;
HttpClient& operator=(HttpClient&&) noexcept = default;
```

**为什么支持移动？**

- `std::unique_ptr`只能移动，不能拷贝
- 允许HttpClient作为返回值
- 支持在容器中存储

**为什么禁用拷贝？**

```cpp
HttpClient(const HttpClient&) = delete;
HttpClient& operator=(const HttpClient&) = delete;
```

- 避免共享libcurl状态
- 避免意外的深拷贝开销

---

### 4.3 GET请求

**签名:**

```cpp
HttpResponse get(const std::string& url);
```

**功能:** 执行HTTP GET请求

**使用示例:**

```cpp
HttpClient client;
client.set_timeout(30);
client.add_header("Authorization", "Bearer token123");

HttpResponse response = client.get("https://api.example.com/agent");

if (response.is_success()) {
    std::cout << "Body: " << response.body << std::endl;
}
```

---

### 4.4 POST请求

**签名:**

```cpp
HttpResponse post(const std::string& url,
                 const std::string& body,
                 const std::string& content_type = "application/json");
```

**参数:**

- `url`: 请求URL
- `body`: 请求体（通常是JSON字符串）
- `content_type`: Content-Type头（默认`application/json`）

**使用示例:**

```cpp
HttpClient client;

JsonRpcRequest request("req-001", "tasks/get", R"({"id":"task-123"})");
std::string request_json = request.to_json();

HttpResponse response = client.post(
    "https://agent.example.com/rpc",
    request_json
);

if (response.is_success()) {
    JsonRpcResponse rpc_response = JsonRpcResponse::from_json(response.body);
    // 处理响应
}
```

---

### 4.5 流式POST请求 (SSE)

**签名:**

```cpp
void post_stream(const std::string& url,
                const std::string& body,
                const std::string& content_type,
                std::function<void(const std::string&)> callback);
```

**功能:** 发送POST请求并接收SSE流式响应

**参数:**

- `callback`: 每收到一个完整的SSE事件时调用

**使用示例:**

```cpp
HttpClient client;

JsonRpcRequest request("req-002", "message/stream", params.dump());

client.post_stream(
    "https://agent.example.com/rpc",
    request.to_json(),
    "application/json",
    [](const std::string& event) {
        // 每收到一个SSE事件都会调用这个回调
        std::cout << "Event: " << event << std::endl;

        // 解析SSE事件
        if (event.find("data:") == 0) {
            std::string data = event.substr(5); // 跳过"data:"
            json j = json::parse(data);
            std::cout << "Type: " << j["event"] << std::endl;
        }
    }
);
```

**SSE事件格式:**

```
data: {"event": "thinking", "message": "Processing..."}\n
\n
```

---

### 4.6 配置方法

#### set_timeout()

```cpp
void set_timeout(long seconds);
```

- 设置请求超时时间（秒）
- **注意**: 流式请求使用特殊的低速超时策略

#### add_header()

```cpp
void add_header(const std::string& key, const std::string& value);
```

- 添加自定义HTTP头
- **示例**:

```cpp
client.add_header("Authorization", "Bearer token123");
client.add_header("X-Custom-Header", "value");
```

#### clear_headers()

```cpp
void clear_headers();
```

- 清除所有自定义HTTP头

---

## 第五部分：实现细节 (Part 1)

### 5.1 libcurl全局初始化（单例模式）

**问题:** libcurl要求在使用前调用`curl_global_init()`，程序结束时调用`curl_global_cleanup()`，且只能调用一次。

**解决方案:** 单例模式确保全局初始化只执行一次

**实现:**

```cpp
class CurlGlobalInit {
public:
    static CurlGlobalInit& getInstance() {
        static CurlGlobalInit instance;  // 静态局部变量，线程安全
        return instance;
    }

    CurlGlobalInit(const CurlGlobalInit&) = delete;
    CurlGlobalInit& operator=(const CurlGlobalInit&) = delete;

private:
    CurlGlobalInit() {
        curl_global_init(CUR L_GLOBAL_DEFAULT);
    }

    ~CurlGlobalInit() {
        curl_global_cleanup();
    }
};
```

**使用:**

```cpp
HttpClient::Impl::Impl() {
    // 确保libcurl已初始化（多次调用也安全）
    CurlGlobalInit::getInstance();
}
```

**优点:**

- ✅ 线程安全（C++11保证）
- ✅ 自动初始化和清理
- ✅ 多个HttpClient实例共享一个初始化

---

### 5.2 CURL回调函数

#### 普通响应写入回调

**libcurl机制:** CURL接收到数据后，调用用户提供的回调函数。

**实现:**

```cpp
static size_t write_callback(void* contents, size_t size, size_t nmemb, void* userp) {
    size_t total_size = size * nmemb;
    std::string* response = static_cast<std::string*>(userp);
    response->append(static_cast<char*>(contents), total_size);
    return total_size;  // 返回处理的字节数
}
```

**参数说明:**

- `contents`: CURL传递的数据块指针
- `size` × `nmemb`: 数据块大小（字节）
- `userp`: 用户数据指针（指向响应体字符串）

**使用:**

```cpp
std::string response_body;
curl_easy_setopt(curl, CURLOPT_WRITEFUNCTION, write_callback);
curl_easy_setopt(curl, CURLOPT_WRITEDATA, &response_body);
```

---

#### 流式回调

**实现:**

```cpp
static size_t stream_callback(void* contents, size_t size, size_t nmemb, void* userp) {
    size_t total_size = size * nmemb;
    auto* ctx = static_cast<StreamContext*>(userp);
    ctx->process_chunk(static_cast<const char*>(contents), total_size);
    return total_size;
}
```

**区别:** 传递`StreamContext`而非字符串，进行复杂的边界处理。

---

### 5.3 GET请求实现

**完整流程:**

```cpp
HttpResponse HttpClient::get(const std::string& url) {
    // 1. 初始化CURL
    CURL* curl = curl_easy_init();
    if (!curl) {
        throw A2AException("Failed to initialize CURL", ErrorCode::InternalError);
    }

    std::string response_body;
    HttpResponse response;

    // 2. 设置选项
    curl_easy_setopt(curl, CURLOPT_URL, url.c_str());
    curl_easy_setopt(curl, CURLOPT_WRITEFUNCTION, write_callback);
    curl_easy_setopt(curl, CURLOPT_WRITEDATA, &response_body);
    curl_easy_setopt(curl, CURLOPT_TIMEOUT, impl_->timeout_);
    curl_easy_setopt(curl, CURLOPT_FOLLOWLOCATION, 1L);  // 跟随重定向

    // 3. 添加自定义headers
    struct curl_slist* header_list = nullptr;
    for (const auto& [key, value] : impl_->headers_) {
        std::string header = key + ": " + value;
        header_list = curl_slist_append(header_list, header.c_str());
    }
    if (header_list) {
        curl_easy_setopt(curl, CURLOPT_HTTPHEADER, header_list);
    }

    // 4. 执行请求
    CURLcode res = curl_easy_perform(curl);

    // 5. 检查错误
    if (res != CURLE_OK) {
        curl_slist_free_all(header_list);
        curl_easy_cleanup(curl);
        throw A2AException(
            std::string("CURL error: ") + curl_easy_strerror(res),
            ErrorCode::InternalError
        );
    }

    // 6. 提取状态码
    long status_code;
    curl_easy_getinfo(curl, CURLINFO_RESPONSE_CODE, &status_code);

    response.status_code = static_cast<int>(status_code);
    response.body = response_body;

    // 7. 清理资源
    curl_slist_free_all(header_list);
    curl_easy_cleanup(curl);

    return response;
}
```

**关键点:**

1. **资源管理**: 确保在所有路径上清理CURL和header_list
2. **错误处理**: CURL错误转换为A2AException
3. **自定义headers**: 遍历`impl_->headers_`添加
4. **跟随重定向**: `CURLOPT_FOLLOWLOCATION`

---

### 5.4 POST请求实现

**与GET的区别:**

```cpp
curl_easy_setopt(curl, CURLOPT_POST, 1L);                     // 使用POST方法
curl_easy_setopt(curl, CURLOPT_POSTFIELDS, body.c_str());     // 设置请求体
curl_easy_setopt(curl, CURLOPT_POSTFIELDSIZE, body.length()); // 设置请求体大小
```

**Content-Type设置:**

```cpp
struct curl_slist* header_list = nullptr;
header_list = curl_slist_append(header_list,
                                ("Content-Type: " + content_type).c_str());
```

---

文档将在Part 2继续讲解流式请求实现、UTF-8边界处理、SSE事件切分等复杂内容...

---

**文档版本:** v1.0 (Part 1/3)  
**最后更新:** 2026-02-05  
**作者:** AI Assistant  
**适用A2A版本:** v0.3.0
