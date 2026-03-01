# MCPClient 客户端详解 - STDIO部分 (Part 2)

## 请求/响应处理与通知机制

**接续**: [Part 1 - 架构与连接管理](./14_MCPClient_Part1_Architecture_and_Connection.md)

---

## 5️⃣ 进程管理（续）

### 5.2 stopMCPServer - 停止服务器进程

#### 函数签名

```cpp
void stopMCPServer();  // 私有方法
```

#### 实现代码

```cpp
void MCPClient::stopMCPServer() {

    // 1️⃣ 终止子进程
    if (server_pid_ > 0) {
        // 1.1 发送 SIGTERM 信号（礼貌地请求退出）
        kill(server_pid_, SIGTERM);

        // 1.2 等待子进程退出（回收僵尸进程）
        //     - waitpid(): 阻塞等待指定进程
        //     - nullptr: 不关心退出状态
        //     - 0: 默认选项（阻塞等待）
        waitpid(server_pid_, nullptr, 0);

        // 1.3 清除 PID
        server_pid_ = -1;
    }

    // 2️⃣ 关闭管道
    if (stdin_pipe_ != -1) {
        close(stdin_pipe_);
        stdin_pipe_ = -1;
    }

    if (stdout_pipe_ != -1) {
        close(stdout_pipe_);
        stdout_pipe_ = -1;
    }
}
```

**关键点**：

- **SIGTERM vs SIGKILL**:
  - `SIGTERM`: 可被捕获，允许子进程清理资源
  - `SIGKILL`: 强制终止，无法捕获
- **waitpid**: 必须调用，否则子进程成为僵尸进程

---

## 6️⃣ JSON-RPC 请求/响应

### 6.1 buildJSONRPCRequest - 构建请求⭐

#### 函数签名

```cpp
std::string buildJSONRPCRequest(const MCPRequest& request);  // 私有方法
```

#### 实现代码

```cpp
std::string MCPClient::buildJSONRPCRequest(const MCPRequest& request) {

    // 1️⃣ 创建 JSON 对象
    Json::Value root;

    // 2️⃣ 设置 JSON-RPC 2.0 必需字段
    root["jsonrpc"] = "2.0";
    root["method"] = request.method;
    root["id"] = request.id;

    // 3️⃣ 解析并添加 params（可选）
    if (!request.params.empty()) {
        Json::Value params;
        Json::Reader reader;

        // 3.1 解析 params 字符串为 JSON
        if (reader.parse(request.params, params)) {
            root["params"] = params;
        }
    }

    // 4️⃣ 序列化为字符串（紧凑格式）
    Json::StreamWriterBuilder builder;
    builder["indentation"] = "";  // 无缩进

    return Json::writeString(builder, root);
}
```

#### 输出示例

**输入**：

```cpp
MCPRequest request;
request.method = "tools/call";
request.id = "call_tool_1706870400";
request.params = R"({"name":"calculator","arguments":{"expression":"2+3"}})";
```

**输出**：

```json
{
  "jsonrpc": "2.0",
  "method": "tools/call",
  "params": { "name": "calculator", "arguments": { "expression": "2+3" } },
  "id": "call_tool_1706870400"
}
```

---

### 6.2 parseJSONRPCResponse - 解析响应⭐

#### 函数签名

```cpp
MCPResponse parseJSONRPCResponse(const std::string& response);  // 私有方法
```

#### 实现代码

```cpp
MCPResponse MCPClient::parseJSONRPCResponse(const std::string& response) {

    MCPResponse mcp_response;

    try {
        // 1️⃣ 解析 JSON
        Json::Value root;
        Json::Reader reader;

        if (reader.parse(response, root)) {

            // 2️⃣ 提取 ID
            mcp_response.id = root["id"].asString();

            // 3️⃣ 检查是否有错误
            if (root.isMember("error")) {
                // 3.1 错误响应
                mcp_response.is_error = true;
                mcp_response.error = root["error"]["message"].asString();

            } else {
                // 3.2 成功响应
                mcp_response.is_error = false;
                mcp_response.result = root["result"].toStyledString();
            }
        }

    } catch (const std::exception& e) {
        // 4️⃣ 解析异常
        mcp_response.is_error = true;
        mcp_response.error = "Failed to parse response: " + std::string(e.what());
    }

    return mcp_response;
}
```

#### 解析示例

**输入（成功响应）**：

```json
{
  "jsonrpc": "2.0",
  "id": "call_tool_1706870400",
  "result": {
    "content": [{ "type": "text", "text": "5" }]
  }
}
```

**输出**：

```cpp
MCPResponse {
    id = "call_tool_1706870400",
    is_error = false,
    result = "{\n  \"content\" : [\n    {\n      \"type\" : \"text\",\n      \"text\" : \"5\"\n    }\n  ]\n}",
    error = ""
}
```

**输入（错误响应）**：

```json
{
  "jsonrpc": "2.0",
  "id": "call_tool_1706870400",
  "error": {
    "code": -32601,
    "message": "Tool not found: calculator"
  }
}
```

**输出**：

```cpp
MCPResponse {
    id = "call_tool_1706870400",
    is_error = true,
    result = "",
    error = "Tool not found: calculator"
}
```

---

## 7️⃣ 请求发送

### 7.1 sendRequest - 统一发送接口

```cpp
bool MCPClient::sendRequest(const MCPRequest& request) {
    // 根据传输类型调用对应方法
    if (transport_type_ == MCPTransportType::STDIO) {
        return sendRequestStdio(request);
    } else if (transport_type_ == MCPTransportType::SSE) {
        return sendRequestSSE(request);  // 本讲解忽略
    }
    return false;
}
```

---

### 7.2 sendRequestStdio - STDIO发送请求⭐

#### 函数签名

```cpp
bool sendRequestStdio(const MCPRequest& request);  // 私有方法
```

#### 实现代码

```cpp
bool MCPClient::sendRequestStdio(const MCPRequest& request) {

    // 1️⃣ 检查管道是否可用
    if (stdin_pipe_ == -1) {
        LOG_ERROR("MCP server stdin pipe not available");
        return false;
    }

    // ========================================================================
    // 阶段1: 构建 JSON-RPC 请求
    // ========================================================================

    // 2️⃣ 构建 JSON 字符串
    std::string json_request = buildJSONRPCRequest(request);

    // 2.1 添加换行符（MCP协议要求）
    //     - MCP 使用换行符分隔消息
    json_request += "\n";

    // ========================================================================
    // 阶段2: 写入管道
    // ========================================================================

    // 3️⃣ 写入 stdin 管道
    //    - write(): 系统调用，写入文件描述符
    //    - 返回实际写入字节数
    ssize_t written = write(stdin_pipe_, json_request.c_str(), json_request.length());

    // 4️⃣ 检查写入是否完整
    if (written != static_cast<ssize_t>(json_request.length())) {
        LOG_ERROR("Failed to write request to MCP server");
        return false;
    }

    return true;
}
```

**关键点**：

- **换行符分隔**: MCP协议规定每条消息以`\n`结尾
- **完整写入**: 检查`written == length`，确保数据完整

---

## 8️⃣ 响应接收

### 8.1 receiveResponse - 接收响应⭐

#### 函数签名

```cpp
MCPResponse receiveResponse();  // 私有方法
```

#### 功能说明

**等待机制**：

- 使用 **条件变量** (`condition_variable`) 等待响应
- 响应由 **通知线程** 放入队列
- 最多等待30秒，超时返回错误

#### 实现代码

```cpp
MCPResponse MCPClient::receiveResponse() {

    // 1️⃣ 加锁
    std::unique_lock<std::mutex> lock(queue_mutex_);

    // ========================================================================
    // 阶段1: 等待响应
    // ========================================================================

    // 2️⃣ 使用条件变量等待（最多30秒）
    //    - wait_for(): 带超时的等待
    //    - Lambda: 等待条件（队列非空）
    //    - 返回 true: 条件满足（有响应）
    //    - 返回 false: 超时
    if (queue_cv_.wait_for(
            lock,
            std::chrono::seconds(30),
            [this] { return !response_queue_.empty(); })) {

        // ====================================================================
        // 阶段2: 取出响应
        // ====================================================================

        // 3️⃣ 从队列取出响应
        MCPResponse response = response_queue_.front();
        response_queue_.pop();

        return response;
    }

    // ========================================================================
    // 阶段3: 超时处理
    // ========================================================================

    // 4️⃣ 超时，返回错误
    MCPResponse timeout_response;
    timeout_response.is_error = true;
    timeout_response.error = "Request timeout";

    return timeout_response;
}
```

#### 等待机制图解

```
调用线程                通知线程               响应队列
   │                      │                      │
   │ receiveResponse()    │                      │
   │                      │                      │
   ├─lock(mutex)──────────│                      │
   │                      │                      │
   ├─wait_for(30s)────────│                      │
   │  (阻塞等待)          │                      │
   │      ...             │                      │
   │                      │ processNotifications│
   │                      ├─收到响应────────────│
   │                      ├─lock(mutex)─────────│
   │                      ├─push(response)──────┤ [response]
   │                      ├─notify_one()────────│
   │                      └────────────────────┘
   │                      │                      │
   ├─被唤醒───────────────│                      │
   ├─pop(response)────────│                     ├─[取出]
   ├─return response──────│                      │
   └──────────────────────┴──────────────────────┘
```

---

## 9️⃣ 通知处理

### 9.1 processNotificationsStdio - 通知线程⭐核心函数

#### 函数签名

```cpp
void processNotificationsStdio();  // 私有方法，在独立线程中运行
```

#### 功能说明

**作用**：

1. 持续读取服务器的 stdout（响应和通知）
2. 按行解析JSON-RPC消息
3. 区分"响应"和"通知"
4. 响应 → 放入队列
5. 通知 → 调用回调

#### 实现代码（详细注释版）

```cpp
void MCPClient::processNotificationsStdio() {

    // 1️⃣ 检查管道是否可用
    if (stdout_pipe_ == -1) {
        LOG_ERROR("MCP server stdout pipe not available");
        return;
    }

    // ========================================================================
    // 阶段1: 初始化缓冲区
    // ========================================================================

    // 2️⃣ 读取缓冲区
    char buffer[4096];
    std::string line;  // 累积未完整的行

    // ========================================================================
    // 阶段2: 主循环（持续读取）
    // ========================================================================

    // 3️⃣ 循环读取服务器输出
    while (running_) {

        // 3.1 从管道读取数据
        //     - read(): 非阻塞（之前设置了 O_NONBLOCK）
        //     - 返回读取字节数
        ssize_t bytes_read = read(stdout_pipe_, buffer, sizeof(buffer) - 1);

        // ====================================================================
        // 阶段3:处理读取结果
        // ====================================================================

        if (bytes_read > 0) {
            // 4️⃣ 读取成功

            // 4.1 添加字符串结束符
            buffer[bytes_read] = '\0';

            // 4.2 累积到 line
            line += buffer;

            // ================================================================
            // 阶段4: 按行处理消息
            // ================================================================

            // 5️⃣ 查找换行符（消息分隔符）
            size_t pos = 0;
            while ((pos = line.find('\n')) != std::string::npos) {

                // 5.1 提取一条完整消息
                std::string message = line.substr(0, pos);
                line.erase(0, pos + 1);  // 移除已处理部分

                // ============================================================
                // 阶段5: 解析消息
                // ============================================================

                // 6️⃣ 跳过空消息
                if (!message.empty()) {

                    // 6.1 解析 JSON-RPC 响应
                    MCPResponse response = parseJSONRPCResponse(message);

                    // ========================================================
                    // 阶段6: 区分通知和响应
                    // ========================================================

                    // 7️⃣ 判断消息类型
                    //    - 通知: id 为空
                    //    - 响应: id 非空
                    if (response.id.empty() && !response.error.empty()) {
                        // 7.1 这是一个通知

                        if (notification_callback_) {
                            // 7.1.1 解析通知内容
                            try {
                                Json::Value root;
                                Json::Reader reader;

                                if (reader.parse(message, root)) {
                                    std::string method = root["method"].asString();

                                    // 7.1.2 检查是否是消息通知
                                    if (method == "notifications/message") {
                                        const Json::Value& params = root["params"];
                                        std::string plugin_name = params["pluginName"].asString();
                                        std::string notification = params["notification"].asString();

                                        // 7.1.3 调用回调
                                        notification_callback_(plugin_name, notification);
                                    }
                                }
                            } catch (const std::exception& e) {
                                LOG_WARN("Failed to parse notification: " + std::string(e.what()));
                            }
                        }

                    } else {
                        // 7.2 这是一个响应

                        // 7.2.1 加锁
                        std::lock_guard<std::mutex> lock(queue_mutex_);

                        // 7.2.2 放入队列
                        response_queue_.push(response);

                        // 7.2.3 通知等待线程
                        queue_cv_.notify_one();
                    }
                }
            }

        } else if (bytes_read == 0) {
            // 8️⃣ 管道关闭（服务器退出）
            break;

        } else {
            // 9️⃣ 读取错误

            // 9.1 忽略 EAGAIN/EWOULDBLOCK（非阻塞模式正常）
            if (errno != EAGAIN && errno != EWOULDBLOCK) {
                LOG_ERROR("Error reading from MCP server stdout");
                break;
            }
        }
    }
}
```

#### 消息处理流程图

```mermaid
flowchart TD
    Start[线程启动] --> While{running?}
    While -->|否| End[线程结束]

    While -->|是| Read[read stdout_pipe]
    Read --> CheckRead{bytes_read?}

    CheckRead -->|>0 成功| AppendLine[line += buffer]
    CheckRead -->|=0 EOF| End
    CheckRead -->|<0 错误| CheckErrno{errno?}

    CheckErrno -->|EAGAIN| While
    CheckErrno -->|其他| End

    AppendLine --> FindNewline{line.find '\\n'?}
    FindNewline -->|没有| While
    FindNewline -->|有| ExtractMsg[提取消息]

    ExtractMsg --> Parse[parseJSONRPCResponse]
    Parse --> CheckID{id.empty?}

    CheckID -->|是| Notification[通知处理<br/>调用 callback]
    CheckID -->|否| Response[响应处理<br/>push queue + notify]

    Notification --> FindNewline
    Response --> FindNewline

    style Read fill:#9cf
    style Notification fill:#f96
    style Response fill:#9f9
```

---

### 9.2 setNotificationCallback - 设置回调

```cpp
void MCPClient::setNotificationCallback(
    std::function<void(const std::string&, const std::string&)> callback) {

    notification_callback_ = callback;
}
```

**使用示例**：

```cpp
client.setNotificationCallback([](const std::string& plugin_name,
                                   const std::string& notification) {
    std::cout << "Notification from " << plugin_name
              << ": " << notification << std::endl;
});
```

---

## 🔟 消息队列机制

### 10.1 核心组件

| 组件              | 类型               | 作用         |
| ----------------- | ------------------ | ------------ |
| `response_queue_` | queue<MCPResponse> | 存储响应     |
| `queue_mutex_`    | mutex              | 保护队列     |
| `queue_cv_`       | condition_variable | 通知等待线程 |

### 10.2 生产者-消费者模式

**生产者**（通知线程）：

```cpp
void processNotificationsStdio() {
    // ...
    {
        std::lock_guard<std::mutex> lock(queue_mutex_);
        response_queue_.push(response);  // 生产
        queue_cv_.notify_one();           // 通知
    }
}
```

**消费者**（调用线程）：

```cpp
MCPResponse receiveResponse() {
    std::unique_lock<std::mutex> lock(queue_mutex_);

    queue_cv_.wait_for(lock, 30s, [this] {
        return !response_queue_.empty();  // 等待
    });

    MCPResponse response = response_queue_.front();
    response_queue_.pop();  // 消费

    return response;
}
```

---

(继续 Part 3: 工具/提示/资源操作...)
