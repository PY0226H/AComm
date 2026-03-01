# http_client.hpp + .cpp 模块详解 (Part 2)

> 续前文 [Part 1](./07_http_client_explanation_part1.md)  
> 本部分讲解SSE流式处理、UTF-8边界处理等高级特性

---

## 第五部分：实现细节 (Part 2 - 流式处理)

### 5.5 StreamContext结构详解

**核心问题:**

1. CURL按网络包边界返回数据，**不保证UTF-8字符完整**
2. SSE事件以`\n\n`分隔，**网络包可能在事件中间切断**

**解决方案:** `StreamContext`提供缓冲和边界检测

---

#### StreamContext完整定义

```cpp
struct StreamContext {
    std::function<void(const std::string&)>* callback;  // 用户回调函数
    std::string buffer;                                 // 累积缓冲区
    std::string last_error;                             // 最后的错误信息

    // UTF-8完整性检测
    static size_t find_valid_utf8_end(const std::string& str);

    // 安全调用回调（捕获异常）
    void safe_callback(const std::string& data);

    // 处理数据块（核心逻辑）
    void process_chunk(const char* data, size_t size);

    // 刷新剩余缓冲区
    void flush();
};
```

---

### 5.6 UTF-8边界检测: find_valid_utf8_end()

**功能:** 检测字符串末尾是否有不完整的UTF-8序列

**完整实现:**

```cpp
static size_t find_valid_utf8_end(const std::string& str) {
    if (str.empty()) return 0;

    size_t len = str.length();
    size_t check_start = (len > 4) ? len - 4 : 0;  // UTF-8最多4字节

    // 从末尾向前最多检查4个字节
    for (size_t i = len; i > check_start; ) {
        i--;
        unsigned char c = static_cast<unsigned char>(str[i]);

        if ((c & 0x80) == 0) {
            // 单字节字符 (ASCII): 0xxxxxxx
            return len;  // 之后的都是有效的
        }
        else if ((c & 0xC0) == 0x80) {
            // 后续字节: 10xxxxxx
            continue;  // 继续向前查找起始字节
        }
        else if ((c & 0xE0) == 0xC0) {
            // 双字节起始: 110xxxxx
            size_t expected_len = 2;
            size_t actual_len = len - i;
            return (actual_len >= expected_len) ? len : i;
        }
        else if ((c & 0xF0) == 0xE0) {
            // 三字节起始: 1110xxxx
            size_t expected_len = 3;
            size_t actual_len = len - i;
            return (actual_len >= expected_len) ? len : i;
        }
        else if ((c & 0xF8) == 0xF0) {
            // 四字节起始: 11110xxx
            size_t expected_len = 4;
            size_t actual_len = len - i;
            return (actual_len >= expected_len) ? len : i;
        }
    }

    return len;  // 默认返回全部
}
```

---

**UTF-8编码规则:**

| 字节数 | 起始字节   | 后续字节                     | 示例字符                 |
| ------ | ---------- | ---------------------------- | ------------------------ |
| 1      | `0xxxxxxx` | 无                           | A (0x41)                 |
| 2      | `110xxxxx` | `10xxxxxx`                   | ñ (0xC3 0xB1)            |
| 3      | `1110xxxx` | `10xxxxxx 10xxxxxx`          | 你 (0xE4 0xBD 0xA0)      |
| 4      | `11110xxx` | `10xxxxxx 10xxxxxx 10xxxxxx` | 😀 (0xF0 0x9F 0x98 0x80) |

---

**示例场景:**

**场景1: 完整的UTF-8字符**

```
str = "你好" = [0xE4 0xBD 0xA0 0xE5 0xA5 0xBD]
                 ──────1字符────  ──────2字符────
find_valid_utf8_end(str) -> 6 (全部有效)
```

**场景2: 不完整的UTF-8字符**

```
str = "你好世" 但最后一个字被切断
    = [0xE4 0xBD 0xA0 0xE5 0xA5 0xBD 0xE7]
       ──────1──────  ──────2──────  ───3(不完整)

find_valid_utf8_end(str) -> 6 (返回第3个字符起始位置之前)
```

---

### 5.7 安全回调: safe_callback()

**功能:** 调用用户回调，捕获所有异常，避免中断CURL

**实现:**

```cpp
void safe_callback(const std::string& data) {
    try {
        (*callback)(data);  // 调用用户回调
    } catch (const std::exception& e) {
        // 记录错误但不传播异常
        last_error = e.what();
    } catch (...) {
        last_error = "Unknown exception in callback";
    }
}
```

**为什么需要捕获异常？**

1. **CURL要求**: 回调函数不应抛出异常，否刚会导致未定义行为
2. **健壮性**: 用户回调可能有bug，不应影响HTTP请求继续
3. **错误记录**: 保存错误信息供调试

---

### 5.8 数据块处理: process_chunk()

**核心功能:** 按SSE事件边界（`\n\n`）切分数据，确保UTF-8完整

**完整实现:**

```cpp
void process_chunk(const char* data, size_t size) {
    // 1. 追加到缓冲区
    buffer.append(data, size);

    // 2. 按双换行符切分SSE事件
    size_t pos = 0;
    while (pos < buffer.size()) {
        // 查找事件分隔符 \n\n
        size_t event_end = buffer.find("\n\n", pos);
        if (event_end == std::string::npos) {
            // 没有找到完整事件，等待更多数据
            break;
        }

        // 3. 提取完整事件（包含第一个\n）
        std::string event = buffer.substr(pos, event_end - pos + 1);

        // 4. 验证UTF-8完整性
        size_t valid_end = find_valid_utf8_end(event);
        if (valid_end == event.length()) {
            // UTF-8完整，传递给回调
            safe_callback(event);
        }
        // 如果UTF-8不完整，跳过这个事件（理论上不应发生）

        pos = event_end + 2;  // 跳过 \n\n
    }

    // 5. 保留未处理的不完整数据
    if (pos < buffer.size()) {
        buffer = buffer.substr(pos);
    } else {
        buffer.clear();
    }
}
```

---

**工作流程图:**

```
CURL数据块
    ↓
追加到buffer
    ↓
查找 \n\n (SSE事件分隔符)
    ↓
  找到？
    ┌─ 是 ─→ 提取事件
    │         ↓
    │       检查UTF-8完整性
    │         ↓
    │       完整？
    │         ┌─ 是 ─→ safe_callback(event)
    │         └─ 否 ─→ 跳过（不应发生）
    │         ↓
    │       移动pos到下一个事件
    │         ↓
    │       继续查找下一个 \n\n
    │
    └─ 否 ─→ 保留buffer，等待更多数据
```

---

**示例场景:**

**场景1: 完整事件**

```
网络包1: "data: {\"msg\": \"hello\"}\n\n"
         ↓
buffer = "data: {\"msg\": \"hello\"}\n\n"
         ↓
找到 \n\n 在位置21
         ↓
event = "data: {\"msg\": \"hello\"}\n"
         ↓
UTF-8完整 ✓
         ↓
callback(event)
         ↓
buffer清空
```

**场景2: 跨包事件**

```
网络包1: "data: {\"ms"
         ↓
buffer = "data: {\"ms"
         ↓
未找到 \n\n，保留buffer

网络包2: "g\": \"hello\"}\n\n"
         ↓
buffer = "data: {\"msg\": \"hello\"}\n\n"
         ↓
找到 \n\n
         ↓
提取完整事件 ✓
         ↓
callback(event)
```

**场景3: UTF-8跨包**

```
网络包1: "data: 你好" (假设"好"被切断)
       = "data: " + [0xE4 0xBD 0xA0] + [0xE5]
                      ────你────     ───好(不完整)
         ↓
buffer = "data: 你[0xE5]"
         ↓
未找到 \n\n，保留buffer

网络包2: [0xA5 0xBD] + "\n\n"
       = ───好(续)──   事件结束
         ↓
buffer = "data: 你好\n\n"
         ↓
找到 \n\n，UTF-8完整 ✓
         ↓
callback(event)
```

---

### 5.9 缓冲区刷新: flush()

**功能:** SSE流结束时，处理buffer中剩余的数据

**实现:**

```cpp
void flush() {
    if (!buffer.empty()) {
        // 验证UTF-8完整性
        size_t valid_end = find_valid_utf8_end(buffer);
        if (valid_end > 0) {
            std::string valid_data = buffer.substr(0, valid_end);
            if (!valid_data.empty() && valid_data != "\n") {
                safe_callback(valid_data);
            }
        }
        buffer.clear();
    }
}
```

**使用场景:**

- SSE流正常结束，但最后一个事件没有以`\n\n`结尾
- 确保所有有效数据都被处理

---

### 5.10 流式POST实现: post_stream()

**完整实现:**

```cpp
void HttpClient::post_stream(
    const std::string& url,
    const std::string& body,
    const std::string& content_type,
    std::function<void(const std::string&)> callback
) {
    // 1. 初始化CURL
    CURL* curl = curl_easy_init();
    if (!curl) {
        throw A2AException("Failed to initialize CURL", ErrorCode::InternalError);
    }

    // 2. 创建流式处理上下文
    StreamContext ctx;
    ctx.callback = &callback;

    // 3. 设置CURL选项（POST）
    curl_easy_setopt(curl, CURLOPT_URL, url.c_str());
    curl_easy_setopt(curl, CURLOPT_POST, 1L);
    curl_easy_setopt(curl, CURLOPT_POSTFIELDS, body.c_str());
    curl_easy_setopt(curl, CURLOPT_POSTFIELDSIZE, body.length());

    // 4. 设置流式回调
    curl_easy_setopt(curl, CURLOPT_WRITEFUNCTION, stream_callback);
    curl_easy_setopt(curl, CURLOPT_WRITEDATA, &ctx);  // 传递上下文

    // 5. 流式请求：使用低速超时而非总超时
    curl_easy_setopt(curl, CURLOPT_TIMEOUT, 0L);         // 禁用总超时
    curl_easy_setopt(curl, CURLOPT_LOW_SPEED_LIMIT, 1L); // 最低速度 1 byte/s
    curl_easy_setopt(curl, CURLOPT_LOW_SPEED_TIME, 60L); // 60秒内低于最低速度则超时

    // 6. 设置headers
    struct curl_slist* header_list = nullptr;
    header_list = curl_slist_append(header_list,
                                    ("Content-Type: " + content_type).c_str());
    header_list = curl_slist_append(header_list, "Accept: text/event-stream");

    for (const auto& [key, value] : impl_->headers_) {
        std::string header = key + ": " + value;
        header_list = curl_slist_append(header_list, header.c_str());
    }

    curl_easy_setopt(curl, CURLOPT_HTTPHEADER, header_list);

    // 7. 执行请求（阻塞直到流结束）
    CURLcode res = curl_easy_perform(curl);

    // 8. 刷新剩余缓冲区
    ctx.flush();

    // 9. 清理资源
    curl_slist_free_all(header_list);
    curl_easy_cleanup(curl);

    // 10. 检查错误
    if (res != CURLE_OK) {
        throw A2AException(
            std::string("CURL error: ") + curl_easy_strerror(res),
            ErrorCode::InternalError
        );
    }
}
```

---

**关键设计:**

#### 1. 超时策略

**普通请求:**

```cpp
curl_easy_setopt(curl, CURLOPT_TIMEOUT, 120L);  // 总超时120秒
```

**流式请求:**

```cpp
curl_easy_setopt(curl, CURLOPT_TIMEOUT, 0L);         // 禁用总超时
curl_easy_setopt(curl, CURLOPT_LOW_SPEED_LIMIT, 1L);  // 最低速度 1 byte/s
curl_easy_setopt(curl, CURLOPT_LOW_SPEED_TIME, 60L);  // 60秒低速超时
```

**原因:**

- SSE流可能持续很长时间（几分钟甚至更久）
- 只要服务器在推送数据，就不应超时
- 只有当60秒内完全没有数据才视为超时

---

#### 2. SSE专用Header

```cpp
header_list = curl_slist_append(header_list, "Accept: text/event-stream");
```

**作用:** 告诉服务器客户端期待SSE格式的流式响应

---

#### 3. 回调上下文

```cpp
StreamContext ctx;
ctx.callback = &callback;

curl_easy_setopt(curl, CURLOPT_WRITEDATA, &ctx);
```

**为什么传递上下文而非直接传递callback？**

- 需要缓冲区来累积数据
- 需要UTF-8边界检测
- 需要SSE事件切分逻辑

---

#### 4. 阻塞执行

```cpp
CURLcode res = curl_easy_perform(curl);  // 阻塞直到流结束
```

**特点:**

- `curl_easy_perform`在SSE流持续期间会一直阻塞
- 每收到数据就调用`stream_callback`
- 流结束（服务器关闭连接）后返回

---

## 第六部分：设计模式和最佳实践

### 6.1 使用的设计模式

#### 模式1: PIMPL (Pointer to Implementation)

**实现:**

```cpp
class HttpClient {
private:
    class Impl;
    std::unique_ptr<Impl> impl_;
};
```

**优点:**

- 隐藏libcurl依赖
- 减少编译依赖
- ABI稳定性

---

#### 模式2: 单例模式 (Singleton)

**实现:**

```cpp
class CurlGlobalInit {
public:
    static CurlGlobalInit& getInstance() {
        static CurlGlobalInit instance;
        return instance;
    }
};
```

**用途:** 确保libcurl全局初始化只执行一次

---

#### 模式3: RAII (Resource Acquisition Is Initialization)

**实现:**

```cpp
CURL* curl = curl_easy_init();
// ... 使用curl
curl_easy_cleanup(curl);  // 确保资源释放
```

**改进建议:** 使用RAII封装

```cpp
class CURLHandle {
    CURL* curl_;
public:
    CURLHandle() : curl_(curl_easy_init()) {
        if (!curl_) throw std::runtime_error("CURL init failed");
    }
    ~CURLHandle() { if (curl_) curl_easy_cleanup(curl_); }

    CURL* get() { return curl_; }
};

// 使用
CURLHandle curl;
curl_easy_setopt(curl.get(), ...);  // 异常安全
```

---

#### 模式4: 回调模式 (Callback Pattern)

**实现:**

```cpp
void post_stream(..., std::function<void(const std::string&)> callback);
```

**特点:**

- 用户提供处理逻辑
- HttpClient负责数据获取和边界处理

---

### 6.2 编码最佳实践

#### 实践1: 异常安全的资源管理

**当前实现:**

```cpp
struct curl_slist* header_list = nullptr;
header_list = curl_slist_append(...);
// ... 可能抛异常的代码
curl_slist_free_all(header_list);  // 可能不被执行
```

**改进建议:** 使用RAII

```cpp
class CurlHeaderList {
    struct curl_slist* list_ = nullptr;
public:
    ~CurlHeaderList() { curl_slist_free_all(list_); }

    void append(const std::string& header) {
        list_ = curl_slist_append(list_, header.c_str());
    }

    struct curl_slist* get() { return list_; }
};
```

---

#### 实践2: 禁用拷贝，启用移动

```cpp
HttpClient(const HttpClient&) = delete;
HttpClient& operator=(const HttpClient&) = delete;
HttpClient(HttpClient&&) noexcept = default;
HttpClient& operator=(HttpClient&&) noexcept = default;
```

**理由:**

- `std::unique_ptr`不可拷贝
- 避免共享CURL状态
- 支持作为返回值

---

#### 实践3: 缓冲区复用

**SSE流处理:**

```cpp
std::string buffer;  // 复用buffer，避免频繁分配
buffer.append(data, size);  // 追加而非创建新字符串
```

**优化:**

```cpp
buffer.reserve(8192);  // 预分配空间
```

---

### 6.3 SOLID原则应用

#### S - 单一职责原则 ✓

- `HttpClient`: 只负责HTTP通信
- `StreamContext`: 只负责SSE流处理
- `CurlGlobalInit`: 只负责libcurl初始化

#### D - 依赖倒置原则 ✓

- 依赖抽象（`std::function`回调）而非具体类

---

文档将在Part 3继续讲解使用示例、常见问题、测试调试等内容...

---

**文档版本:** v1.0 (Part 2/3)  
**最后更新:** 2026-02-05  
**作者:** AI Assistant  
**适用A2A版本:** v0.3.0
