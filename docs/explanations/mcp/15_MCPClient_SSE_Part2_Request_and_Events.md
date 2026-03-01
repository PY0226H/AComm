# MCPClient 客户端详解 - SSE部分 (Part 2)

## 请求发送与事件处理

**接续**: [Part 1 - 连接与Session管理](./15_MCPClient_SSE_Part1_Connection_and_Session.md)

---

## 6️⃣ 请求发送

### 6.1 sendRequestSSE - 发送 HTTP POST 请求⭐

#### 函数签名

```cpp
bool sendRequestSSE(const MCPRequest& request);  // 私有方法
```

#### 功能说明

**作用**：通过 HTTP POST 发送 JSON-RPC 请求到远程服务器。

**与 STDIO 对比**：

- STDIO: `write(stdin_pipe, json_request)`
- SSE: `HTTP POST /message` (携带 session ID)

#### 实现代码（详细注释版）

```cpp
bool MCPClient::sendRequestSSE(const MCPRequest& request) {

    // 1️⃣ 检查连接状态
    if (!curl_handle_) {
        LOG_ERROR("SSE not connected");
        return false;
    }

    // ========================================================================
    // 阶段1: 创建新的 CURL handle
    // ========================================================================

    // 2️⃣ 创建独立的 CURL handle 用于 POST
    //    - 不使用 curl_handle_（那个用于 SSE 监听）
    CURL* curl = curl_easy_init();

    if (!curl) {
        LOG_ERROR("Failed to create CURL handle for SSE request");
        return false;
    }

    // ========================================================================
    // 阶段2: 构建请求 URL
    // ========================================================================

    // 3️⃣ 构建 POST URL
    std::string post_url = config_.sse_url;
    if (post_url.back() != '/') {
        post_url += "/";
    }
    post_url += "message";  // http://example.com/mcp/message

    // 4️⃣ 添加 session ID 查询参数
    if (!sse_session_id_.empty()) {
        post_url += "?sessionId=" + sse_session_id_;
        // http://example.com/mcp/message?sessionId=abc123
    }

    // ========================================================================
    // 阶段3: 构建 JSON-RPC 请求
    // ========================================================================

    // 5️⃣ 构建 JSON 请求体
    std::string json_request = buildJSONRPCRequest(request);
    // {"jsonrpc":"2.0","method":"tools/call","params":{...},"id":"..."}

    // ========================================================================
    // 阶段4: 配置 CURL 选项
    // ========================================================================

    // 6️⃣ 设置 URL
    curl_easy_setopt(curl, CURLOPT_URL, post_url.c_str());

    // 7️⃣ 设置 POST 请求
    curl_easy_setopt(curl, CURLOPT_POST, 1L);
    curl_easy_setopt(curl, CURLOPT_POSTFIELDS, json_request.c_str());
    curl_easy_setopt(curl, CURLOPT_POSTFIELDSIZE, json_request.length());

    // 8️⃣ 设置超时
    curl_easy_setopt(curl, CURLOPT_TIMEOUT, config_.request_timeout_ms / 1000);

    // ========================================================================
    // 阶段5: 设置响应回调
    // ========================================================================

    // 9️⃣ 响应数据缓冲
    std::string response_data;

    // 🔟 设置写回调（Lambda 表达式）
    curl_easy_setopt(curl, CURLOPT_WRITEFUNCTION,
        +[](char* ptr, size_t size, size_t nmemb, void* userdata) -> size_t {
            std::string* data = static_cast<std::string*>(userdata);
            data->append(ptr, size * nmemb);
            return size * nmemb;
        });

    curl_easy_setopt(curl, CURLOPT_WRITEDATA, &response_data);

    // ========================================================================
    // 阶段6: 设置 HTTP 请求头
    // ========================================================================

    // 1️⃣1️⃣ 创建请求头
    struct curl_slist* headers = nullptr;
    headers = curl_slist_append(headers, "Content-Type: application/json");

    // 1️⃣2️⃣ 添加 API Key（如果有）
    if (!config_.api_key.empty()) {
        std::string auth_header = "Authorization: Bearer " + config_.api_key;
        headers = curl_slist_append(headers, auth_header.c_str());
    }

    curl_easy_setopt(curl, CURLOPT_HTTPHEADER, headers);

    // ========================================================================
    // 阶段7: SSL 配置
    // ========================================================================

    // 1️⃣3️⃣ SSL 验证
    if (!config_.verify_ssl) {
        curl_easy_setopt(curl, CURLOPT_SSL_VERIFYPEER, 0L);
        curl_easy_setopt(curl, CURLOPT_SSL_VERIFYHOST, 0L);
    }

    // ========================================================================
    // 阶段8: 执行请求
    // ========================================================================

    // 1️⃣4️⃣ 发送 HTTP POST
    CURLcode res = curl_easy_perform(curl);

    // 1️⃣5️⃣ 清理
    curl_slist_free_all(headers);
    curl_easy_cleanup(curl);

    // 1️⃣6️⃣ 检查结果
    if (res != CURLE_OK) {
        LOG_ERROR("SSE request failed: " + std::string(curl_easy_strerror(res)));
        return false;
    }

    // ========================================================================
    // 阶段9: 处理响应（放入队列）
    // ========================================================================

    // 1️⃣7️⃣ 解析响应并放入队列
    //    - 注意：SSE 模式下，真正的响应会通过 SSE 事件推送
    //    - 这里的 response_data 可能只是确认信息
    if (!response_data.empty()) {
        MCPResponse response = parseJSONRPCResponse(response_data);

        std::lock_guard<std::mutex> lock(queue_mutex_);
        response_queue_.push(response);
        queue_cv_.notify_one();
    }

    return true;
}
```

#### HTTP 请求示例

**请求**：

```http
POST /mcp/message?sessionId=abc123 HTTP/1.1
Host: example.com
Content-Type: application/json
Authorization: Bearer sk-xxxxxxxxxxxxx

{"jsonrpc":"2.0","method":"tools/call","params":{"name":"calculator","arguments":{"expression":"2+3"}},"id":"call_tool_1706870400"}
```

**立即响应**（可选）：

```http
HTTP/1.1 200 OK
Content-Type: application/json

{"status":"received","requestId":"call_tool_1706870400"}
```

**真正的响应**（通过 SSE 推送）：

```
data: {"jsonrpc":"2.0","id":"call_tool_1706870400","result":{"content":[{"type":"text","text":"5"}]}}
```

---

## 7️⃣ SSE 事件处理

### 7.1 processNotificationsSSE - SSE 事件监听⭐核心函数

#### 函数签名

```cpp
void processNotificationsSSE();  // 私有方法，在独立线程中运行
```

#### 功能说明

**作用**：

1. 建立 SSE 长连接
2. 持续接收服务器推送的事件
3. 解析 SSE 事件格式
4. 提取 JSON-RPC 消息
5. 区分响应和通知

#### 实现代码

```cpp
void MCPClient::processNotificationsSSE() {

    // 1️⃣ 检查 curl_handle_
    if (!curl_handle_) {
        return;
    }

    // ========================================================================
    // 阶段1: 创建 SSE 监听连接
    // ========================================================================

    // 2️⃣ 创建新的 CURL handle 用于 SSE 监听
    CURL* curl = curl_easy_init();
    if (!curl) {
        LOG_ERROR("Failed to create CURL handle for SSE events");
        return;
    }

    // ========================================================================
    // 阶段2: 构建 SSE URL
    // ========================================================================

    // 3️⃣ 构建 SSE 事件 URL
    std::string sse_url = config_.sse_url;
    if (sse_url.back() != '/') {
        sse_url += "/";
    }
    sse_url += "sse";

    // 3.1 添加 session ID（如果有）
    if (!sse_session_id_.empty()) {
        sse_url += "?sessionId=" + sse_session_id_;
    }

    // ========================================================================
    // 阶段3: 配置 CURL 选项
    // ========================================================================

    // 4️⃣ 设置 URL
    curl_easy_setopt(curl, CURLOPT_URL, sse_url.c_str());

    // 5️⃣ 设置写回调（接收 SSE 数据）
    curl_easy_setopt(curl, CURLOPT_WRITEFUNCTION, sseWriteCallback);
    curl_easy_setopt(curl, CURLOPT_WRITEDATA, this);

    // 6️⃣ 设置超时（0 = 无超时，持续监听）
    curl_easy_setopt(curl, CURLOPT_TIMEOUT, 0L);

    // ========================================================================
    // 阶段4: 设置 HTTP 请求头
    // ========================================================================

    // 7️⃣ 创建请求头
    struct curl_slist* headers = nullptr;
    headers = curl_slist_append(headers, "Accept: text/event-stream");
    headers = curl_slist_append(headers, "Cache-Control: no-cache");

    if (!config_.api_key.empty()) {
        std::string auth_header = "Authorization: Bearer " + config_.api_key;
        headers = curl_slist_append(headers, auth_header.c_str());
    }

    curl_easy_setopt(curl, CURLOPT_HTTPHEADER, headers);

    // ========================================================================
    // 阶段5: SSL 配置
    // ========================================================================

    // 8️⃣ SSL 验证
    if (!config_.verify_ssl) {
        curl_easy_setopt(curl, CURLOPT_SSL_VERIFYPEER, 0L);
        curl_easy_setopt(curl, CURLOPT_SSL_VERIFYHOST, 0L);
    }

    // ========================================================================
    // 阶段6: 主循环（持续监听）
    // ========================================================================

    // 9️⃣ 循环监听 SSE 事件
    while (running_) {
        // 9.1 执行 SSE 请求（阻塞直到连接关闭或错误）
        CURLcode res = curl_easy_perform(curl);

        // 9.2 检查结果
        if (res != CURLE_OK && running_) {
            LOG_WARN("SSE connection interrupted: " + std::string(curl_easy_strerror(res)));

            // 9.3 短暂等待后重连
            std::this_thread::sleep_for(std::chrono::seconds(1));
        }
    }

    // ========================================================================
    // 阶段7: 清理
    // ========================================================================

    // 🔟 释放资源
    curl_slist_free_all(headers);
    curl_easy_cleanup(curl);
}
```

---

### 7.2 sseWriteCallback - SSE 数据回调⭐核心函数

#### 函数签名

```cpp
static size_t sseWriteCallback(char* ptr, size_t size, size_t nmemb, void* userdata);
```

#### 功能说明

**作用**：

1. 接收 SSE 数据流
2. 累积数据到缓冲区
3. 解析 SSE 事件（按 `\n\n` 分隔）
4. 提取 `data:` 字段
5. 解析 JSON-RPC 消息

#### 实现代码（详细注释版）

```cpp
size_t MCPClient::sseWriteCallback(char* ptr, size_t size, size_t nmemb, void* userdata) {

    // 1️⃣ 转换 userdata
    MCPClient* client = static_cast<MCPClient*>(userdata);
    size_t total_size = size * nmemb;

    // ========================================================================
    // 阶段1: 累积数据
    // ========================================================================

    // 2️⃣ 添加到缓冲区
    std::string data(ptr, total_size);
    client->sse_response_buffer_ += data;

    // ========================================================================
    // 阶段2: 解析 SSE 事件（按 \n\n 分隔）
    // ========================================================================

    // 3️⃣ 查找事件分隔符
    size_t pos = 0;
    while ((pos = client->sse_response_buffer_.find("\n\n")) != std::string::npos) {

        // 3.1 提取一个事件
        std::string event = client->sse_response_buffer_.substr(0, pos);
        client->sse_response_buffer_.erase(0, pos + 2);  // 移除已处理部分

        // ====================================================================
        // 阶段3: 解析事件字段
        // ====================================================================

        // 4️⃣ 解析事件数据
        std::string event_data;
        std::istringstream iss(event);
        std::string line;

        while (std::getline(iss, line)) {
            // 5️⃣ 解析 data: 字段
            if (line.substr(0, 5) == "data:") {
                event_data = line.substr(5);

                // 5.1 去除前导空格
                size_t start = event_data.find_first_not_of(" ");
                if (start != std::string::npos) {
                    event_data = event_data.substr(start);
                }
            }
            // 6️⃣ 解析 id: 字段（更新 session ID）
            else if (line.substr(0, 3) == "id:") {
                client->sse_session_id_ = line.substr(3);

                // 6.1 去除前导空格
                size_t start = client->sse_session_id_.find_first_not_of(" ");
                if (start != std::string::npos) {
                    client->sse_session_id_ = client->sse_session_id_.substr(start);
                }
            }
        }

        // ====================================================================
        // 阶段4: 处理 JSON-RPC 消息
        // ====================================================================

        // 7️⃣ 检查是否有数据
        if (!event_data.empty()) {

            // 7.1 解析 JSON-RPC 响应
            MCPResponse response = client->parseJSONRPCResponse(event_data);

            // ================================================================
            // 阶段5: 区分响应和通知
            // ================================================================

            // 8️⃣ 判断消息类型
            if (response.id.empty()) {
                // 8.1 这是一个通知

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

                                // 8.1.1 调用通知回调
                                client->notification_callback_(plugin_name, notification);
                            }
                        }
                    } catch (const std::exception& e) {
                        LOG_WARN("Failed to parse SSE notification: " + std::string(e.what()));
                    }
                }

            } else {
                // 8.2 这是一个响应

                std::lock_guard<std::mutex> lock(client->queue_mutex_);
                client->response_queue_.push(response);
                client->queue_cv_.notify_one();
            }
        }
    }

    // 9️⃣ 返回处理的字节数（告诉 libcurl 数据已处理）
    return total_size;
}
```

#### SSE 事件解析示例

**原始 SSE 流**：

```
id: session_abc123
data: {"jsonrpc":"2.0","id":"call_tool_1706870400","result":{"content":[{"type":"text","text":"5"}]}}

data: {"jsonrpc":"2.0","method":"notifications/message","params":{"pluginName":"calculator","notification":"Task completed"}}

```

**解析结果**：

1. **第一个事件**（响应）：
   - `id`: `session_abc123` → 更新 `sse_session_id_`
   - `data`: JSON-RPC 响应 → 放入 `response_queue_`

2. **第二个事件**（通知）：
   - `data`: JSON-RPC 通知 → 调用 `notification_callback_`

---

### 7.3 sseHeaderCallback - HTTP 头部回调

```cpp
size_t MCPClient::sseHeaderCallback(char* buffer, size_t size, size_t nitems, void* userdata) {
    // 可以在这里解析 HTTP 响应头
    // 例如提取 Set-Cookie 中的 session ID

    return size * nitems;
}
```

---

## 8️⃣ 完整使用示例

### 8.1 SSE 模式连接示例

```cpp
#include "agent_rpc/mcp/mcp_client.h"
#include <iostream>

int main() {
    // ========================================================================
    // 1. 配置 SSE 连接
    // ========================================================================

    MCPConnectionConfig config;
    config.transport = MCPTransportType::SSE;
    config.sse_url = "https://mcp.example.com/api";
    config.api_key = "sk-xxxxxxxxxxxxx";
    config.connect_timeout_ms = 5000;
    config.request_timeout_ms = 30000;
    config.verify_ssl = true;

    // ========================================================================
    // 2. 创建并连接客户端
    // ========================================================================

    MCPClient client;

    if (!client.connect(config)) {
        std::cerr << "Failed to connect to SSE server" << std::endl;
        return 1;
    }

    std::cout << "Connected to SSE server" << std::endl;
    std::cout << "Transport: " << (client.getTransportType() == MCPTransportType::SSE ? "SSE" : "STDIO") << std::endl;

    // ========================================================================
    // 3. 列出工具
    // ========================================================================

    auto tools = client.listTools();

    std::cout << "\nAvailable tools:" << std::endl;
    for (const auto& tool : tools) {
        std::cout << "- " << tool.name << std::endl;
    }

    // ========================================================================
    // 4. 调用工具
    // ========================================================================

    std::string arguments = R"({"expression": "10*5+3"})";
    MCPResponse response = client.callTool("calculator", arguments);

    if (!response.is_error) {
        std::cout << "\nResult: " << response.result << std::endl;
    } else {
        std::cerr << "Error: " << response.error << std::endl;
    }

    // ========================================================================
    // 5. 断开连接
    // ========================================================================

    client.disconnect();
    std::cout << "\nDisconnected" << std::endl;

    return 0;
}
```

---

### 8.2 带通知的SSE示例

```cpp
int main() {
    MCPConnectionConfig config;
    config.transport = MCPTransportType::SSE;
    config.sse_url = "https://mcp.example.com/api";
    config.api_key = "sk-xxxxxxxxxxxxx";

    MCPClient client;

    // 设置通知回调
    client.setNotificationCallback([](const std::string& plugin, const std::string& msg) {
        std::cout << "[NOTIFICATION] " << plugin << ": " << msg << std::endl;
    });

    if (!client.connect(config)) {
        return 1;
    }

    // 调用长时间运行的工具
    std::cout << "Starting long task..." << std::endl;

    MCPResponse response = client.callTool("data_processor", R"({"file": "large_dataset.csv"})");

    // 执行期间会收到通知：
    // [NOTIFICATION] data_processor: Loading file...
    // [NOTIFICATION] data_processor: Processing: 25%
    // [NOTIFICATION] data_processor: Processing: 50%
    // [NOTIFICATION] data_processor: Processing: 75%
    // [NOTIFICATION] data_processor: Completed

    if (!response.is_error) {
        std::cout << "Task completed successfully" << std::endl;
    }

    client.disconnect();
    return 0;
}
```

---

## 📝 总结

**SSE 模式核心要点**：

1. **基于 HTTP**：
   - 使用 libcurl 发送 HTTP POST 请求
   - 使用 SSE 长连接接收推送

2. **Session 管理**：
   - 连接时获取 session ID
   - 后续请求携带 session ID
   - 支持负载均衡

3. **双向通信**：
   - **发送请求**: HTTP POST `/message?sessionId=xxx`
   - **接收响应**: SSE 事件流 GET `/sse?sessionId=xxx`

4. **事件解析**：
   - SSE 格式: `data: xxx\n\n` - 提取 JSON-RPC 消息
   - 区分响应/通知

5. **关键函数**：
   - `connectSSE()` - 初始化连接
   - `sendRequestSSE()` - HTTP POST 请求
   - `processNotificationsSSE()` - SSE 事件监听
   - `sseWriteCallback()` - SSE 数据处理

**SSE vs STDIO 总结**：

| 特性     | STDIO      | SSE         |
| -------- | ---------- | ----------- |
| 适用场景 | 本地进程   | 远程服务器  |
| 连接方式 | fork/pipe  | HTTP 长连接 |
| 请求发送 | write 管道 | HTTP POST   |
| 响应接收 | read 管道  | SSE 推送    |
| 实现库   | 系统调用   | libcurl     |

**下一步**：学习 MCPToolManager 或其他高层集成组件！
