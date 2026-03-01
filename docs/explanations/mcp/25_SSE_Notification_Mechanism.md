# SSE 模式下的通知机制详解

**文档类型**: 补充技术文档  
**创建日期**: 2026-02-04  
**主题**: SSE (Server-Sent Events) 模式通知处理

**相关文档**:

- [后台异步通知机制](./23_MCP_Background_Notification_Mechanism.md)
- [通知回调函数详解](./24_MCP_Notification_Callback_Function.md)

---

## 📋 目录

1. [SSE vs STDIO 对比](#1️⃣-sse-vs-stdio-对比)
2. [SSE 通知架构](#2️⃣-sse-通知架构)
3. [processNotificationsSSE 详解](#3️⃣-processnotificationssse-详解)
4. [SSE 事件格式](#4️⃣-sse-事件格式)
5. [sseWriteCallback 回调](#5️⃣-ssewritecallback-回调)
6. [完整工作流程](#6️⃣-完整工作流程)

---

## 1️⃣ SSE vs STDIO 对比

### 1.1 两种模式对比⭐⭐⭐

| 特性           | STDIO 模式                    | SSE 模式                    |
| -------------- | ----------------------------- | --------------------------- |
| **传输方式**   | 进程间管道 (pipe)             | HTTP 长连接 (SSE)           |
| **服务器形式** | 本地子进程                    | 远程 HTTP 服务器            |
| **通知源**     | stdout 管道                   | HTTP SSE 事件流             |
| **读取方式**   | `read(stdout_pipe_)`          | libcurl 回调                |
| **线程函数**   | `processNotificationsStdio()` | `processNotificationsSSE()` |
| **消息分隔**   | 换行符 `\n`                   | SSE 格式 `\n\n`             |
| **会话管理**   | 进程 PID                      | Session ID                  |
| **适用场景**   | 本地开发/单机                 | 远程服务/分布式             |

---

### 1.2 线程创建对比

#### STDIO 模式（第 56-59 行）:

```cpp
// STDIO: 直接启动通知线程
notification_thread_ = std::thread([this]() {
    processNotificationsStdio();  // 读取 stdout_pipe_
});
```

#### SSE 模式（第 698-701 行）:

```cpp
// SSE: 启动 SSE 事件监听线程
sse_event_thread_ = std::thread([this]() {
    processNotificationsSSE();  // HTTP SSE 监听
});
```

**区别**:

- STDIO: 使用 `notification_thread_`
- SSE: 使用 `sse_event_thread_`（**不同的成员变量**）

---

## 2️⃣ SSE 通知架构

### 2.1 整体架构⭐⭐⭐

```mermaid
flowchart TB
    subgraph Client["MCP Client 进程"]
        Main[主线程]
        SseThread[SSE事件线程<br/>processNotificationsSSE]
        Queue[响应队列<br/>response_queue_]
        Callback[notification_callback_]
    end

    subgraph Network["HTTP 网络"]
        SseEndpoint[SSE 端点<br/>GET /sse?sessionId=xxx]
    end

    subgraph Server["MCP Server (远程)"]
        HttpServer[HTTP 服务器]
        SseHandler[SSE 事件处理器]
        Plugin[Plugin]
    end

    Main -->|1. 发送请求<br/>POST /rpc| HttpServer
    HttpServer -->|调用| Plugin
    Plugin -->|2. 发送响应| HttpServer
    HttpServer -->|HTTP Response| Main

    SseThread -->|3. 持续监听<br/>libcurl| SseEndpoint

    Plugin -->|4. 主动通知| SseHandler
    SseHandler -->|5. SSE事件流| SseEndpoint
    SseEndpoint -->|6. sseWriteCallback| SseThread

    SseThread -->|响应| Queue
    SseThread -->|通知| Callback

    Queue -->|receiveResponse| Main

    style SseThread fill:#fc9,stroke:#f66,stroke-width:3px
    style SseEndpoint fill:#9cf
    style Callback fill:#9f9
```

---

### 2.2 SSE 连接建立

**代码位置**: `mcp_client.cpp` 第 698-704 行（在 `connectSSE()` 中）

```cpp
bool MCPClient::connectSSE() {
    // ... 建立初始连接，获取 session ID ...

    // ====================================================================
    // 启动 SSE 事件监听线程
    // ====================================================================
    sse_event_thread_ = std::thread([this]() {
        processNotificationsSSE();
    });

    LOG_INFO("SSE connection established, session: " + sse_session_id_);
    return true;
}
```

**关键点**:

- 在 `connectSSE()` 成功后立即启动通知线程
- 使用 Session ID 维护会话

---

## 3️⃣ processNotificationsSSE 详解

### 3.1 完整代码分析⭐⭐⭐

**代码位置**: `mcp_client.cpp` 第 824-882 行

```cpp
void MCPClient::processNotificationsSSE() {
    // ====================================================================
    // 前置检查
    // ====================================================================
    if (!curl_handle_) {
        return;
    }

    // ====================================================================
    // 1️⃣ 创建独立的 CURL 句柄（用于 SSE 监听）
    // ====================================================================
    CURL* curl = curl_easy_init();
    if (!curl) {
        LOG_ERROR("Failed to create CURL handle for SSE events");
        return;
    }

    // ====================================================================
    // 2️⃣ 构建 SSE 事件 URL
    // ====================================================================
    std::string sse_url = config_.sse_url;
    if (sse_url.back() != '/') {
        sse_url += "/";
    }
    sse_url += "sse";  // SSE 端点路径

    // 添加 session ID 参数
    if (!sse_session_id_.empty()) {
        sse_url += "?sessionId=" + sse_session_id_;
    }

    // 示例: http://localhost:8080/mcp/sse?sessionId=abc123

    // ====================================================================
    // 3️⃣ 配置 CURL 选项
    // ====================================================================
    curl_easy_setopt(curl, CURLOPT_URL, sse_url.c_str());

    // 设置写回调（接收 SSE 数据）
    curl_easy_setopt(curl, CURLOPT_WRITEFUNCTION, sseWriteCallback);
    curl_easy_setopt(curl, CURLOPT_WRITEDATA, this);  // 传递 this 指针

    // 无超时，持续监听
    curl_easy_setopt(curl, CURLOPT_TIMEOUT, 0L);

    // ====================================================================
    // 4️⃣ 设置 HTTP 请求头
    // ====================================================================
    struct curl_slist* headers = nullptr;
    headers = curl_slist_append(headers, "Accept: text/event-stream");  // SSE 标准
    headers = curl_slist_append(headers, "Cache-Control: no-cache");

    // API Key（如果需要）
    if (!config_.api_key.empty()) {
        std::string auth_header = "Authorization: Bearer " + config_.api_key;
        headers = curl_slist_append(headers, auth_header.c_str());
    }

    curl_easy_setopt(curl, CURLOPT_HTTPHEADER, headers);

    // ====================================================================
    // 5️⃣ SSL 验证配置
    // ====================================================================
    if (!config_.verify_ssl) {
        curl_easy_setopt(curl, CURLOPT_SSL_VERIFYPEER, 0L);
        curl_easy_setopt(curl, CURLOPT_SSL_VERIFYHOST, 0L);
    }

    // ====================================================================
    // 6️⃣ 执行 SSE 监听（主循环）⭐⭐⭐
    // ====================================================================
    while (running_) {
        // 阻塞执行 HTTP 请求（持续接收 SSE 事件流）
        CURLcode res = curl_easy_perform(curl);

        if (res != CURLE_OK && running_) {
            LOG_ERROR("SSE connection failed: " + std::string(curl_easy_strerror(res)));

            // 重连延迟
            std::this_thread::sleep_for(std::chrono::seconds(5));
        } else if (!running_) {
            // 主动断开
            break;
        }
    }

    // ====================================================================
    // 7️⃣ 清理资源
    // ====================================================================
    curl_slist_free_all(headers);
    curl_easy_cleanup(curl);

    LOG_INFO("SSE notification thread stopped");
}
```

---

### 3.2 关键特点

#### 特点1: 独立的 CURL 句柄

```cpp
CURL* curl = curl_easy_init();  // 新的 CURL 句柄

// vs

curl_handle_  // 用于发送请求（POST /rpc）
```

**原因**:

- `curl_handle_` 用于发送 RPC 请求（主线程）
- SSE 监听需要独立的长连接（SSE 线程）
- 两者不能共用同一个句柄

---

#### 特点2: 无超时设置

```cpp
curl_easy_setopt(curl, CURLOPT_TIMEOUT, 0L);  // 0 = 无超时
```

**原因**:

- SSE 是长连接，需要持续监听
- 设置超时会导致连接中断

---

#### 特点3: 自动重连

```cpp
while (running_) {
    CURLcode res = curl_easy_perform(curl);

    if (res != CURLE_OK && running_) {
        // 连接失败，延迟 5 秒后重连
        std::this_thread::sleep_for(std::chrono::seconds(5));
        // 继续循环，重新执行 curl_easy_perform
    }
}
```

---

## 4️⃣ SSE 事件格式

### 4.1 SSE 协议简介

**Server-Sent Events (SSE)** 是 HTML5 标准，用于服务器主动推送事件到客户端。

**HTTP 响应格式**:

```http
HTTP/1.1 200 OK
Content-Type: text/event-stream
Cache-Control: no-cache

data: {"jsonrpc":"2.0","method":"notifications/message","params":{...}}

data: {"jsonrpc":"2.0","result":{...},"id":"123"}

id: session_abc123

```

**字段说明**:

- `data:` - 事件数据（可以是JSON）
- `id:` - 事件 ID 或 session ID
- `event:` - 事件类型（可选）
- 空行 `\n\n` - 事件分隔符

---

### 4.2 MCP Server 发送的 SSE 事件

#### 事件1: 通知消息

```
data: {"jsonrpc":"2.0","method":"notifications/message","params":{"pluginName":"weather","notification":"Data updated"}}

```

#### 事件2: RPC 响应

```
data: {"jsonrpc":"2.0","id":"call_tool_123","result":{"content":[{"type":"text","text":"Hello"}]}}

```

#### 事件3: Session ID 更新

```
id: session_abc123

```

---

## 5️⃣ sseWriteCallback 回调

### 5.1 libcurl 写回调机制

libcurl 在接收到 HTTP 响应数据时，会调用 `CURLOPT_WRITEFUNCTION` 设置的回调函数。

**回调签名**:

```cpp
size_t callback(char* ptr, size_t size, size_t nmemb, void* userdata);
```

**参数说明**:

- `ptr`: 接收到的数据指针
- `size`: 每个数据块大小（通常为 1）
- `nmemb`: 数据块数量
- `userdata`: 用户自定义数据（这里是 `MCPClient*`）
- **返回值**: 实际处理的字节数（必须返回 `size * nmemb`，否则连接中断）

---

### 5.2 sseWriteCallback 实现⭐⭐⭐

**代码位置**: `mcp_client.cpp` 第 870-949 行

```cpp
size_t MCPClient::sseWriteCallback(char* ptr, size_t size, size_t nmemb, void* userdata) {
    MCPClient* client = static_cast<MCPClient*>(userdata);
    size_t total_size = size * nmemb;

    // ====================================================================
    // 1️⃣ 累积数据到缓冲区
    // ====================================================================
    client->sse_response_buffer_.append(ptr, total_size);

    // ====================================================================
    // 2️⃣ 处理完整的事件（以 \n\n 分隔）
    // ====================================================================
    size_t pos = 0;
    while ((pos = client->sse_response_buffer_.find("\n\n")) != std::string::npos) {
        // 提取一个完整事件
        std::string event = client->sse_response_buffer_.substr(0, pos);
        client->sse_response_buffer_.erase(0, pos + 2);  // 删除已处理的事件

        // ====================================================================
        // 3️⃣ 解析事件字段（data: / id:）
        // ====================================================================
        std::string event_data;
        std::istringstream iss(event);
        std::string line;

        while (std::getline(iss, line)) {
            if (line.substr(0, 5) == "data:") {
                // 提取 data 字段
                event_data = line.substr(5);  // 跳过 "data:"

                // 去除前导空格
                size_t start = event_data.find_first_not_of(" ");
                if (start != std::string::npos) {
                    event_data = event_data.substr(start);
                }

            } else if (line.substr(0, 3) == "id:") {
                // 更新 session ID
                client->sse_session_id_ = line.substr(3);

                // 去除前导空格
                size_t start = client->sse_session_id_.find_first_not_of(" ");
                if (start != std::string::npos) {
                    client->sse_session_id_ = client->sse_session_id_.substr(start);
                }
            }
        }

        // ====================================================================
        // 4️⃣ 处理事件数据
        // ====================================================================
        if (!event_data.empty()) {
            // 解析 JSON-RPC 响应或通知
            MCPResponse response = client->parseJSONRPCResponse(event_data);

            // ================================================================
            // 5️⃣ 区分通知和响应（与 STDIO 模式相同）
            // ================================================================
            if (response.id.empty()) {
                // =============================================================
                // 这是一个通知 ⭐⭐⭐
                // =============================================================
                if (client->notification_callback_) {
                    try {
                        Json::Value root;
                        Json::Reader reader;
                        if (reader.parse(event_data, root)) {
                            std::string method = root["method"].asString();

                            if (method == "notifications/message") {
                                const Json::Value& params = root["params"];
                                std::string plugin_name = params["pluginName"].asString();
                                std::string notification = params["notification"].asString();

                                // 调用回调（与 STDIO 模式相同）
                                client->notification_callback_(plugin_name, notification);
                            }
                        }
                    } catch (const std::exception& e) {
                        LOG_WARN("Failed to parse SSE notification: " + std::string(e.what()));
                    }
                }

            } else {
                // =============================================================
                // 这是一个响应
                // =============================================================
                std::lock_guard<std::mutex> lock(client->queue_mutex_);
                client->response_queue_.push(response);
                client->queue_cv_.notify_one();
            }
        }
    }

    // ====================================================================
    // 6️⃣ 返回处理的字节数（必须！）
    // ====================================================================
    return total_size;
}
```

---

### 5.3 关键逻辑对比

#### STDIO 模式（第 451-453 行）:

```cpp
// 以 \n 分隔
while ((pos = line.find('\n')) != std::string::npos) {
    std::string message = line.substr(0, pos);
    line.erase(0, pos + 1);
    // 处理 message
}
```

#### SSE 模式（第 890-892 行）:

```cpp
// 以 \n\n 分隔（SSE 标准）
while ((pos = client->sse_response_buffer_.find("\n\n")) != std::string::npos) {
    std::string event = client->sse_response_buffer_.substr(0, pos);
    client->sse_response_buffer_.erase(0, pos + 2);
    // 解析 event
}
```

**区别**:

- STDIO: 单换行符 `\n`（JSON-RPC 一行一条）
- SSE: 双换行符 `\n\n`（SSE 标准事件分隔）

---

## 6️⃣ 完整工作流程

### 6.1 端到端流程⭐⭐⭐

```mermaid
sequenceDiagram
    participant App as AI应用<br/>(主线程)
    participant Client as MCPClient<br/>(主线程)
    participant SseThread as SSE事件线程<br/>(processNotificationsSSE)
    participant Curl as libcurl
    participant Server as MCP Server<br/>(HTTP)

    Note over App,Server: === 初始化阶段 ===

    App->>Client: connect(config)
    Client->>Server: POST /rpc/initialize
    Server-->>Client: {"sessionId": "abc123"}

    Client->>SseThread: 创建线程<br/>sse_event_thread_
    activate SseThread

    SseThread->>Curl: curl_easy_init()
    SseThread->>Curl: curl_easy_setopt(...)<br/>URL: /sse?sessionId=abc123
    SseThread->>Curl: curl_easy_perform()

    Curl->>Server: GET /sse?sessionId=abc123<br/>Accept: text/event-stream
    activate Server

    Note over Server: 保持连接

    Client-->>App: 返回 true

    Note over App,Server: === 运行阶段 ===

    App->>Client: callTool("calculator", args)
    Client->>Server: POST /rpc/tools/call
    Server-->>Client: HTTP Response
    Client-->>App: 返回结果

    Note over Server: 插件发送通知

    Server->>Curl: SSE 流:<br/>data: {"method":"notifications/message",...}\n\n

    Curl->>SseThread: sseWriteCallback(ptr, size, nmemb, this)
    activate SseThread

    SseThread->>SseThread: 累积到 sse_response_buffer_
    SseThread->>SseThread: 查找 \n\n 分隔符
    SseThread->>SseThread: 提取 event
    SseThread->>SseThread: 解析 data: 字段
    SseThread->>SseThread: parseJSONRPCResponse()
    SseThread->>SseThread: 判断：id 为空 → 通知

    SseThread->>SseThread: notification_callback_(<br/>  plugin_name,<br/>  notification<br/>)

    Note over SseThread: 用户回调执行

    SseThread->>Curl: return total_size
    deactivate SseThread

    Note over App,Server: === 关闭阶段 ===

    App->>Client: disconnect()
    Client->>Client: running_ = false

    Note over SseThread: while(running_)<br/>退出循环

    SseThread->>Curl: curl_easy_cleanup()

    Client->>SseThread: sse_event_thread_.join()
    SseThread-->>Client: 线程结束
    deactivate SseThread

    deactivate Server

    Client-->>App: 返回
```

---

### 6.2 关键时序

| 时间点 | 事件                          | 所在线程 | 对应代码行 |
| ------ | ----------------------------- | -------- | ---------- |
| T0     | `connect(config)` 调用        | 主线程   | 40         |
| T1     | `connectSSE()` 建立初始连接   | 主线程   | 64         |
| T2     | 创建 SSE 事件线程             | 主线程   | 699        |
| T3     | `curl_easy_init()`            | SSE 线程 | 830        |
| T4     | `curl_easy_perform()` 阻塞    | SSE 线程 | 869        |
| T5     | Server 发送 SSE 事件          | Server   | -          |
| T6     | `sseWriteCallback()` 被调用   | SSE 线程 | 870        |
| T7     | 解析事件，提取 `data:`        | SSE 线程 | 890-914    |
| T8     | 调用 `notification_callback_` | SSE 线程 | 932        |
| T9     | `disconnect()` 调用           | 主线程   | 707        |
| T10    | `running_ = false`            | 主线程   | 708        |
| T11    | `curl_easy_perform()` 退出    | SSE 线程 | 869        |
| T12    | `sse_event_thread_.join()`    | 主线程   | 710        |

---

## 📝 总结

### STDIO vs SSE 对比总结

| 方面         | STDIO 模式           | SSE 模式                            |
| ------------ | -------------------- | ----------------------------------- |
| **通知源**   | `stdout_pipe_`       | HTTP SSE 端点 `/sse`                |
| **读取机制** | `read(stdout_pipe_)` | `curl_easy_perform()` + 回调        |
| **数据分隔** | `\n` (单换行)        | `\n\n` (双换行, SSE 标准)           |
| **字段解析** | 直接 JSON            | 先解析 `data:` / `id:`，再解析 JSON |
| **会话管理** | 进程 PID             | Session ID                          |
| **重连机制** | 进程重启             | 自动重连（5秒延迟）                 |
| **适用场景** | 本地单机             | 远程分布式                          |

---

### 核心要点

1. **SSE 线程独立**:
   - 使用独立的 `sse_event_thread_`（不是 `notification_thread_`）
   - 使用独立的 CURL 句柄（不是 `curl_handle_`）

2. **libcurl 回调驱动**:
   - `sseWriteCallback()` 在接收到数据时被调用
   - 必须返回 `size * nmemb`，否则连接中断

3. **SSE 格式解析**:
   - 事件以 `\n\n` 分隔
   - 字段格式：`data:`, `id:`, `event:`
   - 提取 `data:` 字段后解析 JSON-RPC

4. **通知处理相同**:
   - 最终调用相同的 `notification_callback_`
   - 参数相同：`(plugin_name, notification)`
   - 用户代码无需关心传输模式

5. **自动重连**:
   - 连接失败后延迟 5 秒重试
   - 保证高可用性

---

### 设计优势

✅ **统一接口**: 两种模式使用相同的回调接口  
✅ **自动重连**: SSE 模式支持断线重连  
✅ **标准协议**: 遵循 HTML5 SSE 标准  
✅ **高可用**: 适合远程服务和分布式部署

---

**关键代码位置**:

- SSE 线程启动: `mcp_client.cpp:699`
- `processNotificationsSSE()`: `mcp_client.cpp:824-882`
- `sseWriteCallback()`: `mcp_client.cpp:870-949`
- 通知回调调用: `mcp_client.cpp:932`
