# MCPToolManager 工具管理器详解

**前置模块**: [MCPClient](./14_MCPClient_Part1_Architecture_and_Connection.md)

**文件路径**:

- 头文件：`mcp/include/agent_rpc/mcp/mcp_client.h` (194-228行)
- 实现：`mcp/src/mcp_tool_manager.cpp` (339行)

**模块类型**: 客户端核心 - 工具管理层  
**讲解日期**: 2026-02-03

---

## 📋 目录

1. [模块概述](#1️⃣-模块概述)
2. [类设计](#2️⃣-类设计)
3. [初始化与生命周期](#3️⃣-初始化与生命周期)
4. [工具管理](#4️⃣-工具管理)
5. [工具执行](#5️⃣-工具执行)
6. [工具验证](#6️⃣-工具验证)
7. [通知处理](#7️⃣-通知处理)
8. [完整示例](#8️⃣-完整示例)
9. [最佳实践](#9️⃣-最佳实践)

---

## 1️⃣ 模块概述

### 1.1 MCPToolManager 是什么？

`MCPToolManager` 是 **工具管理器**，在 `MCPClient` 之上提供更高层的工具管理功能。

**核心职责**：

- 自动获取和缓存可用工具列表
- 提供工具可用性检查
- 验证工具参数（JSON Schema）
- 封装同步/异步工具调用
- 处理工具更新通知

---

### 1.2 为什么需要 MCPToolManager？

**对比 MCPClient**：

| 功能         | MCPClient              | MCPToolManager       |
| ------------ | ---------------------- | -------------------- |
| **工具列表** | 每次调用 `listTools()` | 缓存 + 自动刷新      |
| **工具检查** | 手动遍历列表           | `isToolAvailable()`  |
| **参数验证** | 无                     | JSON Schema 验证     |
| **异步调用** | 无                     | `executeToolAsync()` |
| **通知处理** | 原始通知               | 自动刷新工具列表     |

**使用场景**：

```
直接使用 MCPClient   → 底层控制，自己管理工具
使用 MCPToolManager  → 高层封装，自动管理工具
```

---

### 1.3 架构层次

```mermaid
graph TB
    App[Application<br/>应用层]
    ToolMgr[MCPToolManager<br/>工具管理层]
    Client[MCPClient<br/>通信层]
    Server[MCP Server<br/>服务器]

    App -->|executeTool| ToolMgr
    App -->|getAvailableTools| ToolMgr

    ToolMgr -->|callTool| Client
    ToolMgr -->|listTools| Client

    Client <-->|STDIO/SSE| Server

    style ToolMgr fill:#f96,stroke:#333,stroke-width:4px
    style Client fill:#9cf
```

---

## 2️⃣ 类设计

### 2.1 类定义

```cpp
class MCPToolManager {
public:
    // 构造/析构
    MCPToolManager(std::shared_ptr<IMCPClient> mcp_client);
    ~MCPToolManager();

    // 初始化
    bool initialize();
    void shutdown();

    // 工具管理
    std::vector<MCPTool> getAvailableTools() const;
    bool isToolAvailable(const std::string& tool_name) const;

    // 工具调用
    MCPResponse executeTool(const std::string& tool_name, const std::string& arguments);

    // 异步工具调用
    void executeToolAsync(const std::string& tool_name,
                         const std::string& arguments,
                         std::function<void(const MCPResponse&)> callback);

    // 工具验证
    bool validateToolArguments(const std::string& tool_name, const std::string& arguments) const;

    // 内部方法（供 MCPServiceIntegrator 使用）
    void refreshTools();
    void processNotification(const std::string& plugin_name, const std::string& notification);

private:
    std::shared_ptr<IMCPClient> mcp_client_;         // MCP 客户端
    std::vector<MCPTool> available_tools_;           // 可用工具列表
    std::map<std::string, MCPTool> tool_map_;        // 工具名 → 工具映射
    mutable std::mutex tools_mutex_;                 // 线程安全锁
    std::atomic<bool> initialized_{false};           // 初始化标志
};
```

---

### 2.2 成员变量说明

| 成员               | 类型                   | 作用                       |
| ------------------ | ---------------------- | -------------------------- |
| `mcp_client_`      | shared_ptr<IMCPClient> | MCP客户端（依赖注入）      |
| `available_tools_` | vector<MCPTool>        | 缓存的工具列表             |
| `tool_map_`        | map<string, MCPTool>   | 工具名快速查找（O(log N)） |
| `tools_mutex_`     | mutex                  | 保护工具数据的互斥锁       |
| `initialized_`     | atomic<bool>           | 是否已初始化               |

---

### 2.3 设计模式

**1. 依赖注入**：

```cpp
MCPToolManager(std::shared_ptr<IMCPClient> mcp_client);
```

- 不直接创建 `MCPClient`，而是接受接口 `IMCPClient`
- 便于单元测试（可注入 Mock 对象）

**2. 缓存模式**：

```cpp
std::vector<MCPTool> available_tools_;  // 缓存
std::map<std::string, MCPTool> tool_map_;  // 索引
```

- 避免重复调用 `listTools()`
- 提供快速查找

**3. 观察者模式**：

```cpp
void processNotification(...);  // 接收通知
```

- 监听服务器的工具更新通知
- 自动刷新缓存

---

## 3️⃣ 初始化与生命周期

### 3.1 构造函数

```cpp
MCPToolManager::MCPToolManager(std::shared_ptr<IMCPClient> mcp_client)
    : mcp_client_(mcp_client) {
}
```

**简单存储**：只保存客户端指针，不做其他操作。

---

### 3.2 initialize - 初始化⭐

#### 函数签名

```cpp
bool initialize();
```

#### 实现代码

```cpp
bool MCPToolManager::initialize() {

    // 1️⃣ 检查是否已初始化
    if (initialized_) {
        LOG_WARN("MCP tool manager already initialized");
        return true;
    }

    // 2️⃣ 检查客户端连接状态
    if (!mcp_client_ || !mcp_client_->isConnected()) {
        LOG_ERROR("MCP client not connected");
        return false;
    }

    // 3️⃣ 刷新工具列表
    //    - 从服务器获取所有可用工具
    //    - 填充 available_tools_ 和 tool_map_
    refreshTools();

    // 4️⃣ 标记已初始化
    initialized_ = true;

    LOG_INFO("MCP tool manager initialized with " +
             std::to_string(available_tools_.size()) + " tools");

    return true;
}
```

**初始化流程**：

```
检查状态 → 验证连接 → 获取工具列表 → 缓存工具 → 完成
```

---

### 3.3 shutdown - 关闭

```cpp
void MCPToolManager::shutdown() {

    // 1️⃣ 检查是否已初始化
    if (!initialized_) {
        return;
    }

    // 2️⃣ 清空缓存（加锁）
    std::lock_guard<std::mutex> lock(tools_mutex_);
    available_tools_.clear();
    tool_map_.clear();
    initialized_ = false;

    LOG_INFO("MCP tool manager shutdown");
}
```

---

### 3.4 析构函数

```cpp
MCPToolManager::~MCPToolManager() {
    shutdown();  // 自动清理
}
```

---

## 4️⃣ 工具管理

### 4.1 refreshTools - 刷新工具列表⭐

#### 函数签名

```cpp
void refreshTools();  // 内部方法
```

#### 实现代码

```cpp
void MCPToolManager::refreshTools() {

    // 1️⃣ 检查客户端状态
    if (!mcp_client_ || !mcp_client_->isConnected()) {
        LOG_ERROR("MCP client not connected, cannot refresh tools");
        return;
    }

    // ========================================================================
    // 阶段1: 从服务器获取工具列表
    // ========================================================================

    // 2️⃣ 调用客户端的 listTools()
    std::vector<MCPTool> tools = mcp_client_->listTools();

    // ========================================================================
    // 阶段2: 更新缓存（加锁保证线程安全）
    // ========================================================================

    // 3️⃣ 加锁
    std::lock_guard<std::mutex> lock(tools_mutex_);

    // 4️⃣ 更新列表
    available_tools_ = tools;

    // 5️⃣ 清空并重建映射
    tool_map_.clear();
    for (const auto& tool : tools) {
        tool_map_[tool.name] = tool;
    }

    LOG_INFO("Refreshed " + std::to_string(tools.size()) + " MCP tools");
}
```

**数据结构更新**：

```
available_tools_  ← 完整列表（用于遍历）
tool_map_         ← 名称映射（用于快速查找）
```

---

### 4.2 getAvailableTools - 获取工具列表

```cpp
std::vector<MCPTool> MCPToolManager::getAvailableTools() const {
    std::lock_guard<std::mutex> lock(tools_mutex_);
    return available_tools_;  // 返回拷贝
}
```

**线程安全**：使用互斥锁保护读取。

---

### 4.3 isToolAvailable - 检查工具可用性

```cpp
bool MCPToolManager::isToolAvailable(const std::string& tool_name) const {
    std::lock_guard<std::mutex> lock(tools_mutex_);

    // O(log N) 查找
    return tool_map_.find(tool_name) != tool_map_.end();
}
```

**时间复杂度**：O(log N)（`std::map` 红黑树）

---

## 5️⃣ 工具执行

### 5.1 executeTool - 同步执行工具⭐

#### 函数签名

```cpp
MCPResponse executeTool(const std::string& tool_name, const std::string& arguments);
```

#### 实现代码

```cpp
MCPResponse MCPToolManager::executeTool(const std::string& tool_name, const std::string& arguments) {

    // ========================================================================
    // 阶段1: 检查状态
    // ========================================================================

    // 1️⃣ 检查是否已初始化
    if (!initialized_) {
        MCPResponse error_response;
        error_response.is_error = true;
        error_response.error = "Tool manager not initialized";
        return error_response;
    }

    // ========================================================================
    // 阶段2: 检查工具可用性
    // ========================================================================

    // 2️⃣ 检查工具是否存在
    if (!isToolAvailable(tool_name)) {
        MCPResponse error_response;
        error_response.is_error = true;
        error_response.error = "Tool not available: " + tool_name;
        return error_response;
    }

    // ========================================================================
    // 阶段3: 执行工具
    // ========================================================================

    // 3️⃣ 记录日志
    LOG_INFO("Executing MCP tool: " + tool_name);

    // 4️⃣ 委托给 MCPClient
    return mcp_client_->callTool(tool_name, arguments);
}
```

**使用示例**：

```cpp
MCPToolManager manager(client);
manager.initialize();

std::string args = R"({"expression": "2+3"})";
MCPResponse response = manager.executeTool("calculator", args);

if (!response.is_error) {
    std::cout << "Result: " << response.result << std::endl;
}
```

---

### 5.2 executeToolAsync - 异步执行工具⭐

#### 函数签名

```cpp
void executeToolAsync(const std::string& tool_name,
                     const std::string& arguments,
                     std::function<void(const MCPResponse&)> callback);
```

#### 实现代码

```cpp
void MCPToolManager::executeToolAsync(const std::string& tool_name,
                                     const std::string& arguments,
                                     std::function<void(const MCPResponse&)> callback) {

    // 1️⃣ 检查初始化
    if (!initialized_) {
        MCPResponse error_response;
        error_response.is_error = true;
        error_response.error = "Tool manager not initialized";
        callback(error_response);
        return;
    }

    // 2️⃣ 检查工具可用性
    if (!isToolAvailable(tool_name)) {
        MCPResponse error_response;
        error_response.is_error = true;
        error_response.error = "Tool not available: " + tool_name;
        callback(error_response);
        return;
    }

    // ========================================================================
    // 阶段3: 在独立线程中执行
    // ========================================================================

    // 3️⃣ 创建线程执行工具调用
    std::thread([this, tool_name, arguments, callback]() {

        // 3.1 同步调用（在线程中）
        MCPResponse response = mcp_client_->callTool(tool_name, arguments);

        // 3.2 调用回调
        callback(response);

    }).detach();  // 分离线程
}
```

**使用示例**：

```cpp
manager.executeToolAsync("long_task", args, [](const MCPResponse& response) {
    if (!response.is_error) {
        std::cout << "Async result: " << response.result << std::endl;
    }
});

// 主线程继续执行，不阻塞
std::cout << "Tool is running in background..." << std::endl;
```

---

## 6️⃣ 工具验证

### 6.1 validateToolArguments - 参数验证⭐核心功能

#### 函数签名

```cpp
bool validateToolArguments(const std::string& tool_name, const std::string& arguments) const;
```

#### 功能说明

**作用**：根据工具的 JSON Schema 验证参数是否合法。

**验证内容**：

1. **必需字段**：检查 `required` 字段是否存在
2. **字段类型**：检查类型是否匹配（string/integer/number/boolean/array/object）

#### 实现代码（详细注释版）

```cpp
bool MCPToolManager::validateToolArguments(const std::string& tool_name, const std::string& arguments) const {

    std::lock_guard<std::mutex> lock(tools_mutex_);

    // ========================================================================
    // 阶段1: 查找工具
    // ========================================================================

    // 1️⃣ 查找工具
    auto it = tool_map_.find(tool_name);
    if (it == tool_map_.end()) {
        return false;  // 工具不存在
    }

    const MCPTool& tool = it->second;

    try {
        // ====================================================================
        // 阶段2: 解析 Schema
        // ====================================================================

        // 2️⃣ 解析工具的 input_schema
        Json::Value schema;
        Json::Reader reader;

        if (!reader.parse(tool.input_schema, schema)) {
            LOG_WARN("Failed to parse tool schema for: " + tool_name);
            return false;
        }

        // ====================================================================
        // 阶段3: 解析参数
        // ====================================================================

        // 3️⃣ 解析提供的参数
        Json::Value args;
        if (!reader.parse(arguments, args)) {
            LOG_WARN("Invalid JSON arguments for tool: " + tool_name);
            return false;
        }

        // ====================================================================
        // 阶段4: 验证必需字段
        // ====================================================================

        // 4️⃣ 检查必需字段
        if (schema.isMember("required")) {
            const Json::Value& required = schema["required"];

            // 4.1 遍历必需字段
            for (const auto& field : required) {
                std::string field_name = field.asString();

                // 4.2 检查是否存在
                if (!args.isMember(field_name)) {
                    LOG_WARN("Missing required field '" + field_name +
                           "' for tool: " + tool_name);
                    return false;
                }
            }
        }

        // ====================================================================
        // 阶段5: 验证字段类型
        // ====================================================================

        // 5️⃣ 检查字段类型
        if (schema.isMember("properties")) {
            const Json::Value& properties = schema["properties"];

            // 5.1 遍历每个属性
            for (const auto& prop_name : properties.getMemberNames()) {

                // 5.2 检查参数中是否有该属性
                if (args.isMember(prop_name)) {
                    const Json::Value& prop_schema = properties[prop_name];
                    const Json::Value& prop_value = args[prop_name];

                    // 5.3 检查类型
                    if (prop_schema.isMember("type")) {
                        std::string expected_type = prop_schema["type"].asString();
                        std::string actual_type;

                        // 5.4 推断实际类型
                        if (prop_value.isString()) {
                            actual_type = "string";
                        } else if (prop_value.isInt() || prop_value.isUInt()) {
                            actual_type = "integer";
                        } else if (prop_value.isDouble()) {
                            actual_type = "number";
                        } else if (prop_value.isBool()) {
                            actual_type = "boolean";
                        } else if (prop_value.isArray()) {
                            actual_type = "array";
                        } else if (prop_value.isObject()) {
                            actual_type = "object";
                        }

                        // 5.5 比较类型
                        if (actual_type != expected_type) {
                            LOG_WARN("Type mismatch for field '" + prop_name +
                                   "' in tool " + tool_name +
                                   ": expected " + expected_type +
                                   ", got " + actual_type);
                            return false;
                        }
                    }
                }
            }
        }

        return true;

    } catch (const std::exception& e) {
        LOG_ERROR("Error validating tool arguments for " + tool_name + ": " + e.what());
        return false;
    }
}
```

#### 验证示例

**工具 Schema**：

```json
{
  "type": "object",
  "properties": {
    "expression": { "type": "string" },
    "precision": { "type": "integer" }
  },
  "required": ["expression"]
}
```

**有效参数**：

```json
{ "expression": "2+3", "precision": 2 }
```

✅ 验证通过

**无效参数（缺少必需字段）**：

```json
{ "precision": 2 }
```

❌ 缺少 `expression`

**无效参数（类型错误）**：

```json
{ "expression": 123 }
```

❌ `expression` 应为 string，实际为 integer

---

## 7️⃣ 通知处理

### 7.1 processNotification - 处理通知⭐

#### 函数签名

```cpp
void processNotification(const std::string& plugin_name, const std::string& notification);
```

#### 功能说明

**作用**：处理来自 MCP Server 的通知，自动刷新工具列表。

**通知类型**：

- `tools_changed` - 工具列表已变更
- `tools_updated` - 工具已更新

#### 实现代码

```cpp
void MCPToolManager::processNotification(const std::string& plugin_name, const std::string& notification) {

    // 1️⃣ 记录日志
    LOG_INFO("Received notification from plugin " + plugin_name + ": " + notification);

    // ========================================================================
    // 阶段2: 检查是否需要刷新工具列表
    // ========================================================================

    // 2️⃣ 检查通知内容
    if (notification.find("tools_changed") != std::string::npos ||
        notification.find("tools_updated") != std::string::npos) {

        // 2.1 自动刷新工具列表
        refreshTools();
    }
}
```

#### 使用场景

**场景1：MCP Server 动态加载插件**

```
MCP Server 加载新插件
    ↓
发送通知: "tools_changed"
    ↓
MCPToolManager 接收通知
    ↓
自动调用 refreshTools()
    ↓
应用层无需手动刷新
```

**场景2：MCP Server 热更新工具**

```
MCP Server 更新工具定义
    ↓
发送通知: "tools_updated"
    ↓
自动刷新缓存
```

---

## 8️⃣ 完整示例

### 8.1 基础使用示例

```cpp
#include "agent_rpc/mcp/mcp_client.h"
#include <iostream>

int main() {
    // ========================================================================
    // 1. 创建并连接 MCPClient
    // ========================================================================

    auto client = std::make_shared<MCPClient>();

    if (!client->connect("/path/to/mcp_server")) {
        std::cerr << "Failed to connect" << std::endl;
        return 1;
    }

    // ========================================================================
    // 2. 创建 MCPToolManager
    // ========================================================================

    MCPToolManager manager(client);

    if (!manager.initialize()) {
        std::cerr << "Failed to initialize tool manager" << std::endl;
        return 1;
    }

    // ========================================================================
    // 3. 列出可用工具
    // ========================================================================

    auto tools = manager.getAvailableTools();

    std::cout << "Available tools (" << tools.size() << "):" << std::endl;
    for (const auto& tool : tools) {
        std::cout << "- " << tool.name << ": " << tool.description << std::endl;
    }

    // ========================================================================
    // 4. 检查工具可用性
    // ========================================================================

    if (manager.isToolAvailable("calculator")) {
        std::cout << "\nCalculator tool is available!" << std::endl;
    }

    // ========================================================================
    // 5. 执行工具（同步）
    // ========================================================================

    std::string args = R"({"expression": "10 * 5 + 3"})";

    MCPResponse response = manager.executeTool("calculator", args);

    if (!response.is_error) {
        std::cout << "Result: " << response.result << std::endl;
    } else {
        std::cerr << "Error: " << response.error << std::endl;
    }

    // ========================================================================
    // 6. 清理
    // ========================================================================

    manager.shutdown();
    client->disconnect();

    return 0;
}
```

**输出**：

```
Available tools (3):
- calculator: 执行数学表达式计算
- weather: 查询天气信息
- search: 搜索网络内容

Calculator tool is available!
Result: {"content":[{"type":"text","text":"53"}]}
```

---

### 8.2 参数验证示例

```cpp
int main() {
    MCPClient client;
    client.connect("/path/to/server");

    MCPToolManager manager(std::make_shared<MCPClient>(std::move(client)));
    manager.initialize();

    // ========================================================================
    // 1. 有效参数
    // ========================================================================

    std::string valid_args = R"({"expression": "2+3"})";

    if (manager.validateToolArguments("calculator", valid_args)) {
        std::cout << "✅ Valid arguments" << std::endl;

        auto response = manager.executeTool("calculator", valid_args);
        // 执行成功
    }

    // ========================================================================
    // 2. 无效参数（缺少必需字段）
    // ========================================================================

    std::string invalid_args = R"({})";

    if (!manager.validateToolArguments("calculator", invalid_args)) {
        std::cerr << "❌ Invalid arguments: missing required field 'expression'" << std::endl;
        // 不执行，避免错误
    }

    // ========================================================================
    // 3. 无效参数（类型错误）
    // ========================================================================

    std::string wrong_type = R"({"expression": 123})";

    if (!manager.validateToolArguments("calculator", wrong_type)) {
        std::cerr << "❌ Invalid arguments: type mismatch" << std::endl;
    }

    manager.shutdown();
    return 0;
}
```

---

### 8.3 异步执行示例

```cpp
#include <chrono>
#include <thread>

int main() {
    auto client = std::make_shared<MCPClient>();
    client->connect("/path/to/server");

    MCPToolManager manager(client);
    manager.initialize();

    // ========================================================================
    // 异步执行多个工具
    // ========================================================================

    std::atomic<int> completed{0};

    // 任务1：计算器
    manager.executeToolAsync("calculator", R"({"expression": "100*100"})",
        [&](const MCPResponse& response) {
            std::cout << "[Task 1] Calculator result: " << response.result << std::endl;
            completed++;
        });

    // 任务2：天气查询
    manager.executeToolAsync("weather", R"({"city": "Beijing"})",
        [&](const MCPResponse& response) {
            std::cout << "[Task 2] Weather result: " << response.result << std::endl;
            completed++;
        });

    // 任务3：搜索
    manager.executeToolAsync("search", R"({"query": "C++ tutorial"})",
        [&](const MCPResponse& response) {
            std::cout << "[Task 3] Search result: " << response.result << std::endl;
            completed++;
        });

    std::cout << "All tasks started, waiting for completion..." << std::endl;

    // 等待所有任务完成
    while (completed < 3) {
        std::this_thread::sleep_for(std::chrono::milliseconds(100));
    }

    std::cout << "All tasks completed!" << std::endl;

    manager.shutdown();
    client->disconnect();

    return 0;
}
```

**输出**：

```
All tasks started, waiting for completion...
[Task 1] Calculator result: {"content":[{"type":"text","text":"10000"}]}
[Task 2] Weather result: {"content":[{"type":"text","text":"晴天，25°C"}]}
[Task 3] Search result: {"content":[...]}
All tasks completed!
```

---

### 8.4 通知处理示例

```cpp
int main() {
    auto client = std::make_shared<MCPClient>();

    // ========================================================================
    // 1. 设置通知回调（连接前）
    // ========================================================================

    client->setNotificationCallback([](const std::string& plugin, const std::string& msg) {
        std::cout << "[Notification] " << plugin << ": " << msg << std::endl;
    });

    client->connect("/path/to/server");

    // ========================================================================
    // 2. 创建 ToolManager（会自动处理通知）
    // ========================================================================

    MCPToolManager manager(client);

    // 设置通知转发（让 ToolManager 处理）
    client->setNotificationCallback([&](const std::string& plugin, const std::string& msg) {
        manager.processNotification(plugin, msg);
    });

    manager.initialize();

    std::cout << "Initial tools: " << manager.getAvailableTools().size() << std::endl;

    // ========================================================================
    // 3. 等待通知（模拟服务器动态加载插件）
    // ========================================================================

    std::this_thread::sleep_for(std::chrono::seconds(5));

    // 服务器发送通知: "tools_changed"
    // MCPToolManager 自动刷新工具列表

    std::cout << "After notification: " << manager.getAvailableTools().size() << std::endl;

    manager.shutdown();
    client->disconnect();

    return 0;
}
```

---

## 9️⃣ 最佳实践

### 9.1 错误处理封装

```cpp
class SafeToolManager {
private:
    MCPToolManager& manager_;

public:
    SafeToolManager(MCPToolManager& manager) : manager_(manager) {}

    MCPResponse safeExecute(const std::string& tool_name, const std::string& arguments) {
        // 1. 检查初始化
        // 2. 验证参数
        // 3. 执行工具
        // 4. 捕获异常

        MCPResponse error_response;
        error_response.is_error = true;

        try {
            // Step 1: 验证参数
            if (!manager_.validateToolArguments(tool_name, arguments)) {
                error_response.error = "Invalid arguments";
                return error_response;
            }

            // Step 2: 检查工具可用性
            if (!manager_.isToolAvailable(tool_name)) {
                error_response.error = "Tool not available: " + tool_name;
                return error_response;
            }

            // Step 3: 执行
            return manager_.executeTool(tool_name, arguments);

        } catch (const std::exception& e) {
            error_response.error = "Exception: " + std::string(e.what());
            return error_response;
        }
    }
};
```

---

### 9.2 工具缓存刷新策略

```cpp
class SmartToolManager {
private:
    MCPToolManager& manager_;
    std::chrono::steady_clock::time_point last_refresh_;
    std::chrono::seconds refresh_interval_{300};  // 5分钟

public:
    void autoRefresh() {
        auto now = std::chrono::steady_clock::now();
        auto elapsed = std::chrono::duration_cast<std::chrono::seconds>(now - last_refresh_);

        if (elapsed >= refresh_interval_) {
            manager_.refreshTools();
            last_refresh_ = now;
        }
    }

    MCPResponse executeTool(const std::string& tool_name, const std::string& arguments) {
        // 执行前自动检查刷新
        autoRefresh();

        return manager_.executeTool(tool_name, arguments);
    }
};
```

---

### 9.3 批量工具执行

```cpp
struct ToolTask {
    std::string tool_name;
    std::string arguments;
};

std::vector<MCPResponse> executeBatch(MCPToolManager& manager,
                                       const std::vector<ToolTask>& tasks) {
    std::vector<MCPResponse> responses;
    std::mutex responses_mutex;
    std::atomic<int> completed{0};

    // 异步执行所有任务
    for (const auto& task : tasks) {
        manager.executeToolAsync(task.tool_name, task.arguments,
            [&](const MCPResponse& response) {
                std::lock_guard<std::mutex> lock(responses_mutex);
                responses.push_back(response);
                completed++;
            });
    }

    // 等待所有任务完成
    while (completed < static_cast<int>(tasks.size())) {
        std::this_thread::sleep_for(std::chrono::milliseconds(10));
    }

    return responses;
}

// 使用
std::vector<ToolTask> tasks = {
    {"calculator", R"({"expression": "2+3"})"},
    {"weather", R"({"city": "Beijing"})"},
    {"search", R"({"query": "AI news"})"}
};

auto results = executeBatch(manager, tasks);
```

---

### 9.4 工具重试机制

```cpp
MCPResponse executeWithRetry(MCPToolManager& manager,
                              const std::string& tool_name,
                              const std::string& arguments,
                              int max_retries = 3) {
    MCPResponse response;

    for (int attempt = 0; attempt < max_retries; ++attempt) {
        response = manager.executeTool(tool_name, arguments);

        if (!response.is_error) {
            return response;  // 成功
        }

        LOG_WARN("Tool execution failed, attempt " + std::to_string(attempt + 1) +
                "/" + std::to_string(max_retries));

        // 指数退避
        std::this_thread::sleep_for(std::chrono::milliseconds(100 * (1 << attempt)));
    }

    return response;  // 返回最后一次的失败
}
```

---

## 📝 总结

**MCPToolManager 核心要点**：

1. **高层封装**：
   - 在 MCPClient 之上提供工具管理功能
   - 自动缓存工具列表
   - JSON Schema 参数验证

2. **依赖注入**：
   - 接受 `IMCPClient` 接口
   - 便于测试和解耦

3. **线程安全**：
   - 使用 `std::mutex` 保护共享数据
   - `atomic<bool>` 标志位

4. **核心功能**：
   - `initialize()` - 初始化并缓存工具
   - `getAvailableTools()` - 获取工具列表
   - `isToolAvailable()` - 检查工具存在
   - `executeTool()` - 同步执行
   - `executeToolAsync()` - 异步执行
   - `validateToolArguments()` - JSON Schema 验证
   - `processNotification()` - 自动刷新

5. **设计模式**：
   - 依赖注入
   - 缓存模式
   - 观察者模式

**架构总结**：

```
Application
    ↓
MCPToolManager (工具管理层)
    ├─ 工具缓存 (available_tools_)
    ├─ 工具映射 (tool_map_)
    ├─ 参数验证 (JSON Schema)
    └─ 异步执行 (std::thread)
    ↓
MCPClient (通信层)
    ↓
MCP Server
```

**下一步**：学习 MCPServiceIntegrator（最高层集成器）！
