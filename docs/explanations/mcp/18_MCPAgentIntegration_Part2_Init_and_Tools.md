# MCPAgentIntegration 集成层详解 (Part 2)

## 初始化、工具管理与调用

**接续**: [Part 1 - 概述与设计](./18_MCPAgentIntegration_Part1_Overview_and_Design.md)

---

## 4️⃣ 初始化流程

### 4.1 initialize - 初始化⭐⭐⭐

#### 函数签名

```cpp
bool initialize(const MCPAgentConfig& config);
```

#### 功能说明

**核心特性**：

- **降级模式**：MCP不可用时仍能初始化成功
- **可选MCP**：`enable_mcp=false` 时跳过MCP初始化
- **RAG集成**：自动初始化 RAG-MCP（如果启用）

#### 实现代码（详细注释版）

```cpp
bool MCPAgentIntegration::initialize(const MCPAgentConfig& config) {

    // ========================================================================
    // 阶段1: 检查状态
    // ========================================================================

    // 1️⃣ 防止重复初始化
    if (initialized_) {
        LOG_WARN("MCPAgentIntegration already initialized");
        return true;
    }

    // 2️⃣ 保存配置
    config_ = config;

    // ========================================================================
    // 阶段2: MCP 启用检查
    // ========================================================================

    // 3️⃣ 如果 MCP 未启用，直接返回成功
    if (!config_.enable_mcp) {
        LOG_INFO("MCP is disabled, skipping initialization");
        initialized_ = true;
        return true;  // ✅ 正常返回，不报错
    }

    // ========================================================================
    // 阶段3: Server 路径检查
    // ========================================================================

    // 4️⃣ 检查 MCP Server 路径
    if (config_.mcp_server_path.empty()) {
        LOG_WARN("MCP Server path is empty, MCP will not be available");
        initialized_ = true;
        return true;  // ✅ 降级模式：初始化成功但 MCP 不可用
    }

    // ========================================================================
    // 阶段4: 连接 MCP Server
    // ========================================================================

    // 5️⃣ 尝试连接 MCP Server
    if (!connectToMCPServer()) {
        LOG_WARN("Failed to connect to MCP Server, continuing in degraded mode");
        // ✅ 降级模式：初始化成功但 MCP 不可用
        initialized_ = true;
        return true;
    }

    // ========================================================================
    // 阶段5: 工具缓存
    // ========================================================================

    // 6️⃣ 更新工具缓存
    updateToolCache();

    // ========================================================================
    // 阶段6: RAG-MCP 初始化
    // ========================================================================

    // 7️⃣ 初始化 RAG-MCP (如果启用)
    if (config_.rag_config.enabled) {
        initializeRAG();
    }

    // 8️⃣ 标记已初始化
    initialized_ = true;

    LOG_INFO("MCPAgentIntegration initialized successfully with " +
             std::to_string(tool_cache_.size()) + " tools available");

    return true;
}
```

#### 降级模式说明

**什么是降级模式？**

- initialize() 返回 `true`
- 但 `connected_ = false`
- `isAvailable()` 返回 `false`
- 工具调用会失败但不崩溃

**为什么需要降级模式？**

```cpp
// AI Agent 应用可以在没有 MCP 的情况下运行
MCPAgentIntegration agent;
agent.initialize(config);  // 返回 true（即使MCP不可用）

// 调用工具时检查
if (agent.isAvailable()) {
    auto result = agent.callTool("calculator", args);
} else {
    // 使用其他方式（如直接调用Python）
    fallback_calculator(args);
}
```

---

### 4.2 connectToMCPServer - 连接服务器

```cpp
bool MCPAgentIntegration::connectToMCPServer() {
    try {
        // 1️⃣ 创建 MCP Client
        mcp_client_ = std::make_shared<MCPClient>();

        // 2️⃣ 连接到 MCP Server
        if (!mcp_client_->connect(config_.mcp_server_path, config_.mcp_args)) {
            LOG_ERROR("Failed to connect to MCP Server: " + config_.mcp_server_path);
            mcp_client_.reset();
            return false;
        }

        // 3️⃣ 创建工具管理器
        tool_manager_ = std::make_shared<MCPToolManager>(mcp_client_);

        // 4️⃣ 初始化工具管理器
        if (!tool_manager_->initialize()) {
            LOG_ERROR("Failed to initialize MCPToolManager");
            mcp_client_->disconnect();
            mcp_client_.reset();
            tool_manager_.reset();
            return false;
        }

        // 5️⃣ 标记已连接
        connected_ = true;
        LOG_INFO("Connected to MCP Server: " + config_.mcp_server_path);
        return true;

    } catch (const std::exception& e) {
        LOG_ERROR("Exception connecting to MCP Server: " + std::string(e.what()));
        mcp_client_.reset();
        tool_manager_.reset();
        return false;
    }
}
```

---

### 4.3 shutdown - 关闭

```cpp
void MCPAgentIntegration::shutdown() {

    // 1️⃣ 检查是否已初始化
    if (!initialized_) {
        return;
    }

    // 2️⃣ 关闭 RAG-MCP
    shutdownRAG();

    // 3️⃣ 断开 MCP Server
    disconnectFromMCPServer();

    // 4️⃣ 清空工具缓存
    {
        std::lock_guard<std::mutex> lock(tool_cache_mutex_);
        tool_cache_.clear();
    }

    // 5️⃣ 重置标志
    initialized_ = false;

    LOG_INFO("MCPAgentIntegration shutdown");
}
```

---

## 5️⃣ 工具管理

### 5.1 updateToolCache - 更新工具缓存

```cpp
void MCPAgentIntegration::updateToolCache() {
    if (!tool_manager_) {
        return;
    }

    try {
        // 1️⃣ 从工具管理器获取工具列表
        auto mcp_tools = tool_manager_->getAvailableTools();

        // 2️⃣ 转换为 ToolInfo 格式
        std::vector<ToolInfo> tools;
        tools.reserve(mcp_tools.size());

        for (const auto& mcp_tool : mcp_tools) {
            ToolInfo tool_info;
            tool_info.name = mcp_tool.name;
            tool_info.description = mcp_tool.description;
            tool_info.input_schema = mcp_tool.input_schema;
            tools.push_back(tool_info);
        }

        // 3️⃣ 更新缓存（加锁）
        {
            std::lock_guard<std::mutex> lock(tool_cache_mutex_);
            tool_cache_ = std::move(tools);
        }

        LOG_INFO("Tool cache updated with " + std::to_string(tool_cache_.size()) + " tools");

    } catch (const std::exception& e) {
        LOG_ERROR("Failed to update tool cache: " + std::string(e.what()));
    }
}
```

---

### 5.2 getAvailableTools - 获取工具列表

```cpp
std::vector<ToolInfo> MCPAgentIntegration::getAvailableTools() const {
    std::lock_guard<std::mutex> lock(tool_cache_mutex_);
    return tool_cache_;  // 返回拷贝
}
```

---

### 5.3 getToolNames - 获取工具名称列表

```cpp
std::vector<std::string> MCPAgentIntegration::getToolNames() const {
    std::lock_guard<std::mutex> lock(tool_cache_mutex_);

    std::vector<std::string> names;
    names.reserve(tool_cache_.size());

    for (const auto& tool : tool_cache_) {
        names.push_back(tool.name);
    }

    return names;
}
```

---

### 5.4 hasToolAvailable - 检查工具可用性

```cpp
bool MCPAgentIntegration::hasToolAvailable(const std::string& tool_name) const {
    std::lock_guard<std::mutex> lock(tool_cache_mutex_);

    for (const auto& tool : tool_cache_) {
        if (tool.name == tool_name) {
            return true;
        }
    }

    return false;
}
```

---

### 5.5 getToolDescription & getToolInputSchema

```cpp
std::string MCPAgentIntegration::getToolDescription(const std::string& tool_name) const {
    std::lock_guard<std::mutex> lock(tool_cache_mutex_);

    for (const auto& tool : tool_cache_) {
        if (tool.name == tool_name) {
            return tool.description;
        }
    }

    return "";  // 工具不存在
}

std::string MCPAgentIntegration::getToolInputSchema(const std::string& tool_name) const {
    std::lock_guard<std::mutex> lock(tool_cache_mutex_);

    for (const auto& tool : tool_cache_) {
        if (tool.name == tool_name) {
            return tool.input_schema;
        }
    }

    return "";
}
```

---

## 6️⃣ 工具调用

### 6.1 callTool - 同步调用工具⭐⭐⭐

#### 函数签名

```cpp
ToolCallResult callTool(const std::string& tool_name, const std::string& arguments);
```

#### 功能说明

**核心特性**：

- **自动重试**：失败时自动重试（指数退避）
- **计时统计**：记录调用总耗时
- **错误处理**：统一返回 `ToolCallResult`

#### 实现代码（详细注释版）

```cpp
ToolCallResult MCPAgentIntegration::callTool(const std::string& tool_name,
                                              const std::string& arguments) {

    ToolCallResult result;
    auto start_time = std::chrono::steady_clock::now();

    // ========================================================================
    // 阶段1: 前置检查
    // ========================================================================

    // 1️⃣ 检查 MCP 是否可用
    if (!isAvailable()) {
        result.success = false;
        result.error = "MCP is not available";
        LOG_WARN("Tool call failed: MCP is not available");
        return result;
    }

    // 2️⃣ 检查工具是否存在
    if (!hasToolAvailable(tool_name)) {
        result.success = false;
        result.error = "Tool not found: " + tool_name;
        LOG_WARN("Tool call failed: Tool not found - " + tool_name);
        return result;
    }

    // ========================================================================
    // 阶段2: 调用工具（带重试）
    // ========================================================================

    LOG_INFO("Calling MCP tool: " + tool_name);

    int retry_count = 0;

    // 3️⃣ 重试循环
    while (retry_count <= config_.max_retry_count) {
        try {
            // 3.1 执行工具调用
            MCPResponse response = tool_manager_->executeTool(tool_name, arguments);

            // 3.2 计算耗时
            auto end_time = std::chrono::steady_clock::now();
            result.duration_ms = std::chrono::duration_cast<std::chrono::milliseconds>(
                end_time - start_time).count();

            // 3.3 处理响应
            if (response.is_error) {
                result.success = false;
                result.error = response.error;
                LOG_ERROR("Tool call failed: " + tool_name + " - " + response.error);
            } else {
                result.success = true;
                result.result = response.result;
                LOG_INFO("Tool call succeeded: " + tool_name +
                        " in " + std::to_string(result.duration_ms) + "ms");
            }

            return result;  // ✅ 成功，直接返回

        } catch (const std::exception& e) {
            // ====================================================================
            // 阶段3: 异常处理与重试
            // ====================================================================

            retry_count++;

            // 3.4 检查是否还有重试次数
            if (retry_count <= config_.max_retry_count) {
                LOG_WARN("Tool call failed, retrying (" + std::to_string(retry_count) +
                        "/" + std::to_string(config_.max_retry_count) + "): " + e.what());

                // 3.5 指数退避延迟
                std::this_thread::sleep_for(
                    std::chrono::milliseconds(config_.retry_delay_ms * retry_count));
            } else {
                // 3.6 重试次数用尽
                result.success = false;
                result.error = "Tool call failed after retries: " + std::string(e.what());
                LOG_ERROR(result.error);
            }
        }
    }

    // ========================================================================
    // 阶段4: 返回最终结果
    // ========================================================================

    // 4️⃣ 计算总耗时（包括重试）
    auto end_time = std::chrono::steady_clock::now();
    result.duration_ms = std::chrono::duration_cast<std::chrono::milliseconds>(
        end_time - start_time).count();

    return result;
}
```

#### 重试机制解析

**指数退避策略**：

```
retry_count = 1  → delay = 1000ms * 1 = 1s
retry_count = 2  → delay = 1000ms * 2 = 2s
retry_count = 3  → delay = 1000ms * 3 = 3s
```

**重试流程图**：

```mermaid
flowchart TD
    Start[callTool] --> Check1{isAvailable?}
    Check1 -->|否| Error1[返回错误]
    Check1 -->|是| Check2{hasToolAvailable?}
    Check2 -->|否| Error2[返回Tool not found]
    Check2 -->|是| Try[executeTool]

    Try --> Success{成功?}
    Success -->|是| Return[返回result]
    Success -->|否| Exception[捕获异常]

    Exception --> CheckRetry{retry_count <= max?}
    CheckRetry -->|是| Delay[指数退避延迟]
    Delay --> Try

    CheckRetry -->|否| Error3[返回失败<br/>含所有重试]

    Error1 --> End[结束]
    Error2 --> End
    Error3 --> End
    Return --> End

    style Try fill:#f96
    style Delay fill:#9f9
```

---

### 6.2 callToolAsync - 异步调用工具

```cpp
void MCPAgentIntegration::callToolAsync(const std::string& tool_name,
                                         const std::string& arguments,
                                         std::function<void(const ToolCallResult&)> callback) {

    // 1️⃣ 检查回调是否有效
    if (!callback) {
        LOG_ERROR("callToolAsync: callback is null");
        return;
    }

    // 2️⃣ 在新线程中执行工具调用
    std::thread([this, tool_name, arguments, callback]() {
        // 2.1 同步调用（在线程中）
        ToolCallResult result = callTool(tool_name, arguments);

        // 2.2 调用回调
        callback(result);

    }).detach();  // 分离线程
}
```

**使用示例**：

```cpp
agent.callToolAsync("long_task", args, [](const ToolCallResult& result) {
    if (result.success) {
        std::cout << "Async result: " << result.result << std::endl;
    } else {
        std::cerr << "Async error: " << result.error << std::endl;
    }
});

// 主线程继续执行...
```

---

### 6.3 callToolSimple - 简化调用

```cpp
std::string MCPAgentIntegration::callToolSimple(const std::string& tool_name,
                                                 const std::string& arguments) {

    // 1️⃣ 调用 callTool
    ToolCallResult result = callTool(tool_name, arguments);

    // 2️⃣ 返回简化结果
    if (result.success) {
        return result.result;
    } else {
        return "[ERROR] " + result.error;
    }
}
```

**使用场景**：

```cpp
// 快速调用，不关心详细错误
std::string result = agent.callToolSimple("calculator", R"({"expression": "2+3"})");

// 结果检查
if (result.substr(0, 7) == "[ERROR]") {
    // 处理错误
} else {
    // 使用结果
}
```

---

### 6.4 getStatusDescription - 状态描述

```cpp
std::string MCPAgentIntegration::getStatusDescription() const {

    // 1️⃣ 未初始化
    if (!initialized_) {
        return "Not initialized";
    }

    // 2️⃣ MCP 禁用
    if (!config_.enable_ mcp) {
        return "MCP disabled";
    }

    // 3️⃣ 未连接
    if (!connected_) {
        return "Disconnected from MCP Server";
    }

    // 4️⃣ 客户端未连接
    if (!mcp_client_ || !mcp_client_->isConnected()) {
        return "MCP Client not connected";
    }

    // 5️⃣ 正常运行
    std::lock_guard<std::mutex> lock(tool_cache_mutex_);
    return "Connected, " + std::to_string(tool_cache_.size()) + " tools available";
}
```

---

## 📝 总结 Part 2

**初始化流程**：

- ✅ 降级模式支持（MCP不可用时仍能初始化）
- ✅ 可选MCP（enable_mcp控制）
- ✅ 自动RAG初始化

**工具管理**：

- ✅ 工具缓存（updateToolCache）
- ✅ 线程安全（mutex保护）
- ✅ 便捷查询（getToolNames/hasToolAvailable/getToolDescription）

**工具调用**：

- ✅ 自动重试（指数退避）
- ✅ 异步支持（callToolAsync）
- ✅ 简化接口（callToolSimple）
- ✅ 统一错误处理（ToolCallResult）

**下一部分**: Part 3 将讲解 RAG-MCP 功能、配置解析、完整示例和最佳实践！
