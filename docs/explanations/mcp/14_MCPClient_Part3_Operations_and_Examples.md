# MCPClient 客户端详解 - STDIO部分 (Part 3)

## 工具/提示/资源操作与完整示例

**接续**:

- [Part 1 - 架构与连接管理](./14_MCPClient_Part1_Architecture_and_Connection.md)
- [Part 2 - 请求/响应/通知](./14_MCPClient_Part2_Request_Response_Notification.md)

---

## 1️⃣1️⃣ MCP 功能操作

### 11.1 listTools - 列出所有工具⭐

#### 函数签名

```cpp
std::vector<MCPTool> listTools() override;
```

#### 实现代码（详细注释版）

```cpp
std::vector<MCPTool> MCPClient::listTools() {

    std::vector<MCPTool> tools;

    // 1️⃣ 检查连接状态
    if (!connected_) {
        LOG_ERROR("MCP client not connected");
        return tools;  // 返回空列表
    }

    // ========================================================================
    // 阶段1: 构建请求
    // ========================================================================

    // 2️⃣ 创建请求
    MCPRequest request;
    request.method = "tools/list";
    request.id = "list_tools_" + std::to_string(std::time(nullptr));
    // params 为空（listTools 无需参数）

    // ========================================================================
    // 阶段2: 发送请求
    // ========================================================================

    // 3️⃣ 发送请求
    if (!sendRequest(request)) {
        LOG_ERROR("Failed to send tools/list request");
        return tools;
    }

    // ========================================================================
    // 阶段3: 接收响应
    // ========================================================================

    // 4️⃣ 等待响应
    MCPResponse response = receiveResponse();

    // 4.1 检查错误
    if (response.is_error) {
        LOG_ERROR("Error listing tools: " + response.error);
        return tools;
    }

    // ========================================================================
    // 阶段4: 解析结果
    // ========================================================================

    // 5️⃣ 解析 JSON 响应
    try {
        Json::Value root;
        Json::Reader reader;

        if (reader.parse(response.result, root)) {
            // 5.1 获取 tools 数组
            const Json::Value& tools_array = root["tools"];

            // 5.2 遍历工具
            for (const auto& tool : tools_array) {
                MCPTool mcp_tool;
                mcp_tool.name = tool["name"].asString();
                mcp_tool.description = tool["description"].asString();
                mcp_tool.input_schema = tool["inputSchema"].toStyledString();

                tools.push_back(mcp_tool);
            }
        }

    } catch (const std::exception& e) {
        LOG_ERROR("Failed to parse tools list: " + std::string(e.what()));
    }

    return tools;
}
```

#### 响应格式

**MCP Server 响应**：

```json
{
  "jsonrpc": "2.0",
  "id": "list_tools_1706870400",
  "result": {
    "tools": [
      {
        "name": "calculator",
        "description": "执行数学表达式计算",
        "inputSchema": {
          "type": "object",
          "properties": {
            "expression": { "type": "string" }
          },
          "required": ["expression"]
        }
      },
      {
        "name": "weather",
        "description": "查询天气信息",
        "inputSchema": {
          "type": "object",
          "properties": {
            "city": { "type": "string" }
          }
        }
      }
    ]
  }
}
```

---

### 11.2 callTool - 调用工具⭐核心功能

#### 函数签名

```cpp
MCPResponse callTool(const std::string& tool_name, const std::string& arguments) override;
```

#### 实现代码

```cpp
MCPResponse MCPClient::callTool(const std::string& tool_name, const std::string& arguments) {

    // 1️⃣ 初始化错误响应
    MCPResponse response;
    response.is_error = true;
    response.error = "Not connected";

    // 2️⃣ 检查连接
    if (!connected_) {
        LOG_ERROR("MCP client not connected");
        return response;
    }

    // ========================================================================
    // 阶段1: 构建请求
    // ========================================================================

    // 3️⃣ 创建请求
    MCPRequest request;
    request.method = "tools/call";
    request.id = "call_tool_" + std::to_string(std::time(nullptr));

    // 4️⃣ 构建参数 JSON
    Json::Value params;
    params["name"] = tool_name;

    // 4.1 解析 arguments 字符串
    Json::Value args_json;
    Json::Reader reader;
    if (reader.parse(arguments, args_json)) {
        params["arguments"] = args_json;
    } else {
        // 解析失败，使用空对象
        params["arguments"] = Json::Value(Json::objectValue);
    }

    // 4.2 序列化参数
    Json::StreamWriterBuilder builder;
    builder["indentation"] = "";
    request.params = Json::writeString(builder, params);

    // ========================================================================
    // 阶段2: 发送和接收
    // ========================================================================

    // 5️⃣ 发送请求
    if (!sendRequest(request)) {
        LOG_ERROR("Failed to send tools/call request");
        response.error = "Failed to send request";
        return response;
    }

    // 6️⃣ 接收响应
    response = receiveResponse();

    // 6.1 记录日志
    if (response.is_error) {
        LOG_ERROR("Error calling tool " + tool_name + ": " + response.error);
    } else {
        LOG_INFO("Successfully called tool: " + tool_name);
    }

    return response;
}
```

#### 使用示例

```cpp
// 调用 calculator 工具
std::string arguments = R"({"expression": "2+3"})";
MCPResponse response = client.callTool("calculator", arguments);

if (!response.is_error) {
    std::cout << "Result: " << response.result << std::endl;
    // 输出:
    // Result: {"content":[{"type":"text","text":"5"}]}
} else {
    std::cerr << "Error: " << response.error << std::endl;
}
```

---

### 11.3 listPrompts - 列出提示

```cpp
std::vector<MCPPrompt> MCPClient::listPrompts() {
    // 实现与 listTools 类似
    // method = "prompts/list"
    // 解析 root["prompts"]
}
```

---

### 11.4 getPrompt - 获取提示

```cpp
MCPResponse MCPClient::getPrompt(const std::string& prompt_name, const std::string& arguments) {
    // 实现与 callTool 类似
    // method = "prompts/get"
}
```

---

### 11.5 listResources - 列出资源

```cpp
std::vector<MCPResource> MCPClient::listResources() {
    // 实现与 listTools 类似
    // method = "resources/list"
    // 解析 root["resources"]
}
```

---

### 11.6 readResource - 读取资源

```cpp
MCPResponse MCPClient::readResource(const std::string& uri) {
    // 实现与 callTool 类似
    // method = "resources/read"
    // params["uri"] = uri
}
```

---

## 1️⃣2️⃣ 完整使用示例

### 12.1 基础示例

```cpp
#include "agent_rpc/mcp/mcp_client.h"
#include <iostream>

int main() {
    // ========================================================================
    // 1. 创建客户端
    // ========================================================================

    MCPClient client;

    // ========================================================================
    // 2. 连接服务器
    // ========================================================================

    std::string server_path = "/path/to/mcp_server";
    std::vector<std::string> args = {"--log-level", "info"};

    if (!client.connect(server_path, args)) {
        std::cerr << "Failed to connect to MCP server" << std::endl;
        return 1;
    }

    std::cout << "Connected to MCP server" << std::endl;

    // ========================================================================
    // 3. 列出工具
    // ========================================================================

    auto tools = client.listTools();

    std::cout << "\nAvailable tools (" << tools.size() << "):" << std::endl;
    for (const auto& tool : tools) {
        std::cout << "- " << tool.name << ": " << tool.description << std::endl;
    }

    // ========================================================================
    // 4. 调用工具
    // ========================================================================

    std::cout << "\nCalling calculator tool..." << std::endl;

    std::string arguments = R"({"expression": "(2+3)*5"})";
    MCPResponse response = client.callTool("calculator", arguments);

    if (!response.is_error) {
        std::cout << "Result: " << response.result << std::endl;
    } else {
        std::cerr << "Error: " << response.error << std::endl;
    }

    // ========================================================================
    // 5. 断开连接
    // ========================================================================

    client.disconnect();
    std::cout << "\nDisconnected from MCP server" << std::endl;

    return 0;
}
```

**输出示例**：

```
Connected to MCP server

Available tools (3):
- calculator: 执行数学表达式计算
- weather: 查询天气信息
- search: 搜索网络内容

Calling calculator tool...
Result: {"content":[{"type":"text","text":"25"}]}

Disconnected from MCP server
```

---

### 12.2 通知回调示例

```cpp
#include "agent_rpc/mcp/mcp_client.h"
#include <iostream>
#include <atomic>
#include <thread>
#include <chrono>

int main() {
    MCPClient client;

    // ========================================================================
    // 1. 设置通知回调
    // ========================================================================

    std::atomic<int> notification_count{0};

    client.setNotificationCallback([&](const std::string& plugin_name,
                                        const std::string& notification) {
        std::cout << "\n[NOTIFICATION] From " << plugin_name
                  << ": " << notification << std::endl;

        notification_count++;
    });

    // ========================================================================
    // 2. 连接服务器
    // ========================================================================

    if (!client.connect("/path/to/mcp_server")) {
        return 1;
    }

    // =========================================================================
    // 3. 执行长时间运行的工具（可能发送进度通知）
    // ========================================================================

    std::cout << "Calling long-running tool..." << std::endl;

    MCPResponse response = client.callTool("long_task", R"({"duration": 10})");

    // 工具执行期间，可能收到通知：
    // [NOTIFICATION] From long_task: Progress: 25%
    // [NOTIFICATION] From long_task: Progress: 50%
    // [NOTIFICATION] From long_task: Progress: 75%
    // [NOTIFICATION] From long_task: Progress: 100%

    std::cout << "\nTask completed. Received " << notification_count
              << " notifications" << std::endl;

    client.disconnect();

    return 0;
}
```

---

### 12.3 配置模式示例

```cpp
int main() {
    // 使用配置对象连接
    MCPConnectionConfig config;
    config.transport = MCPTransportType::STDIO;
    config.server_path = "/usr/local/bin/mcp_server";
    config.server_args = {
        "--log-level", "debug",
        "--plugin-dir", "/path/to/plugins"
    };

    MCPClient client;

    if (!client.connect(config)) {
        std::cerr << "Failed to connect" << std::endl;
        return 1;
    }

    // 检查传输类型
    if (client.getTransportType() == MCPTransportType::STDIO) {
        std::cout << "Using STDIO transport" << std::endl;
    }

    // 执行操作...

    client.disconnect();
    return 0;
}
```

---

## 1️⃣3️⃣ 最佳实践

### 13.1 错误处理

```cpp
class SafeMCPClient {
private:
    MCPClient client_;

public:
    bool safeConnect(const std::string& server_path) {
        try {
            if (!client_.connect(server_path)) {
                LOG_ERROR("Connection failed");
                return false;
            }

            // 验证连接
            if (!client_.isConnected()) {
                LOG_ERROR("Connection state invalid");
                return false;
            }

            // 测试连接（列出工具）
            auto tools = client_.listTools();
            if (tools.empty()) {
                LOG_WARN("No tools available");
            }

            return true;

        } catch (const std::exception& e) {
            LOG_ERROR("Exception during connection: " + std::string(e.what()));
            return false;
        }
    }

    MCPResponse safeCallTool(const std::string& tool_name,
                             const std::string& arguments) {
        MCPResponse error_response;
        error_response.is_error = true;

        if (!client_.isConnected()) {
            error_response.error = "Not connected";
            return error_response;
        }

        try {
            auto response = client_.callTool(tool_name, arguments);

            if (response.is_error) {
                LOG_ERROR("Tool call failed: " + response.error);
            }

            return response;

        } catch (const std::exception& e) {
            error_response.error = "Exception: " + std::string(e.what());
            return error_response;
        }
    }
};
```

---

### 13.2 资源管理（RAII）

```cpp
class MCPClientGuard {
private:
    MCPClient& client_;
    bool connected_ = false;

public:
    MCPClientGuard(MCPClient& client, const std::string& server_path)
        : client_(client) {
        connected_ = client_.connect(server_path);
        if (!connected_) {
            throw std::runtime_error("Failed to connect to MCP server");
        }
    }

    ~MCPClientGuard() {
        if (connected_) {
            client_.disconnect();
        }
    }

    // 禁止拷贝
    MCPClientGuard(const MCPClientGuard&) = delete;
    MCPClientGuard& operator=(const MCPClientGuard&) = delete;
};

// 使用
MCPClient client;
{
    MCPClientGuard guard(client, "/path/to/server");

    // 使用 client
    auto tools = client.listTools();

    // guard 析构时自动 disconnect
}
```

---

### 13.3 超时控制

```cpp
// 自定义超时时间（需要扩展 MCPClient）
class ExtendedMCPClient : public MCPClient {
public:
    MCPResponse callToolWithTimeout(const std::string& tool_name,
                                     const std::string& arguments,
                                     int timeout_ms) {
        // 发送请求
        MCPRequest request;
        request.method = "tools/call";
        request.id = "call_tool_" + std::to_string(std::time(nullptr));

        Json::Value params;
        params["name"] = tool_name;
        // ...

        if (!sendRequest(request)) {
            MCPResponse error;
            error.is_error = true;
            error.error = "Failed to send request";
            return error;
        }

        // 自定义超时等待
        std::unique_lock<std::mutex> lock(queue_mutex_);

        if (queue_cv_.wait_for(
                lock,
                std::chrono::milliseconds(timeout_ms),
                [this] { return !response_queue_.empty(); })) {

            MCPResponse response = response_queue_.front();
            response_queue_.pop();
            return response;
        }

        // 超时
        MCPResponse timeout;
        timeout.is_error = true;
        timeout.error = "Timeout after " + std::to_string(timeout_ms) + "ms";
        return timeout;
    }
};
```

---

## 1️⃣4️⃣ 性能优化

### 14.1 批量操作

```cpp
// 批量获取多个工具的信息
std::vector<MCPResponse> callToolsBatch(
    MCPClient& client,
    const std::vector<std::pair<std::string, std::string>>& tool_calls) {

    std::vectorMCPResponse> responses;

    for (const auto& [tool_name, arguments] : tool_calls) {
        auto response = client.callTool(tool_name, arguments);
        responses.push_back(response);
    }

    return responses;
}
```

---

### 14.2 连接池（如果需要多个客户端）

```cpp
class MCPClientPool {
private:
    std::vector<std::unique_ptr<MCPClient>> clients_;
    std::queue<MCPClient*> available_;
    std::mutex mutex_;
    std::condition_variable cv_;

public:
    MCPClientPool(const std::string& server_path, int pool_size) {
        for (int i = 0; i < pool_size; ++i) {
            auto client = std::make_unique<MCPClient>();
            if (client->connect(server_path)) {
                available_.push(client.get());
                clients_.push_back(std::move(client));
            }
        }
    }

    MCPClient* acquire() {
        std::unique_lock<std::mutex> lock(mutex_);
        cv_.wait(lock, [this] { return !available_.empty(); });

        MCPClient* client = available_.front();
        available_.pop();
        return client;
    }

    void release(MCPClient* client) {
        std::lock_guard<std::mutex> lock(mutex_);
        available_.push(client);
        cv_.notify_one();
    }
};
```

---

## 📝 总结

**MCPClient STDIO 模式核心要点**：

1. **进程管理**：
   - `fork()` + `execv()` 启动子进程
   - `pipe()` 创建双向通信管道
   - `waitpid()` 回收子进程

2. **通信机制**：
   - stdin_pipe: 父→子（发送请求）
   - stdout_pipe: 子→父（接收响应）
   - JSON-RPC 2.0 协议
   - 换行符分隔消息

3. **异步处理**：
   - 独立线程 (`notification_thread_`) 读取响应
   - 消息队列 + 条件变量
   - 区分"响应"和"通知"

4. **功能接口**：
   - `listTools()` - 列出工具
   - `callTool()` - 调用工具
   - `listPrompts/getPrompt` - 提示操作
   - `listResources/readResource` - 资源操作

5. **关键技术**：
   - 生产者-消费者模式
   - 条件变量等待机制
   - 非阻塞I/O
   - RAII资源管理

**与其他组件配合**：

```
Application
    ↓
MCPClient (STDIO)
    ↓
MCP Server Process
    ↓
Plugins (Tools/Prompts/Resources)
```

**下一步**：学习其他客户端核心组件或MCP服务集成！
