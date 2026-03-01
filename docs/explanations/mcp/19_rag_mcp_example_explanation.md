# rag_mcp_example.cpp - RAG-MCP 示例应用详解

**文件路径**: `examples/rag_mcp_example.cpp` (138行)

**模块类型**: 示例应用  
**讲解日期**: 2026-02-03

**前置模块**: [MCPAgentIntegration](./18_MCPAgentIntegration_Part1_Overview_and_Design.md)

---

## 📋 目录

1. [概述](#1️⃣-概述)
2. [代码结构](#2️⃣-代码结构)
3. [详细讲解](#3️⃣-详细讲解)
4. [运行示例](#4️⃣-运行示例)
5. [扩展学习](#5️⃣-扩展学习)

---

## 1️⃣ 概述

### 1.1 程序功能

**rag_mcp_example** 是一个完整的示例程序，演示如何使用 **MCPAgentIntegration** 和 **RAG-MCP** 框架。

**核心演示**：

1. **MCPAgentIntegration 初始化**
2. **工具列表查询**
3. **智能工具选择**（RAG检索）
4. **LLM 函数调用格式**
5. **工具调用**（如果MCP可用）

---

### 1.2 程序流程

```mermaid
flowchart TD
    Start[程序启动] --> ParseArgs[解析命令行参数]
    ParseArgs --> Init[初始化<br/>MCPAgentIntegration]

    Init --> ListTools[列出所有工具]
    ListTools --> Demo1[演示智能工具选择]

    Demo1 --> Loop{遍历查询}
    Loop -->|每个查询| GetRelevant[getRelevantTools]
    GetRelevant --> ToJSON[getRelevantToolsAsJson]
    ToJSON --> Loop

    Loop -->|完成| CheckMCP{MCP可用?}
    CheckMCP -->|是| CallTool[调用calculator工具]
    CheckMCP -->|否| Shutdown[关闭]

    CallTool --> Shutdown
    Shutdown --> End[程序结束]

    style Init fill:#f96
    style GetRelevant fill:#9f9
    style CallTool fill:#9cf
```

---

## 2️⃣ 代码结构

### 2.1 文件组成

```cpp
// 1. 头文件引用
#include "agent_rpc/mcp/mcp_agent_integration.h"
#include <iostream>
#include <string>
#include <vector>

// 2. 命名空间
using namespace agent_rpc::mcp;

// 3. 帮助函数
void printUsage(const char* program);

// 4. 主函数
int main(int argc, char* argv[]) {
    // 4.1 解析参数
    // 4.2 初始化
    // 4.3 列出工具
    // 4.4 智能选择演示
    // 4.5 工具调用演示
    // 4.6 关闭
}
```

---

### 2.2 命令行参数

| 参数                  | 作用           | 默认值 |
| --------------------- | -------------- | ------ |
| `--mcp-server <path>` | MCP Server路径 | -      |
| `--enable-rag`        | 启用RAG-MCP    | false  |
| `--top-k <n>`         | 检索工具数量   | 5      |
| `--threshold <f>`     | 相似度阈值     | 0.3    |
| `--help`              | 显示帮助       | -      |

---

## 3️⃣ 详细讲解

### 3.1 printUsage - 帮助信息

```cpp
void printUsage(const char* program) {
    std::cout << "Usage: " << program << " [options]\n"
              << "Options:\n"
              << "  --mcp-server <path>   MCP Server executable path\n"
              << "  --enable-rag          Enable RAG-MCP for intelligent tool selection\n"
              << "  --top-k <n>           Number of tools to retrieve (default: 5)\n"
              << "  --threshold <f>       Similarity threshold (default: 0.3)\n"
              << "  --help                Show this help message\n";
}
```

**简单明了的帮助信息**，用户友好。

---

### 3.2 参数解析

```cpp
// ========================================================================
// 阶段1: 初始化配置
// ========================================================================

// 1️⃣ 创建配置对象
MCPAgentConfig config;
config.enable_mcp = false;               // 默认禁用MCP
config.rag_config.enabled = false;       // 默认禁用RAG
config.rag_config.top_k = 5;             // Top-5
config.rag_config.similarity_threshold = 0.3f;  // 0.3阈值

// ========================================================================
// 阶段2: 解析命令行参数
// ========================================================================

// 2️⃣ 遍历参数
for (int i = 1; i < argc; ++i) {
    std::string arg = argv[i];

    // 2.1 帮助
    if (arg == "--help") {
        printUsage(argv[0]);
        return 0;
    }
    // 2.2 MCP Server路径
    else if (arg == "--mcp-server" && i + 1 < argc) {
        config.mcp_server_path = argv[++i];
        config.enable_mcp = true;  // 自动启用MCP
    }
    // 2.3 启用RAG
    else if (arg == "--enable-rag") {
        config.rag_config.enabled = true;
    }
    // 2.4 Top-K
    else if (arg == "--top-k" && i + 1 < argc) {
        config.rag_config.top_k = std::stoi(argv[++i]);
    }
    // 2.5 相似度阈值
    else if (arg == "--threshold" && i + 1 < argc) {
        config.rag_config.similarity_threshold = std::stof(argv[++i]);
    }
}
```

**设计特点**：

- 合理的默认值
- `--mcp-server` 自动启用 MCP
- 参数验证（`i + 1 < argc`）

---

### 3.3 初始化 MCPAgentIntegration

```cpp
std::cout << "=== RAG-MCP Framework Example ===\n\n";

// ========================================================================
// 阶段3: 创建和初始化
// ========================================================================

// 3️⃣ 创建实例
MCPAgentIntegration integration;

// 4️⃣ 打印配置
std::cout << "Initializing MCPAgentIntegration...\n";
std::cout << "  MCP Enabled: " << (config.enable_mcp ? "Yes" : "No") << "\n";
std::cout << "  RAG Enabled: " << (config.rag_config.enabled ? "Yes" : "No") << "\n";

// 5️⃣ 初始化
if (!integration.initialize(config)) {
    std::cerr << "Failed to initialize MCPAgentIntegration\n";
    return 1;
}

// 6️⃣ 打印状态
std::cout << "  Initialized: " << (integration.isInitialized() ? "Yes" : "No") << "\n";
std::cout << "  Available: " << (integration.isAvailable() ? "Yes" : "No") << "\n";
std::cout << "  RAG Active: " << (integration.isRAGEnabled() ? "Yes" : "No") << "\n\n";
```

**关键点**：

- 错误检查（`if (!integration.initialize(config))`）
- 详细的状态输出
- 三个状态标志：
  - `isInitialized()` - 初始化成功
  - `isAvailable()` - MCP可用
  - `isRAGEnabled()` - RAG启用

---

### 3.4 列出所有工具

```cpp
// ========================================================================
// 阶段4: 获取工具列表
// ========================================================================

// 7️⃣ 获取所有工具
auto tools = integration.getAvailableTools();

std::cout << "Available Tools (" << tools.size() << "):\n";

// 8️⃣ 遍历打印
for (const auto& tool : tools) {
    std::cout << "  - " << tool.name << ": " << tool.description << "\n";
}
std::cout << "\n";
```

**输出示例**：

```
Available Tools (10):
  - calculator: Evaluate mathematical expressions
  - weather: Get weather information for a city
  - search: Search the web for information
  - email: Send an email
  - ...
```

---

### 3.5 智能工具选择演示⭐⭐⭐

```cpp
// ========================================================================
// 阶段5: 智能工具选择演示
// ========================================================================

// 9️⃣ 准备测试查询
std::vector<std::string> queries = {
    "计算 123 + 456 的结果",
    "今天北京的天气怎么样",
    "搜索关于人工智能的最新新闻",
    "发送一封邮件给张三"
};

std::cout << "=== Intelligent Tool Selection Demo ===\n\n";

// 🔟 遍历查询
for (const auto& query : queries) {
    std::cout << "Query: \"" << query << "\"\n";

    // ====================================================================
    // 10.1 获取相关工具
    // ====================================================================

    auto relevant_tools = integration.getRelevantTools(query);

    std::cout << "Relevant Tools (" << relevant_tools.size() << "):\n";
    for (const auto& tool : relevant_tools) {
        std::cout << "  - " << tool.name << "\n";
    }

    // ====================================================================
    // 10.2 获取LLM函数调用格式
    // ====================================================================

    std::string functions_json = integration.getRelevantToolsAsJson(query);

    // 打印前100个字符（避免输出过长）
    std::cout << "Functions JSON (truncated): "
              << functions_json.substr(0, std::min(size_t(100), functions_json.size()))
              << (functions_json.size() > 100 ? "..." : "") << "\n\n";
}
```

**输出示例**：

```
=== Intelligent Tool Selection Demo ===

Query: "计算 123 + 456 的结果"
Relevant Tools (3):
  - calculator
  - math_solver
  - eval
Functions JSON (truncated): [
  {
    "name": "calculator",
    "description": "Evaluate mathematical expressions",
    "param...

Query: "今天北京的天气怎么样"
Relevant Tools (2):
  - weather
  - forecast
Functions JSON (truncated): [
  {
    "name": "weather",
    "description": "Get weather information",
    "param...
```

**关键点**：

- **RAG 启用时**: 返回相似度最高的工具
- **RAG 禁用时**: 返回所有工具
- **LLM 格式**: 可直接传递给 OpenAI/Qwen API

---

### 3.6 工具调用演示

```cpp
// ========================================================================
// 阶段6: 工具调用演示（仅当MCP可用）
// ========================================================================

// 1️⃣1️⃣ 检查MCP可用性
if (integration.isAvailable()) {
    std::cout << "=== Tool Call Demo ===\n\n";

    // ====================================================================
    // 11.1 准备调用参数
    // ====================================================================

    std::string tool_name = "calculator";
    std::string arguments = R"({"expression": "123 + 456"})";

    std::cout << "Calling tool: " << tool_name << "\n";
    std::cout << "Arguments: " << arguments << "\n";

    // ====================================================================
    // 11.2 调用工具
    // ====================================================================

    auto result = integration.callTool(tool_name, arguments);

    // ====================================================================
    // 11.3 处理结果
    // ====================================================================

    if (result.success) {
        std::cout << "Result: " << result.result << "\n";
    } else {
        std::cout << "Error: " << result.error << "\n";
    }

    std::cout << "Duration: " << result.duration_ms << "ms\n\n";
}
```

**输出示例**（成功）：

```
=== Tool Call Demo ===

Calling tool: calculator
Arguments: {"expression": "123 + 456"}
Result: {"content":[{"type":"text","text":"579"}]}
Duration: 45ms
```

**输出示例**（MCP不可用）：

```
(跳过工具调用演示，因为 isAvailable() 返回 false)
```

---

### 3.7 关闭清理

```cpp
// ========================================================================
// 阶段7: 关闭
// ========================================================================

std::cout << "Shutting down...\n";
integration.shutdown();

std::cout << "Done.\n";
return 0;
```

**RAII 原则**: 即使不调用 `shutdown()`，析构函数也会自动清理。

---

## 4️⃣ 运行示例

### 4.1 编译

```bash
# 方式1：使用 CMake
cmake --build build --target rag_mcp_example

# 方式2：直接编译（如果需要）
g++ -std=c++17 \
    examples/rag_mcp_example.cpp \
    -o rag_mcp_example \
    -I./mcp/include \
    -L./build/mcp \
    -lmcp \
    -lpthread
```

---

### 4.2 运行场景

#### 场景1：MCP 禁用（默认）

```bash
./build/examples/rag_mcp_example
```

**输出**：

```
=== RAG-MCP Framework Example ===

Initializing MCPAgentIntegration...
  MCP Enabled: No
  RAG Enabled: No
  Initialized: Yes
  Available: No
  RAG Active: No

Available Tools (0):

=== Intelligent Tool Selection Demo ===

Query: "计算 123 + 456 的结果"
Relevant Tools (0):
Functions JSON (truncated): []

...

Shutting down...
Done.
```

---

#### 场景2：MCP 启用

```bash
./build/examples/rag_mcp_example \
    --mcp-server /usr/local/bin/mcp_server
```

**输出**：

```
=== RAG-MCP Framework Example ===

Initializing MCPAgentIntegration...
  MCP Enabled: Yes
  RAG Enabled: No
  Initialized: Yes
  Available: Yes
  RAG Active: No

Available Tools (8):
  - calculator: Evaluate mathematical expressions
  - weather: Get weather information for a city
  - search: Search the web for information
  - email: Send an email
  - file_read: Read file contents
  - file_write: Write to a file
  - http_get: Make HTTP GET request
  - http_post: Make HTTP POST request

=== Intelligent Tool Selection Demo ===

Query: "计算 123 + 456 的结果"
Relevant Tools (8):
  - calculator
  - weather
  - search
  - email
  - file_read
  - file_write
  - http_get
  - http_post
Functions JSON (truncated): [
  {
    "name": "calculator",
    "description": "Evaluate mathematical expre...

=== Tool Call Demo ===

Calling tool: calculator
Arguments: {"expression": "123 + 456"}
Result: {"content":[{"type":"text","text":"579"}]}
Duration: 42ms

Shutting down...
Done.
```

**注意**: RAG 禁用时，`getRelevantTools()` 返回**所有工具**。

---

#### 场景3：RAG-MCP 启用⭐

```bash
# 设置 API Key
export DASHSCOPE_API_KEY=sk-xxx

./build/examples/rag_mcp_example \
    --mcp-server /usr/local/bin/mcp_server \
    --enable-rag \
    --top-k 3 \
    --threshold 0.5
```

**输出**：

```
=== RAG-MCP Framework Example ===

Initializing MCPAgentIntegration...
  MCP Enabled: Yes
  RAG Enabled: Yes
  Initialized: Yes
  Available: Yes
  RAG Active: Yes

Available Tools (8):
  - calculator: Evaluate mathematical expressions
  - weather: Get weather information for a city
  - search: Search the web for information
  - email: Send an email
  - file_read: Read file contents
  - file_write: Write to a file
  - http_get: Make HTTP GET request
  - http_post: Make HTTP POST request

=== Intelligent Tool Selection Demo ===

Query: "计算 123 + 456 的结果"
Relevant Tools (3):
  - calculator
  - http_get
  - file_read
Functions JSON (truncated): [
  {
    "name": "calculator",
    "description": "Evaluate mathematical expre...

Query: "今天北京的天气怎么样"
Relevant Tools (3):
  - weather
  - http_get
  - search
Functions JSON (truncated): [
  {
    "name": "weather",
    "description": "Get weather information for...

Query: "搜索关于人工智能的最新新闻"
Relevant Tools (3):
  - search
  - http_get
  - weather
Functions JSON (truncated): [
  {
    "name": "search",
    "description": "Search the web for informat...

Query: "发送一封邮件给张三"
Relevant Tools (3):
  - email
  - http_post
  - file_write
Functions JSON (truncated): [
  {
    "name": "email",
    "description": "Send an email",...

=== Tool Call Demo ===

Calling tool: calculator
Arguments: {"expression": "123 + 456"}
Result: {"content":[{"type":"text","text":"579"}]}
Duration: 38ms

Shutting down...
Done.
```

**关键观察**：

- RAG 启用后，每个查询只返回 **top-3** 相关工具
- "计算" → `calculator`
- "天气" → `weather`
- "搜索" → `search`
- "邮件" → `email`

---

### 4.3 完整命令行示例

```bash
# 帮助信息
./build/examples/rag_mcp_example --help

# 基础MCP
./build/examples/rag_mcp_example \
    --mcp-server ./mcp_server

# MCP + RAG（环境变量API Key）
export DASHSCOPE_API_KEY=sk-xxx
./build/examples/rag_mcp_example \
    --mcp-server ./mcp_server \
    --enable-rag

# 自定义RAG参数
./build/examples/rag_mcp_example \
    --mcp-server ./mcp_server \
    --enable-rag \
    --top-k 10 \
    --threshold 0.3
```

---

## 5️⃣ 扩展学习

### 5.1 修改测试查询

```cpp
// 原始查询
std::vector<std::string> queries = {
    "计算 123 + 456 的结果",
    "今天北京的天气怎么样",
    // ...
};

// 扩展查询
std::vector<std::string> queries = {
    // 数学相关
    "计算平方根",
    "求解方程",

    // 网络相关
    "获取API数据",
    "下载文件",

    // 文件操作
    "读取配置文件",
    "保存日志",

    // 通信
    "发送通知",
    "调用webhook"
};
```

---

### 5.2 添加交互式模式

```cpp
// 在 main() 末尾添加
std::cout << "\n=== Interactive Mode ===\n";
std::cout << "Enter queries (or 'quit' to exit):\n";

std::string query;
while (true) {
    std::cout << "\nQuery> ";
    std::getline(std::cin, query);

    if (query == "quit" || query == "exit") {
        break;
    }

    if (query.empty()) {
        continue;
    }

    // 获取相关工具
    auto tools = integration.getRelevantTools(query);

    std::cout << "Relevant tools:\n";
    for (const auto& tool : tools) {
        std::cout << "  - " << tool.name << ": " << tool.description << "\n";
    }
}
```

---

### 5.3 添加性能测试

```cpp
// 测试 RAG 检索性能
#include <chrono>

std::cout << "\n=== Performance Test ===\n";

int iterations = 100;
std::string test_query = "计算数学表达式";

auto start = std::chrono::high_resolution_clock::now();

for (int i = 0; i < iterations; ++i) {
    auto tools = integration.getRelevantTools(test_query);
}

auto end = std::chrono::high_resolution_clock::now();
auto duration = std::chrono::duration_cast<std::chrono::milliseconds>(end - start);

std::cout << "Iterations: " << iterations << "\n";
std::cout << "Total time: " << duration.count() << "ms\n";
std::cout << "Average time: " << (duration.count() / iterations) << "ms\n";
```

---

### 5.4 添加日志输出

```cpp
// 在初始化前添加
#include "agent_rpc/common/logger.h"

// 设置日志级别
agent_rpc::common::setLogLevel(agent_rpc::common::LogLevel::DEBUG);

// 运行程序，查看详细日志
```

---

## 📝 总结

**rag_mcp_example.cpp 核心要点**：

1. **简洁示例** (138行)：
   - 演示完整的 MCPAgentIntegration 使用流程
   - 命令行参数灵活配置
   - 清晰的输出格式

2. **关键功能演示**：
   - ✅ 初始化（降级模式支持）
   - ✅ 工具列表查询
   - ✅ 智能工具选择（RAG）
   - ✅ LLM 函数调用格式
   - ✅ 工具调用

3. **三种运行模式**：
   - **模式1**: MCP禁用（默认）
   - **模式2**: MCP启用，RAG禁用
   - **模式3**: MCP+RAG 启用 ⭐

4. **RAG 效果对比**：
   - **禁用**: 返回所有工具
   - **启用**: 返回 top-k 相关工具

5. **最佳实践**：
   - 合理的默认值
   - 详细的状态输出
   - 错误检查
   - RAII 资源管理

**学习路径**：

```
1. 运行示例（MCP禁用）
2. 运行示例（MCP启用）
3. 运行示例（RAG启用）
4. 修改测试查询
5. 添加交互式模式
6. 性能测试
7. 基于此开发自己的AI Agent
```

**代码质量**: ⭐⭐⭐⭐⭐

- 简洁清晰
- 功能完整
- 易于理解
- 便于扩展
