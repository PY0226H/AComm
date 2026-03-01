# MCPServiceIntegrator 服务集成器详解

**前置模块**:

- [MCPClient](./14_MCPClient_Part1_Architecture_and_Connection.md)
- [MCPToolManager](./16_MCPToolManager_explanation.md)

**文件路径**:

- 头文件：`mcp/include/agent_rpc/mcp/mcp_client.h` (230-260行)
- 实现：`mcp/src/mcp_tool_manager.cpp` (216-333行)

**模块类型**: 客户端核心 - 最高层集成器  
**讲解日期**: 2026-02-03

---

## 📋 目录

1. [模块概述](#1️⃣-模块概述)
2. [类设计](#2️⃣-类设计)
3. [初始化流程](#3️⃣-初始化流程)
4. [服务管理](#4️⃣-服务管理)
5. [配置管理](#5️⃣-配置管理)
6. [完整示例](#6️⃣-完整示例)
7. [最佳实践](#7️⃣-最佳实践)

---

## 1️⃣ 模块概述

### 1.1 MCPServiceIntegrator 是什么？

`MCPServiceIntegrator` 是 **MCP 服务集成器**，提供**最高层**的一站式 MCP 服务接入能力。

**核心职责**：

- 自动创建和管理 `MCPClient` + `MCPToolManager`
- 一次调用完成所有初始化
- 自动配置通知转发
- 提供统一的服务查询接口

---

### 1.2 为什么需要 MCPServiceIntegrator？

**没有集成器时**（手动管理）：

```cpp
// 1. 创建并连接 MCPClient
auto client = std::make_shared<MCPClient>();
client->connect("/path/to/server");

// 2. 设置通知回调
client->setNotificationCallback([](auto& plugin, auto& msg) {
    // 手动处理通知
});

// 3. 创建 MCPToolManager
auto manager = std::make_shared<MCPToolManager>(client);
manager->initialize();

// 4. 手动转发通知给 ToolManager
client->setNotificationCallback([&manager](auto& plugin, auto& msg) {
    manager->processNotification(plugin, msg);
});

// 使用 manager...

// 5. 清理（注意顺序！）
manager->shutdown();
client->disconnect();
```

**使用集成器**（一站式）：

```cpp
// 1️⃣ 一步初始化
MCPServiceIntegrator integrator;
integrator.initialize("/path/to/server");

// 2️⃣ 获取工具管理器
auto manager = integrator.getToolManager();

// 使用 manager...

// 3️⃣ 一步清理
integrator.shutdown();
```

**对比总结**：

| 方式       | 代码行数 | 复杂度 | 出错风险         |
| ---------- | -------- | ------ | ---------------- |
| 手动管理   | ~15行    | 高     | 高（顺序、回调） |
| 使用集成器 | ~3行     | 低     | 低               |

---

### 1.3 架构定位

```mermaid
graph TB
    App[Application<br/>应用层]
    Integrator[MCPServiceIntegrator<br/>一站式集成]
    ToolMgr[MCPToolManager<br/>工具管理]
    Client[MCPClient<br/>通信层]
    Server[MCP Server]

    App -->|initialize| Integrator
    App -->|getToolManager| Integrator

    Integrator -->|创建并管理| ToolMgr
    Integrator -->|创建并管理| Client
    Integrator -.->|通知转发| ToolMgr

    ToolMgr --> Client
    Client <--> Server

    style Integrator fill:#f96,stroke:#333,stroke-width:4px
    style ToolMgr fill:#9cf
    style Client fill:#9f9
```

---

## 2️⃣ 类设计

### 2.1 类定义

```cpp
class MCPServiceIntegrator {
public:
    // 构造/析构
    MCPServiceIntegrator();
    ~MCPServiceIntegrator();

    // 初始化
    bool initialize(const std::string& mcp_server_path,
                   const std::vector<std::string>& mcp_args = {});
    void shutdown();

    // 服务管理
    bool isServiceAvailable() const;
    std::vector<std::string> getAvailableServices() const;

    // 工具服务
    std::shared_ptr<MCPToolManager> getToolManager() const;

    // 配置管理
    void setMCPServerPath(const std::string& path);
    void setMCPServerArgs(const std::vector<std::string>& args);
    void setLogLevel(common::LogLevel level);

private:
    std::shared_ptr<MCPClient> mcp_client_;           // MCP 客户端
    std::shared_ptr<MCPToolManager> tool_manager_;    // 工具管理器
    std::string mcp_server_path_;                     // 服务器路径
    std::vector<std::string> mcp_args_;               // 启动参数
    std::atomic<bool> initialized_{false};            // 初始化标志
    std::shared_ptr<common::Logger> logger_;          // 日志器（未使用）
};
```

---

### 2.2 成员变量说明

| 成员               | 类型                       | 作用                   |
| ------------------ | -------------------------- | ---------------------- |
| `mcp_client_`      | shared_ptr<MCPClient>      | MCP 客户端实例         |
| `tool_manager_`    | shared_ptr<MCPToolManager> | 工具管理器实例         |
| `mcp_server_path_` | string                     | MCP Server 路径        |
| `mcp_args_`        | vector<string>             | 启动参数               |
| `initialized_`     | atomic<bool>               | 是否已初始化           |
| `logger_`          | shared_ptr<Logger>         | 日志器（保留但未使用） |

---

### 2.3 设计模式

**1. 门面模式 (Facade Pattern)**：

```
MCPServiceIntegrator 隐藏了 MCPClient + MCPToolManager 的复杂性
应用层只需要与 Integrator 交互
```

**2. 工厂模式**：

```cpp
// initialize() 内部创建所有需要的对象
mcp_client_ = std::make_shared<MCPClient>();
tool_manager_ = std::make_shared<MCPToolManager>(mcp_client_);
```

**3. 管理器模式**：

```
统一管理多个组件的生命周期（创建→初始化→使用→清理）
```

---

## 3️⃣ 初始化流程

### 3.1 构造函数

```cpp
MCPServiceIntegrator::MCPServiceIntegrator() {
    // Logger 使用全局宏，不需要实例化
}
```

**简单初始化**：仅声明，不做任何操作。

---

### 3.2 initialize - 一站式初始化⭐⭐⭐

#### 函数签名

```cpp
bool initialize(const std::string& mcp_server_path,
               const std::vector<std::string>& mcp_args = {});
```

#### 实现代码（详细注释版）

```cpp
bool MCPServiceIntegrator::initialize(const std::string& mcp_server_path,
                                     const std::vector<std::string>& mcp_args) {

    // ========================================================================
    // 阶段1: 检查状态
    // ========================================================================

    // 1️⃣ 检查是否已初始化
    if (initialized_) {
        LOG_WARN("MCP service integrator already initialized");
        return true;
    }

    // 2️⃣ 保存配置
    mcp_server_path_ = mcp_server_path;
    mcp_args_ = mcp_args;

    // ========================================================================
    // 阶段2: 创建 MCPClient
    // ========================================================================

    // 3️⃣ 创建 MCP 客户端
    mcp_client_ = std::make_shared<MCPClient>();

    // ========================================================================
    // 阶段3: 设置通知回调（提前设置，连接前）
    // ========================================================================

    // 4️⃣ 设置通知回调（Lambda 捕获 this）
    //    - 重要：在连接前设置，确保不丢失通知
    mcp_client_->setNotificationCallback([this](const std::string& plugin_name,
                                                 const std::string& notification) {
        // 4.1 检查工具管理器是否已创建
        if (tool_manager_) {
            // 4.2 转发通知给工具管理器
            tool_manager_->processNotification(plugin_name, notification);
        }
    });

    // ========================================================================
    // 阶段4: 连接 MCP 服务器
    // ========================================================================

    // 5️⃣ 连接到 MCP 服务器
    if (!mcp_client_->connect(mcp_server_path_, mcp_args_)) {
        LOG_ERROR("Failed to connect to MCP server: " + mcp_server_path_);
        return false;
    }

    // ========================================================================
    // 阶段5: 创建并初始化 MCPToolManager
    // ========================================================================

    // 6️⃣ 创建工具管理器（依赖注入 MCPClient）
    tool_manager_ = std::make_shared<MCPToolManager>(mcp_client_);

    // 7️⃣ 初始化工具管理器
    //    - 内部会调用 listTools() 获取工具列表
    if (!tool_manager_->initialize()) {
        LOG_ERROR("Failed to initialize MCP tool manager");

        // 7.1 失败时清理客户端
        mcp_client_->disconnect();
        return false;
    }

    // ========================================================================
    // 阶段6: 完成
    // ========================================================================

    // 8️⃣ 标记已初始化
    initialized_ = true;

    LOG_INFO("MCP service integrator initialized successfully");
    return true;
}
```

#### initialize 流程图

```mermaid
flowchart TD
    Start[initialize] --> CheckInit{已初始化?}
    CheckInit -->|是| ReturnTrue[return true]

    CheckInit -->|否| SaveConfig[保存配置<br/>mcp_server_path_<br/>mcp_args_]

    SaveConfig --> CreateClient[创建 MCPClient<br/>mcp_client_ = make_shared]

    CreateClient --> SetCallback[设置通知回调<br/>转发给 tool_manager_]

    SetCallback --> Connect[连接服务器<br/>mcp_client_->connect]

    Connect --> CheckConnect{连接成功?}
    CheckConnect -->|否| Error1[LOG_ERROR<br/>return false]

    CheckConnect -->|是| CreateMgr[创建 MCPToolManager<br/>tool_manager_ = make_shared]

    CreateMgr --> InitMgr[初始化工具管理器<br/>tool_manager_->initialize]

    InitMgr --> CheckMgr{初始化成功?}
    CheckMgr -->|否| Cleanup[mcp_client_->disconnect<br/>LOG_ERROR<br/>return false]

    CheckMgr -->|是| SetFlag[initialized_ = true<br/>LOG_INFO]

    SetFlag --> ReturnTrue

    Error1 --> End[结束]
    Cleanup --> End
    ReturnTrue --> End

    style CreateClient fill:#f96
    style SetCallback fill:#9f9
    style CreateMgr fill:#9cf
```

#### 关键点解析

**1. 通知回调的提前设置**：

```cpp
// ❌ 错误：连接后设置（可能丢失早期通知）
mcp_client_->connect(...);
mcp_client_->setNotificationCallback(...);

// ✅ 正确：连接前设置
mcp_client_->setNotificationCallback(...);
mcp_client_->connect(...);
```

**2. Lambda 捕获 this**：

```cpp
[this](const std::string& plugin_name, const std::string& notification) {
    if (tool_manager_) {  // 使用 this->tool_manager_
        tool_manager_->processNotification(plugin_name, notification);
    }
}
```

- Lambda 捕获 `this` 指针
- 可以访问成员变量 `tool_manager_`

**3. 错误处理**：

```cpp
if (!tool_manager_->initialize()) {
    // 失败时必须清理已连接的客户端
    mcp_client_->disconnect();
    return false;
}
```

---

### 3.3 shutdown - 清理资源

```cpp
void MCPServiceIntegrator::shutdown() {

    // 1️⃣ 检查是否已初始化
    if (!initialized_) {
        return;
    }

    // ========================================================================
    // 阶段2: 清理工具管理器
    // ========================================================================

    // 2️⃣ 关闭工具管理器
    if (tool_manager_) {
        tool_manager_->shutdown();
        tool_manager_.reset();  // 释放 shared_ptr
    }

    // ========================================================================
    // 阶段3: 清理客户端
    // ========================================================================

    // 3️⃣ 断开并释放客户端
    if (mcp_client_) {
        mcp_client_->disconnect();
        mcp_client_.reset();  // 释放 shared_ptr
    }

    // 4️⃣ 重置标志
    initialized_ = false;

    LOG_INFO("MCP service integrator shutdown");
}
```

**清理顺序**：

```
1. 先关闭 tool_manager_（高层）
2. 再断开 mcp_client_（底层）
3. 最后重置 initialized_ 标志
```

**为什么这个顺序？**

- `MCPToolManager` 依赖 `MCPClient`
- 必须先清理依赖方，再清理被依赖方

---

### 3.4 析构函数

```cpp
MCPServiceIntegrator::~MCPServiceIntegrator() {
    shutdown();  // 自动清理
}
```

**RAII 原则**：析构函数自动调用 `shutdown()`，确保资源释放。

---

## 4️⃣ 服务管理

### 4.1 isServiceAvailable - 检查服务可用性

```cpp
bool MCPServiceIntegrator::isServiceAvailable() const {
    // 三个条件：
    // 1. 已初始化
    // 2. 客户端存在
    // 3. 客户端已连接
    return initialized_ && mcp_client_ && mcp_client_->isConnected();
}
```

**使用场景**：

```cpp
if (integrator.isServiceAvailable()) {
    // 执行工具调用
} else {
    // 重新初始化或报错
}
```

---

### 4.2 getAvailableServices - 获取所有服务⭐

#### 函数签名

```cpp
std::vector<std::string> getAvailableServices() const;
```

#### 实现代码

```cpp
std::vector<std::string> MCPServiceIntegrator::getAvailableServices() const {

    std::vector<std::string> services;

    // 1️⃣ 检查服务可用性
    if (!isServiceAvailable()) {
        return services;  // 返回空列表
    }

    // ========================================================================
    // 阶段2: 获取工具服务
    // ========================================================================

    // 2️⃣ 获取所有工具
    if (tool_manager_) {
        auto tools = tool_manager_->getAvailableTools();

        // 2.1 添加到服务列表（前缀 "tool:"）
        for (const auto& tool : tools) {
            services.push_back("tool:" + tool.name);
        }
    }

    // ========================================================================
    // 阶段3: 获取提示服务
    // ========================================================================

    // 3️⃣ 获取所有提示
    if (mcp_client_) {
        auto prompts = mcp_client_->listPrompts();

        // 3.1 添加到服务列表（前缀 "prompt:"）
        for (const auto& prompt : prompts) {
            services.push_back("prompt:" + prompt.name);
        }

        // ====================================================================
        // 阶段4: 获取资源服务
        // ====================================================================

        // 4️⃣ 获取所有资源
        auto resources = mcp_client_->listResources();

        // 4.1 添加到服务列表（前缀 "resource:"）
        for (const auto& resource : resources) {
            services.push_back("resource:" + resource.name);
        }
    }

    return services;
}
```

#### 服务分类

**返回格式**：使用前缀区分不同类型的服务

| 前缀        | 类型 | 示例                    |
| ----------- | ---- | ----------------------- |
| `tool:`     | 工具 | `tool:calculator`       |
| `prompt:`   | 提示 | `prompt:summarize`      |
| `resource:` | 资源 | `resource:doc://readme` |

#### 使用示例

```cpp
auto services = integrator.getAvailableServices();

for (const auto& service : services) {
    std::cout << "- " << service << std::endl;
}

// 输出：
// - tool:calculator
// - tool:weather
// - prompt:summarize
// - resource:doc://readme.md
```

---

### 4.3 getToolManager - 获取工具管理器

```cpp
std::shared_ptr<MCPToolManager> MCPServiceIntegrator::getToolManager() const {
    return tool_manager_;
}
```

**使用场景**：

```cpp
auto integrator = std::make_shared<MCPServiceIntegrator>();
integrator->initialize("/path/to/server");

// 获取工具管理器
auto manager = integrator->getToolManager();

// 执行工具
manager->executeTool("calculator", R"({"expression": "2+3"})");
```

---

## 5️⃣ 配置管理

### 5.1 setMCPServerPath - 设置服务器路径

```cpp
void MCPServiceIntegrator::setMCPServerPath(const std::string& path) {
    mcp_server_path_ = path;
}
```

**使用场景**：连接前配置

```cpp
integrator.setMCPServerPath("/usr/local/bin/mcp_server");
integrator.setMCPServerArgs({"--log-level", "debug"});
integrator.initialize(mcp_server_path_, mcp_args_);  // 使用已配置的参数
```

---

### 5.2 setMCPServerArgs - 设置启动参数

```cpp
void MCPServiceIntegrator::setMCPServerArgs(const std::vector<std::string>& args) {
    mcp_args_ = args;
}
```

---

### 5.3 setLogLevel - 设置日志级别

```cpp
void MCPServiceIntegrator::setLogLevel(common::LogLevel level) {
    // 使用全局日志系统，不需要单独设置
    (void)level;  // 避免未使用参数警告
}
```

**注意**：当前实现使用全局日志，此函数为空操作。

---

## 6️⃣ 完整示例

### 6.1 基础使用示例

```cpp
#include "agent_rpc/mcp/mcp_client.h"
#include <iostream>

int main() {
    // ========================================================================
    // 1. 创建集成器
    // ========================================================================

    MCPServiceIntegrator integrator;

    // ========================================================================
    // 2. 一步初始化
    // ========================================================================

    if (!integrator.initialize("/path/to/mcp_server", {"--log-level", "info"})) {
        std::cerr << "Failed to initialize" << std::endl;
        return 1;
    }

    std::cout << "Service initialized successfully!" << std::endl;

    // ========================================================================
    // 3. 检查服务状态
    // ========================================================================

    if (integrator.isServiceAvailable()) {
        std::cout << "Service is available" << std::endl;
    }

    // ========================================================================
    // 4. 列出所有服务
    // ========================================================================

    auto services = integrator.getAvailableServices();

    std::cout << "\nAvailable services (" << services.size() << "):" << std::endl;
    for (const auto& service : services) {
        std::cout << "- " << service << std::endl;
    }

    // ========================================================================
    // 5. 获取工具管理器并执行工具
    // ========================================================================

    auto manager = integrator.getToolManager();

    if (manager) {
        std::string args = R"({"expression": "10 * 5 + 3"})";
        auto response = manager->executeTool("calculator", args);

        if (!response.is_error) {
            std::cout << "\nCalculator result: " << response.result << std::endl;
        }
    }

    // ========================================================================
    // 6. 清理（自动或手动）
    // ========================================================================

    integrator.shutdown();
    // 或者依赖析构函数自动清理

    return 0;
}
```

**输出**：

```
Service initialized successfully!
Service is available

Available services (5):
- tool:calculator
- tool:weather
- tool:search
- prompt:summarize
- resource:doc://readme.md

Calculator result: {"content":[{"type":"text","text":"53"}]}
```

---

### 6.2 RAII 自动管理示例

```cpp
void processWithMCP() {
    // ========================================================================
    // 使用 RAII（Resource Acquisition Is Initialization）
    // ========================================================================

    MCPServiceIntegrator integrator;
    integrator.initialize("/path/to/server");

    auto manager = integrator.getToolManager();

    // 执行工具
    manager->executeTool("calculator", R"({"expression": "2+3"})");

    // 函数结束时，integrator 析构函数自动调用 shutdown()
    // 无需手动清理
}

int main() {
    processWithMCP();

    // 此时所有资源已自动释放
    std::cout << "All resources cleaned up automatically" << std::endl;

    return 0;
}
```

---

### 6.3 错误处理示例

```cpp
int main() {
    MCPServiceIntegrator integrator;

    // ========================================================================
    // 1. 初始化失败处理
    // ========================================================================

    if (!integrator.initialize("/invalid/path/to/server")) {
        std::cerr << "Failed to initialize MCP service" << std::endl;

        // 尝试备用服务器
        if (!integrator.initialize("/backup/path/to/server")) {
            std::cerr << "All servers failed" << std::endl;
            return 1;
        }
    }

    // ========================================================================
    // 2. 服务可用性检查
    // ========================================================================

    if (!integrator.isServiceAvailable()) {
        std::cerr << "Service not available" << std::endl;
        return 1;
    }

    // ========================================================================
    // 3. 工具执行错误处理
    // ========================================================================

    auto manager = integrator.getToolManager();

    if (!manager) {
        std::cerr << "Tool manager not available" << std::endl;
        return 1;
    }

    // 验证参数
    std::string args = R"({"expression": "2+3"})";

    if (!manager->validateToolArguments("calculator", args)) {
        std::cerr << "Invalid arguments" << std::endl;
        return 1;
    }

    // 执行工具
    auto response = manager->executeTool("calculator", args);

    if (response.is_error) {
        std::cerr << "Tool execution error: " << response.error << std::endl;
        return 1;
    }

    std::cout << "Success: " << response.result << std::endl;

    return 0;
}
```

---

### 6.4 多服务协同示例

```cpp
int main() {
    MCPServiceIntegrator integrator;
    integrator.initialize("/path/to/server");

    // ========================================================================
    // 1. 查询所有服务
    // ========================================================================

    auto services = integrator.getAvailableServices();

    std::cout << "Total services: " << services.size() << std::endl;

    // ========================================================================
    // 2. 按类型分组
    // ========================================================================

    std::vector<std::string> tools;
    std::vector<std::string> prompts;
    std::vector<std::string> resources;

    for (const auto& service : services) {
        if (service.substr(0, 5) == "tool:") {
            tools.push_back(service.substr(5));  // 去除 "tool:" 前缀
        } else if (service.substr(0, 7) == "prompt:") {
            prompts.push_back(service.substr(7));
        } else if (service.substr(0, 9) == "resource:") {
            resources.push_back(service.substr(9));
        }
    }

    std::cout << "\nTools (" << tools.size() << "):" << std::endl;
    for (const auto& tool : tools) {
        std::cout << "- " << tool << std::endl;
    }

    std::cout << "\nPrompts (" << prompts.size() << "):" << std::endl;
    for (const auto& prompt : prompts) {
        std::cout << "- " << prompt << std::endl;
    }

    std::cout << "\nResources (" << resources.size() << "):" << std::endl;
    for (const auto& resource : resources) {
        std::cout << "- " << resource << std::endl;
    }

    return 0;
}
```

**输出**：

```
Total services: 7

Tools (3):
- calculator
- weather
- search

Prompts (2):
- summarize
- translate

Resources (2):
- doc://readme.md
- file://config.json
```

---

## 7️⃣ 最佳实践

### 7.1 单例模式（全局唯一实例）

```cpp
class MCPServiceSingleton {
public:
    // 获取单例
    static MCPServiceIntegrator& getInstance() {
        static MCPServiceIntegrator instance;
        static bool initialized = false;

        if (!initialized) {
            instance.initialize("/path/to/server");
            initialized = true;
        }

        return instance;
    }

    // 禁用拷贝
    MCPServiceSingleton(const MCPServiceSingleton&) = delete;
    MCPServiceSingleton& operator=(const MCPServiceSingleton&) = delete;

private:
    MCPServiceSingleton() = default;
};

// 使用
auto& integrator = MCPServiceSingleton::getInstance();
auto manager = integrator.getToolManager();
```

---

### 7.2 延迟初始化

```cpp
class LazyMCPService {
private:
    std::unique_ptr<MCPServiceIntegrator> integrator_;
    std::string server_path_;
    std::mutex init_mutex_;

public:
    LazyMCPService(const std::string& server_path)
        : server_path_(server_path) {}

    MCPServiceIntegrator& getIntegrator() {
        std::lock_guard<std::mutex> lock(init_mutex_);

        // 延迟初始化（首次调用时）
        if (!integrator_) {
            integrator_ = std::make_unique<MCPServiceIntegrator>();
            integrator_->initialize(server_path_);
        }

        return *integrator_;
    }
};
```

---

### 7.3 健康检查与自动重连

```cpp
class ResilientMCPService {
private:
    MCPServiceIntegrator integrator_;
    std::string server_path_;
    std::vector<std::string> server_args_;

public:
    ResilientMCPService(const std::string& path, const std::vector<std::string>& args)
        : server_path_(path), server_args_(args) {}

    bool ensureConnected() {
        // 检查服务是否可用
        if (integrator_.isServiceAvailable()) {
            return true;
        }

        // 尝试重连
        LOG_WARN("Service unavailable, attempting reconnect...");

        integrator_.shutdown();

        if (integrator_.initialize(server_path_, server_args_)) {
            LOG_INFO("Reconnected successfully");
            return true;
        }

        LOG_ERROR("Reconnect failed");
        return false;
    }

    MCPResponse safeExecuteTool(const std::string& tool_name, const std::string& args) {
        // 执行前确保连接
        if (!ensureConnected()) {
            MCPResponse error;
            error.is_error = true;
            error.error = "Service unavailable";
            return error;
        }

        auto manager = integrator_.getToolManager();
        return manager->executeTool(tool_name, args);
    }
};
```

---

### 7.4 配置管理封装

```cpp
struct MCPConfig {
    std::string server_path = "/usr/local/bin/mcp_server";
    std::vector<std::string> server_args = {"--log-level", "info"};
    bool auto_reconnect = true;
    int reconnect_max_retries = 3;
    int reconnect_delay_ms = 1000;
};

class ConfigurableMCPService {
private:
    MCPServiceIntegrator integrator_;
    MCPConfig config_;

public:
    ConfigurableMCPService(const MCPConfig& config) : config_(config) {}

    bool initialize() {
        int retries = 0;

        while (retries < config_.reconnect_max_retries) {
            if (integrator_.initialize(config_.server_path, config_.server_args)) {
                return true;
            }

            if (!config_.auto_reconnect) {
                break;
            }

            LOG_WARN("Initialization failed, retry " + std::to_string(retries + 1) +
                    "/" + std::to_string(config_.reconnect_max_retries));

            std::this_thread::sleep_for(std::chrono::milliseconds(config_.reconnect_delay_ms));
            retries++;
        }

        return false;
    }

    MCPServiceIntegrator& getIntegrator() {
        return integrator_;
    }
};

// 使用
MCPConfig config;
config.server_path = "/path/to/server";
config.auto_reconnect = true;
config.reconnect_max_retries = 5;

ConfigurableMCPService service(config);
if (service.initialize()) {
    // 使用服务
}
```

---

### 7.5 服务注册表

```cpp
class MCPServiceRegistry {
private:
    std::map<std::string, std::shared_ptr<MCPServiceIntegrator>> services_;
    std::mutex registry_mutex_;

public:
    // 注册服务
    bool registerService(const std::string& name,
                        const std::string& server_path,
                        const std::vector<std::string>& args = {}) {
        std::lock_guard<std::mutex> lock(registry_mutex_);

        auto integrator = std::make_shared<MCPServiceIntegrator>();

        if (!integrator->initialize(server_path, args)) {
            return false;
        }

        services_[name] = integrator;
        return true;
    }

    // 获取服务
    std::shared_ptr<MCPServiceIntegrator> getService(const std::string& name) {
        std::lock_guard<std::mutex> lock(registry_mutex_);

        auto it = services_.find(name);
        if (it != services_.end()) {
            return it->second;
        }

        return nullptr;
    }

    // 列出所有服务
    std::vector<std::string> listServices() {
        std::lock_guard<std::mutex> lock(registry_mutex_);

        std::vector<std::string> names;
        for (const auto& [name, _] : services_) {
            names.push_back(name);
        }

        return names;
    }

    // 注销服务
    void unregisterService(const std::string& name) {
        std::lock_guard<std::mutex> lock(registry_mutex_);

        auto it = services_.find(name);
        if (it != services_.end()) {
            it->second->shutdown();
            services_.erase(it);
        }
    }
};

// 使用
MCPServiceRegistry registry;

registry.registerService("primary", "/path/to/primary_server");
registry.registerService("backup", "/path/to/backup_server");

auto primary = registry.getService("primary");
auto manager = primary->getToolManager();
```

---

## 📝 总结

**MCPServiceIntegrator 核心要点**：

1. **门面模式**：
   - 隐藏 `MCPClient` + `MCPToolManager` 的复杂性
   - 提供简单的一站式初始化

2. **自动化管理**：
   - 自动创建组件
   - 自动配置通知转发
   - 自动生命周期管理（RAII）

3. **核心功能**：
   - `initialize()` - 一步完成所有初始化
   - `shutdown()` - 正确顺序清理资源
   - `isServiceAvailable()` - 服务健康检查
   - `getAvailableServices()` - 统一服务查询
   - `getToolManager()` - 获取工具管理器

4. **关键实现细节**：
   - 通知回调在连接**前**设置
   - Lambda 捕获 `this` 访问成员
   - 清理顺序：ToolManager → Client
   - RAII 自动清理

5. **适用场景**：
   - 简单应用（快速接入 MCP）
   - 需要自动管理的场景
   - 不想处理底层细节

**架构总结**：

```
MCPServiceIntegrator (一站式集成)
    ↓
  [自动创建]
    ├─ MCPClient (通信层)
    └─ MCPToolManager (工具管理层)
    ↓
  [自动配置]
    └─ 通知转发: Client → ToolManager
    ↓
  [统一接口]
    ├─ initialize() - 一步初始化
    ├─ getToolManager() - 获取管理器
    ├─ getAvailableServices() - 查询服务
    └─ shutdown() - 清理资源
```

**与手动管理对比**：

| 对比项     | 手动管理     | MCPServiceIntegrator |
| ---------- | ------------ | -------------------- |
| 初始化代码 | ~10行        | 1行                  |
| 通知配置   | 手动设置     | 自动配置             |
| 清理顺序   | 需关注       | 自动处理             |
| 出错风险   | 高           | 低                   |
| 适用场景   | 需要精细控制 | 快速接入             |

**完整调用链**：

```
Application
    ↓
integrator.initialize()
    ├─ create MCPClient
    ├─ set notification callback [自动]
    ├─ connect to server
    ├─ create MCPToolManager [自动]
    └─ initialize ToolManager [自动]
    ↓
integrator.getToolManager()
    ↓
manager->executeTool()
    ↓
client->callTool()
    ↓
MCP Server
```

**🎉 客户端核心模块全部完成！**

至此，MCP 项目的客户端核心（第五阶段）已全部讲解完毕：

- ✅ MCPClient (STDIO) - 3个文档
- ✅ MCPClient (SSE) - 2个文档
- ✅ MCPToolManager - 1个文档
- ✅ MCPServiceIntegrator - 1个文档

**总计**: 7个文档，约400KB详细讲解！
