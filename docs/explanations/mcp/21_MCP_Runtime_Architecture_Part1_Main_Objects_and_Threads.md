# MCP 运行时架构详解 (Part 1)

## 运行时主体对象与线程模型

**文档类型**: 运行时架构分析  
**创建日期**: 2026-02-04

**前置阅读**: 建议先阅读各模块的详细讲解文档

---

## 📋 目录

1. [概述](#1️⃣-概述)
2. [运行时主体识别](#2️⃣-运行时主体识别)
3. [客户端架构](#3️⃣-客户端架构---mcpagentintegration)
4. [服务端架构](#4️⃣-服务端架构---mcp-server)
5. [线程模型详解](#5️⃣-线程模型详解)

---

## 1️⃣ 概述

### 1.1 什么是"运行时主体"？

**运行时主体**是指在MCP系统运行时，**真正作为独立运行实体**的对象。这些对象：

- ✅ 拥有完整的生命周期（创建→初始化→运行→销毁）
- ✅ 包含多个子对象作为组件
- ✅ 管理线程和资源
- ✅ 是应用程序的入口点

**非主体对象**则是：

- ❌ 被主体对象包含和管理
- ❌ 生命周期由主体控制
- ❌ 作为功能组件存在

---

### 1.2 MCP系统的两大运行时主体

```mermaid
flowchart TB
    subgraph Client["客户端侧"]
        App1[AI Agent 应用]
        App2[一般应用]

        App1 -->|主体对象| MCPAgent[MCPAgentIntegration]
        App2 -->|主体对象| MCPIntegrator[MCPServiceIntegrator]
    end

    subgraph Server["服务端侧"]
        ServerApp[MCP Server 进程]
        ServerApp -->|主体对象| MCPServer[MCPServer]
    end

    MCPAgent -.->|JSON-RPC| MCPServer
    MCPIntegrator -.->|JSON-RPC| MCPServer

    style MCPAgent fill:#f96,color:#fff
    style MCPIntegrator fill:#9cf
    style MCPServer fill:#9f9
```

---

## 2️⃣ 运行时主体识别

### 2.1 客户端主体对象

#### 主体1: MCPAgentIntegration

**定义位置**: `mcp/include/agent_rpc/mcp/mcp_agent_integration.h`

**使用场景**: AI Agent 应用（需要 RAG 智能工具检索）

**特征**:

```cpp
class MCPAgentIntegration {
private:
    // ====================================================================
    // 包含的子对象（组件）
    // ====================================================================
    std::shared_ptr<MCPClient> mcp_client_;           // MCP 客户端
    std::shared_ptr<MCPToolManager> tool_manager_;    // 工具管理器
    std::unique_ptr<rag::ToolRetriever> tool_retriever_;  // RAG 检索器

    // ====================================================================
    // 状态标志
    // ====================================================================
    std::atomic<bool> initialized_{false};            // 初始化状态
    std::atomic<bool> connected_{false};              // 连接状态
    std::atomic<bool> rag_initialized_{false};        // RAG 初始化状态

    // ====================================================================
    // 线程同步
    // ====================================================================
    mutable std::mutex tool_cache_mutex_;             // 工具缓存锁
    std::vector<ToolInfo> tool_cache_;                // 工具缓存
};
```

**关键方法**:

- `initialize()` - 初始化（创建所有子对象）
- `callTool()` - 同步工具调用
- `callToolAsync()` - 异步工具调用
- `getRelevantTools()` - RAG 智能检索
- `shutdown()` - 清理资源

---

#### 主体2: MCPServiceIntegrator

**定义位置**: `mcp/include/agent_rpc/mcp/mcp_client.h`

**使用场景**: 一般应用（不需要 RAG）

**特征**:

```cpp
class MCPServiceIntegrator {
private:
    // ====================================================================
    // 包含的子对象（简化版）
    // ====================================================================
    std::shared_ptr<MCPClient> mcp_client_;           // MCP 客户端
    std::shared_ptr<MCPToolManager> tool_manager_;    // 工具管理器
    // 注意：不包含 ToolRetriever

    // ====================================================================
    // 状态标志
    // ====================================================================
    std::atomic<bool> initialized_{false};
};
```

**对比 MCPAgentIntegration**:
| 特性 | MCPAgentIntegration | MCPServiceIntegrator |
|------|---------------------|----------------------|
| RAG支持 | ✅ 有 `ToolRetriever` | ❌ 无 |
| 工具缓存 | ✅ 有 `tool_cache_` | ❌ 无 |
| 复杂度 | 高 | 低 |
| 适用场景 | AI Agent | 一般应用 |

---

### 2.2 服务端主体对象

#### 主体3: MCPServer（需确认实现）

**使用场景**: MCP Server 进程

**推测结构**（基于Transport和Plugins代码）:

```cpp
class MCPServer {
private:
    // ====================================================================
    // 包含的子对象
    // ====================================================================
    std::unique_ptr<ITransport> transport_;           // STDIO 或 SSE
    std::unique_ptr<PluginsLoader> plugins_loader_;   // 插件加载器

    // ====================================================================
    // 请求处理
    // ====================================================================
    std::thread request_thread_;                      // 请求处理线程
};
```

**关键方法**（推测）:

- `start()` - 启动服务器
- `handleRequest()` - 处理 JSON-RPC 请求
- `stop()` - 停止服务器

---

## 3️⃣ 客户端架构 - MCPAgentIntegration

### 3.1 对象组合层次⭐⭐⭐

```mermaid
flowchart TD
    MCPAgent[MCPAgentIntegration<br/>★ 运行时主体]

    MCPAgent -->|shared_ptr| MCPClient[MCPClient<br/>◆ 通信组件]
    MCPAgent -->|shared_ptr| ToolMgr[MCPToolManager<br/>◆ 工具管理组件]
    MCPAgent -->|unique_ptr| ToolRet[ToolRetriever<br/>◆ RAG检索组件]

    MCPClient -->|owns| NotifyThread[通知处理线程<br/>std::thread]
    MCPClient -->|STDIO模式| StdioData[stdin_pipe<br/>stdout_pipe<br/>child_pid]
    MCPClient -->|SSE模式| SseData[libcurl<br/>SSE连接]

    ToolRet -->|组合| EmbedSvc[EmbeddingService<br/>向量化服务]
    ToolRet -->|组合| VecIdx[VectorIndex<br/>向量索引]

    EmbedSvc -->|创建| HttpThreads[HTTP请求线程池]

    style MCPAgent fill:#f96,color:#fff,stroke:#000,stroke-width:4px
    style MCPClient fill:#9cf
    style ToolMgr fill:#9cf
    style ToolRet fill:#9cf
    style NotifyThread fill:#fc9
    style HttpThreads fill:#fc9
```

**层次说明**:

- **★ 运行时主体**: MCPAgentIntegration
- **◆ 组件对象**: MCPClient, MCPToolManager, ToolRetriever
- **⚙️ 子组件**: EmbeddingService, VectorIndex
- **🧵 线程**: NotifyThread, HttpThreads

---

### 3.2 对象所有权模型

```cpp
// ========================================================================
// MCPAgentIntegration 成员变量
// ========================================================================

class MCPAgentIntegration {
private:
    // 1️⃣ shared_ptr - 共享所有权（可能被外部引用）
    std::shared_ptr<MCPClient> mcp_client_;
    std::shared_ptr<MCPToolManager> tool_manager_;

    // 2️⃣ unique_ptr - 独占所有权（仅 MCPAgentIntegration 拥有）
    std::unique_ptr<rag::ToolRetriever> tool_retriever_;

    // 3️⃣ 值类型 - 直接包含
    MCPAgentConfig config_;
    std::vector<ToolInfo> tool_cache_;

    // 4️⃣ 原子类型 - 线程安全标志
    std::atomic<bool> initialized_;
    std::atomic<bool> connected_;
    std::atomic<bool> rag_initialized_;

    // 5️⃣ 互斥锁 - 线程同步
    mutable std::mutex tool_cache_mutex_;
};
```

**为什么使用 shared_ptr？**

- `MCPClient` 和 `MCPToolManager` 可能被外部通过 `getToolManager()` 获取
- 允许多个对象共享同一个实例

**为什么使用 unique_ptr？**

- `ToolRetriever` 仅被 `MCPAgentIntegration` 使用
- 保证独占所有权

---

### 3.3 创建与销毁顺序

#### 创建顺序（initialize）

```cpp
bool MCPAgentIntegration::initialize(const MCPAgentConfig& config) {
    // ====================================================================
    // 阶段1: 连接 MCP Server（创建 MCPClient）
    // ====================================================================
    // 1️⃣ 创建 MCPClient
    mcp_client_ = std::make_shared<MCPClient>();

    // 2️⃣ 连接到 MCP Server
    mcp_client_->connect(config.mcp_server_path, config.mcp_args);

    // ====================================================================
    // 阶段2: 创建 Tool Manager
    // ====================================================================
    // 3️⃣ 创建 MCPToolManager（依赖 MCPClient）
    tool_manager_ = std::make_shared<MCPToolManager>(mcp_client_);

    // 4️⃣ 初始化 Tool Manager
    tool_manager_->initialize();

    // ====================================================================
    // 阶段3: 创建 RAG 检索器（如果启用）
    // ====================================================================
    if (config.rag_config.enabled) {
        // 5️⃣ 创建 ToolRetriever
        tool_retriever_ = std::make_unique<rag::ToolRetriever>(retriever_config);

        // 6️⃣ 初始化 ToolRetriever
        tool_retriever_->initialize();

        // 7️⃣ 索引工具
        tool_retriever_->indexTools(tool_cache_);
    }

    initialized_ = true;
    return true;
}
```

**创建顺序总结**:

```
1. MCPClient（最底层 - 通信）
   ↓
2. MCPToolManager（中层 - 工具管理）
   ↓
3. ToolRetriever（高层 - RAG检索）
```

---

#### 销毁顺序（shutdown）

```cpp
void MCPAgentIntegration::shutdown() {
    // ====================================================================
    // 销毁顺序：与创建顺序相反！
    // ====================================================================

    // 1️⃣ 关闭 RAG（最高层）
    shutdownRAG();  // tool_retriever_.reset()

    // 2️⃣ 断开 MCP Server（中层）
    disconnectFromMCPServer();  // tool_manager_.reset() + mcp_client_.reset()

    // 3️⃣ 清空工具缓存
    {
        std::lock_guard<std::mutex> lock(tool_cache_mutex_);
        tool_cache_.clear();
    }

    initialized_ = false;
}
```

**销毁顺序总结**:

```
1. ToolRetriever（最高层先销毁）
   ↓
2. MCPToolManager（中层）
   ↓
3. MCPClient（最底层最后销毁）
```

**为什么要逆序销毁？**

- 高层依赖低层
- 先销毁高层，避免悬空引用

---

## 4️⃣ 服务端架构 - MCP Server

### 4.1 对象组合层次（推测）

```mermaid
flowchart TD
    Server[MCPServer<br/>★ 运行时主体]

    Server -->|unique_ptr| Transport[ITransport<br/>◆ 传输组件]
    Server -->|unique_ptr| Plugins[PluginsLoader<br/>◆ 插件加载器]

    Transport -->|运行时选择| Stdio[StdioTransport]
    Transport -->|运行时选择| Sse[SseTransport]

    Stdio -->|owns| StdioThread[请求处理线程<br/>读取 stdin]
    Sse -->|owns| HttpServer[HTTP服务器线程]
    Sse -->|owns| SseConns[多个SSE连接线程]

    Plugins -->|加载| Plugin1[Plugin 1]
    Plugins -->|加载| Plugin2[Plugin 2]
    Plugins -->|加载| PluginN[Plugin N]

    Plugin1 -.->|注册| ToolFunc1[Tool Functions]
    Plugin1 -.->|可能创建| PluginThread1[Plugin 后台线程]

    style Server fill:#9f9,color:#000,stroke:#000,stroke-width:4px
    style Transport fill:#9cf
    style Plugins fill:#9cf
    style StdioThread fill:#fc9
    style HttpServer fill:#fc9
    style SseConns fill:#fc9
    style PluginThread1 fill:#fc9
```

---

### 4.2 服务端线程模型（推测）

#### STDIO 模式

```
MCPServer 进程
├─ 主线程
│   └─ 初始化 → 启动请求处理
│
├─ 请求处理线程（StdioTransport）
│   └─ while (true) {
│       1. 从 stdin 读取 JSON-RPC 请求
│       2. 解析请求
│       3. 调用 Plugin 处理
│       4. 将结果写入 stdout
│   }
│
└─ Plugin 线程（可选）
    └─ 某些插件可能创建后台线程
```

---

#### SSE 模式

```
MCPServer 进程
├─ 主线程
│   └─ 初始化 → 启动 HTTP 服务器
│
├─ HTTP 服务器线程（SseTransport）
│   └─ 监听 HTTP 请求
│
├─ SSE 连接线程 1
│   └─ 处理客户端1的请求
│
├─ SSE 连接线程 2
│   └─ 处理客户端2的请求
│
├─ SSE 连接线程 N
│   └─ 处理客户端N的请求
│
└─ Plugin 线程（可选）
    └─ 某些插件可能创建后台线程
```

---

## 5️⃣ 线程模型详解

### 5.1 客户端线程模型⭐⭐⭐

#### MCPAgentIntegration 线程分布

```
AI Agent 应用进程
│
├─ 主线程（应用逻辑）
│   ├─ 创建 MCPAgentIntegration
│   ├─ agent.initialize()
│   ├─ agent.getRelevantTools(query)  ← RAG 检索
│   ├─ agent.callTool(tool, args)     ← 同步调用（阻塞）
│   └─ agent.shutdown()
│
├─ MCPClient 通知线程（后台线程）
│   ├─ STDIO模式: processNotificationsStdio()
│   │   └─ while (connected_) {
│   │       1. 从 stdout_pipe 读取通知
│   │       2. 解析 JSON
│   │       3. 放入 notification_queue_
│   │       4. condition_variable_.notify_one()
│   │   }
│   │
│   └─ SSE模式: processNotificationsSSE()
│       └─ while (connected_) {
│           1. 从 SSE 连接读取事件
│           2. 解析 JSON
│           3. 放入 notification_queue_
│       }
│
├─ 异步调用线程（detached）
│   └─ callToolAsync() 创建
│       └─ std::thread([this, tool_name, arguments, callback]() {
│           ToolCallResult result = callTool(tool_name, arguments);
│           callback(result);  ← 回调在此线程执行
│       }).detach();
│
└─ EmbeddingService HTTP 线程（RAG启用时）
    └─ 异步 HTTP 请求线程池
        └─ 调用 DashScope API 获取向量
```

---

#### 线程间通信

**1. 主线程 ← 通知线程**

```cpp
// 通知线程（生产者）
{
    std::lock_guard<std::mutex> lock(notification_mutex_);
    notification_queue_.push(notification);
    notification_cv_.notify_one();  // 唤醒主线程
}

// 主线程（消费者）
{
    std::unique_lock<std::mutex> lock(notification_mutex_);
    notification_cv_.wait(lock, [this]{ return !notification_queue_.empty(); });
    auto notification = notification_queue_.front();
    notification_queue_.pop();
}
```

**2. 异步调用线程 → 回调**

```cpp
// 异步线程直接调用回调（可能在不同线程执行）
callback(result);
```

---

### 5.2 线程安全机制

#### 工具缓存保护

```cpp
// MCPAgentIntegration 线程安全
class MCPAgentIntegration {
private:
    mutable std::mutex tool_cache_mutex_;  // 保护工具缓存
    std::vector<ToolInfo> tool_cache_;

public:
    // 读取时加锁
    std::vector<ToolInfo> getAvailableTools() const {
        std::lock_guard<std::mutex> lock(tool_cache_mutex_);
        return tool_cache_;  // 返回拷贝
    }

    // 写入时加锁
    void updateToolCache() {
        std::lock_guard<std::mutex> lock(tool_cache_mutex_);
        tool_cache_ = std::move(new_tools);
    }
};
```

---

#### MCPClient 连接状态保护

```cpp
class MCPClient {
private:
    std::atomic<bool> connected_{false};  // 原子操作，无需锁

public:
    bool isConnected() const {
        return connected_.load();  // 原子读取
    }

    void disconnect() {
        connected_.store(false);  // 原子写入
        // 触发通知线程退出
    }
};
```

---

### 5.3 线程生命周期

#### 通知线程生命周期

```cpp
// MCPClient::connect() - 创建通知线程
bool MCPClient::connect(const std::string& server_path,
                        const std::vector<std::string>& args) {
    // ... 连接逻辑 ...

    // 启动通知处理线程
    if (transport_type_ == MCPTransportType::STDIO) {
        notification_thread_ = std::thread([this]() {
            processNotificationsStdio();
        });
    } else if (transport_type_ == MCPTransportType::SSE) {
        notification_thread_ = std::thread([this]() {
            processNotificationsSSE();
        });
    }

    connected_.store(true);
    return true;
}

// MCPClient::disconnect() - 销毁通知线程
void MCPClient::disconnect() {
    if (!connected_.load()) {
        return;
    }

    // 1️⃣ 设置标志，触发线程退出
    connected_.store(false);

    // 2️⃣ 等待线程结束
    if (notification_thread_.joinable()) {
        notification_thread_.join();  // 阻塞等待
    }

    // 3️⃣ 清理资源
    // ...
}
```

**关键点**:

- 线程在 `connect()` 时创建
- 线程在 `disconnect()` 时销毁
- 使用 `joined()` 等待线程结束

---

## 📝 Part 1 总结

### 运行时主体识别

| 主体对象                 | 所在侧 | 包含对象                                   | 适用场景        |
| ------------------------ | ------ | ------------------------------------------ | --------------- |
| **MCPAgentIntegration**  | 客户端 | MCPClient + MCPToolManager + ToolRetriever | AI Agent（RAG） |
| **MCPServiceIntegrator** | 客户端 | MCPClient + MCPToolManager                 | 一般应用        |
| **MCPServer**            | 服务端 | ITransport + PluginsLoader                 | MCP Server      |

---

### 对象组合层次

**客户端（MCPAgentIntegration）**:

```
MCPAgentIntegration (主体)
├─ MCPClient (shared_ptr)
├─ MCPToolManager (shared_ptr)
└─ ToolRetriever (unique_ptr)
    ├─ EmbeddingService
    └─ VectorIndex
```

**服务端（MCPServer）**:

```
MCPServer (主体)
├─ ITransport (unique_ptr)
│   ├─ StdioTransport
│   └─ SseTransport
└─ PluginsLoader (unique_ptr)
    └─ Plugin[]
```

---

### 线程模型

**客户端线程**:

- **主线程**: 应用逻辑
- **通知线程**: MCPClient 后台处理
- **异步调用线程**: callToolAsync() 创建
- **HTTP线程**: EmbeddingService（RAG）

**服务端线程**:

- **主线程**: 初始化和启动
- **请求处理线程**: StdioTransport / HTTP服务器
- **SSE连接线程**: 每个客户端一个（SSE模式）
- **Plugin线程**: 插件可选线程

---

**下一部分**: Part 2 将讲解对象生命周期、实际交互流程和运行时状态管理。
