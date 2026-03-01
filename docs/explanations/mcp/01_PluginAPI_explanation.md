# PluginAPI.h 模块详解

**文件路径**: `mcp_server_integrated/src/interface/PluginAPI.h`  
**行数**: 93行  
**模块类型**: 基础设施层 - 接口定义  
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

`PluginAPI.h` 是整个 MCP 插件系统的**基石**，定义了插件与 MCP Server 之间的契约。它位于架构的最底层，是一个纯接口定义文件。

**在架构中的位置**：

```mermaid
graph TD
    A[MCP Server] --> B[PluginAPI.h 接口定义]
    B --> C[Calculator Plugin]
    B --> D[Weather Plugin]
    B --> E[Custom Plugins...]

    style B fill:#f9f,stroke:#333,stroke-width:4px
```

### 1.2 核心职责

`PluginAPI.h` 的核心职责包括：

1. **定义插件类型** (`PluginType`)
   - TOOLS: 工具类插件（如计算器、天气查询）
   - PROMPTS: 提示词模板插件
   - RESOURCES: 资源访问插件

2. **定义插件能力结构** (`PluginTool`, `PluginPrompt`, `PluginResource`)
   - 描述插件提供的具体功能
   - 定义参数格式（JSON Schema）

3. **定义插件生命周期接口** (`PluginAPI`)
   - 初始化 (`Initialize`)
   - 请求处理 (`HandleRequest`)
   - 关闭清理 (`Shutdown`)

4. **定义导出函数规范**
   - 插件创建函数 (`CreatePlugin`)
   - 插件销毁函数 (`DestroyPlugin`)

### 1.3 设计目标

**为什么要这样设计？**

1. **跨平台兼容性**
   - 使用 C 风格的接口（extern "C"）
   - 避免 C++ ABI 兼容性问题
   - 支持不同编译器编译的插件

2. **动态加载支持**
   - 通过动态库（.so/.dll）加载插件
   - 运行时发现和加载插件
   - 无需重新编译 Server

3. **清晰的职责边界**
   - Server 只需知道接口，不需要关心实现
   - 插件开发者只需实现接口即可

4. **可扩展性**
   - 新增插件类型只需修改枚举
   - 向后兼容老版本插件

### 1.4 依赖关系

**依赖分析**：

```
PluginAPI.h
  ├─ 无外部依赖（纯接口定义）
  └─ 被依赖：
      ├─ PluginsLoader.h/cpp (加载插件)
      ├─ Server.h/cpp (调用插件)
      └─ 所有插件实现 (Calculator.cpp, Weather.cpp, etc.)
```

**Mermaid 依赖图**：

```mermaid
graph LR
    A[PluginAPI.h] --> B[PluginsLoader]
    A --> C[Server]
    A --> D[Calculator Plugin]
    A --> E[Weather Plugin]
    A --> F[Custom Plugins]

    B --> C
    D --> C
    E --> C
    F --> C
```

---

## 2️⃣ 接口定义

### 2.1 数据结构

#### 2.1.1 插件类型枚举 (`PluginType`)

```cpp
typedef enum {
    PLUGIN_TYPE_TOOLS = 0,      // 工具类插件
    PLUGIN_TYPE_PROMPTS = 1,    // 提示词模板插件
    PLUGIN_TYPE_RESOURCES = 2   // 资源访问插件
} PluginType;
```

**设计说明**：

- 使用枚举值 0/1/2，便于数组索引
- 可扩展，未来可添加新类型（如 PLUGIN_TYPE_AGENTS）

**使用场景**：

```cpp
// Server 根据插件类型分组
std::vector<PluginAPI*> tool_plugins;
std::vector<PluginAPI*> prompt_plugins;

for (auto& plugin : all_plugins) {
    switch (plugin->GetType()) {
        case PLUGIN_TYPE_TOOLS:
            tool_plugins.push_back(plugin);
            break;
        case PLUGIN_TYPE_PROMPTS:
            prompt_plugins.push_back(plugin);
            break;
        // ...
    }
}
```

---

#### 2.1.2 工具定义结构 (`PluginTool`)

```cpp
typedef struct {
    const char* name;           // 工具名称，如 "calculator"
    const char* description;    // 工具描述，如 "Evaluates a mathematical expression"
    const char* inputSchema;    // JSON Schema 格式的参数定义
} PluginTool;
```

**字段详解**：

| 字段          | 类型          | 说明                       | 示例                                    |
| ------------- | ------------- | -------------------------- | --------------------------------------- |
| `name`        | `const char*` | 工具的唯一标识符           | `"calculator"`, `"weather_query"`       |
| `description` | `const char*` | 工具的功能描述             | `"Evaluates a mathematical expression"` |
| `inputSchema` | `const char*` | JSON Schema 格式的参数定义 | `{"type":"object","properties":{...}}`  |

**JSON Schema 示例**：

```json
{
  "type": "object",
  "properties": {
    "expression": {
      "type": "string",
      "description": "The mathematical expression to evaluate"
    }
  },
  "required": ["expression"]
}
```

**为什么使用 `const char*` 而不是 `std::string`？**

- C 风格接口，跨编译器兼容
- 避免 C++ ABI 问题（不同编译器的 std::string 内存布局可能不同）
- 插件和 Server 可能使用不同的 C++ 标准库版本

---

#### 2.1.3 提示词模板结构 (`PluginPrompt`)

```cpp
typedef struct {
    const char* name;           // 提示词模板名称
    const char* description;    // 模板描述
    const char* arguments;      // 模板参数（JSON Schema）
} PluginPrompt;
```

**使用场景**：

- 提供预定义的提示词模板
- 支持参数化的提示词生成

**示例**：

```cpp
PluginPrompt prompt = {
    "code_review",
    "Generate a code review prompt",
    R"({
        "type": "object",
        "properties": {
            "language": {"type": "string"},
            "code": {"type": "string"}
        }
    })"
};
```

---

#### 2.1.4 资源定义结构 (`PluginResource`)

```cpp
typedef struct {
    const char* uri;            // 资源 URI，如 "file:///path/to/data"
    const char* name;           // 资源名称
    const char* description;    // 资源描述
    const char* mimeType;       // MIME 类型，如 "application/json"
} PluginResource;
```

**使用场景**：

- 访问文件系统资源
- 访问数据库资源
- 访问 API 资源

**示例**：

```cpp
PluginResource resource = {
    "file:///data/weather_stations.json",
    "weather_stations",
    "List of weather monitoring stations",
    "application/json"
};
```

---

### 2.2 核心接口 (`PluginAPI`)

`PluginAPI` 是整个插件系统的核心接口，定义了插件的完整生命周期和功能。

```cpp
typedef struct PluginAPI {
    // === 基本信息 ===
    const char* (*GetName)();
    const char* (*GetVersion)();
    PluginType (*GetType)();

    // === 生命周期管理 ===
    int (*Initialize)();
    void (*Shutdown)();

    // === 请求处理 ===
    char* (*HandleRequest)(const char* request);

    // === 工具类插件接口 ===
    int (*GetToolCount)();
    const PluginTool* (*GetTool)(int index);

    // === 提示词类插件接口 ===
    int (*GetPromptCount)();
    const PluginPrompt* (*GetPrompt)(int index);

    // === 资源类插件接口 ===
    int (*GetResourceCount)();
    const PluginResource* (*GetResource)(int index);
} PluginAPI;
```

#### 函数指针详解

**1. 基本信息函数**

```cpp
const char* (*GetName)();
```

- **作用**：返回插件名称
- **返回值**：插件名称字符串（如 "Calculator Plugin"）
- **调用时机**：插件加载时

```cpp
const char* (*GetVersion)();
```

- **作用**：返回插件版本号
- **返回值**：版本字符串（如 "1.0.0"）
- **用途**：版本兼容性检查

```cpp
PluginType (*GetType)();
```

- **作用**：返回插件类型
- **返回值**：`PLUGIN_TYPE_TOOLS` / `PLUGIN_TYPE_PROMPTS` / `PLUGIN_TYPE_RESOURCES`
- **用途**：Server 根据类型分组插件

---

**2. 生命周期函数**

```cpp
int (*Initialize)();
```

- **作用**：初始化插件
- **返回值**：0 表示成功，非 0 表示失败
- **调用时机**：插件加载后立即调用
- **用途**：
  - 分配资源
  - 加载配置
  - 建立连接

```cpp
void (*Shutdown)();
```

- **作用**：关闭插件
- **返回值**：无
- **调用时机**：Server 关闭前或插件卸载时
- **用途**：
  - 释放资源
  - 关闭连接
  - 保存状态

---

**3. 请求处理函数**

```cpp
char* (*HandleRequest)(const char* request);
```

- **作用**：处理 JSON-RPC 格式的请求
- **参数**：`request` - JSON 格式的请求字符串
- **返回值**：JSON 格式的响应字符串（需调用者释放内存）
- **请求格式**：
  ```json
  {
    "jsonrpc": "2.0",
    "id": "1",
    "method": "tools/call",
    "params": {
      "name": "calculator",
      "arguments": { "expression": "1+7" }
    }
  }
  ```
- **响应格式**：
  ```json
  {
    "jsonrpc": "2.0",
    "id": "1",
    "result": {
      "content": [{ "type": "text", "text": "8" }]
    }
  }
  ```

⚠️ **内存管理注意事项**：

- 返回的字符串需要调用者使用 `free()` 释放
- 插件内部通常使用 `strdup()` 或 `malloc()` 分配内存

---

**4. 工具枚举函数**

```cpp
int (*GetToolCount)();
```

- **作用**：返回插件提供的工具数量
- **返回值**：工具数量（>= 0）

```cpp
const PluginTool* (*GetTool)(int index);
```

- **作用**：获取指定索引的工具定义
- **参数**：`index` - 工具索引（0 到 GetToolCount()-1）
- **返回值**：指向 `PluginTool` 结构的指针

**使用示例**：

```cpp
int tool_count = plugin->GetToolCount();
for (int i = 0; i < tool_count; i++) {
    const PluginTool* tool = plugin->GetTool(i);
    std::cout << "Tool: " << tool->name << std::endl;
    std::cout << "Description: " << tool->description << std::endl;
}
```

---

### 2.3 导出函数规范

```cpp
#ifdef _WIN32
#define PLUGIN_API __declspec(dllexport)
#else
#define PLUGIN_API __attribute__((visibility("default")))
#endif

extern "C" {
    PLUGIN_API PluginAPI* CreatePlugin();
    PLUGIN_API void DestroyPlugin(PluginAPI* plugin);
}
```

**宏定义说明**：

| 平台      | 宏定义                                   | 作用           |
| --------- | ---------------------------------------- | -------------- |
| Windows   | `__declspec(dllexport)`                  | 导出 DLL 符号  |
| Linux/Mac | `__attribute__((visibility("default")))` | 导出共享库符号 |

**为什么使用 `extern "C"`？**

- 禁用 C++ 名称修饰（Name Mangling）
- 确保函数名在动态库中可被 `dlsym` 查找到
- 提高跨编译器兼容性

**C++ 名称修饰示例**：

```cpp
// 没有 extern "C"
void CreatePlugin();  // 编译后可能变成 _Z12CreatePluginv

// 有 extern "C"
extern "C" void CreatePlugin();  // 编译后仍然是 CreatePlugin
```

---

## 3️⃣ 核心实现

### 3.1 插件实现模式

虽然 `PluginAPI.h` 只是接口定义，但我们可以看看典型的实现模式：

```cpp
// 插件实现示例（Calculator.cpp）
#include "PluginAPI.h"
#include <cstring>
#include <cstdlib>

// 1. 定义工具（静态数组）
static PluginTool tools[] = {
    {
        "calculator",
        "Evaluates a mathematical expression",
        R"({
            "type": "object",
            "properties": {
                "expression": {"type": "string"}
            },
            "required": ["expression"]
        })"
    }
};

// 2. 实现接口函数
static const char* GetNameImpl() {
    return "Calculator Plugin";
}

static const char* GetVersionImpl() {
    return "1.0.0";
}

static PluginType GetTypeImpl() {
    return PLUGIN_TYPE_TOOLS;
}

static int InitializeImpl() {
    // 初始化逻辑
    return 0;  // 成功
}

static void ShutdownImpl() {
    // 清理逻辑
}

static char* HandleRequestImpl(const char* request) {
    // 解析请求
    // 执行计算
    // 构造响应
    char* response = strdup(R"({"jsonrpc":"2.0","id":"1","result":{"content":[{"type":"text","text":"8"}]}})");
    return response;
}

static int GetToolCountImpl() {
    return sizeof(tools) / sizeof(PluginTool);
}

static const PluginTool* GetToolImpl(int index) {
    if (index < 0 || index >= GetToolCountImpl()) {
        return nullptr;
    }
    return &tools[index];
}

// 3. 创建 PluginAPI 实例（静态）
static PluginAPI pluginAPI = {
    GetNameImpl,
    GetVersionImpl,
    GetTypeImpl,
    InitializeImpl,
    ShutdownImpl,
    HandleRequestImpl,
    GetToolCountImpl,
    GetToolImpl,
    nullptr,  // GetPromptCount
    nullptr,  // GetPrompt
    nullptr,  // GetResourceCount
    nullptr   // GetResource
};

// 4. 导出函数
extern "C" PLUGIN_API PluginAPI* CreatePlugin() {
    return &pluginAPI;
}

extern "C" PLUGIN_API void DestroyPlugin(PluginAPI* plugin) {
    // 清理（如果需要）
}
```

### 3.2 内存管理策略

**关键点**：

1. **工具定义使用静态数组**
   - 生命周期与插件相同
   - 无需动态分配/释放

2. **HandleRequest 返回值需要动态分配**
   - 使用 `strdup()` 或 `malloc()` 分配
   - 调用者负责释放（使用 `free()`）

3. **PluginAPI 实例使用静态变量**
   - 避免内存泄漏
   - 简化 `DestroyPlugin` 的实现

---

## 4️⃣ 线程安全与并发

### 4.1 线程安全分析

**PluginAPI.h 本身不涉及线程安全**（只是接口定义），但插件实现需要考虑：

**场景 1：多个线程同时调用同一个插件**

```cpp
// MCP Server 可能在多个线程中调用 HandleRequest
std::thread t1([&]() { plugin->HandleRequest(req1); });
std::thread t2([&]() { plugin->HandleRequest(req2); });
```

**解决方案**：

```cpp
// 插件内部需要加锁
static std::mutex request_mutex;

static char* HandleRequestImpl(const char* request) {
    std::lock_guard<std::mutex> lock(request_mutex);
    // 处理请求
    return response;
}
```

**场景 2：插件初始化和关闭**

- `Initialize()` 和 `Shutdown()` 通常只调用一次
- MCP Server 需要确保线程安全

---

## 5️⃣ 性能考量

### 5.1 接口设计的性能影响

**1. 函数指针调用开销**

- 间接调用，无法内联
- 但开销相对于业务逻辑可忽略

**2. 字符串拷贝开销**

- `HandleRequest` 需要拷贝输入和输出
- **优化建议**：
  - 使用字符串池
  - 批量处理请求

**3. 动态库加载性能**

- 使用 `RTLD_LAZY` 延迟符号解析
- 预加载常用插件

---

## 6️⃣ 使用示例

### 6.1 Server 端使用插件

```cpp
// 1. 加载插件
void* handle = dlopen("./plugins/calculator.so", RTLD_LAZY);
auto createFunc = (PluginAPI* (*)()) dlsym(handle, "CreatePlugin");
PluginAPI* plugin = createFunc();

// 2. 初始化插件
if (plugin->Initialize() != 0) {
    std::cerr << "Failed to initialize plugin\n";
    return;
}

// 3. 获取工具列表
int tool_count = plugin->GetToolCount();
for (int i = 0; i < tool_count; i++) {
    const PluginTool* tool = plugin->GetTool(i);
    std::cout << "Tool: " << tool->name << "\n";
}

// 4. 调用工具
const char* request = R"({
    "jsonrpc": "2.0",
    "id": "1",
    "method": "tools/call",
    "params": {
        "name": "calculator",
        "arguments": {"expression": "1+7"}
    }
})";

char* response = plugin->HandleRequest(request);
std::cout << "Response: " << response << "\n";
free(response);  // 释放内存

// 5. 关闭插件
plugin->Shutdown();
auto destroyFunc = (void (*)(PluginAPI*)) dlsym(handle, "DestroyPlugin");
destroyFunc(plugin);
dlclose(handle);
```

---

## 7️⃣ 设计模式与最佳实践

### 7.1 使用的设计模式

**1. 工厂模式 (Factory Pattern)**

```cpp
extern "C" PLUGIN_API PluginAPI* CreatePlugin() {
    return &pluginAPI;  // 工厂函数创建插件实例
}
```

**作用**：

- 统一插件创建接口
- 隐藏内部实现细节

---

**2. 策略模式 (Strategy Pattern)**

```cpp
PluginAPI plugin = {
    GetNameImpl,        // 策略 1
    GetVersionImpl,     // 策略 2
    // ...
};
```

**作用**：

- 不同插件可以有不同的实现策略
- MCP Server 通过统一接口调用

---

**3. 接口隔离原则 (Interface Segregation)**

```cpp
// 工具类插件只需实现工具相关接口
static PluginAPI pluginAPI = {
    // ...
    GetToolCountImpl,
    GetToolImpl,
    nullptr,  // 不实现 Prompt 接口
    nullptr,
    nullptr,  // 不实现 Resource 接口
    nullptr
};
```

---

### 7.2 最佳实践

**✅ DO**：

1. 使用静态数组存储工具定义
2. `HandleRequest` 返回值使用 `strdup()`
3. 实现完整的错误处理
4. 添加详细的日志

**❌ DON'T**：

1. 不要在 `GetTool()` 中动态分配内存
2. 不要在 `HandleRequest()` 中使用全局变量（除非加锁）
3. 不要忘记释放 `HandleRequest()` 返回的内存
4. 不要在 `Initialize()` 中阻塞太久

---

### 7.3 常见错误

**错误 1：忘记导出符号**

```cpp
// ❌ 错误
PluginAPI* CreatePlugin() { ... }

// ✅ 正确
extern "C" PLUGIN_API PluginAPI* CreatePlugin() { ... }
```

**错误 2：内存泄漏**

```cpp
// ❌ 错误
char* response = plugin->HandleRequest(req);
// 忘记 free(response)

// ✅ 正确
char* response = plugin->HandleRequest(req);
processResponse(response);
free(response);
```

**错误 3：返回栈上的字符串**

```cpp
// ❌ 错误
static char* HandleRequestImpl(const char* request) {
    char buffer[256];
    sprintf(buffer, "{\"result\": 123}");
    return buffer;  // 返回栈上的内存，危险！
}

// ✅ 正确
static char* HandleRequestImpl(const char* request) {
    return strdup("{\"result\": 123}");
}
```

---

## 8️⃣ 测试与验证

### 8.1 单元测试

```cpp
// 测试插件加载
TEST(PluginAPITest, LoadPlugin) {
    void* handle = dlopen("./plugins/calculator.so", RTLD_LAZY);
    ASSERT_NE(handle, nullptr);

    auto createFunc = (PluginAPI* (*)()) dlsym(handle, "CreatePlugin");
    ASSERT_NE(createFunc, nullptr);

    PluginAPI* plugin = createFunc();
    ASSERT_NE(plugin, nullptr);

    dlclose(handle);
}

// 测试插件初始化
TEST(PluginAPITest, Initialize) {
    PluginAPI* plugin = loadPlugin("calculator");
    int result = plugin->Initialize();
    EXPECT_EQ(result, 0);  // 初始化成功
    plugin->Shutdown();
}

// 测试工具枚举
TEST(PluginAPITest, EnumerateTools) {
    PluginAPI* plugin = loadPlugin("calculator");
    plugin->Initialize();

    int count = plugin->GetToolCount();
    EXPECT_GT(count, 0);

    for (int i = 0; i < count; i++) {
        const PluginTool* tool = plugin->GetTool(i);
        ASSERT_NE(tool, nullptr);
        EXPECT_NE(tool->name, nullptr);
        EXPECT_NE(tool->description, nullptr);
    }

    plugin->Shutdown();
}

// 测试请求处理
TEST(PluginAPITest, HandleRequest) {
    PluginAPI* plugin = loadPlugin("calculator");
    plugin->Initialize();

    const char* request = R"({
        "jsonrpc": "2.0",
        "id": "1",
        "method": "tools/call",
        "params": {
            "name": "calculator",
            "arguments": {"expression": "1+7"}
        }
    })";

    char* response = plugin->HandleRequest(request);
    ASSERT_NE(response, nullptr);

    // 解析响应并验证
    json j = json::parse(response);
    EXPECT_EQ(j["jsonrpc"], "2.0");
    EXPECT_EQ(j["id"], "1");
    EXPECT_TRUE(j.contains("result"));

    free(response);
    plugin->Shutdown();
}
```

---

## 9️⃣ 扩展性与可维护性

### 9.1 扩展点

**1. 新增插件类型**

```cpp
typedef enum {
    PLUGIN_TYPE_TOOLS = 0,
    PLUGIN_TYPE_PROMPTS = 1,
    PLUGIN_TYPE_RESOURCES = 2,
    PLUGIN_TYPE_AGENTS = 3,     // 新增：Agent 类插件
    PLUGIN_TYPE_WORKFLOWS = 4   // 新增：工作流插件
} PluginType;
```

**2. 新增插件接口**

```cpp
typedef struct PluginAPI {
    // 现有接口...

    // 新增：Agent 相关接口
    int (*GetAgentCount)();
    const PluginAgent* (*GetAgent)(int index);
} PluginAPI;
```

### 9.2 版本兼容性

**向后兼容策略**：

1. 新增接口放在结构体末尾
2. 检查版本号，使用不同的调用路径
3. 提供默认实现（nullptr）

```cpp
// 检查版本兼容性
const char* version = plugin->GetVersion();
if (strcmp(version, "2.0.0") >= 0) {
    // 使用新接口
    if (plugin->GetAgentCount) {
        int agent_count = plugin->GetAgentCount();
    }
} else {
    // 使用旧接口
}
```

---

## 🔟 参考资料

### 10.1 相关文档

- [MCP Plugin Development Guide](../../docs/mcp-plugin-development.md)
- [MCP Server Architecture](../../docs/mcp-server-architecture.md)
- [JSON Schema Specification](https://json-schema.org/)

### 10.2 相关代码

- **依赖模块**：无（纯接口定义）
- **被依赖模块**：
  - [PluginsLoader.h](../loader/PluginsLoader.h) - 插件加载器
  - [Server.h](../server/Server.h) - MCP 服务器
- **实现示例**：
  - [Calculator.cpp](../../plugins/calculator/Calculator.cpp)
  - [Weather.cpp](../../plugins/weather/Weather.cpp)

### 10.3 外部依赖

- **动态库加载**：
  - Linux/Mac: `dlopen`, `dlsym`, `dlclose`
  - Windows: `LoadLibrary`, `GetProcAddress`, `FreeLibrary`
- **JSON 解析**：[nlohmann/json](https://github.com/nlohmann/json)

---

## 📚 技术八股文

### Q1: 什么是 C++ 名称修饰（Name Mangling）？为什么要使用 `extern "C"`？

**答**：

**名称修饰（Name Mangling）**是 C++ 编译器为了支持函数重载而对函数名进行的编码转换。

**示例**：

```cpp
// C++ 代码
void foo(int x);
void foo(double x);  // 函数重载

// 编译后的符号（GCC）
_Z3fooi  // void foo(int)
_Z3food  // void foo(double)
```

**问题**：

1. 不同编译器的修饰规则不同（GCC、MSVC、Clang）
2. `dlsym()` 无法找到修饰后的符号
3. C 和 C++ 互相调用困难

**解决方案**：

```cpp
extern "C" {
    PluginAPI* CreatePlugin();  // 编译后仍然是 CreatePlugin
}
```

**`extern "C"` 的作用**：

- 禁用名称修饰
- 使用 C 的调用约定（Calling Convention）
- 确保符号名在动态库中可被查找

---

### Q2: 动态库加载的完整流程是什么？

**答**：

**Linux/Mac 系统** (`dlopen`/`dlsym`/`dlclose`)：

```cpp
// 1. 加载动态库
void* handle = dlopen("./libplugin.so", RTLD_LAZY);
if (!handle) {
    std::cerr << "Failed to load: " << dlerror() << std::endl;
    return;
}

// 2. 查找符号
typedef PluginAPI* (*CreateFunc)();
CreateFunc createFunc = (CreateFunc) dlsym(handle, "CreatePlugin");
if (!createFunc) {
    std::cerr << "Symbol not found: " << dlerror() << std::endl;
    dlclose(handle);
    return;
}

// 3. 调用函数
PluginAPI* plugin = createFunc();

// 4. 使用插件
plugin->Initialize();
// ...
plugin->Shutdown();

// 5. 卸载动态库
dlclose(handle);
```

**加载选项**：

- `RTLD_LAZY`: 延迟符号解析（用到时才解析）
- `RTLD_NOW`: 立即解析所有符号
- `RTLD_LOCAL`: 符号仅在本库可见
- `RTLD_GLOBAL`: 符号对后续加载的库可见

**Windows 系统** (`LoadLibrary`/`GetProcAddress`/`FreeLibrary`)：

```cpp
HMODULE handle = LoadLibrary("plugin.dll");
auto createFunc = (PluginAPI* (*)()) GetProcAddress(handle, "CreatePlugin");
PluginAPI* plugin = createFunc();
// ...
FreeLibrary(handle);
```

---

### Q3: 为什么使用函数指针表而不是虚函数？

**答**：

**函数指针表方式**：

```cpp
typedef struct PluginAPI {
    const char* (*GetName)();
    int (*Initialize)();
    // ...
} PluginAPI;
```

**虚函数方式**：

```cpp
class IPlugin {
public:
    virtual const char* GetName() = 0;
    virtual int Initialize() = 0;
    // ...
};
```

**对比分析**：

| 特性           | 函数指针表            | 虚函数                            |
| -------------- | --------------------- | --------------------------------- |
| **ABI 兼容性** | ✅ 好（C 接口）       | ❌ 差（C++ ABI 不统一）           |
| **跨编译器**   | ✅ 支持               | ❌ 不同编译器 vtable 布局可能不同 |
| **性能**       | ✅ 相同               | ✅ 相同                           |
| **类型安全**   | ❌ 弱（需要强制转换） | ✅ 强                             |
| **可维护性**   | ❌ 手动管理           | ✅ 编译器自动                     |

**为什么选择函数指针表？**

1. **跨平台兼容性**：C 接口在所有平台和编译器上都兼容
2. **动态库加载**：`dlsym` 只能查找 C 符号
3. **版本兼容**：更容易保持向后兼容

---

### Q4: JSON Schema 是什么？如何使用？

**答**：

**JSON Schema** 是一种用于描述 JSON 数据结构的规范。

**基本示例**：

```json
{
  "type": "object",
  "properties": {
    "name": {
      "type": "string",
      "description": "User's name"
    },
    "age": {
      "type": "integer",
      "minimum": 0,
      "maximum": 120
    },
    "email": {
      "type": "string",
      "format": "email"
    }
  },
  "required": ["name", "email"]
}
```

**数据类型**：

- `string`: 字符串
- `number`: 数字（浮点数）
- `integer`: 整数
- `boolean`: 布尔值
- `array`: 数组
- `object`: 对象
- `null`: 空值

**验证约束**：

- `minimum` / `maximum`: 数字范围
- `minLength` / `maxLength`: 字符串长度
- `pattern`: 正则表达式
- `enum`: 枚举值
- `format`: 格式（email、uri、date-time 等）

**在 MCP 中的使用**：

```cpp
PluginTool tool = {
    "calculator",
    "Evaluates a mathematical expression",
    R"({
        "type": "object",
        "properties": {
            "expression": {
                "type": "string",
                "description": "Mathematical expression",
                "pattern": "^[0-9+\\-*/().\\s]+$"
            }
        },
        "required": ["expression"]
    })"
};
```

---

### Q5: 插件系统中的内存管理有哪些注意事项？

**答**：

**关键原则**：**谁分配，谁释放**

**场景 1：插件返回字符串**

```cpp
// 插件端
char* HandleRequestImpl(const char* request) {
    // ✅ 正确：使用 strdup 分配内存
    return strdup(R"({"result": "success"})");

    // ❌ 错误：返回栈上的内存
    // char buffer[256];
    // sprintf(buffer, "{...}");
    // return buffer;  // 危险！
}

// Server 端
char* response = plugin->HandleRequest(request);
processResponse(response);
free(response);  // 必须释放
```

**场景 2：传递静态数据**

```cpp
// 插件端
static PluginTool tools[] = {
    {"calculator", "...", "..."}
};

const PluginTool* GetToolImpl(int index) {
    // ✅ 返回静态数组的指针，无需释放
    return &tools[index];
}

// Server 端
const PluginTool* tool = plugin->GetTool(0);
// 无需释放，tool 指向插件内部的静态数据
```

**场景 3：跨边界分配**
⚠️ **危险**：插件和 Server 可能使用不同的内存分配器

```cpp
// 避免跨边界 new/delete
// ❌ 插件中 new，Server 中 delete
char* ptr = new char[256];  // 插件中分配
// Server 中 delete[] ptr;  // 可能崩溃！

// ✅ 使用 malloc/free
char* ptr = (char*)malloc(256);  // 插件中分配
// Server 中 free(ptr);  // 安全
```

**最佳实践**：

1. 使用 `malloc`/`free` 或 `strdup`
2. 明确文档说明内存责任
3. 提供配对的分配/释放函数

---

### Q6: 如何实现版本兼容的插件接口？

**答**：

**策略 1：接口末尾扩展**

```cpp
// v1.0 接口
typedef struct PluginAPI_v1 {
    const char* (*GetName)();
    const char* (*GetVersion)();
    // ...
} PluginAPI_v1;

// v2.0 接口（在末尾添加）
typedef struct PluginAPI_v2 {
    const char* (*GetName)();
    const char* (*GetVersion)();
    // ... v1.0 的所有接口 ...

    // 新增接口
    int (*GetAgentCount)();
    const PluginAgent* (*GetAgent)(int index);
} PluginAPI_v2;
```

**策略 2：版本检查**

```cpp
PluginAPI* plugin = CreatePlugin();
const char* version = plugin->GetVersion();

if (strcmp(version, "2.0.0") >= 0) {
    // 强制转换为 v2 接口
    PluginAPI_v2* plugin_v2 = (PluginAPI_v2*)plugin;
    int agent_count = plugin_v2->GetAgentCount();
} else {
    // 使用 v1 接口
    PluginAPI_v1* plugin_v1 = (PluginAPI_v1*)plugin;
}
```

**策略 3：使用 nullptr 表示不支持**

```cpp
// 老版本插件
static PluginAPI pluginAPI = {
    GetNameImpl,
    GetVersionImpl,
    // ...
    nullptr,  // GetAgentCount（不支持）
    nullptr   // GetAgent（不支持）
};

// Server 检查
if (plugin->GetAgentCount != nullptr) {
    int count = plugin->GetAgentCount();
}
```

---

### Q7: 如何调试插件加载问题？

**答**：

**问题 1：插件加载失败**

```bash
# 使用 ldd 检查依赖
ldd ./plugins/calculator.so
# 输出可能显示缺少的库

# 使用 nm 检查符号
nm -D ./plugins/calculator.so | grep CreatePlugin
# 应该看到：
# 00001234 T CreatePlugin
```

**问题 2：符号找不到**

```cpp
void* handle = dlopen("./plugin.so", RTLD_LAZY);
auto createFunc = (PluginAPI* (*)()) dlsym(handle, "CreatePlugin");
if (!createFunc) {
    // 检查错误信息
    std::cerr << "Error: " << dlerror() << std::endl;
    // 可能输出：undefined symbol: CreatePlugin
}
```

**原因和解决**：

1. **忘记 `extern "C"`**

   ```bash
   # 检查符号
   nm plugin.so | grep CreatePlugin
   # 输出：_Z12CreatePluginv  (修饰后的名字)

   # 解决：添加 extern "C"
   ```

2. **符号未导出**

   ```bash
   # 检查是否导出
   nm -D plugin.so | grep CreatePlugin
   # 如果没有输出，说明符号未导出

   # 解决：添加 PLUGIN_API 宏
   ```

3. **链接选项错误**
   ```cmake
   # CMakeLists.txt
   add_library(calculator SHARED Calculator.cpp)
   set_target_properties(calculator PROPERTIES
       CXX_VISIBILITY_PRESET default  # 设置符号可见性
   )
   ```

**调试工具**：

- `ldd`: 查看动态库依赖
- `nm`: 查看符号表
- `objdump`: 反汇编查看
- `strace`: 追踪系统调用

---

## 📝 总结

`PluginAPI.h` 是 MCP 插件系统的基石，它通过：

1. ✅ **C 风格接口** 实现跨平台、跨编译器兼容
2. ✅ **函数指针表** 实现灵活的插件机制
3. ✅ **清晰的生命周期** 管理插件的加载和卸载
4. ✅ **JSON Schema** 定义工具参数格式

掌握这个接口的设计思想，是理解整个 MCP 插件系统的关键！

---

**下一个模块**：[mcp_client.h (数据结构部分)](./02_MCPClient_DataStructures_explanation.md)
