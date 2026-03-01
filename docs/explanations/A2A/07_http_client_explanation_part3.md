# http_client.hpp + .cpp 模块详解 (Part 3)

> 续前文 [Part 2](./07_http_client_explanation_part2.md)  
> 本部分讲解使用示例、常见问题、测试、面试题等

---

## 第七部分：使用示例

### 7.1 基本HTTP请求

#### 示例1: 简单GET请求

```cpp
#include "a2a/core/http_client.hpp"

HttpClient client;
client.set_timeout(30);

try {
    HttpResponse response = client.get("https://api.example.com/status");

    if (response.is_success()) {
        std::cout << "Status: " << response.status_code << std::endl;
        std::cout << "Body: " << response.body << std::endl;
    } else {
        std::cerr << "HTTP error: " << response.status_code << std::endl;
    }
} catch (const A2AException& e) {
    std::cerr << "Request failed: " << e.what() << std::endl;
}
```

---

#### 示例2: POST JSON-RPC请求

```cpp
HttpClient client;
client.add_header("Authorization", "Bearer token123");

// 构造JSON-RPC请求
JsonRpcRequest request("req-001", A2AMethods::TASK_GET, R"({"id":"task-123"})");

// 发送POST请求
HttpResponse response = client.post(
    "https://agent.example.com/rpc",
    request.to_json()
);

if (response.is_success()) {
    // 解析JSON-RPC响应
    JsonRpcResponse rpc_response = JsonRpcResponse::from_json(response.body);

    if (rpc_response.is_success()) {
        std::cout << "Result: " << *rpc_response.result_json() << std::endl;
    } else {
        const auto& error = *rpc_response.error();
        std::cerr << "RPC error [" << error.code << "]: "
                  << error.message << std::endl;
    }
}
```

---

### 7.2 SSE流式请求

#### 示例1: 接收实时AI响应

```cpp
HttpClient client;

// 构造流式请求
JsonRpcRequest request("req-002", A中AMethods::MESSAGE_STREAM);
json params;
params["message"] = message.to_json();
request.set_params_json(params.dump());

// 发送流式请求
client.post_stream(
    "https://ai-agent.example.com/rpc",
    request.to_json(),
    "application/json",
    [](const std::string& event) {
        // 解析SSE事件
        if (event.find("data:") == 0) {
            std::string data_str = event.substr(5);  // 跳过"data:"
            data_str.erase(data_str.find_last_not_of(" \n\r\t") + 1);  // trim

            try {
                json data = json::parse(data_str);

                std::string event_type = data["event"];

                if (event_type == "thinking") {
                    std::cout << "[思考] " << data["message"] << std::endl;
                }
                else if (event_type == "content") {
                    std::cout << data["text"];  // 逐字输出
                    std::cout.flush();
                }
                else if (event_type == "done") {
                    std::cout << "\n[完成] Task ID: " << data["task_id"] << std::endl;
                }
            } catch (const json::parse_error& e) {
                // 跳过无法解析的事件
            }
        }
    }
);
```

**输出示例:**

```
[思考] 正在分析问题...
[思考] 查询知识库...
答案是42
[完成] Task ID: task-456
```

---

#### 示例2: 任务进度监控

```cpp
void monitor_task_progress(const std::string& task_id) {
    HttpClient client;

    JsonRpcRequest request("req-003", A2AMethods::TASK_SUBSCRIBE);
    request.set_params_json(R"({"id":")" + task_id + R"("})");

    std::cout << "监控任务: " << task_id << std::endl;

    client.post_stream(
        "https://agent.example.com/rpc",
        request.to_json(),
        "application/json",
        [task_id](const std::string& event) {
            if (event.find("data:") == 0) {
                json data = json::parse(event.substr(5));

                if (data.contains("task")) {
                    AgentTask task = AgentTask::from_json(data["task"].dump());

                    std::cout << "\r状态: " << task_state_to_string(task.status().state())
                              << "    " << std::flush;

                    if (task.is_terminal()) {
                        std::cout << "\n任务结束!" << std::endl;
                    }
                }
            }
        }
    );
}
```

---

### 7.3 自定义HTTP头

```cpp
HttpClient client;

// 添加认证头
client.add_header("Authorization", "Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...");

// 添加自定义元数据
client.add_header("X-Request-ID", "req-" + generate_uuid());
client.add_header("X-Client-Version", "1.0.0");

// 发送请求（所有自定义头都会附加）
HttpResponse response = client.post(url, body);

// 清除头部（下次请求不会包含）
client.clear_headers();
```

---

## 第八部分：常见问题和陷阱

### 8.1 常见错误

#### 错误1: SSE回调中阻塞太久

```cpp
// ❌ 错误：回调中执行耗时操作
client.post_stream(url, body, type, [](const std::string& event) {
    process_heavy_task(event);  // 可能阻塞几秒
});
// 问题：阻塞回调会延迟处理后续事件

// ✓ 正确：使用队列+异步处理
std::queue<std::string> event_queue;
std::mutex queue_mutex;

client.post_stream(url, body, type, [&](const std::string& event) {
    std::lock_guard<std::mutex> lock(queue_mutex);
    event_queue.push(event);  // 快速入队
});

// 另一个线程处理队列
std::thread processor([&]() {
    while (true) {
        std::string event;
        {
            std::lock_guard<std::mutex> lock(queue_mutex);
            if (event_queue.empty()) continue;
            event = event_queue.front();
            event_queue.pop();
        }
        process_heavy_task(event);
    }
});
```

---

#### 错误2: 忘记处理异常

```cpp
// ❌ 错误：未捕获异常
HttpResponse response = client.get(url);  // 可能抛A2AException

// ✓ 正确：捕获异常
try {
    HttpResponse response = client.get(url);
} catch (const A2AException& e) {
    if (e.error_code() == ErrorCode::InternalError) {
        log_error("Network error: " + std::string(e.what()));
    }
}
```

---

#### 错误3: 超时设置不当

```cpp
// ❌ 错误：流式请求设置短超时
client.set_timeout(10);  // 10秒
client.post_stream(...);  // 可能在AI还在思考时就超时

// ✓ 正确：流式请求依赖LOW_SPEED_TIMEOUT
// set_timeout对post_stream无效，已内置60秒低速超时
client.post_stream(...);  // 只要有数据流就不会超时
```

---

### 8.2 性能陷阱

#### 陷阱1: 频繁创建HttpClient

```cpp
// ❌ 低效：每次请求创建新客户端
for (int i = 0; i < 100; ++i) {
    HttpClient client;  // 重复初始化开销
    client.get(url);
}

// ✓ 高效：复用客户端
HttpClient client;
for (int i = 0; i < 100; ++i) {
    client.get(url);
}
```

---

#### 陷阱2: SSE回调中的字符串拷贝

```cpp
// ⚠️ 注意：回调传递const引用，避免拷贝
client.post_stream(url, body, type, [](const std::string& event) {
    // event是引用，不拷贝
    process(event);
});

// 如果需要存储，显式拷贝
std::vector<std::string> events;
client.post_stream(url, body, type, [&events](const std::string& event) {
    events.push_back(event);  // 显式拷贝
});
```

---

### 8.3 常见问题解答

**Q1: HttpClient是线程安全的吗？**

A: **不是**。每个线程应使用独立的HttpClient实例。

**原因:**

- `impl_->headers_`不是线程安全的
- libcurl的handle不应跨线程共享

**推荐做法:**

```cpp
// 每个线程创建自己的HttpClient
void worker_thread() {
    HttpClient client;  // 线程局部
    client.get(url);
}
```

---

**Q2: 如何取消正在进行的请求？**

A: libcurl不直接支持取消，但可以通过以下方式实现：

**方法1: 超时**

```cpp
client.set_timeout(5);  // 5秒后自动超时
```

**方法2: 回调返回0（SSE流）**

```cpp
// 从回调返回0会中止CURL请求（当前实现不支持，需修改）
// 需要修改stream_callback返回值
```

**方法3: 使用线程+取消标志**

```cpp
std::atomic<bool> should_cancel{false};

std::thread request_thread([&]() {
    client.post_stream(url, body, type, [&](const std::string& event) {
        if (should_cancel.load()) {
            // 无法从回调中取消，只能停止处理
            return;
        }
        process(event);
    });
});

// 取消
should_cancel.store(true);
request_thread.join();
```

---

**Q3: 如何处理HTTP重定向？**

A: GET请求自动跟随重定向（`CURLOPT_FOLLOWLOCATION`），POST不自动跟随（安全考虑）。

**手动处理3XX状态码:**

```cpp
HttpResponse response = client.post(url, body);

if (response.status_code == 301 || response.status_code == 302) {
    std::string new_url = response.headers["Location"];
    response = client.post(new_url, body);  // 重新请求
}
```

---

**Q4: SSE事件格式必须是`data: ...`吗？**

A: 是的。SSE规范定义事件格式为：

```
data: <payload>\n
\n
```

其他字段（如`event:`, `id:`）当前实现会传递但不解析。

---

**Q5: UTF-8边界检测会影响性能吗？**

A: 影响很小。`find_valid_utf8_end`只检查最后4个字节，时间复杂度O(1)。

---

## 第九部分：与其他模块的关系

### 9.1 上游依赖

```
http_client
    ↑
├─ libcurl (外部库)
├─ std::function, std::unique_ptr (标准库)
└─ exception.hpp (A2A异常)
```

---

### 9.2 下游使用方

```
http_client
    ↓
├─ a2a_client.cpp (RPC请求)
│   ├─ send_message() → post()
│   ├─ send_message_streaming() → post_stream()
│   └─ get_task() → post()
│
└─ 任何需要HTTP通信的模块
```

---

### 9.3 协作场景

#### 场景: 完整的RPC调用流程

```
用户代码
  ↓
A2AClient.send_message()
  ↓
构造JsonRpcRequest
  ↓
HttpClient.post(url, request.to_json())
  ↓
libcurl发送HTTP POST
  ↓
服务器处理
  ↓
HTTP响应
  ↓
HttpClient.post()返回HttpResponse
  ↓
JsonRpcResponse.from_json(response.body)
  ↓
A2AClient返回结果
  ↓
用户代码处理结果
```

---

## 第十部分：测试和调试

### 10.1 单元测试

```cpp
#include <gtest/gtest.h>
#include "a2a/core/http_client.hpp"

// 测试1: GET请求
TEST(HttpClientTest, GetRequest) {
    HttpClient client;

    // 使用公共测试API
    HttpResponse response = client.get("https://httpbin.org/get");

    EXPECT_TRUE(response.is_success());
    EXPECT_EQ(response.status_code, 200);
    EXPECT_FALSE(response.body.empty());
}

// 测试2: POST请求
TEST(HttpClientTest, PostRequest) {
    HttpClient client;

    std::string test_data = R"({"key": "value"})";
    HttpResponse response = client.post(
        "https://httpbin.org/post",
        test_data
    );

    EXPECT_TRUE(response.is_success());
    EXPECT_NE(response.body.find("value"), std::string::npos);
}

// 测试3: 自定义Header
TEST(HttpClientTest, CustomHeaders) {
    HttpClient client;
    client.add_header("X-Custom-Header", "test-value");

    HttpResponse response = client.get("https://httpbin.org/headers");

    EXPECT_NE(response.body.find("X-Custom-Header"), std::string::npos);
}

// 测试4: 超时
TEST(HttpClientTest, Timeout) {
    HttpClient client;
    client.set_timeout(1);  // 1秒超时

    EXPECT_THROW({
        client.get("https://httpbin.org/delay/5");  // 延迟5秒响应
    }, A2AException);
}

// 测试5: UTF-8边界检测
TEST(StreamContextTest, UTF8BoundaryDetection) {
    std::string complete = "你好";  // 完整UTF-8
    EXPECT_EQ(StreamContext::find_valid_utf8_end(complete), complete.length());

    std::string incomplete = "你\xE5";  // 不完整（"好"的第一个字节）
    EXPECT_LT(StreamContext::find_valid_utf8_end(incomplete), incomplete.length());
}
```

---

### 10.2 调试技巧

#### 技巧1: 启用CURL详细输出

```cpp
// 临时调试代码
curl_easy_setopt(curl, CURLOPT_VERBOSE, 1L);
```

**输出:**

```
* Connected to agent.example.com (1.2.3.4) port 443
> POST /rpc HTTP/1.1
> Host: agent.example.com
> Content-Type: application/json
> Content-Length: 123
...
< HTTP/1.1 200 OK
< Content-Type: application/json
...
```

---

#### 技巧2: 记录SSE事件

```cpp
void debug_sse_stream() {
    client.post_stream(url, body, type, [](const std::string& event) {
        std::cout << "=== SSE Event ===" << std::endl;
        std::cout << event << std::endl;
        std::cout << "Length: " << event.length() << " bytes" << std::endl;
        std::cout << "==================" << std::endl;
    });
}
```

---

#### 技巧3: 断点调试回调

```cpp
client.post_stream(url, body, type, [](const std::string& event) {
    // 在这里设置断点
    if (event.find("error") != std::string::npos) {
        // 调试器会在这里停止
        int debug_here = 1;
    }
});
```

---

## 第十一部分：扩展和演进

### 11.1 可扩展点

#### 扩展1: 支持其他HTTP方法

```cpp
class HttpClient {
public:
    HttpResponse put(const std::string& url, const std::string& body);
    HttpResponse delete_(const std::string& url);
    HttpResponse patch(const std::string& url, const std::string& body);
};
```

---

#### 扩展2: 请求/响应拦截器

```cpp
class HttpClient {
public:
    using RequestInterceptor = std::function<void(HttpRequest&)>;
    using ResponseInterceptor = std::function<void(HttpResponse&)>;

    void add_request_interceptor(RequestInterceptor interceptor);
    void add_response_interceptor(ResponseInterceptor interceptor);
};

// 使用
client.add_request_interceptor([](HttpRequest& req) {
    req.headers["X-Request-Time"] = current_timestamp();
});

client.add_response_interceptor([](HttpResponse& resp) {
    log_response(resp);
});
```

---

### 11.2 未来改进方向

#### 改进1: 连接池

```cpp
class HttpConnectionPool {
    std::vector<CURL*> available_connections_;
    std::mutex mutex_;

public:
    CURL* acquire();
    void release(CURL* curl);
};
```

**优点:** 复用TCP连接，减少握手开销

---

#### 改进2: 异步请求

```cpp
std::future<HttpResponse> client.get_async(const std::string& url);

// 使用
auto future = client.get_async(url);
// ... 做其他事情
HttpResponse response = future.get();  // 阻塞等待结果
```

---

## 第十二部分：面试八股文

### 12.1 基础概念题

**Q1: HttpClient使用了哪种设计模式隐藏实现细节？**

A: **PIMPL (Pointer to Implementation)** 模式

**实现:**

```cpp
class HttpClient {
private:
    class Impl;  // 前向声明
    std::unique_ptr<Impl> impl_;  // 指向实现
};
```

**优点:**

- 隐藏libcurl依赖（头文件不暴露CURL类型）
- 减少编译依赖（修改实现不需重新编译使用者）
- ABI稳定性

---

### 12.2 C++特性题

**Q1: 为什么HttpClient禁用拷贝但允许移动？**

A:

- **禁用拷贝:** `std::unique_ptr`不可拷贝，避免共享CURL状态
- **允许移动:** 支持作为返回值、存入容器

```cpp
HttpClient(const HttpClient&) = delete;              // 禁用拷贝
HttpClient(HttpClient&&) noexcept = default;         // 允许移动
```

---

### 12.3 网络编程题

**Q1: SSE流式请求为什么不使用总超时，而用低速超时？**

A:

**普通请求:**

```cpp
CURLOPT_TIMEOUT = 120  // 总共120秒
```

**流式请求:**

```cpp
CURLOPT_TIMEOUT = 0              // 禁用总超时
CURLOPT_LOW_SPEED_LIMIT = 1      // 最低速度1 byte/s
CURLOPT_LOW_SPEED_TIME = 60      // 60秒低速超时
```

**原因:**

- SSE流可能持续很长时间（几分钟）
- 只要服务器在推送数据就不应超时
- 只有60秒完全无数据才算超时

---

### 12.4 UTF-8编码题

**Q1: 如何检测UTF-8字符串末尾是否有不完整的多字节字符？**

A: 从末尾向前扫描最多4个字节（UTF-8最大长度），检查多字节序列是否完整。

**算法:**

```cpp
size_t find_valid_utf8_end(const std::string& str) {
    // 从末尾向前最多检查4字节
    for (size_t i = str.length(); i > str.length() - 4 && i > 0; i--) {
        unsigned char c = str[i - 1];

        if (c < 0x80) return str.length();  // ASCII，完整

        if ((c & 0xE0) == 0xC0) {  // 2字节起始
            return (str.length() - i + 1 >= 2) ? str.length() : i - 1;
        }
        // ... 检查3字节、4字节
    }
    return str.length();
}
```

---

### 12.5 实战题

**Q1: 如何实现可取消的HTTP请求？**

A: libcurl不直接支持取消，解决方案：

**方案1: 超时中止**

```cpp
client.set_timeout(10);  // 10秒后自动中止
```

**方案2: 线程 + 取消标志**

```cpp
std::atomic<bool> cancelled{false};

std::thread t([&]() {
    client.post_stream(url, body, type, [&](const std::string& event) {
        if (cancelled.load()) return;
        process(event);
    });
});

// 取消
cancelled.store(true);
```

**方案3: 修改回调返回0**

```cpp
// 修改stream_callback，允许回调返回0中止
// (需要修改实现)
```

---

## 第十三部分：参考资料

### 13.1 相关标准和规范

- [libcurl Documentation](https://curl.se/libcurl/)
- [Server-Sent Events Specification](https://html.spec.whatwg.org/multipage/server-sent-events.html)
- [UTF-8 Encoding](https://en.wikipedia.org/wiki/UTF-8)
- [HTTP/1.1 RFC 7230](https://tools.ietf.org/html/rfc7230)

### 13.2 相关代码

- **头文件:** `a2a/include/a2a/core/http_client.hpp`
- **实现文件:** `a2a/src/core/http_client.cpp`
- **使用示例:** `a2a/src/client/a2a_client.cpp`

### 13.3 进一步阅读

- PIMPL模式详解
- libcurl最佳实践
- SSE vs WebSocket对比
- UTF-8编码原理

---

**文档版本:** v1.0 (Part 3/3 - Complete)  
**最后更新:** 2026-02-05  
**作者:** AI Assistant  
**适用A2A版本:** v0.3.0

---

## 系列文档索引

1. [Part 1: 模块概述、PIMPL模式、基本请求](./07_http_client_explanation_part1.md)
2. [Part 2: SSE流式处理、UTF-8边界处理](./07_http_client_explanation_part2.md)
3. **Part 3: 使用示例、常见问题、测试调试** (本文档)
