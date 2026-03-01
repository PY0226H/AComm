# MCPClient 客户端详解 - SSE部分 (Part 1)

**前置讲解**: [MCPClient STDIO部分](./14_MCPClient_Part1_Architecture_and_Connection.md)

**文件路径**:

- 头文件：`mcp/include/agent_rpc/mcp/mcp_client.h`
- 实现：`mcp/src/mcp_client.cpp` (第621-954行)

**模块类型**: 客户端核心 - SSE传输模式  
**讲解日期**: 2026-02-02

---

## 📋 目录

1. [SSE模式概述](#1️⃣-sse模式概述)
2. [SSE vs STDIO对比](#2️⃣-sse-vs-stdio对比)
3. [架构设计](#3️⃣-架构设计)
4. [连接管理](#4️⃣-连接管理)
5. [Session管理](#5️⃣-session管理)

---

## 1️⃣ SSE模式概述

### 1.1 什么是 SSE？

**SSE (Server-Sent Events)** 是一种基于 HTTP 的服务器推送技术，允许服务器向客户端推送实时更新。

**核心特性**：

- 基于 HTTP/HTTPS 协议
- 单向通信（服务器→客户端）
- 自动重连机制
- 文本格式传输（通常是JSON）

---

### 1.2 为什么需要 SSE 模式？

| 需求场景       | STDIO         | SSE         |
| -------------- | ------------- | ----------- |
| **本地进程**   | ✅ 适合       | ❌ 不适用   |
| **远程服务器** | ❌ 无法跨网络 | ✅ 适合     |
| **防火墙穿透** | ❌ 需要SSH等  | ✅ 标准HTTP |
| **负载均衡**   | ❌ 一对一     | ✅ 支持     |
| **云服务部署** | ❌ 困难       | ✅ 简单     |

**使用场景**：

```
本地调试    → STDIO（简单、直接）
生产环境    → SSE（可扩展、安全）
云端服务    → SSE（标准HTTP）
企业内网    → SSE（HTTP防火墙友好）
```

---

### 1.3 SSE 协议简介

**SSE 事件格式**（文本流）：

```
data: {"jsonrpc":"2.0","id":"123","result":{"content":"..."}}

data: {"jsonrpc":"2.0","method":"notifications/message","params":{...}}

id: session_abc123
data: {"status":"connected"}
```

**关键字段**：

- `data:` - 事件数据（JSON）
- `id:` - 事件ID或Session ID
- `event:` - 事件类型（可选）
- `retry:` - 重连延迟（毫秒）

**消息分隔**：

- 两个连续换行符 `\n\n` 表示一个事件结束

---

## 2️⃣ SSE vs STDIO对比

### 2.1 通信方式对比

```mermaid
graph TB
    subgraph "STDIO Mode (本地)"
        ClientSTDIO[MCPClient]
        ServerSTDIO[MCP Server<br/>子进程]

        ClientSTDIO <-->|stdin/stdout<br/>pipe| ServerSTDIO
    end

    subgraph "SSE Mode (远程)"
        ClientSSE[MCPClient]
        HTTP[HTTP/HTTPS]
        ServerSSE[MCP Server<br/>远程服务]

        ClientSSE -->|POST /message<br/>发送请求| HTTP
        HTTP -->|GET /sse<br/>接收事件流| ClientSSE
        HTTP <--> ServerSSE
    end

    style ClientSTDIO fill:#f96
    style ClientSSE fill:#f96
    style HTTP fill:#9cf
```

---

### 2.2 技术对比

| 对比项       | STDIO             | SSE             |
| ------------ | ----------------- | --------------- |
| **底层协议** | Unix pipe         | HTTP/HTTPS      |
| **连接方式** | fork/exec子进程   | HTTP长连接      |
| **请求发送** | write(stdin_pipe) | HTTP POST       |
| **响应接收** | read(stdout_pipe) | SSE事件流       |
| **实现库**   | 系统调用          | libcurl         |
| **安全性**   | 本地进程隔离      | SSL/TLS加密     |
| **认证**     | -                 | API Key / OAuth |
| **超时控制** | 管道阻塞          | HTTP超时        |
| **重连机制** | 手动重启          | SSE自动重连     |

---

## 3️⃣ 架构设计

### 3.1 SSE 模式成员变量

```cpp
class MCPClient {
private:
    // ========== 通用配置 ==========
    MCPConnectionConfig config_;
    MCPTransportType transport_type_;
    std::atomic<bool> connected_;
    std::atomic<bool> running_;

    // ========== SSE 专用成员 ==========
    void* curl_handle_;              // CURL handle (发送请求)
    void* curl_multi_;               // CURL multi handle (SSE监听)
    std::string sse_session_id_;     // SSE 会话 ID
    std::string sse_response_buffer_;// SSE 响应缓冲
    std::thread sse_event_thread_;   // SSE 事件监听线程

    // ========== 消息队列（共用） ==========
    std::queue<MCPResponse> response_queue_;
    std::mutex queue_mutex_;
    std::condition_variable queue_cv_;

    // ========== 通知回调（共用） ==========
    std::function<void(const std::string&, const std::string&)> notification_callback_;
};
```

**关键成员说明**：

| 成员                   | 类型           | 作用                      |
| ---------------------- | -------------- | ------------------------- |
| `curl_handle_`         | void* (CURL*)  | 用于发送 HTTP POST 请求   |
| `curl_multi_`          | void* (CURLM*) | 用于 SSE 长连接（未使用） |
| `sse_session_id_`      | string         | 会话标识符                |
| `sse_response_buffer_` | string         | 累积 SSE 事件数据         |
| `sse_event_thread_`    | thread         | SSE 事件监听线程          |

---

### 3.2 SSE 模式工作流程

```mermaid
sequenceDiagram
    participant Client as MCPClient
    participant CURL as libcurl
    participant Server as MCP Server<br/>(远程)

    Note over Client: 1. 初始化连接
    Client->>CURL: curl_easy_init()
    Client->>+Server: GET /sse (获取Session)
    Server-->>-Client: session_id

    Note over Client: 2. 启动事件监听线程
    Client->>Client: std::thread(processNotificationsSSE)

    Note over Client: 3. 发送请求
    Client->>CURL: HTTP POST /message?sessionId=xxx
    CURL->>+Server: JSON-RPC Request

    Note over Server: 4. 服务器处理
    Server->>Server: 处理请求

    Note over Server: 5. SSE 推送响应
    Server-->>-Client: SSE Event (JSON-RPC Response)

    Note over Client: 6. 事件监听线程接收
    Client->>Client: sseWriteCallback()
    Client->>Client: 解析 JSON-RPC
    Client->>Client: push to response_queue_

    Note over Client: 7. 调用线程获取响应
    Client->>Client: receiveResponse() (wait)
    Client->>Client: pop from queue
```

---

## 4️⃣ 连接管理

### 4.1 connectSSE - 连接 SSE 服务器⭐

#### 函数签名

```cpp
bool connectSSE();  // 私有方法
```

#### 功能说明

**作用**：

1. 初始化 libcurl
2. 发送初始化请求获取 session ID
3. 启动 SSE 事件监听线程

#### 实现代码（详细注释版）

```cpp
bool MCPClient::connectSSE() {

    // ========================================================================
    // 阶段1: 初始化 libcurl
    // ========================================================================

    // 1️⃣ 全局初始化 libcurl
    //    - CURL_GLOBAL_ALL: 初始化所有功能
    curl_global_init(CURL_GLOBAL_ALL);

    // 2️⃣ 创建 CURL handle
    curl_handle_ = curl_easy_init();

    if (!curl_handle_) {
        LOG_ERROR("Failed to initialize CURL for SSE");
        return false;
    }

    // ========================================================================
    // 阶段2: 构建初始化请求
    // ========================================================================

    // 3️⃣ 类型转换
    CURL* curl = static_cast<CURL*>(curl_handle_);

    // 4️⃣ 构建 SSE 初始化 URL
    std::string init_url = config_.sse_url;
    if (init_url.back() != '/') {
        init_url += "/";
    }
    init_url += "sse";  // http://example.com/mcp/sse

    // ========================================================================
    // 阶段3: 配置 CURL 选项
    // ========================================================================

    // 5️⃣ 设置 URL
    curl_easy_setopt(curl, CURLOPT_URL, init_url.c_str());

    // 6️⃣ 设置响应回调
    //    - sseWriteCallback: 处理响应数据
    curl_easy_setopt(curl, CURLOPT_WRITEFUNCTION, sseWriteCallback);
    curl_easy_setopt(curl, CURLOPT_WRITEDATA, this);  // userdata = this

    // 7️⃣ 设置头部回调
    curl_easy_setopt(curl, CURLOPT_HEADERFUNCTION, sseHeaderCallback);
    curl_easy_setopt(curl, CURLOPT_HEADERDATA, this);

    // 8️⃣ 设置超时
    curl_easy_setopt(curl, CURLOPT_TIMEOUT, config_.connect_timeout_ms / 1000);
    curl_easy_setopt(curl, CURLOPT_CONNECTTIMEOUT, config_.connect_timeout_ms / 1000);

    // ========================================================================
    // 阶段4: 设置 HTTP 请求头
    // ========================================================================

    // 9️⃣ 创建请求头链表
    struct curl_slist* headers = nullptr;

    // 9.1 SSE 必需的头部
    headers = curl_slist_append(headers, "Accept: text/event-stream");
    headers = curl_slist_append(headers, "Cache-Control: no-cache");

    // 9.2 API Key 认证（可选）
    if (!config_.api_key.empty()) {
        std::string auth_header = "Authorization: Bearer " + config_.api_key;
        headers = curl_slist_append(headers, auth_header.c_str());
    }

    curl_easy_setopt(curl, CURLOPT_HTTPHEADER, headers);

    // ========================================================================
    // 阶段5: SSL 配置
    // ========================================================================

    // 🔟 SSL 验证配置
    if (!config_.verify_ssl) {
        curl_easy_setopt(curl, CURLOPT_SSL_VERIFYPEER, 0L);  // 不验证证书
        curl_easy_setopt(curl, CURLOPT_SSL_VERIFYHOST, 0L);  // 不验证主机名
    }

    // ========================================================================
    // 阶段6: 执行初始化请求
    // ========================================================================

    // 1️⃣1️⃣ 清空响应缓冲
    sse_response_buffer_.clear();

    // 1️⃣2️⃣ 发送 HTTP GET 请求
    CURLcode res = curl_easy_perform(curl);

    // 1️⃣3️⃣ 释放请求头
    curl_slist_free_all(headers);

    // 1️⃣4️⃣ 检查请求结果
    if (res != CURLE_OK) {
        LOG_ERROR("SSE connection failed: " + std::string(curl_easy_strerror(res)));
        curl_easy_cleanup(curl);
        curl_handle_ = nullptr;
        return false;
    }

    // ========================================================================
    // 阶段7: 解析 Session ID
    // ========================================================================

    // 1️⃣5️⃣ 从响应中提取 session ID
    if (sse_session_id_.empty()) {
        // 尝试从 JSON 响应解析
        try {
            Json::Value root;
            Json::Reader reader;

            if (reader.parse(sse_response_buffer_, root)) {
                if (root.isMember("sessionId")) {
                    sse_session_id_ = root["sessionId"].asString();
                }
            }
        } catch (...) {
            // 忽略解析错误（可能 session ID 在 header 中）
        }
    }

    // ========================================================================
    // 阶段8: 启动事件监听线程
    // ========================================================================

    // 1️⃣6️⃣ 创建线程监听 SSE 事件
    sse_event_thread_ = std::thread([this]() {
        processNotificationsSSE();  // 持续接收 SSE 事件
    });

    // 1️⃣7️⃣ 记录成功日志
    LOG_INFO("SSE connection established, session: " + sse_session_id_);

    return true;
}
```

#### connectSSE 流程图

```mermaid
flowchart TD
    Start[connectSSE] --> InitCURL[curl_global_init<br/>curl_easy_init]
    InitCURL --> CheckHandle{curl_handle_<br/>成功?}
    CheckHandle -->|否| Error1[LOG_ERROR<br/>return false]

    CheckHandle -->|是| BuildURL[构建 init_url<br/>/sse]
    BuildURL --> SetOptions[设置 CURL 选项<br/>URL, callbacks, timeouts]

    SetOptions --> SetHeaders[设置 HTTP 头<br/>Accept: text/event-stream]
    SetHeaders --> CheckAPIKey{api_key<br/>存在?}
    CheckAPIKey -->|是| AddAuth[添加 Authorization 头]
    CheckAPIKey -->|否| CheckSSL
    AddAuth --> CheckSSL{verify_ssl?}

    CheckSSL -->|否| DisableSSL[禁用 SSL 验证]
    CheckSSL -->|是| Perform
    DisableSSL --> Perform[curl_easy_perform<br/>发送 GET /sse]

    Perform --> CheckResult{CURLcode?}
    CheckResult -->|CURLE_OK| ParseSession[解析 session ID<br/>从 JSON 响应]
    CheckResult -->|错误| Error2[LOG_ERROR<br/>cleanup<br/>return false]

    ParseSession --> StartThread[启动事件监听线程<br/>processNotificationsSSE]
    StartThread --> LogSuccess[LOG_INFO<br/>连接成功]
    LogSuccess --> ReturnTrue[return true]

    Error1 --> End[结束]
    Error2 --> End
    ReturnTrue --> End

    style Perform fill:#f96
    style StartThread fill:#9f9
```

---

### 4.2 disconnectSSE - 断开 SSE 连接

#### 实现代码

```cpp
void MCPClient::disconnectSSE() {

    // 1️⃣ 停止事件监听线程
    running_ = false;

    // 2️⃣ 等待线程退出
    if (sse_event_thread_.joinable()) {
        sse_event_thread_.join();
    }

    // 3️⃣ 清理 CURL handle
    if (curl_handle_) {
        curl_easy_cleanup(static_cast<CURL*>(curl_handle_));
        curl_handle_ = nullptr;
    }

    // 4️⃣ 全局清理 libcurl
    curl_global_cleanup();

    // 5️⃣ 清除 session ID
    sse_session_id_.clear();

    LOG_INFO("SSE connection closed");
}
```

---

## 5️⃣ Session管理

### 5.1 Session ID 的作用

**Session ID** 是 SSE 连接的唯一标识符，用于：

1. 关联请求和响应
2. 区分不同的客户端连接
3. 支持负载均衡（请求路由到正确的实例）

**生命周期**：

```
连接建立 → 获取 session_id → 后续请求携带
   ↓
断开连接 → 清除 session_id
```

---

### 5.2 Session ID 的传递

**方式1：在 HTTP 响应中（JSON）**

```json
// GET /sse 响应
{
  "sessionId": "abc123def456",
  "status": "connected"
}
```

**方式2：在 SSE 事件中（id 字段）**

```
id: abc123def456
data: {"status":"connected"}
```

**方式3：在 HTTP 头中（Set-Cookie）**

```
Set-Cookie: MCP_SESSION=abc123def456; Path=/
```

**当前实现**：优先从 JSON 响应解析

---

### 5.3 Session ID 的使用

**发送请求时携带**：

```cpp
bool MCPClient::sendRequestSSE(const MCPRequest& request) {
    // 构建 URL
    std::string post_url = config_.sse_url;
    post_url += "/message";

    // 添加 session ID 作为查询参数
    if (!sse_session_id_.empty()) {
        post_url += "?sessionId=" + sse_session_id_;
    }

    // 发送 POST 请求
    // ...
}
```

**服务器端处理**：

```python
# MCP Server (Python示例)
@app.route('/message')
def handle_message():
    session_id = request.args.get('sessionId')

    # 根据 session_id 路由到对应的处理器
    handler = get_handler_by_session(session_id)

    # 处理请求...
```

---

(继续 Part 2: 请求发送、事件处理...)
