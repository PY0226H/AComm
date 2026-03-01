# ai_mcp_integration_example.cpp - AI接口集成示例详解

**文件路径**: `examples/ai_mcp_integration_example.cpp` (190行)

**模块类型**: 示例应用  
**讲解日期**: 2026-02-03

**前置模块**: [AIInterface](需查看ai_interface.h)

---

## 📋 目录

1. [概述](#1️⃣-概述)
2. [代码结构](#2️⃣-代码结构)
3. [详细讲解](#3️⃣-详细讲解)
4. [5个测试场景](#4️⃣-5个测试场景)
5. [运行示例](#5️⃣-运行示例)

---

## 1️⃣ 概述

### 1.1 程序功能

**ai_mcp_integration_example** 演示 **AIServiceProxy** 和 **AIInterface** 的使用。

**核心演示**：

1. **AIServiceProxy 初始化** - 创建AI服务代理
2. **获取可用工具** - 查询MCP工具列表
3. **同步工具调用** - callTool()
4. **异步工具调用** - callToolAsync()
5. **错误处理** - 不存在的工具
6. **参数验证** - 无效参数处理

---

### 1.2 程序流程

```mermaid
flowchart TD
    Start[程序启动] --> CreateProxy[创建AIServiceProxy]
    CreateProxy --> Init[initialize MCP Server]

    Init --> GetInterface[getAIInterface]
    GetInterface --> GetTools[getAvailableTools]

    GetTools --> Test1[测试1: sleep工具<br/>同步调用]
    Test1 --> Test2[测试2: weather工具<br/>同步调用]
    Test2 --> Test3[测试3: sleep工具<br/>异步调用]
    Test3 --> Test4[测试4: 错误处理<br/>不存在的工具]
    Test4 --> Test5[测试5: 参数验证<br/>无效参数]

    Test5 --> CheckStatus[检查服务状态]
    CheckStatus --> Shutdown[shutdown清理]
    Shutdown --> End[程序结束]

    style Init fill:#f96
    style Test3 fill:#9f9
    style Test4 fill:#fc9
```

---

## 2️⃣ 代码结构

### 2.1 文件组成

```cpp
// 1. 头文件
#include <iostream>
#include <string>
#include <vector>
#include <chrono>
#include <thread>
#include "agent_rpc/ai/ai_interface.h"
#include "agent_rpc/common/logger.h"

// 2. 命名空间
using namespace agent_rpc::ai;
using namespace agent_rpc::common;

// 3. 辅助函数
void printSeparator(const std::string& title);      // 打印分隔符
void printToolResponse(const AIToolResponse& response);  // 打印工具响应

// 4. 主函数
int main() {
    // 4.1 创建AIServiceProxy
    // 4.2 初始化
    // 4.3 获取工具列表
    // 4.4 5个测试场景
    // 4.5 服务状态检查
    // 4.6 清理资源
}
```

---

### 2.2 关键数据结构

#### AIToolRequest

```cpp
struct AIToolRequest {
    std::string tool_name;                      // 工具名称
    std::string arguments;                      // JSON参数
    std::string request_id;                     // 请求ID
    std::map<std::string, std::string> metadata;  // 元数据
};
```

#### AIToolResponse

```cpp
struct AIToolResponse {
    std::string request_id;                     // 请求ID
    bool is_error;                              // 是否错误
    std::string result;                         // 结果
    std::string error_message;                  // 错误信息
    std::map<std::string, std::string> metadata;  // 元数据
};
```

---

## 3️⃣ 详细讲解

### 3.1 辅助函数

#### printSeparator - 打印分隔符

```cpp
void printSeparator(const std::string& title) {
    std::cout << "\n" << std::string(60, '=') << std::endl;
    std::cout << " " << title << std::endl;
    std::cout << std::string(60, '=') << std::endl;
}
```

**输出**：

```
============================================================
 初始化AI服务
============================================================
```

---

#### printToolResponse - 打印工具响应

```cpp
void printToolResponse(const AIToolResponse& response) {
    // 1️⃣ 打印请求ID
    std::cout << "请求ID: " << response.request_id << std::endl;

    // 2️⃣ 打印错误状态
    std::cout << "是否错误: " << (response.is_error ? "是" : "否") << std::endl;

    // 3️⃣ 打印结果或错误信息
    if (response.is_error) {
        std::cout << "错误信息: " << response.error_message << std::endl;
    } else {
        std::cout << "结果: " << response.result << std::endl;
    }

    // 4️⃣ 打印元数据（如果有）
    if (!response.metadata.empty()) {
        std::cout << "元数据:" << std::endl;
        for (const auto& pair : response.metadata) {
            std::cout << "  " << pair.first << ": " << pair.second << std::endl;
        }
    }
}
```

---

### 3.2 主函数 - 初始化

```cpp
int main() {
    std::cout << "=== AI-MCP集成示例 ===" << std::endl;

    // ========================================================================
    // 阶段1: 创建AIServiceProxy
    // ========================================================================

    // 1️⃣ 创建AI服务代理
    AIServiceProxy ai_proxy;

    printSeparator("初始化AI服务");

    // ========================================================================
    // 阶段2: 初始化AI服务
    // ========================================================================

    // 2️⃣ 初始化（连接到MCP Server）
    if (!ai_proxy.initialize("/root/mcp_server/build/mcp_server",
                            {"-n", "ai-integration-server",
                             "-l", "/tmp/mcp_logs",
                             "-p", "/root/mcp_server/plugins"})) {
        std::cerr << "❌ 初始化AI服务失败!" << std::endl;
        return 1;
    }

    std::cout << "✅ AI服务初始化成功!" << std::endl;

    // ========================================================================
    // 阶段3: 获取AI接口
    // ========================================================================

    // 3️⃣ 获取AI接口
    auto ai_interface = ai_proxy.getAIInterface();
    if (!ai_interface) {
        std::cerr << "❌ 获取AI接口失败!" << std::endl;
        return 1;
    }

    printSeparator("获取可用工具");

    // 4️⃣ 获取可用工具列表
    auto available_tools = ai_interface->getAvailableTools();
    std::cout << "可用工具数量: " << available_tools.size() << std::endl;

    for (const auto& tool : available_tools) {
        std::cout << "  - " << tool << std::endl;
    }

    // 5️⃣ 检查工具可用性
    if (available_tools.empty()) {
        std::cout << "⚠️  没有可用的工具，请检查MCP服务器是否正常运行" << std::endl;
        return 1;
    }
```

**关键点**：

- `AIServiceProxy` 封装 MCP Server 连接
- `initialize()` 需要 MCP Server 路径和参数
- `getAIInterface()` 返回统一的 AI 接口
- 错误检查完善

---

## 4️⃣ 5个测试场景

### 测试1: 同步调用 sleep 工具⭐

```cpp
printSeparator("测试工具调用");

// ========================================================================
// 测试1: 调用sleep工具
// ========================================================================

// 1️⃣ 检查工具是否存在
if (std::find(available_tools.begin(), available_tools.end(), "sleep") != available_tools.end()) {
    std::cout << "测试1: 调用sleep工具" << std::endl;

    // 2️⃣ 构建请求
    AIToolRequest sleep_request;
    sleep_request.tool_name = "sleep";
    sleep_request.arguments = R"({"milliseconds": 2000})";  // 睡眠2秒
    sleep_request.request_id = "sleep_test_001";
    sleep_request.metadata["test_type"] = "sleep_test";

    // 3️⃣ 计时开始
    auto start_time = std::chrono::high_resolution_clock::now();

    // 4️⃣ 同步调用
    AIToolResponse sleep_response = ai_interface->callTool(sleep_request);

    // 5️⃣ 计时结束
    auto end_time = std::chrono::high_resolution_clock::now();

    // 6️⃣ 计算耗时
    auto duration = std::chrono::duration_cast<std::chrono::milliseconds>(end_time - start_time);
    std::cout << "执行时间: " << duration.count() << " 毫秒" << std::endl;

    // 7️⃣ 打印响应
    printToolResponse(sleep_response);
}
```

**输出示例**：

```
测试1: 调用sleep工具
执行时间: 2005 毫秒
请求ID: sleep_test_001
是否错误: 否
结果: {"content":[{"type":"text","text":"Slept for 2000ms"}]}
元数据:
  test_type: sleep_test
```

---

### 测试2: 同步调用 weather 工具

```cpp
// ========================================================================
// 测试2: 调用weather工具
// ========================================================================

if (std::find(available_tools.begin(), available_tools.end(), "get_weather") != available_tools.end()) {
    std::cout << "\n测试2: 调用weather工具" << std::endl;

    // 1️⃣ 构建请求
    AIToolRequest weather_request;
    weather_request.tool_name = "get_weather";
    weather_request.arguments = R"({
        "city": "北京",
        "latitude": "39.9042",
        "longitude": "116.4074"
    })";
    weather_request.request_id = "weather_test_001";
    weather_request.metadata["test_type"] = "weather_test";
    weather_request.metadata["location"] = "北京";

    // 2️⃣ 调用工具
    AIToolResponse weather_response = ai_interface->callTool(weather_request);

    // 3️⃣ 打印响应
    printToolResponse(weather_response);
}
```

**输出示例**：

```
测试2: 调用weather工具
请求ID: weather_test_001
是否错误: 否
结果: {"temperature": 15, "condition": "Sunny", "humidity": 45}
元数据:
  test_type: weather_test
  location: 北京
```

---

### 测试3: 异步调用 sleep 工具⭐⭐⭐

```cpp
// ========================================================================
// 测试3: 异步工具调用
// ========================================================================

if (std::find(available_tools.begin(), available_tools.end(), "sleep") != available_tools.end()) {
    std::cout << "\n测试3: 异步调用sleep工具" << std::endl;

    // 1️⃣ 构建请求
    AIToolRequest async_request;
    async_request.tool_name = "sleep";
    async_request.arguments = R"({"milliseconds": 1500})";
    async_request.request_id = "async_sleep_test_001";
    async_request.metadata["test_type"] = "async_test";

    std::cout << "开始异步调用..." << std::endl;
    auto async_start = std::chrono::high_resolution_clock::now();

    // 2️⃣ 异步调用（Lambda回调）
    ai_interface->callToolAsync(async_request, [async_start](const AIToolResponse& response) {
        // 回调函数在工具完成时执行

        // 2.1 计算耗时
        auto async_end = std::chrono::high_resolution_clock::now();
        auto async_duration = std::chrono::duration_cast<std::chrono::milliseconds>(async_end - async_start);

        std::cout << "异步调用完成，执行时间: " << async_duration.count() << " 毫秒" << std::endl;

        // 2.2 打印响应
        printToolResponse(response);
    });

    // 3️⃣ 等待异步调用完成（主线程继续）
    std::this_thread::sleep_for(std::chrono::seconds(3));
}
```

**输出示例**：

```
测试3: 异步调用sleep工具
开始异步调用...
(主线程继续...)
异步调用完成，执行时间: 1503 毫秒
请求ID: async_sleep_test_001
是否错误: 否
结果: {"content":[{"type":"text","text":"Slept for 1500ms"}]}
元数据:
  test_type: async_test
```

**关键点**：

- `callToolAsync()` 立即返回
- 回调在完成时执行（可能在不同线程）
- 主线程可以继续执行其他任务

---

### 测试4: 错误处理⭐

```cpp
// ========================================================================
// 测试4: 错误处理
// ========================================================================

std::cout << "\n测试4: 错误处理测试" << std::endl;

// 1️⃣ 调用不存在的工具
AIToolRequest error_request;
error_request.tool_name = "nonexistent_tool";  // 不存在的工具
error_request.arguments = R"({})";
error_request.request_id = "error_test_001";

// 2️⃣ 调用工具（预期失败）
AIToolResponse error_response = ai_interface->callTool(error_request);

// 3️⃣ 打印错误响应
printToolResponse(error_response);
```

**输出示例**：

```
测试4: 错误处理测试
请求ID: error_test_001
是否错误: 是
错误信息: Tool not found: nonexistent_tool
```

---

### 测试5: 参数验证

```cpp
// ========================================================================
// 测试5: 参数验证
// ========================================================================

if (std::find(available_tools.begin(), available_tools.end(), "get_weather") != available_tools.end()) {
    std::cout << "\n测试5: 参数验证测试" << std::endl;

    // 1️⃣ 构建无效参数请求
    AIToolRequest invalid_request;
    invalid_request.tool_name = "get_weather";
    invalid_request.arguments = R"({"invalid_param": "test"})";  // 缺少必需参数
    invalid_request.request_id = "validation_test_001";

    // 2️⃣ 调用工具（预期失败）
    AIToolResponse validation_response = ai_interface->callTool(invalid_request);

    // 3️⃣ 打印验证错误
    printToolResponse(validation_response);
}
```

**输出示例**：

```
测试5: 参数验证测试
请求ID: validation_test_001
是否错误: 是
错误信息: Missing required parameter: city
```

---

### 4.6 服务状态检查与清理

```cpp
printSeparator("服务状态检查");

// ========================================================================
// 检查服务状态
// ========================================================================

// 1️⃣ 检查服务可用性
std::cout << "AI服务可用: " << (ai_proxy.isServiceAvailable() ? "是" : "否") << std::endl;

// 2️⃣ 检查接口初始化
std::cout << "AI接口初始化: " << (ai_interface->isInitialized() ? "是" : "否") << std::endl;

// 3️⃣ 获取可用服务列表
auto services = ai_proxy.getAvailableServices();
std::cout << "可用服务数量: " << services.size() << std::endl;
for (const auto& service : services) {
    std::cout << "  - " << service << std::endl;
}

printSeparator("清理资源");

// ========================================================================
// 关闭服务
// ========================================================================

// 4️⃣ 关闭AI服务
ai_proxy.shutdown();
std::cout << "✅ AI服务已关闭" << std::endl;

std::cout << "\n=== 集成测试完成 ===" << std::endl;
return 0;
```

---

## 5️⃣ 运行示例

### 5.1 编译

```bash
# 使用 CMake
cmake --build build --target ai_mcp_integration_example

# 直接编译（如果需要）
g++ -std=c++17 \
    examples/ai_mcp_integration_example.cpp \
    -o ai_mcp_integration_example \
    -I./mcp/include \
    -L./build/mcp \
    -lmcp \
    -lpthread
```

---

### 5.2 运行

```bash
./build/examples/ai_mcp_integration_example
```

**完整输出示例**：

```
=== AI-MCP集成示例 ===

============================================================
 初始化AI服务
============================================================
✅ AI服务初始化成功!

============================================================
 获取可用工具
============================================================
可用工具数量: 5
  - sleep
  - get_weather
  - calculator
  - http_get
  - file_read

============================================================
 测试工具调用
============================================================
测试1: 调用sleep工具
执行时间: 2005 毫秒
请求ID: sleep_test_001
是否错误: 否
结果: {"content":[{"type":"text","text":"Slept for 2000ms"}]}
元数据:
  test_type: sleep_test

测试2: 调用weather工具
请求ID: weather_test_001
是否错误: 否
结果: {"temperature": 15, "condition": "Sunny", "humidity": 45}
元数据:
  test_type: weather_test
  location: 北京

测试3: 异步调用sleep工具
开始异步调用...
异步调用完成，执行时间: 1503 毫秒
请求ID: async_sleep_test_001
是否错误: 否
结果: {"content":[{"type":"text","text":"Slept for 1500ms"}]}
元数据:
  test_type: async_test

测试4: 错误处理测试
请求ID: error_test_001
是否错误: 是
错误信息: Tool not found: nonexistent_tool

测试5: 参数验证测试
请求ID: validation_test_001
是否错误: 是
错误信息: Missing required parameter: city

============================================================
 服务状态检查
============================================================
AI服务可用: 是
AI接口初始化: 是
可用服务数量: 3
  - tool
  - prompt
  - resource

============================================================
 清理资源
============================================================
✅ AI服务已关闭

=== 集成测试完成 ===
```

---

## 📝 总结

**ai_mcp_integration_example.cpp 核心要点**：

1. **AIServiceProxy 使用**：
   - 创建：`AIServiceProxy ai_proxy;`
   - 初始化：`ai_proxy.initialize(server_path, args)`
   - 获取接口：`ai_proxy.getAIInterface()`
   - 关闭：`ai_proxy.shutdown()`

2. **AIInterface 使用**：
   - 获取工具：`getAvailableTools()`
   - 同步调用：`callTool(request)`
   - 异步调用：`callToolAsync(request, callback)`
   - 状态检查：`isInitialized()`

3. **5个测试场景**：
   - ✅ 测试1: sleep工具（同步，计时）
   - ✅ 测试2: weather工具（同步，元数据）
   - ✅ 测试3: sleep工具（异步，回调）
   - ✅ 测试4: 错误处理（不存在的工具）
   - ✅ 测试5: 参数验证（无效参数）

4. **关键特性**：
   - **元数据支持** (`metadata`)
   - **请求ID追踪** (`request_id`)
   - **异步回调** (`callToolAsync`)
   - **错误处理** (`is_error`, `error_message`)

5. **最佳实践**：
   - 工具存在性检查 (`std::find`)
   - 详细的错误检查
   - 清晰的输出格式
   - 资源清理 (`shutdown`)

**对比 rag_mcp_example**：

| 特性   | rag_mcp_example     | ai_mcp_integration_example |
| ------ | ------------------- | -------------------------- |
| 层级   | MCPAgentIntegration | AIServiceProxy             |
| 焦点   | RAG智能检索         | AI接口集成                 |
| 测试   | 智能工具选择        | 工具调用测试               |
| 异步   | 支持                | 支持                       |
| 元数据 | -                   | ✅ 支持                    |

**适用场景**：

- AI Agent 开发
- 工具调用测试
- MCP 服务集成
- 异步操作演示
