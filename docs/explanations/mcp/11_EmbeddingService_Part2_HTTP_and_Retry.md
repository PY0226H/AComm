# EmbeddingService 向量化服务详解 (Part 2)

## HTTP API 调用与重试机制

**接续**: [Part 1 - 配置与基础功能](./11_EmbeddingService_Part1_Config_and_Basic.md)

---

## 4️⃣ HTTP API 调用

### 4.1 sendPostRequest - 发送 HTTP POST 请求

#### 函数签名

```cpp
std::string sendPostRequest(const std::string& data);
```

#### 功能说明

**作用**：通过 libcurl 发送 HTTP POST 请求到 DashScope API。

**参数**：

- `data`：请求体（JSON 字符串）

**返回值**：

- `std::string`：响应体（JSON 字符串）

**异常**：

- `std::runtime_error`：CURL 初始化失败、网络错误、超时等

**调用时机**：

- 由 `callApiWithRetry()` 调用
- 每次重试都会调用一次

#### 实现代码（详细注释版）

```cpp
std::string EmbeddingService::sendPostRequest(const std::string& data) {

    // ========================================================================
    // 阶段1: 初始化 CURL
    // ========================================================================

    // 1️⃣ 创建 CURL 句柄
    //    - curl_easy_init() 返回 CURL* 或 nullptr
    CURL* curl = curl_easy_init();
    if (!curl) {
        throw std::runtime_error("Failed to initialize CURL");
    }

    // 2️⃣ 创建响应数据缓冲区
    //    - 用于存储 API 返回的内容
    std::string response_data;

    // ========================================================================
    // 阶段2: 设置 HTTP 请求头
    // ========================================================================

    // 3️⃣ 创建请求头链表
    struct curl_slist* headers = nullptr;

    // 3.1 添加 Content-Type 头
    //     - 告诉服务器请求体是 JSON 格式
    headers = curl_slist_append(headers, "Content-Type: application/json");

    // 3.2 添加 Authorization 头
    //     - Bearer Token 认证方式
    //     - 使用配置中的 API Key
    std::string auth_header = "Authorization: Bearer " + config_.api_key;
    headers = curl_slist_append(headers, auth_header.c_str());

    // ========================================================================
    // 阶段3: 配置 CURL 选项
    // ========================================================================

    // 4️⃣ 设置 URL
    curl_easy_setopt(curl, CURLOPT_URL, config_.api_url.c_str());

    // 5️⃣ 设置请求头
    curl_easy_setopt(curl, CURLOPT_HTTPHEADER, headers);

    // 6️⃣ 设置 POST 数据
    //    - CURLOPT_POSTFIELDS: 指定 POST 请求体
    curl_easy_setopt(curl, CURLOPT_POSTFIELDS, data.c_str());

    // 7️⃣ 设置响应处理回调
    //    - CURLOPT_WRITEFUNCTION: 数据到达时调用的函数
    //    - writeCallback: 静态回调函数（下面定义）
    curl_easy_setopt(curl, CURLOPT_WRITEFUNCTION, writeCallback);

    // 8️⃣ 设置回调函数的用户数据
    //    - CURLOPT_WRITEDATA: 传递给 writeCallback 的参数
    //    - &response_data: 响应数据将写入这个 string
    curl_easy_setopt(curl, CURLOPT_WRITEDATA, &response_data);

    // 9️⃣ 设置超时时间
    //    - CURLOPT_TIMEOUT_MS: 整个请求的最大时长（毫秒）
    //    - 包括连接、发送、接收的总时间
    curl_easy_setopt(curl, CURLOPT_TIMEOUT_MS, config_.timeout_ms);

    // ========================================================================
    // 阶段4: 执行请求
    // ========================================================================

    // 🔟 执行 HTTP 请求
    //    - curl_easy_perform() 会阻塞直到完成或超时
    //    - 返回 CURLcode: CURLE_OK 表示成功
    CURLcode res = curl_easy_perform(curl);

    // ========================================================================
    // 阶段5: 清理资源
    // ========================================================================

    // 1️⃣1️⃣ 释放请求头链表
    curl_slist_free_all(headers);

    // 1️⃣2️⃣ 释放 CURL 句柄
    curl_easy_cleanup(curl);

    // ========================================================================
    // 阶段6: 错误处理
    // ========================================================================

    // 1️⃣3️⃣ 检查执行结果
    if (res != CURLE_OK) {
        // 获取错误描述
        //    - curl_easy_strerror() 将错误码转为可读字符串
        throw std::runtime_error(std::string("CURL error: ") + curl_easy_strerror(res));
    }

    // 1️⃣4️⃣ 返回响应数据
    return response_data;
}
```

#### CURL 回调函数

```cpp
// CURL 数据接收回调函数
//    - 这是一个符合 CURL 规范的 C 风格回调
static size_t writeCallback(
    void* contents,     // 接收到的数据块
    size_t size,        // 单个元素大小
    size_t nmemb,       // 元素数量
    void* userp) {      // 用户数据（我们传入的 &response_data）

    // 1️⃣ 将 void* 转换为 std::string*
    std::string* str = (std::string*)userp;

    // 2️⃣ 计算数据大小
    //    - 总字节数 = size * nmemb
    size_t total_size = size * nmemb;

    // 3️⃣ 追加数据到 string
    //    - contents: char* 数据指针
    //    - total_size: 数据长度
    str->append((char*)contents, total_size);

    // 4️⃣ 返回处理的字节数
    //    - CURL 需要知道有多少数据被成功处理
    //    - 返回值 != total_size 会导致 CURL 认为出错
    return total_size;
}
```

**为什么需要回调函数？**

- CURL 的响应数据是**流式接收**的
- 数据可能分多次到达（多次调用 writeCallback）
- 回调函数负责将每次接收的数据存储起来

#### CURL 错误码示例

| CURLcode                    | 含义      | 原因                   |
| --------------------------- | --------- | ---------------------- |
| `CURLE_OK`                  | 成功      | 请求正常完成           |
| `CURLE_TIMEOUT`             | 超时      | 超过 `timeout_ms` 时间 |
| `CURLE_COULDNT_CONNECT`     | 连接失败  | 网络不通、DNS 失败     |
| `CURLE_HTTP_RETURNED_ERROR` | HTTP 错误 | 4xx/5xx 状态码         |
| `CURLE_SSL_CONNECT_ERROR`   | SSL 错误  | HTTPS 证书问题         |

---

### 4.2 HTTP 请求流程图

```mermaid
sequenceDiagram
    participant Service as EmbeddingService
    participant CURL as libcurl
    participant API as DashScope API

    Service->>CURL: curl_easy_init()
    CURL-->>Service: CURL* handle

    Service->>CURL: 设置 URL
    Service->>CURL: 设置 Headers<br/>(Content-Type, Authorization)
    Service->>CURL: 设置 POST Data
    Service->>CURL: 设置回调函数
    Service->>CURL: 设置超时: 10000ms

    Service->>CURL: curl_easy_perform()
    CURL->>API: POST /api/v1/services/embeddings/...
    API-->>CURL: HTTP 200 OK<br/>{JSON 响应}

    loop 响应数据流式接收
        CURL->>Service: writeCallback(data_chunk)
        Service->>Service: response_data.append(chunk)
    end

    CURL-->>Service: CURLE_OK
    Service->>CURL: curl_easy_cleanup()
    Service-->>Service: return response_data
```

---

## 5️⃣ 重试机制

### 5.1 callApiWithRetry - 带重试的 API 调用⭐核心函数

#### 函数签名

```cpp
std::string callApiWithRetry(const std::string& request_body);
```

#### 功能说明

**作用**：调用 API，失败时自动重试（指数退避策略）。

**参数**：

- `request_body`：请求体（JSON 字符串）

**返回值**：

- `std::string`：成功的响应

**异常**：

- `std::runtime_error`：所有重试都失败后抛出

**调用时机**：

- 由 `embedBatch()` 调用
- 负责处理临时性网络故障

#### 实现代码（详细注释版）

```cpp
std::string EmbeddingService::callApiWithRetry(const std::string& request_body) {

    // ========================================================================
    // 阶段1: 初始化统计信息
    // ========================================================================

    // 1️⃣ 重置重试统计
    //    - 每次调用都重新开始统计
    last_retry_stats_ = RetryStats{};

    // 2️⃣ 保存最后一次异常
    //    - 如果所有重试都失败，重新抛出这个异常
    std::exception_ptr last_exception;

    // ========================================================================
    // 阶段2: 重试循环
    // ========================================================================

    // 3️⃣ 重试循环
    //    - attempt = 0: 首次尝试
    //    - attempt = 1, 2, 3: 重试
    //    - 总共最多 max_retries + 1 次尝试
    for (int attempt = 0; attempt <= config_.max_retries; ++attempt) {

        // 3.1 增加总尝试次数
        last_retry_stats_.total_attempts++;

        // ====================================================================
        // 子阶段2.1: 计算重试延迟（首次尝试跳过）
        // ====================================================================

        if (attempt > 0) {
            // 4️⃣ 计算指数退避延迟
            //    - attempt=1: ~1000ms
            //    - attempt=2: ~2000ms
            //    - attempt=3: ~4000ms
            int delay_ms = calculateBackoffDelay(attempt);

            // 4.1 记录延迟时间
            last_retry_stats_.retry_delays_ms.push_back(delay_ms);

            // 4.2 记录日志
            LOG_WARN("Embedding API retry " + std::to_string(attempt) +
                    "/" + std::to_string(config_.max_retries) +
                    ", delay: " + std::to_string(delay_ms) + "ms");

            // 4.3 调用重试回调（用于测试）
            //     - retry_callback_ 可能为空
            if (retry_callback_) {
                retry_callback_(attempt, delay_ms);
            }

            // 4.4 等待指定时间
            //     - std::this_thread::sleep_for: 阻塞当前线程
            std::this_thread::sleep_for(std::chrono::milliseconds(delay_ms));
        }

        // ====================================================================
        // 子阶段2.2: 执行 HTTP 请求
        // ====================================================================

        try {
            // 5️⃣ 调用 sendPostRequest
            //    - 可能抛出异常
            std::string response = sendPostRequest(request_body);

            // 6️⃣ 成功！
            //    - 增加成功次数
            last_retry_stats_.successful_attempts++;

            // 6.1 直接返回响应
            //     - 不再重试
            return response;

        } catch (const std::exception& e) {
            // 7️⃣ 失败：捕获异常

            // 7.1 增加失败次数
            last_retry_stats_.failed_attempts++;

            // 7.2 保存异常
            //     - std::current_exception(): 获取当前异常的指针
            last_exception = std::current_exception();

            // 7.3 记录错误日志
            LOG_ERROR("Embedding API call failed: " + std::string(e.what()));

            // 7.4 继续循环（尝试下一次重试）
        }
    }

    // ========================================================================
    // 阶段3: 所有重试都失败
    // ========================================================================

    // 8️⃣ 重新抛出最后的异常
    if (last_exception) {
        std::rethrow_exception(last_exception);
    }

    // 9️⃣ 理论上不会到达这里
    //    - 如果到达，说明有 bug（没有捕获到异常但失败了）
    throw std::runtime_error("Embedding API call failed after all retries");
}
```

#### 重试逻辑流程图

```mermaid
flowchart TD
    Start[开始] --> Init[初始化统计信息]
    Init --> Loop{attempt <= max_retries?}

    Loop -->|是| CheckFirst{首次尝试?}
    CheckFirst -->|否| CalcDelay[计算退避延迟]
    CalcDelay --> Sleep[sleep(delay)]
    Sleep --> TryRequest

    CheckFirst -->|是| TryRequest[调用 sendPostRequest]

    TryRequest --> Success{成功?}
    Success -->|是| RecordSuccess[记录成功统计]
    RecordSuccess --> Return[返回响应]

    Success -->|否| RecordFail[记录失败统计]
    RecordFail --> SaveException[保存异常]
    SaveException --> Loop

    Loop -->|否| AllFailed[所有重试失败]
    AllFailed --> Rethrow[重新抛出异常]

    Return --> End[结束]
    Rethrow --> End
```

---

### 5.2 calculateBackoffDelay - 计算指数退避延迟

#### 函数签名

```cpp
int calculateBackoffDelay(int attempt) const;
```

#### 功能说明

**作用**：计算第 N 次重试应该等待的时间（指数退避 + 抖动）。

**参数**：

- `attempt`：重试次数（1, 2, 3, ...）

**返回值**：

- `int`：延迟时间（毫秒）

**算法**：

```
基础延迟 = initial_retry_delay_ms × 2^(attempt-1)
抖动 = random(0, 基础延迟 * 25%)
最终延迟 = 基础延迟 + 抖动
```

#### 实现代码

```cpp
int EmbeddingService::calculateBackoffDelay(int attempt) const {
    // 1️⃣ 计算基础延迟（指数增长）
    //    - initial_retry_delay_ms: 基数（默认1000ms）
    //    - 1 << (attempt - 1): 2的(attempt-1)次方
    //    - attempt=1: 1000 * 2^0 = 1000ms
    //    - attempt=2: 1000 * 2^1 = 2000ms
    //    - attempt=3: 1000 * 2^2 = 4000ms
    int base_delay = config_.initial_retry_delay_ms * (1 << (attempt - 1));

    // 2️⃣ 添加随机抖动（0-25%）
    //    - 目的：避免多个客户端同时重试（雷鸣群羊效应）
    //    - std::rand(): 生成随机数
    //    - % (base_delay / 4 + 1): 限制在 [0, 25%] 范围
    int jitter = (std::rand() % (base_delay / 4 + 1));

    // 3️⃣ 返回最终延迟
    return base_delay + jitter;
}
```

#### 延迟示例表

假设 `initial_retry_delay_ms = 1000`：

| 重试次数 | 基础延迟 | 抖动范围 | 实际延迟范围 |
| -------- | -------- | -------- | ------------ |
| 1        | 1000ms   | 0-250ms  | 1000-1250ms  |
| 2        | 2000ms   | 0-500ms  | 2000-2500ms  |
| 3        | 4000ms   | 0-1000ms | 4000-5000ms  |
| 4        | 8000ms   | 0-2000ms | 8000-10000ms |

**总耗时（最坏情况）**：

```
首次尝试: 0ms
重试1: ~1250ms
重试2: ~2500ms
重试3: ~5000ms
------------------------
总计: ~8750ms + HTTP请求时间
```

#### 为什么需要抖动（Jitter）？

**问题场景**：

```
假设 1000 个客户端同时失败：
- T=0s: 1000 个请求失败
- T=1s: 1000 个请求同时重试（无抖动）→ 服务器压力峰值
- T=2s: 再次失败，1000 个请求同时第二次重试 → 雪崩

加入抖动后：
- T=1s 到 1.25s: 请求分散重试 → 平滑负载
```

**推荐阅读**：

- [AWS Architecture Blog - Exponential Backoff And Jitter](https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/)

---

### 5.3 重试统计示例

```cpp
EmbeddingService service(config);

try {
    // 假设 API 在第 2 次重试时成功
    auto vec = service.embed("Hello");

    const RetryStats& stats = service.getLastRetryStats();

    std::cout << "Total attempts: " << stats.total_attempts << std::endl;
    // 输出: Total attempts: 3  (首次 + 重试1 + 重试2)

    std::cout << "Successful: " << stats.successful_attempts << std::endl;
    // 输出: Successful: 1

    std::cout << "Failed: " << stats.failed_attempts << std::endl;
    // 输出: Failed: 2

    std::cout << "Retry delays: ";
    for (int delay : stats.retry_delays_ms) {
        std::cout << delay << "ms ";
    }
    std::cout << std::endl;
    // 输出: Retry delays: 1123ms 2456ms

} catch (const std::exception& e) {
    // 所有重试都失败
    std::cerr << "Error: " << e.what() << std::endl;
}
```

---

## 6️⃣ 响应解析

### 6.1 parseEmbeddingResponse - 解析 API 响应

#### 函数签名

```cpp
std::vector<std::vector<float>> parseEmbeddingResponse(const std::string& response);
```

#### 功能说明

**作用**：解析 DashScope API 的 JSON 响应，提取向量数据。

**参数**：

- `response`：API 返回的 JSON 字符串

**返回值**：

- `std::vector<std::vector<float>>`：向量列表

**异常**：

- `std::runtime_error`：JSON 格式错误、API 返回错误等

#### 实现代码（详细注释版）

```cpp
std::vector<std::vector<float>> EmbeddingService::parseEmbeddingResponse(
    const std::string& response) {

    try {
        // ====================================================================
        // 阶段1: 解析 JSON
        // ====================================================================

        // 1️⃣ 解析 JSON 字符串
        //    - 可能抛出 json::parse_error
        json response_json = json::parse(response);

        // ====================================================================
        // 阶段2: 检查 API 错误
        // ====================================================================

        // 2️⃣ 检查是否有错误码
        //    - DashScope API 错误响应格式：{"code": "...", "message": "..."}
        if (response_json.contains("code")) {
            // 2.1 提取错误信息
            std::string error_msg = "DashScope API Error: " +
                response_json.value("message", "Unknown error");

            // 2.2 抛出异常
            throw std::runtime_error(error_msg);
        }

        // ====================================================================
        // 阶段3: 提取 embeddings
        // ====================================================================

        // 3️⃣ 创建结果向量
        std::vector<std::vector<float>> results;

        // 4️⃣ 检查响应结构
        //    - 成功响应格式：
        //      {
        //        "output": {
        //          "embeddings": [
        //            {"embedding": [...], "text_index": 0},
        //            {"embedding": [...], "text_index": 1}
        //          ]
        //        }
        //      }
        if (response_json.contains("output") &&
            response_json["output"].contains("embeddings")) {

            // 5️⃣ 遍历 embeddings 数组
            for (const auto& item : response_json["output"]["embeddings"]) {

                // 5.1 检查是否有 embedding 字段
                if (item.contains("embedding")) {

                    // 5.2 创建向量
                    std::vector<float> embedding;

                    // 5.3 遍历 embedding 数组，逐个添加
                    for (const auto& val : item["embedding"]) {
                        embedding.push_back(val.get<float>());
                    }

                    // 5.4 添加到结果中
                    results.push_back(embedding);
                }
            }
        }

        // ====================================================================
        // 阶段4: 验证结果
        // ====================================================================

        // 6️⃣ 检查是否为空
        //    - 如果响应中没有任何 embedding，认为是错误
        if (results.empty()) {
            throw std::runtime_error("No embeddings in response");
        }

        // 7️⃣ 返回结果
        return results;

    } catch (const json::exception& e) {
        // 8️⃣ JSON 解析异常
        //    - 格式错误、类型不匹配等
        throw std::runtime_error(std::string("JSON parse error: ") + e.what());
    }
}
```

#### API 响应示例

**成功响应**：

```json
{
  "output": {
    "embeddings": [
      {
        "text_index": 0,
        "embedding": [0.123, -0.456, 0.789, ..., 0.111]  // 1536个浮点数
      },
      {
        "text_index": 1,
        "embedding": [0.222, -0.333, 0.444, ..., 0.555]
      }
    ]
  },
  "usage": {
    "total_tokens": 25
  },
  "request_id": "12345678-1234-1234-1234-123456789012"
}
```

**错误响应**：

```json
{
  "code": "InvalidParameter",
  "message": "API key is invalid",
  "request_id": "12345678-1234-1234-1234-123456789012"
}
```

#### 错误类型总结

| 错误情况              | 响应特征                            | 异常信息                                 |
| --------------------- | ----------------------------------- | ---------------------------------------- |
| **API Key 无效**      | `{"code": "InvalidApiKey", ...}`    | `DashScope API Error: Invalid API key`   |
| **请求格式错误**      | `{"code": "InvalidParameter", ...}` | `DashScope API Error: Invalid parameter` |
| **配额不足**          | `{"code": "QuotaExceeded", ...}`    | `DashScope API Error: Quota exceeded`    |
| **JSON 格式错误**     | 无法解析                            | `JSON parse error: ...`                  |
| **响应无 embeddings** | 缺少 `output.embeddings`            | `No embeddings in response`              |

---

(继续创建第三部分：使用示例、最佳实践、技术八股...)
