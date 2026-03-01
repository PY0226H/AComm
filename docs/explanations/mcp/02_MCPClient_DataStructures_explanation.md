# mcp_client.h 数据结构详解

**文件路径**: `mcp/include/agent_rpc/mcp/mcp_client.h`  
**讲解部分**: 数据结构定义 (1-150行)  
**模块类型**: 基础设施层 - 数据结构定义  
**讲解日期**: 2026-02-02

---

## 📋 目录

1. [模块概述](#1️⃣-模块概述)
2. [接口定义](#2️⃣-接口定义)
3. [核心实现](#3️⃣-核心实现)
4. [线程安全与并发](#4️⃣-线程安全与并发)
5. [性能考量](#5️⃣-性能考量)
6. [使用示例](#6️⃣-使用示例)
7. [设计模式与最佳实践](#7️⃣-设计模式与最佳实践)
8. [测试与验证](#8️⃣-测试与验证)
9. [扩展性与可维护性](#9️⃣-扩展性与可维护性)
10. [参考资料](#🔟-参考资料)
11. [技术八股文](#📚-技术八股文)

---

## 1️⃣ 模块概述

### 1.1 模块定位

`mcp_client.h` 的数据结构部分定义了 MCP Client 与 MCP Server 交互的**所有核心数据类型**，是 MCP 客户端系统的类型基础。

**在架构中的位置**：

```mermaid
graph TD
    A[AI Agent] --> B[MCPAgentIntegration]
    B --> C[MCPToolManager]
    C --> D[MCPClient]
    D --> E[mcp_client.h 数据结构]
    E --> F[Server via STDIO/SSE]

    style E fill:#f9f,stroke:#333,stroke-width:4px
```

### 1.2 核心职责

1. **定义传输类型** (`MCPTransportType`)
   - STDIO: 本地进程通信
   - SSE: HTTP 远程通信

2. **定义 MCP 实体** (`MCPTool`, `MCPPrompt`, `MCPResource`)
   - 工具、提示词、资源的数据结构

3. **定义通信协议** (`MCPRequest`, `MCPResponse`)
   - JSON-RPC 2.0 请求/响应封装

4. **定义连接配置** (`MCPConnectionConfig`)
   - 支持 STDIO 和 SSE 两种传输模式的配置

5. **定义客户端接口** (`IMCPClient`)
   - 抽象接口，支持多种实现

### 1.3 依赖关系

```
mcp_client.h (数据结构)
  ├─ 依赖：
  │   ├─ <string>, <vector>, <map> (STL)
  │   └─ agent_rpc/common/types.h
  └─ 被依赖：
      ├─ MCPClient 实现
      ├─ MCPToolManager
      └─ MCPAgentIntegration
```

---

## 2️⃣ 接口定义

### 2.1 传输类型枚举

```cpp
enum class MCPTransportType {
    STDIO,      // 标准输入输出（本地进程）
    SSE         // Server-Sent Events（HTTP 远程）
};
```

**设计说明**：

- **STDIO**: 适用于本地部署，通过 fork + pipe 实现进程间通信
- **SSE**: 适用于远程部署，通过 HTTP 长连接实现

**使用场景对比**：

| 特性         | STDIO                | SSE                       |
| ------------ | -------------------- | ------------------------- |
| **部署方式** | 本地同机部署         | 远程服务器部署            |
| **通信方式** | 标准输入输出         | HTTP + Server-Sent Events |
| **性能**     | 极快（内存拷贝）     | 较慢（网络延迟）          |
| **安全性**   | 高（本地通信）       | 中（需要 HTTPS）          |
| **适用场景** | 开发、测试、单机部署 | 生产环境、分布式系统      |

---

### 2.2 MCP 实体定义

#### 2.2.1 工具定义 (`MCPTool`)

```cpp
struct MCPTool {
    std::string name;           // 工具名称
    std::string description;    // 工具描述
    std::string input_schema;   // JSON Schema 格式的参数定义
};
```

**与 PluginTool 的区别**：

- `PluginTool`: C 风格，使用 `const char*`（插件系统）
- `MCPTool`: C++ 风格，使用 `std::string`（客户端）

**示例**：

```cpp
MCPTool tool = {
    "calculator",
    "Evaluates a mathematical expression",
    R"({
        "type": "object",
        "properties": {
            "expression": {"type": "string", "description": "Math expression"}
        },
        "required": ["expression"]
    })"
};
```

---

#### 2.2.2 提示词定义 (`MCPPrompt`)

```cpp
struct MCPPrompt {
    std::string name;           // 提示词名称
    std::string description;    // 提示词描述
    std::string arguments;      // JSON 参数
};
```

**使用场景**：

- 预定义的提示词模板
- 参数化的提示词生成

---

#### 2.2.3 资源定义 (`MCPResource`)

```cpp
struct MCPResource {
    std::string name;           // 资源名称
    std::string description;    // 资源描述
    std::string uri;            // 资源 URI
    std::string mime_type;      // MIME 类型
};
```

---

### 2.3 通信协议定义

#### 2.3.1 请求结构 (`MCPRequest`)

```cpp
struct MCPRequest {
    std::string method;     // JSON-RPC 方法名，如 "tools/call"
    std::string params;     // JSON 格式的参数
    std::string id;         // 请求 ID（用于匹配响应）
};
```

**JSON-RPC 2.0 格式**：

```json
{
  "jsonrpc": "2.0",
  "id": "req_123",
  "method": "tools/call",
  "params": {
    "name": "calculator",
    "arguments": { "expression": "1+7" }
  }
}
```

**method 字段说明**：

- `tools/list`: 列出所有工具
- `tools/call`: 调用工具
- `prompts/list`: 列出提示词
- `prompts/get`: 获取提示词
- `resources/list`: 列出资源
- `resources/read`: 读取资源

---

#### 2.3.2 响应结构 (`MCPResponse`)

```cpp
struct MCPResponse {
    std::string id;         // 对应请求的 ID
    std::string result;     // JSON 格式的结果
    std::string error;      // 错误信息
    bool is_error = false;  // 是否是错误响应
};
```

**成功响应示例**：

```json
{
  "jsonrpc": "2.0",
  "id": "req_123",
  "result": {
    "content": [{ "type": "text", "text": "8" }]
  }
}
```

**错误响应示例**：

```json
{
  "jsonrpc": "2.0",
  "id": "req_123",
  "error": {
    "code": -32601,
    "message": "Method not found"
  }
}
```

---

### 2.4 连接配置 (`MCPConnectionConfig`)

```cpp
struct MCPConnectionConfig {
    MCPTransportType transport = MCPTransportType::STDIO;

    // STDIO 模式配置
    std::string server_path;                    // MCP Server 可执行文件路径
    std::vector<std::string> server_args;       // 启动参数

    // SSE 模式配置
    std::string sse_url;                        // SSE 服务器 URL
    std::string api_key;                        // API Key（可选）
    int connect_timeout_ms = 5000;              // 连接超时（毫秒）
    int request_timeout_ms = 30000;             // 请求超时（毫秒）
    bool verify_ssl = true;                     // 是否验证 SSL 证书
};
```

**STDIO 模式配置示例**：

```cpp
MCPConnectionConfig config;
config.transport = MCPTransportType::STDIO;
config.server_path = "/path/to/mcp_server";
config.server_args = {"--plugins", "./plugins", "--log-level", "INFO"};
```

**SSE 模式配置示例**：

```cpp
MCPConnectionConfig config;
config.transport = MCPTransportType::SSE;
config.sse_url = "https://mcp-server.example.com/mcp";
config.api_key = "sk-1234567890abcdef";
config.connect_timeout_ms = 10000;  // 10秒连接超时
config.request_timeout_ms = 60000;  // 60秒请求超时
config.verify_ssl = true;
```

---

### 2.5 客户端接口 (`IMCPClient`)

```cpp
class IMCPClient {
public:
    virtual ~IMCPClient() = default;

    // 连接管理
    virtual bool connect(const std::string& server_path,
                        const std::vector<std::string>& args = {}) = 0;
    virtual bool connect(const MCPConnectionConfig& config) = 0;
    virtual void disconnect() = 0;
    virtual bool isConnected() const = 0;
    virtual MCPTransportType getTransportType() const = 0;

    // 工具相关
    virtual std::vector<MCPTool> listTools() = 0;
    virtual MCPResponse callTool(const std::string& tool_name,
                                 const std::string& arguments) = 0;

    // 提示相关
    virtual std::vector<MCPPrompt> listPrompts() = 0;
    virtual MCPResponse getPrompt(const std::string& prompt_name,
                                  const std::string& arguments) = 0;

    // 资源相关
    virtual std::vector<MCPResource> listResources() = 0;
    virtual MCPResponse readResource(const std::string& uri) = 0;

    // 通知回调
    virtual void setNotificationCallback(
        std::function<void(const std::string&, const std::string&)> callback) = 0;
};
```

**接口设计原则**：

1. **纯虚接口**：所有方法都是纯虚函数，支持多种实现
2. **传输无关**：接口不关心底层传输方式
3. **同步调用**：所有方法都是同步的，简化使用

---

## 3️⃣ 核心实现

### 3.1 数据结构的内存布局

**MCPTool 内存布局**（64位系统）：

```
+0  name (std::string)         24 bytes
+24 description (std::string)  24 bytes
+48 input_schema (std::string) 24 bytes
总计: 72 bytes
```

**MCPResponse 内存布局**：

```
+0  id (std::string)       24 bytes
+24 result (std::string)   24 bytes
+48 error (std::string)    24 bytes
+72 is_error (bool)        1 byte
+73 padding                7 bytes (对齐)
总计: 80 bytes
```

---

## 4️⃣ 线程安全与并发

### 4.1 数据结构的线程安全

**基本数据结构（MCPTool、MCPRequest等）**：

- ❌ **不是线程安全的**
- 需要外部同步机制

**示例 - 多线程访问工具列表**：

```cpp
class ToolCache {
private:
    std::vector<MCPTool> tools_;
    mutable std::mutex mutex_;

public:
    std::vector<MCPTool> getTools() const {
        std::lock_guard<std::mutex> lock(mutex_);
        return tools_;  // 拷贝
    }

    void updateTools(const std::vector<MCPTool>& tools) {
        std::lock_guard<std::mutex> lock(mutex_);
        tools_ = tools;
    }
};
```

---

## 5️⃣ 性能考量

### 5.1 字符串拷贝优化

**问题**：`std::string` 的拷贝开销

```cpp
MCPResponse response = client->callTool("calculator", args);
// response.result 可能很大，拷贝开销高
```

**优化方案**：

```cpp
// 使用移动语义
MCPResponse callTool(const std::string& tool_name,
                     const std::string& arguments) {
    MCPResponse response;
    response.result = std::move(buildResult());  // 移动而非拷贝
    return response;  // RVO/NRVO 优化
}
```

---

## 6️⃣ 使用示例

### 6.1 STDIO 模式连接

```cpp
#include "agent_rpc/mcp/mcp_client.h"

MCPClient client;

// 方式1：简化连接
client.connect("/path/to/mcp_server", {"--plugins", "./plugins"});

// 方式2：详细配置
MCPConnectionConfig config;
config.transport = MCPTransportType::STDIO;
config.server_path = "/path/to/mcp_server";
config.server_args = {"--plugins", "./plugins", "--verbose"};
client.connect(config);

// 获取工具列表
auto tools = client.listTools();
for (const auto& tool : tools) {
    std::cout << tool.name << ": " << tool.description << "\n";
}

// 调用工具
auto response = client.callTool("calculator", R"({"expression": "1+7"})");
if (!response.is_error) {
    std::cout << "Result: " << response.result << "\n";
}
```

### 6.2 SSE 模式连接

```cpp
MCPConnectionConfig config;
config.transport = MCPTransportType::SSE;
config.sse_url = "https://mcp.example.com/api";
config.api_key = "sk-xxx";
config.connect_timeout_ms = 10000;

MCPClient client;
if (!client.connect(config)) {
    std::cerr << "Failed to connect\n";
    return;
}

auto tools = client.listTools();
```

---

## 7️⃣ 设计模式与最佳实践

### 7.1 设计模式

**1. 接口隔离原则**

```cpp
// IMCPClient 接口清晰分组
class IMCPClient {
    // 连接管理组
    virtual bool connect(...) = 0;
    virtual void disconnect() = 0;

    // 工具操作组
    virtual std::vector<MCPTool> listTools() = 0;
    virtual MCPResponse callTool(...) = 0;

    // 提示操作组
    virtual std::vector<MCPPrompt> listPrompts() = 0;
};
```

**2. 策略模式**

```cpp
// 根据 transport 类型选择不同的通信策略
if (config.transport == MCPTransportType::STDIO) {
    // STDIO 策略
} else {
    // SSE 策略
}
```

### 7.2 最佳实践

**✅ DO**：

1. 使用 `MCPConnectionConfig` 统一配置
2. 检查 `is_error` 字段判断响应状态
3. 使用移动语义减少拷贝
4. 合理设置超时时间

**❌ DON'T**：

1. 不要在多线程中直接共享 `MCPTool` 等对象
2. 不要忘记检查连接状态
3. 不要使用过短的超时时间（< 1000ms）

---

## 8️⃣ 测试与验证

### 8.1 数据结构测试

```cpp
TEST(MCPDataStructuresTest, MCPToolBasic) {
    MCPTool tool;
    tool.name = "calculator";
    tool.description = "Math calculator";
    tool.input_schema = R"({"type":"object"})";

    EXPECT_EQ(tool.name, "calculator");
    EXPECT_FALSE(tool.input_schema.empty());
}

TEST(MCPDataStructuresTest, MCPRequestAndResponse) {
    MCPRequest req;
    req.method = "tools/call";
    req.params = R"({"name":"calculator"})";
    req.id = "req_001";

    MCPResponse resp;
    resp.id = "req_001";
    resp.result = R"({"value":8})";
    resp.is_error = false;

    EXPECT_EQ(req.id, resp.id);
    EXPECT_FALSE(resp.is_error);
}
```

---

## 9️⃣ 扩展性与可维护性

### 9.1 扩展新的实体类型

```cpp
// 未来可能新增
struct MCPAgent {
    std::string name;
    std::string description;
    std::string capabilities;
};

// 扩展 IMCPClient 接口
class IMCPClient {
    // ...现有接口...

    // 新增 Agent 相关
    virtual std::vector<MCPAgent> listAgents() = 0;
};
```

---

## 🔟 参考资料

### 10.1 相关代码

- [MCPClient 实现](../../src/mcp_client.cpp)
- [MCPToolManager](./mcp_client.h) - 150行后的类定义部分
- [MCPAgentIntegration](./mcp_agent_integration.h)

### 10.2 相关文档

- [JSON-RPC 2.0 规范](https://www.jsonrpc.org/specification)
- [Server-Sent Events (SSE) 规范](https://html.spec.whatwg.org/multipage/server-sent-events.html)
- [MCP 协议文档](../../docs/mcp-protocol.md)

---

## 📚 技术八股文

### Q1: std::string的内存管理机制是什么？

**答**：

**小字符串优化（SSO - Small String Optimization）**：

```cpp
sizeof(std::string) == 24  // GCC/Clang (64位)
sizeof(std::string) == 32  // MSVC (64位)

// 内部结构（简化）
class string {
    union {
        char small_buffer[23];  // 小字符串缓冲区
        char* ptr;              // 大字符串指针
    };
    size_t size;
    size_t capacity;
};
```

**SSO 行为**：

- **字符串 ≤ 22字符**（GCC）：存储在栈上的小缓冲区，无堆分配
- **字符串 > 22字符**：动态分配堆内存

**示例**：

```cpp
std::string small = "hello";        // 栈上，快
std::string large = "this is a very long string that exceeds SSO limit";  // 堆上
```

**性能影响**：

- 小字符串：拷贝快（内联数据）
- 大字符串：拷贝慢（需要堆分配和内存拷贝）

---

### Q2: JSON-RPC 2.0 协议的核心要素是什么？

**答**：

**核心字段**：

1. **jsonrpc** (必需): 协议版本，固定为 "2.0"
2. **method** (必需): 要调用的方法名
3. **params** (可选): 参数（数组或对象）
4. **id** (可选): 请求标识符

**请求示例**：

```json
{
  "jsonrpc": "2.0",
  "method": "tools/call",
  "params": { "name": "calculator", "arguments": { "expression": "1+7" } },
  "id": "req_123"
}
```

**响应格式**：

```json
// 成功响应
{
  "jsonrpc": "2.0",
  "result": {"value": 8},
  "id": "req_123"
}

// 错误响应
{
  "jsonrpc": "2.0",
  "error": {"code": -32601, "message": "Method not found"},
  "id": "req_123"
}
```

**标准错误码**：

- `-32700`: Parse error
- `-32600`: Invalid Request
- `-32601`: Method not found
- `-32602`: Invalid params
- `-32603`: Internal error

---

### Q3: STDIO 和 SSE 通信机制的本质区别？

**答**：

**STDIO（标准输入输出）**：

```cpp
// fork 子进程 + pipe 通信
int stdin_pipe[2], stdout_pipe[2];
pipe(stdin_pipe);
pipe(stdout_pipe);

pid_t pid = fork();
if (pid == 0) {
    // 子进程：MCP Server
    dup2(stdin_pipe[0], STDIN_FILENO);   // 重定向 stdin
    dup2(stdout_pipe[1], STDOUT_FILENO); // 重定向 stdout
    execv("/path/to/mcp_server", args);
} else {
    // 父进程：MCP Client
    write(stdin_pipe[1], request);   // 写入请求
    read(stdout_pipe[0], response);  // 读取响应
}
```

**SSE（Server-Sent Events）**：

```cpp
// HTTP 长连接 + 事件流
// 1. 建立 HTTP 连接
GET /mcp/stream HTTP/1.1
Host: mcp-server.example.com
Accept: text/event-stream

// 2. 服务器推送事件
HTTP/1.1 200 OK
Content-Type: text/event-stream

event: tool_result
data: {"id":"req_123","result":{"value":8}}

event: notification
data: {"type":"tools_changed"}
```

**对比表**：

| 特性         | STDIO             | SSE                             |
| ------------ | ----------------- | ------------------------------- |
| **通信层**   | 进程间通信（IPC） | HTTP/HTTPS                      |
| **双向通信** | 是（双向pipe）    | 半双向（客户端请求+服务器推送） |
| **延迟**     | 极低（微秒级）    | 较高（网络延迟）                |
| **安全性**   | 高（本地通信）    | 中（依赖HTTPS）                 |
| **复杂度**   | 中（需要fork）    | 高（需要HTTP服务器）            |

---

### Q4: 如何正确处理超时？

**答**：

**问题场景**：

```cpp
// 工具调用可能很慢（如网络请求）
auto response = client.callTool("weather_query", args);
// 如果工具无响应，会一直阻塞吗？
```

**解决方案 - 使用超时**：

```cpp
// 1. 配置级别超时
MCPConnectionConfig config;
config.request_timeout_ms = 30000;  // 30秒超时

// 2. 实现级别超时（STDIO示例）
MCPResponse receiveResponse() {
    auto start = std::chrono::steady_clock::now();

    while (true) {
        if (response_queue_.try_pop(response, 100ms)) {
            return response;
        }

        auto elapsed = std::chrono::steady_clock::now() - start;
        if (elapsed > config_.request_timeout_ms) {
            throw std::runtime_error("Request timeout");
        }
    }
}

// 3. 使用 future 超时（异步）
std::future<MCPResponse> future = std::async([&]() {
    return client.callTool(tool_name, args);
});

if (future.wait_for(30s) == std::future_status::timeout) {
    // 超时处理
}
```

---

### Q5: 接口抽象（IMCPClient）的意义？

**答**：

**1. 依赖倒置原则（DIP）**

```cpp
// 高层模块（MCPToolManager）依赖接口，而非具体实现
class MCPToolManager {
private:
    std::shared_ptr<IMCPClient> client_;  // 依赖接口

public:
    MCPToolManager(std::shared_ptr<IMCPClient> client)
        : client_(client) {}
};

// 可以注入不同的实现
auto real_client = std::make_shared<MCPClient>();
auto mock_client = std::make_shared<MockMCPClient>();

MCPToolManager manager1(real_client);  // 生产环境
MCPToolManager manager2(mock_client);  // 测试环境
```

**2. 方便单元测试**

```cpp
class MockMCPClient : public IMCPClient {
public:
    std::vector<MCPTool> listTools() override {
        // 返回预定义的测试数据
        return {{"test_tool", "Test", "{}"}};
    }

    MCPResponse callTool(const std::string& tool_name,
                         const std::string& arguments) override {
        // 模拟响应
        return {"req_123", R"({"value":42})", "", false};
    }
};

// 测试时使用 Mock
TEST(MCPToolManagerTest, CallTool) {
    auto mock = std::make_shared<MockMCPClient>();
    MCPToolManager manager(mock);

    auto response = manager.executeTool("test_tool", "{}");
    EXPECT_FALSE(response.is_error);
}
```

**3. 支持多种实现**

```cpp
// 未来可以轻松添加新的传输方式
class MCPClientWebSocket : public IMCPClient {
    // WebSocket 实现
};

class MCPClientGRPC : public IMCPClient {
    // gRPC 实现
};
```

---

### Q6: 如何避免数据竞争（Data Race）？

**答**：

**场景：多线程访问共享的工具列表**

```cpp
class ToolCache {
private:
    std::vector<MCPTool> tools_;  // 共享数据

public:
    // ❌ 不安全：可能数据竞争
    void updateTools(const std::vector<MCPTool>& tools) {
        tools_ = tools;  // 线程1写
    }

    std::vector<MCPTool> getTools() const {
        return tools_;  // 线程2读
    }
};
```

**解决方案 1：互斥锁**

```cpp
class ToolCache {
private:
    std::vector<MCPTool> tools_;
    mutable std::mutex mutex_;

public:
    void updateTools(const std::vector<MCPTool>& tools) {
        std::lock_guard<std::mutex> lock(mutex_);
        tools_ = tools;
    }

    std::vector<MCPTool> getTools() const {
        std::lock_guard<std::mutex> lock(mutex_);
        return tools_;  // 拷贝，锁内返回
    }
};
```

**解决方案 2：读写锁（适合读多写少）**

```cpp
class ToolCache {
private:
    std::vector<MCPTool> tools_;
    mutable std::shared_mutex mutex_;

public:
    void updateTools(const std::vector<MCPTool>& tools) {
        std::unique_lock<std::shared_mutex> lock(mutex_);
        tools_ = tools;
    }

    std::vector<MCPTool> getTools() const {
        std::shared_lock<std::shared_mutex> lock(mutex_);
        return tools_;
    }
};
```

---

### Q7: 如何设计版本兼容的数据结构？

**答**：

**策略 1：在结构体末尾添加字段**

```cpp
// v1.0
struct MCPTool_v1 {
    std::string name;
    std::string description;
    std::string input_schema;
};

// v2.0 - 添加新字段
struct MCPTool_v2 {
    std::string name;
    std::string description;
    std::string input_schema;

    // 新增字段
    std::string category;          // 工具分类
    std::vector<std::string> tags; // 标签
};
```

**策略 2：使用可选字段**

```cpp
struct MCPTool {
    std::string name;
    std::string description;
    std::string input_schema;

    // 可选字段
    std::optional<std::string> category;
    std::optional<std::vector<std::string>> tags;
};
```

**策略 3：版本字段**

```cpp
struct MCPResponse {
    int version = 1;  // 协议版本
    std::string id;
    std::string result;
    std::string error;
    bool is_error = false;

    // v2+ 字段
    std::optional<std::string> trace_id;
};
```

---

## 📝 总结

`mcp_client.h` 的数据结构部分是 MCP 客户端的类型基础，通过清晰的数据结构定义：

1. ✅ 支持 **STDIO 和 SSE 两种传输模式**
2. ✅ 封装 **JSON-RPC 2.0 协议**
3. ✅ 提供 **清晰的接口抽象**
4. ✅ 支持 **工具、提示词、资源三种实体**

掌握这些数据结构，是理解 MCP Client 实现的第一步！

**下一个模块**：[ITransport.h - 传输层接口](./03_ITransport_explanation.md)
