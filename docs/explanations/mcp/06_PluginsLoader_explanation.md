# PluginsLoader 插件加载器详解

**文件路径**: `mcp_server_integrated/src/loader/PluginsLoader.{h,cpp}`  
**行数**: 头文件82行 + 实现170行  
**模块类型**: 插件系统 - 动态库加载器  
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

`PluginsLoader` 是 **MCP Server 插件系统的核心**，负责动态加载和管理插件生命周期。

**在架构中的位置**：

```mermaid
graph TD
    A[main.cpp] --> B[PluginsLoader]
    B --> C[动态库 1: calculator.so]
    B --> D[动态库 2: weather.so]
    B --> E[动态库 N: ...]

    C --> F[PluginAPI实现]
    D --> F
    E --> F

    B --> G[Server]
    G --> H[tools/list]
    G --> I[tools/call]

    style B fill:#f9f,stroke:#333,stroke-width:4px
```

### 1.2 核心职责

1. **扫描插件目录**：递归查找所有动态库文件
2. **动态加载库**：跨平台加载 .so/.dylib/.dll
3. **符号解析**：获取 CreatePlugin/DestroyPlugin 函数指针
4. **生命周期管理**：
   - Initialize → 使用 → Shutdown
   - RAII 自动清理
5. **错误处理**：加载失败的详细诊断

### 1.3 设计目标

**为什么需要插件系统？**

1. **扩展性**：无需重新编译 Server 即可添加新功能
2. **模块化**：插件独立开发、测试、部署
3. **热插拔**：理论上可运行时加载/卸载（当前为启动时加载）
4. **隔离性**：插件崩溃不影响其他插件

### 1.4 依赖关系

```
PluginsLoader
  ├─ 依赖：
  │   ├─ PluginAPI.h (插件接口定义)
  │   ├─ <dlfcn.h> (POSIX 动态库加载)
  │   ├─ <windows.h> (Windows 动态库加载)
  │   └─ <filesystem> (目录扫描)
  └─ 被依赖：
      └─ main.cpp (Server启动时使用)
```

---

## 2️⃣ 接口定义

### 2.1 核心数据结构

```cpp
// 平台无关的库句柄
#ifdef _WIN32
typedef HMODULE LibraryHandle;  // Windows: HMODULE
#else
typedef void* LibraryHandle;    // POSIX: void*
#endif

// 插件条目
struct PluginEntry {
    std::string path;            // 动态库路径
    LibraryHandle handle;        // 库句柄
    PluginAPI* instance;         // 插件实例

    // 函数指针
    PluginAPI* (*createFunc)();         // CreatePlugin
    void (*destroyFunc)(PluginAPI*);    // DestroyPlugin
};
```

### 2.2 类定义

```cpp
class PluginsLoader {
public:
    PluginsLoader();
    ~PluginsLoader();  // RAII：自动卸载所有插件

    // 加载插件目录
    bool LoadPlugins(const std::string& directory);

    // 卸载所有插件
    void UnloadPlugins();

    // 获取已加载插件列表
    const std::vector<PluginEntry>& GetPlugins() const;

private:
    // 加载单个插件
    bool LoadPlugin(const std::string& path);

    // 卸载单个插件
    void UnloadPlugin(PluginEntry& entry);

    std::vector<PluginEntry> m_plugins;  // 插件列表
};
```

---

## 3️⃣ 核心实现

### 3.1 加载插件目录 (LoadPlugins)

```cpp
bool PluginsLoader::LoadPlugins(const std::string& directory) {
    try {
        // 递归遍历目录
        for (const auto& entry : std::filesystem::recursive_directory_iterator(directory)) {
            if (entry.is_regular_file()) {
                std::string extension = entry.path().extension().string();

                // 检查是否是动态库
                bool is_shared_lib = false;
#ifdef _WIN32
                if (extension == ".dll") is_shared_lib = true;
#elif __APPLE__
                if (extension == ".dylib" || extension == ".so") is_shared_lib = true;
#else  // Linux
                if (extension == ".so") is_shared_lib = true;
#endif

                if (is_shared_lib) {
                    LoadPlugin(entry.path().string());
                }
            }
        }
        return true;
    } catch (const std::exception& ex) {
        LOG(ERROR) << "Error loading plugins: " << ex.what();
        return false;
    }
}
```

**关键点**：

1. **递归扫描**：`recursive_directory_iterator` 查找子目录
2. **跨平台扩展名**：Windows(.dll) / macOS(.dylib/.so) / Linux(.so)
3. **异常安全**：catch 所有异常，记录错误

---

### 3.2 加载单个插件 (LoadPlugin)

```cpp
bool PluginsLoader::LoadPlugin(const std::string& path) {
    PluginEntry entry;
    entry.path = path;

    // 1. 加载动态库
#ifdef _WIN32
    entry.handle = LoadLibraryA(path.c_str());
    if (!entry.handle) {
        DWORD error = GetLastError();
        char errorMsg[256] = {0};
        FormatMessageA(
            FORMAT_MESSAGE_FROM_SYSTEM | FORMAT_MESSAGE_IGNORE_INSERTS,
            nullptr, error, MAKELANGID(LANG_NEUTRAL, SUBLANG_DEFAULT),
            errorMsg, sizeof(errorMsg), nullptr
        );
        LOG(ERROR) << "Failed to load plugin: " << path
                   << " - Error " << error << ": " << errorMsg;
        return false;
    }

    // 2. 获取函数指针
    entry.createFunc = (PluginAPI* (*)())GetProcAddress(entry.handle, "CreatePlugin");
    entry.destroyFunc = (void (*)(PluginAPI*))GetProcAddress(entry.handle, "DestroyPlugin");
#else  // POSIX (Linux/macOS)
    entry.handle = dlopen(path.c_str(), RTLD_LAZY);
    if (!entry.handle) {
        LOG(ERROR) << "Failed to load plugin: " << path << " - " << dlerror();
        return false;
    }

    // 2. 获取函数指针
    entry.createFunc = (PluginAPI* (*)())dlsym(entry.handle, "CreatePlugin");
    entry.destroyFunc = (void (*)(PluginAPI*))dlsym(entry.handle, "DestroyPlugin");
#endif

    // 3. 验证函数指针
    if (!entry.createFunc || !entry.destroyFunc) {
        LOG(ERROR) << "Plugin does not export required functions: " << path;
#ifdef _WIN32
        FreeLibrary(entry.handle);
#else
        dlclose(entry.handle);
#endif
        return false;
    }

    // 4. 创建插件实例
    entry.instance = entry.createFunc();

    // 5. 初始化插件
    if (!entry.instance->Initialize()) {
        LOG(ERROR) << "Plugin initialization failed: " << path;
        entry.destroyFunc(entry.instance);
#ifdef _WIN32
        FreeLibrary(entry.handle);
#else
        dlclose(entry.handle);
#endif
        return false;
    }

    // 6. 添加到插件列表
    m_plugins.push_back(entry);
    LOG(INFO) << "Loaded plugin: " << entry.instance->GetName()
              << " v" << entry.instance->GetVersion();

    return true;
}
```

**加载流程图**：

```mermaid
sequenceDiagram
    participant L as PluginsLoader
    participant DL as 动态库
    participant P as Plugin实例

    L->>DL: dlopen/LoadLibrary (加载库)
    DL-->>L: handle

    L->>DL: dlsym/GetProcAddress (获取CreatePlugin)
    DL-->>L: createFunc

    L->>DL: dlsym/GetProcAddress (获取DestroyPlugin)
    DL-->>L: destroyFunc

    L->>P: createFunc() (创建实例)
    P-->>L: instance

    L->>P: Initialize() (初始化)
    P-->>L: success/fail

    alt 成功
        L->>L: 保存到 m_plugins
    else 失败
        L->>P: destroyFunc(instance)
        L->>DL: dlclose/FreeLibrary
    end
```

---

### 3.3 卸载插件 (UnloadPlugins / UnloadPlugin)

```cpp
PluginsLoader::~PluginsLoader() {
    UnloadPlugins();  // RAII：析构时自动卸载
}

void PluginsLoader::UnloadPlugins() {
    for (auto& entry : m_plugins) {
        UnloadPlugin(entry);
    }
    m_plugins.clear();
}

void PluginsLoader::UnloadPlugin(PluginEntry& entry) {
    if (entry.instance) {
        // 1. 关闭插件
        entry.instance->Shutdown();

        // 2. 销毁实例
        entry.destroyFunc(entry.instance);
        entry.instance = nullptr;
    }

    // 3. 卸载动态库
    if (entry.handle) {
#ifdef _WIN32
        FreeLibrary(entry.handle);
#else
        dlclose(entry.handle);
#endif
        entry.handle = nullptr;
    }
}
```

**卸载顺序**（逆序初始化）：

1. Shutdown() - 插件清理资源
2. DestroyPlugin() - 销毁实例
3. dlclose() - 卸载动态库

---

## 4️⃣ 线程安全与并发

### 4.1 线程安全分析

**当前实现：非线程安全**

```cpp
// ❌ 不安全：多线程同时加载插件
std::thread t1([&]() { loader.LoadPlugins("/path1"); });
std::thread t2([&]() { loader.LoadPlugins("/path2"); });
// m_plugins 并发写入，数据竞争！
```

### 4.2 线程安全改进

```cpp
class PluginsLoader {
private:
    std::vector<PluginEntry> m_plugins;
    mutable std::shared_mutex m_mutex;  // 读写锁

public:
    bool LoadPlugins(const std::string& directory) {
        std::unique_lock<std::shared_mutex> lock(m_mutex);  // 写锁
        // ... 加载逻辑 ...
    }

    const std::vector<PluginEntry>& GetPlugins() const {
        std::shared_lock<std::shared_mutex> lock(m_mutex);  // 读锁
        return m_plugins;
    }
};
```

---

## 5️⃣ 性能考量

### 5.1 加载性能

**加载时间**（取决于插件数量和复杂度）：

- 单个插件：~10-50ms
- 10个插件：~100-500ms

**优化建议**：

```cpp
// 并行加载（需加锁）
std::vector<std::future<bool>> futures;
for (const auto& path : plugin_paths) {
    futures.push_back(std::async(std::launch::async, [&]() {
        return LoadPlugin(path);
    }));
}
```

### 5.2 内存占用

| 组件             | 大小         |
| ---------------- | ------------ |
| **PluginEntry**  | ~64 bytes    |
| **动态库代码**   | 100KB - 10MB |
| **插件实例数据** | 取决于实现   |

---

## 6️⃣ 使用示例

### 6.1 基本用法

```cpp
#include "loader/PluginsLoader.h"

int main() {
    // 创建加载器
    auto loader = std::make_shared<vx::mcp::PluginsLoader>();

    // 加载插件目录
    if (!loader->LoadPlugins("./plugins")) {
        std::cerr << "Failed to load plugins\n";
        return 1;
    }

    // 遍历已加载插件
    for (const auto& plugin : loader->GetPlugins()) {
        std::cout << "Plugin: " << plugin.instance->GetName()
                  << " v" << plugin.instance->GetVersion() << "\n";

        // 获取插件类型
        PluginType type = plugin.instance->GetType();
        std::cout << "Type: " << (type == PLUGIN_TYPE_TOOLS ? "TOOLS" : "PROMPTS") << "\n";

        // 获取工具列表
        if (type == PLUGIN_TYPE_TOOLS) {
            int count = plugin.instance->GetToolCount();
            for (int i = 0; i < count; i++) {
                const PluginTool* tool = plugin.instance->GetTool(i);
                std::cout << "  Tool: " << tool->name << " - " << tool->description << "\n";
            }
        }
    }

    // 析构时自动卸载所有插件
    return 0;
}
```

### 6.2 集成到 MCP Server

```cpp
// main.cpp
int main(int argc, char* argv[]) {
    // 1. 加载插件
    auto loader = std::make_shared<vx::mcp::PluginsLoader>();
    loader->LoadPlugins(plugins_dir);

    // 2. 创建 Server
    auto server = std::make_shared<vx::mcp::Server>();

    // 3. 注册 tools/list 回调
    server->OverrideCallback("tools/list", [&loader](const json& request) {
        json tools = json::array();
        for (const auto& plugin : loader->GetPlugins()) {
            for (int i = 0; i < plugin.instance->GetToolCount(); ++i) {
                const PluginTool* tool = plugin.instance->GetTool(i);
                tools.push_back({
                    {"name", tool->name},
                    {"description", tool->description},
                    {"inputSchema", json::parse(tool->inputSchema)}
                });
            }
        }
        return json{{"tools", tools}};
    });

    // 4. 注册 tools/call 回调
    server->OverrideCallback("tools/call", [&loader](const json& request) {
        std::string tool_name = request["params"]["name"];

        // 查找并调用插件
        for (const auto& plugin : loader->GetPlugins()) {
            // 构造请求JSON
            json plugin_request = {
                {"method", "callTool"},
                {"params", request["params"]}
            };

            char* result = plugin.instance->HandleRequest(plugin_request.dump().c_str());
            if (result) {
                json response = json::parse(result);
                free(result);
                return response;
            }
        }

        return json{{"error", "Tool not found"}};
    });

    // 5. 启动 Server
    server->Connect(transport);
}
```

---

## 7️⃣ 设计模式与最佳实践

### 7.1 设计模式

**RAII (Resource Acquisition Is Initialization)**

```cpp
PluginsLoader::~PluginsLoader() {
    UnloadPlugins();  // 析构时自动释放资源
}
```

**工厂模式**

```cpp
// 插件通过 CreatePlugin 工厂函数创建
PluginAPI* instance = entry.createFunc();
```

**策略模式**

```cpp
// 不同插件实现相同接口（PluginAPI）
// Loader 不关心具体插件类型
```

### 7.2 最佳实践

**✅ DO**：

1. 使用 RAII 管理动态库句柄
2. 验证函数指针是否有效
3. 调用 Initialize 检查返回值
4. 记录详细的加载错误信息

**❌ DON'T**：

1. 不要忘记调用 Shutdown
2. 不要多次卸载同一个插件
3. 不要在插件加载失败后继续使用
4. 不要假设线程安全（当前实现不是）

### 7.3 常见错误

**错误1：忘记 Initialize**

```cpp
// ❌ 错误
entry.instance = entry.createFunc();
m_plugins.push_back(entry);  // 未初始化！

// ✅ 正确
entry.instance = entry.createFunc();
if (!entry.instance->Initialize()) {
    // 清理并返回失败
}
```

**错误2：资源泄漏**

```cpp
// ❌ 错误
if (加载失败) {
    return false;  // 泄漏 entry.handle！
}

// ✅ 正确
if (加载失败) {
    if (entry.handle) {
        dlclose(entry.handle);
    }
    return false;
}
```

---

## 8️⃣ 测试与验证

### 8.1 单元测试

```cpp
TEST(PluginsLoaderTest, LoadValidPlugin) {
    vx::mcp::PluginsLoader loader;

    // 加载插件目录
    ASSERT_TRUE(loader.LoadPlugins("./test_plugins"));

    // 验证插件数量
    const auto& plugins = loader.GetPlugins();
    EXPECT_GT(plugins.size(), 0);

    // 验证插件实例
    for (const auto& plugin : plugins) {
        EXPECT_NE(plugin.instance, nullptr);
        EXPECT_NE(plugin.instance->GetName(), nullptr);
        EXPECT_NE(plugin.instance->GetVersion(), nullptr);
    }
}

TEST(PluginsLoaderTest, LoadInvalidPlugin) {
    vx::mcp::PluginsLoader loader;

    // 加载不存在的目录
    EXPECT_FALSE(loader.LoadPlugins("/nonexistent"));
}

TEST(PluginsLoaderTest, UnloadPlugins) {
    vx::mcp::PluginsLoader loader;
    loader.LoadPlugins("./test_plugins");

    // 手动卸载
    loader.UnloadPlugins();
    EXPECT_EQ(loader.GetPlugins().size(), 0);
}
```

---

## 9️⃣ 扩展性与可维护性

### 9.1 扩展点

**扩展1：热重载**

```cpp
class PluginsLoader {
public:
    bool ReloadPlugin(const std::string& plugin_name) {
        // 1. 查找插件
        auto it = std::find_if(m_plugins.begin(), m_plugins.end(),
            [&](const PluginEntry& e) {
                return e.instance->GetName() == plugin_name;
            });

        if (it == m_plugins.end()) return false;

        // 2. 记住路径
        std::string path = it->path;

        // 3. 卸载
        UnloadPlugin(*it);
        m_plugins.erase(it);

        // 4. 重新加载
        return LoadPlugin(path);
    }
};
```

**扩展2：插件依赖**

```cpp
struct PluginEntry {
    std::vector<std::string> dependencies;  // 依赖的插件名称
};

bool PluginsLoader::LoadPluginsWithDependencies() {
    // 拓扑排序，按依赖顺序加载
}
```

---

## 🔟 参考资料

### 10.1 相关代码

- [PluginAPI.h](../interface/PluginAPI.h) - 插件接口定义
- [Server.cpp](../server/Server.cpp) - 使用插件的服务器
- [Calculator.cpp](../../plugins/calculator/Calculator.cpp) - 示例插件

### 10.2 相关文档

- [dlopen/dlsym 手册](https://man7.org/linux/man-pages/man3/dlopen.3.html)
- [LoadLibrary/GetProcAddress 文档](https://docs.microsoft.com/en-us/windows/win32/api/libloaderapi/)
- [C++ 动态库编程指南](https://tldp.org/HOWTO/Program-Library-HOWTO/)

---

## 📚 技术八股文

### Q1: dlopen 和 dlsym 的工作原理？

**答**：

**dlopen - 动态库加载**：

```c
void* dlopen(const char* filename, int flag);
```

**flags 参数**：

- `RTLD_LAZY`: 延迟绑定（首次调用时解析符号）
- `RTLD_NOW`: 立即绑定（加载时解析所有符号）
- `RTLD_LOCAL`: 符号不对后续加载可见
- `RTLD_GLOBAL`: 符号对后续加载可见

**返回值**：

- 成功：句柄（void\*）
- 失败：NULL，可用 `dlerror()` 获取错误

**dlsym - 符号查找**：

```c
void* dlsym(void* handle, const char* symbol);
```

**示例**：

```cpp
// 1. 加载动态库
void* handle = dlopen("./libplugin.so", RTLD_LAZY);
if (!handle) {
    fprintf(stderr, "dlopen failed: %s\n", dlerror());
    return;
}

// 2. 获取函数指针
typedef int (*CreateFunc)();
CreateFunc create = (CreateFunc)dlsym(handle, "CreatePlugin");
if (!create) {
    fprintf(stderr, "dlsym failed: %s\n", dlerror());
    dlclose(handle);
    return;
}

// 3. 调用函数
int result = create();

// 4. 卸载
dlclose(handle);
```

**工作流程**：

1. **查找文件**：在 LD_LIBRARY_PATH 和系统路径查找
2. **加载到内存**：映射 .so 文件到进程地址空间
3. **重定位**：修正地址引用（PIC: Position Independent Code）
4. **执行初始化**：调用 `.init` 段的构造函数

**符号可见性**：

```cpp
// 插件中定义
extern "C" {
    __attribute__((visibility("default")))  // 导出符号
    PluginAPI* CreatePlugin() { ... }
}
```

---

### Q2: Windows 的 LoadLibrary 与 POSIX 的 dlopen 有何异同？

**答**：

**对比表**：

| 特性         | dlopen (POSIX)                  | LoadLibrary (Windows)                |
| ------------ | ------------------------------- | ------------------------------------ |
| **函数名**   | `dlopen`                        | `LoadLibraryA` / `LoadLibraryW`      |
| **句柄类型** | `void*`                         | `HMODULE`                            |
| **符号查找** | `dlsym`                         | `GetProcAddress`                     |
| **卸载**     | `dlclose`                       | `FreeLibrary`                        |
| **错误信息** | `dlerror()`                     | `GetLastError()` + `FormatMessage()` |
| **文件扩展** | `.so` (Linux), `.dylib` (macOS) | `.dll`                               |
| **加载模式** | RTLD_LAZY / RTLD_NOW            | 默认立即加载                         |

**POSIX 示例**：

```cpp
void* handle = dlopen("libplugin.so", RTLD_LAZY);
void* func = dlsym(handle, "CreatePlugin");
dlclose(handle);
```

**Windows 示例**：

```cpp
HMODULE handle = LoadLibraryA("plugin.dll");
FARPROC func = GetProcAddress(handle, "CreatePlugin");
FreeLibrary(handle);
```

**跨平台封装**：

```cpp
#ifdef _WIN32
  #define DL_OPEN(path) LoadLibraryA(path)
  #define DL_SYM(handle, name) GetProcAddress(handle, name)
  #define DL_CLOSE(handle) FreeLibrary(handle)
  typedef HMODULE DL_HANDLE;
#else
  #define DL_OPEN(path) dlopen(path, RTLD_LAZY)
  #define DL_SYM(handle, name) dlsym(handle, name)
  #define DL_CLOSE(handle) dlclose(handle)
  typedef void* DL_HANDLE;
#endif
```

---

### Q3: extern "C" 的作用和原理？

**答**：

**问题：C++ 名称修饰（Name Mangling）**

```cpp
// C++ 代码
int foo(int x, double y) { return x; }

// 编译后符号（g++）
_Z3fooiddouble  // 包含函数名、参数类型信息
```

**为什么需要？**

- C++ 支持函数重载
- 编译器需要区分 `foo(int)` 和 `foo(double)`
- 符号中编码函数签名

**问题**：

```cpp
// 插件中定义
int CreatePlugin();  // 编译后：_Z13CreatePluginv

// 加载器中查找
dlsym(handle, "CreatePlugin");  // 查找：CreatePlugin（未修饰）
// 找不到！
```

**解决：extern "C"**

```cpp
extern "C" {
    PluginAPI* CreatePlugin() {  // 符号：CreatePlugin（不修饰）
        return new MyPlugin();
    }
}
```

**extern "C" 的效果**：

1. 禁止名称修饰
2. 使用 C 链接约定（参数传递、栈清理）
3. 禁止函数重载（同名函数只能有一个）

**实际应用**：

```cpp
// 插件导出
extern "C" {
    PLUGIN_API PluginAPI* CreatePlugin() { ... }
    PLUGIN_API void DestroyPlugin(PluginAPI* p) { ... }
}

// 加载器
auto createFunc = (PluginAPI* (*)())dlsym(handle, "CreatePlugin");
auto destroyFunc = (void (*)(PluginAPI*))dlsym(handle, "DestroyPlugin");
```

**注意**：

```cpp
// ❌ 错误：返回 C++ 对象
extern "C" std::string GetName();  // 编译错误！C链接不支持 std::string

// ✅ 正确：返回 C 类型
extern "C" const char* GetName();
```

---

### Q4: RAII 在动态库管理中的应用？

**答**：

**RAII 原则**：

- **Resource Acquisition Is Initialization**
- 构造时获取资源，析构时释放资源
- 利用 C++ 对象生命周期管理资源

**应用在 PluginsLoader**：

```cpp
class PluginsLoader {
public:
    PluginsLoader() {
        // 构造：无需获取资源
    }

    ~PluginsLoader() {
        UnloadPlugins();  // 析构：自动释放资源
    }
};

// 使用
{
    PluginsLoader loader;
    loader.LoadPlugins("./plugins");

    // ... 使用插件 ...

}  // 离开作用域，自动卸载所有插件（调用析构函数）
```

**更精细的 RAII 封装**：

```cpp
class PluginHandle {
private:
    LibraryHandle handle_;

public:
    explicit PluginHandle(const std::string& path) {
        handle_ = dlopen(path.c_str(), RTLD_LAZY);
        if (!handle_) {
            throw std::runtime_error(dlerror());
        }
    }

    ~PluginHandle() {
        if (handle_) {
            dlclose(handle_);
        }
    }

    // 禁止拷贝
    PluginHandle(const PluginHandle&) = delete;
    PluginHandle& operator=(const PluginHandle&) = delete;

    // 支持移动
    PluginHandle(PluginHandle&& other) noexcept : handle_(other.handle_) {
        other.handle_ = nullptr;
    }

    LibraryHandle get() const { return handle_; }
};

// 使用
try {
    PluginHandle handle("./libplugin.so");
    auto func = (PluginAPI* (*)())dlsym(handle.get(), "CreatePlugin");
    // ...
} catch (const std::exception& e) {
    // handle 自动释放
}
```

**RAII 的优势**：

1. **异常安全**：异常时自动清理
2. **代码简洁**：无需手动释放
3. **防止泄漏**：忘记 dlclose 的风险降低

---

### Q5: 如何调试动态库加载失败？

**答**：

**常见失败原因**：

**1. 库文件不存在**

```bash
$ ./server
dlopen failed: ./libplugin.so: cannot open shared object file: No such file
```

**排查**：

```bash
# 检查文件是否存在
ls -l ./libplugin.so

# 检查路径是否正确
ldd ./server  # 查看依赖库路径
```

**2. 依赖库缺失**

```bash
$ ldd libplugin.so
    libfoo.so.1 => not found  # 缺少依赖
```

**解决**：

```bash
# 设置 LD_LIBRARY_PATH
export LD_LIBRARY_PATH=/path/to/libs:$LD_LIBRARY_PATH

# 或使用 rpath（编译时指定）
g++ -Wl,-rpath,/path/to/libs -o libplugin.so plugin.cpp
```

**3. 符号未定义**

```bash
dlsym failed: undefined symbol: CreatePlugin
```

**排查**：

```bash
# 检查导出的符号
nm -D libplugin.so | grep CreatePlugin

# 应该看到：
00001234 T CreatePlugin  # T表示导出

# 如果看到：
00001234 t _Z13CreatePluginv  # 被修饰了，缺少 extern "C"
```

**解决**：

```cpp
extern "C" {
    PluginAPI* CreatePlugin() { ... }
}
```

**4. ABI 不兼容**

```bash
dlopen failed: ./libplugin.so: version `GLIBCXX_3.4.29' not found
```

**原因**：插件用新版 g++ 编译，运行环境是旧版

**解决**：

- 在目标环境编译插件
- 或升级运行环境的 libstdc++

**调试工具**：

```bash
# 查看依赖
ldd libplugin.so

# 查看符号
nm -D libplugin.so

# 查看段信息
objdump -h libplugin.so

# 查看加载过程（Linux）
LD_DEBUG=all ./server 2>&1 | grep libplugin

# macOS
DYLD_PRINT_LIBRARIES=1 ./server
```

**代码中调试**：

```cpp
void* handle = dlopen("./libplugin.so", RTLD_NOW | RTLD_LOCAL);
if (!handle) {
    const char* error = dlerror();
    fprintf(stderr, "dlopen failed:\n%s\n", error);

    // 详细诊断
    fprintf(stderr, "Working directory: %s\n", getcwd(NULL, 0));
    fprintf(stderr, "LD_LIBRARY_PATH: %s\n", getenv("LD_LIBRARY_PATH"));
}
```

---

### Q6: 插件的版本兼容性如何保证？

**答**：

**问题场景**：

- Server 升级到 v2.0
- 旧插件（v1.0）是否兼容？

**策略1：版本检查**

```cpp
struct PluginAPI {
    int (*GetAPIVersion)();  // 返回 API 版本
    // ...
};

bool PluginsLoader::LoadPlugin(const std::string& path) {
    // ...
    entry.instance = entry.createFunc();

    // 检查 API 版本
    int api_version = entry.instance->GetAPIVersion();
    if (api_version < MIN_SUPPORTED_VERSION) {
        LOG(ERROR) << "Plugin API version " << api_version
                   << " is too old (min: " << MIN_SUPPORTED_VERSION << ")";
        // 卸载插件
        return false;
    }
}
```

**策略2：接口扩展（向后兼容）**

```cpp
// v1.0
struct PluginAPI_v1 {
    const char* (*GetName)();
    const char* (*GetVersion)();
};

// v2.0：扩展接口
struct PluginAPI_v2 : PluginAPI_v1 {
    int (*GetToolCount)();   // 新增方法
    const Tool* (*GetTool)(int);
};

// 旧插件仍然兼容（只实现 v1 接口）
```

**策略3：能力查询**

```cpp
struct PluginAPI {
    bool (*HasCapability)(const char* capability);
};

// 使用
if (plugin->HasCapability("streaming")) {
    // 使用流式功能
}
```

**最佳实践**：

1. 语义化版本：MAJOR.MINOR.PATCH
2. MAJOR 变化：破坏性更新（不兼容）
3. MINOR 变化：新增功能（向后兼容）
4. PATCH 变化：Bug修复（向后兼容）

---

### Q7: 如何实现插件的热重载？

**答**：

**挑战**：

1. 卸载旧版本
2. 加载新版本
3. 保留插件状态（如果需要）
4. 线程安全

**实现方案**：

```cpp
class PluginsLoader {
private:
    std::unordered_map<std::string, PluginEntry> m_plugins_map;
    std::mutex m_mutex;

public:
    bool ReloadPlugin(const std::string& name) {
        std::unique_lock<std::mutex> lock(m_mutex);

        auto it = m_plugins_map.find(name);
        if (it == m_plugins_map.end()) {
            return false;  // 找不到插件
        }

        // 1. 保存路径
        std::string path = it->second.path;

        // 2. 通知使用者停止使用
        // (需要引用计数或通知机制)

        // 3. 卸载旧版本
        UnloadPlugin(it->second);

        // 4. 加载新版本
        PluginEntry new_entry;
        if (!LoadPluginInternal(path, new_entry)) {
            // 回滚：重新加载旧版本
            return false;
        }

        // 5. 替换
        it->second = new_entry;

        return true;
    }
};
```

**状态保存**：

```cpp
// 插件接口扩展
struct PluginAPI {
    // 序列化状态
    char* (*SaveState)();

    // 恢复状态
    void (*LoadState)(const char* state);
};

// 热重载时
char* old_state = old_plugin->SaveState();
// 卸载旧插件
// 加载新插件
new_plugin->LoadState(old_state);
free(old_state);
```

**监控文件变化（自动重载）**：

```cpp
#include <sys/inotify.h>  // Linux

class PluginWatcher {
public:
    void watchDirectory(const std::string& dir) {
        int fd = inotify_init();
        int wd = inotify_add_watch(fd, dir.c_str(), IN_MODIFY | IN_CREATE);

        while (true) {
            char buf[4096];
            int len = read(fd, buf, sizeof(buf));

            // 解析事件
            for (char* ptr = buf; ptr < buf + len;) {
                struct inotify_event* event = (struct inotify_event*)ptr;
                if (event->len) {
                    std::string filename = event->name;
                    if (isPluginFile(filename)) {
                        loader->ReloadPlugin(filename);
                    }
                }
                ptr += sizeof(struct inotify_event) + event->len;
            }
        }
    }
};
```

---

## 📝 总结

`PluginsLoader` 实现了跨平台的动态库加载和管理：

1. ✅ **跨平台支持**：Windows/Linux/macOS
2. ✅ **RAII资源管理**：析构时自动卸载
3. ✅ **错误诊断**：详细的加载失败信息
4. ✅ **生命周期管理**：Initialize → 使用 → Shutdown

**关键技术点**：

- `dlopen`/`LoadLibrary` 动态库加载
- `dlsym`/`GetProcAddress` 符号查找
- `extern "C"` 避免名称修饰
- RAII 自动资源管理

**适用场景**：

- 插件系统
- 动态扩展
- 热更新（需额外实现）

**下一个模块**：[Server - MCP服务器核心](./07_Server_explanation.md)
