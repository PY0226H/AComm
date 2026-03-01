# MCP 运行时架构详解 (Part 2)

## 对象生命周期与交互流程

**文档类型**: 运行时架构分析  
**创建日期**: 2026-02-04

**前置阅读**: [Part 1 - 运行时主体对象与线程模型](./21_MCP_Runtime_Architecture_Part1_Main_Objects_and_Threads.md)

---

## 📋 目录

1. [对象生命周期时间线](#1️⃣-对象生命周期时间线)
2. [完整调用链追踪](#2️⃣-完整调用链追踪)
3. [运行时状态管理](#3️⃣-运行时状态管理)
4. [实例化模式](#4️⃣-实例化模式)
5. [实际运行时示例](#5️⃣-实际运行时示例)

---

## 1️⃣ 对象生命周期时间线

### 1.1 MCPAgentIntegration 完整生命周期⭐⭐⭐

```mermaid
sequenceDiagram
    participant App as AI Agent应用
    participant Agent as MCPAgentIntegration
    participant Client as MCPClient
    participant ToolMgr as MCPToolManager
    participant Retriever as ToolRetriever
    participant NotifyThread as 通知线程

    Note over App: 应用启动

    App->>Agent: 1. 创建对象<br/>MCPAgentIntegration agent;
    activate Agent
    Note over Agent: 构造函数<br/>仅初始化成员变量

    App->>Agent: 2. initialize(config)
    activate Agent

    Agent->>Client: 2.1 创建 MCPClient
    activate Client
    Note over Client: shared_ptr 创建

    Agent->>Client: 2.2 connect(server_path, args)
    Client->>Client: fork/exec MCP Server
    Client->>NotifyThread: 2.3 启动通知线程
    activate NotifyThread
    Note over NotifyThread: 后台运行<br/>processNotifications()

    Agent->>ToolMgr: 2.4 创建 MCPToolManager
    activate ToolMgr
    Agent->>ToolMgr: 2.5 initialize()
    ToolMgr->>Client: listTools()
    Client-->>ToolMgr: tools[]

    Agent->>Retriever: 2.6 创建 ToolRetriever (RAG)
    activate Retriever
    Agent->>Retriever: 2.7 initialize()
    Note over Retriever: 初始化 EmbeddingService<br/>初始化 VectorIndex

    Agent->>Retriever: 2.8 indexTools(tool_cache)
    Note over Retriever: 向量化工具描述<br/>构建索引

    Note over Agent: initialized_ = true
    deactivate Agent

    Note over App,NotifyThread: === 运行阶段 ===

    App->>Agent: 3. getRelevantTools(query)
    Agent->>Retriever: retrieve(query)
    Retriever-->>Agent: relevant_tools[]
    Agent-->>App: tools[]

    App->>Agent: 4. callTool(tool_name, args)
    Agent->>ToolMgr: executeTool(tool_name, args)
    ToolMgr->>Client: callTool(tool_name, args)
    Client-->>ToolMgr: response
    ToolMgr-->>Agent: result
    Agent-->>App: ToolCallResult

    Note over App: 应用关闭

    App->>Agent: 5. shutdown()
    activate Agent

    Agent->>Retriever: 5.1 shutdownRAG()
    deactivate Retriever
    Note over Retriever: unique_ptr.reset()

    Agent->>ToolMgr: 5.2 shutdown()
    deactivate ToolMgr
    Note over ToolMgr: shared_ptr.reset()

    Agent->>Client: 5.3 disconnect()
    Client->>NotifyThread: 停止信号<br/>connected_ = false
    deactivate NotifyThread
    Note over NotifyThread: 线程退出

    Client->>Client: join() 等待线程
    deactivate Client
    Note over Client: shared_ptr.reset()

    Note over Agent: initialized_ = false
    deactivate Agent

    App->>Agent: 6. 析构 ~MCPAgentIntegration()
    deactivate Agent
    Note over Agent: 对象销毁
```

**关键时间点**:

| 阶段       | 时间点 | 操作                             | 对象状态                      |
| ---------- | ------ | -------------------------------- | ----------------------------- |
| **创建**   | T0     | `MCPAgentIntegration agent;`     | 对象存在，未初始化            |
| **初始化** | T1     | `agent.initialize(config)`       | `initialized_=false` → `true` |
|            | T1.1   | 创建 MCPClient                   | `mcp_client_` 有效            |
|            | T1.2   | `client->connect()`              | `connected_=false` → `true`   |
|            | T1.3   | 启动通知线程                     | 后台线程运行                  |
|            | T1.4   | 创建 MCPToolManager              | `tool_manager_` 有效          |
|            | T1.5   | 创建 ToolRetriever               | `tool_retriever_` 有效        |
| **运行**   | T2-Tn  | 调用 `getRelevantTools/callTool` | 正常运行                      |
| **关闭**   | Tn+1   | `agent.shutdown()`               | 开始清理                      |
|            | Tn+1.1 | 销毁 ToolRetriever               | `tool_retriever_=nullptr`     |
|            | Tn+1.2 | 销毁 MCPToolManager              | `tool_manager_=nullptr`       |
|            | Tn+1.3 | `client->disconnect()`           | `connected_=true` → `false`   |
|            | Tn+1.4 | 等待通知线程                     | `join()` 阻塞                 |
|            | Tn+1.5 | 销毁 MCPClient                   | `mcp_client_=nullptr`         |
|            | Tn+1.6 | `initialized_=true` → `false`    | 关闭完成                      |
| **销毁**   | Tn+2   | `~MCPAgentIntegration()`         | 对象不存在                    |

---

### 1.2 MCPClient 通知线程生命周期

```mermaid
sequenceDiagram
    participant Main as 主线程
    participant Client as MCPClient
    participant Thread as 通知线程
    participant Server as MCP Server

    Main->>Client: connect(server_path, args)
    activate Client

    Client->>Server: fork/exec 启动进程
    activate Server

    Client->>Thread: 创建 std::thread
    activate Thread
    Note over Thread: while (connected_) {<br/>1. 读取 stdout<br/>2. 解析通知<br/>3. 放入队列<br/>}

    Client->>Main: 返回 true
    deactivate Client

    Note over Main,Thread: === 运行阶段 ===

    Server->>Thread: 发送通知（stdout）
    Thread->>Thread: 解析 JSON
    Thread->>Thread: notification_queue_.push()
    Thread->>Thread: cv_.notify_one()

    Note over Main: 可以从队列获取通知

    Note over Main: 应用关闭

    Main->>Client: disconnect()
    activate Client

    Client->>Client: connected_ = false
    Note over Thread: 检测到 connected_=false<br/>while循环退出

    Thread->>Thread: 线程函数返回
    deactivate Thread

    Client->>Thread: join() 等待
    Note over Client: 阻塞直到线程结束

    Client->>Server: kill(child_pid_)
    deactivate Server

    Client->>Main: 返回
    deactivate Client
```

**通知线程关键代码**:

```cpp
// 启动通知线程
void MCPClient::connect(const std::string& server_path, ...) {
    // ... 连接逻辑 ...

    connected_.store(true);  // ← T1: 设置标志

    // T2: 创建线程
    notification_thread_ = std::thread([this]() {
        processNotificationsStdio();
    });
}

// 通知线程函数
void MCPClient::processNotificationsStdio() {
    while (connected_.load()) {  // ← T3: 检查标志
        // 读取通知...
    }
    // T4: 线程退出
}

// 停止通知线程
void MCPClient::disconnect() {
    connected_.store(false);  // ← T5: 清除标志（触发T3退出）

    if (notification_thread_.joinable()) {
        notification_thread_.join();  // ← T6: 等待T4完成
    }
}
```

---

## 2️⃣ 完整调用链追踪

### 2.1 RAG智能检索调用链⭐⭐⭐

**用户操作**: `agent.getRelevantTools("计算数学表达式")`

```mermaid
sequenceDiagram
    participant App as AI应用
    participant Agent as MCPAgentIntegration
    participant Retriever as ToolRetriever
    participant EmbedSvc as EmbeddingService
    participant HttpThread as HTTP线程
    participant DashScope as DashScope API
    participant VecIdx as VectorIndex

    App->>Agent: getRelevantTools("计算数学表达式")
    activate Agent

    Agent->>Agent: 1. 检查 isRAGEnabled()
    Note over Agent: ✅ rag_initialized_ = true

    Agent->>Retriever: 2. retrieve(query, top_k)
    activate Retriever

    Retriever->>EmbedSvc: 3. getEmbedding(query)
    activate EmbedSvc

    EmbedSvc->>EmbedSvc: 4. 检查缓存
    Note over EmbedSvc: 缓存未命中

    EmbedSvc->>HttpThread: 5. 异步HTTP请求
    activate HttpThread

    HttpThread->>DashScope: 6. POST /embeddings
    activate DashScope
    Note over DashScope: model: text-embedding-v2<br/>input: "计算数学表达式"

    DashScope-->>HttpThread: 7. 返回向量 [0.12, -0.34, ...]
    deactivate DashScope

    HttpThread-->>EmbedSvc: 8. 向量数据
    deactivate HttpThread

    EmbedSvc->>EmbedSvc: 9. 缓存向量
    EmbedSvc-->>Retriever: 10. query_embedding
    deactivate EmbedSvc

    Retriever->>VecIdx: 11. search(query_embedding, top_k)
    activate VecIdx

    VecIdx->>VecIdx: 12. 计算相似度
    Note over VecIdx: 遍历工具向量<br/>计算余弦相似度<br/>排序

    VecIdx-->>Retriever: 13. 相似工具列表<br/>[calculator:0.95, math:0.82, ...]
    deactivate VecIdx

    Retriever->>Retriever: 14. 过滤阈值<br/>threshold=0.3

    Retriever-->>Agent: 15. RetrievedTool[]
    deactivate Retriever

    Agent->>Agent: 16. 转换为 ToolInfo

    Agent-->>App: 17. vector<ToolInfo>
    deactivate Agent

    Note over App: 返回：[calculator, math_solver]
```

**调用链总结**:

```
AI应用 (主线程)
  ↓ getRelevantTools()
MCPAgentIntegration
  ↓ retrieve()
ToolRetriever
  ↓ getEmbedding()
EmbeddingService
  ↓ 异步HTTP (HTTP线程)
DashScope API
  ↓ 返回向量
VectorIndex.search()
  ↓ 返回相似工具
逐层返回到应用
```

**涉及线程**:

- **主线程**: 应用调用 → MCPAgentIntegration → ToolRetriever
- **HTTP线程**: EmbeddingService 异步请求（等待返回）
- **主线程**: VectorIndex.search()（同步计算）

---

### 2.2 同步工具调用链⭐⭐⭐

**用户操作**: `agent.callTool("calculator", "{\"expression\": \"2+3\"}")`

```mermaid
sequenceDiagram
    participant App as AI应用
    participant Agent as MCPAgentIntegration
    participant ToolMgr as MCPToolManager
    participant Client as MCPClient
    participant Server as MCP Server
    participant Plugin as Calculator Plugin

    App->>Agent: callTool("calculator", args)
    activate Agent

    Agent->>Agent: 1. 检查 isAvailable()
    Note over Agent: ✅ connected_ = true

    Agent->>Agent: 2. 检查 hasToolAvailable("calculator")
    Note over Agent: ✅ 工具存在

    Agent->>Agent: 3. 开始重试循环<br/>retry_count = 0

    loop 重试循环 (最多 max_retry_count 次)
        Agent->>ToolMgr: 4. executeTool("calculator", args)
        activate ToolMgr

        ToolMgr->>ToolMgr: 5. 验证参数<br/>validateToolArguments()
        Note over ToolMgr: JSON Schema 验证

        ToolMgr->>Client: 6. callTool("calculator", args)
        activate Client

        Client->>Client: 7. 构建 JSON-RPC 请求
        Note over Client: {<br/>  "jsonrpc": "2.0",<br/>  "method": "tools/call",<br/>  "params": {...}<br/>}

        Client->>Server: 8. 发送请求 (stdin)
        activate Server

        Server->>Server: 9. 解析 JSON-RPC
        Server->>Plugin: 10. 调用 calculator
        activate Plugin

        Plugin->>Plugin: 11. 执行计算<br/>eval("2+3")

        Plugin-->>Server: 12. 返回结果<br/>{"result": 5}
        deactivate Plugin

        Server->>Server: 13. 构建响应
        Server-->>Client: 14. 发送响应 (stdout)
        deactivate Server

        Client->>Client: 15. 解析响应
        Client-->>ToolMgr: 16. MCPResponse
        deactivate Client

        ToolMgr->>ToolMgr: 17. 检查响应
        Note over ToolMgr: is_error = false

        ToolMgr-->>Agent: 18. 返回结果
        deactivate ToolMgr

        Note over Agent: ✅ 成功，退出重试循环
    end

    Agent->>Agent: 19. 计算耗时
    Agent->>Agent: 20. 构建 ToolCallResult

    Agent-->>App: 21. ToolCallResult{<br/>  success: true,<br/>  result: "5",<br/>  duration_ms: 42<br/>}
    deactivate Agent
```

**调用链总结**:

```
AI应用 (主线程)
  ↓ callTool()
MCPAgentIntegration
  ↓ executeTool()
MCPToolManager
  ↓ callTool()
MCPClient
  ↓ JSON-RPC (stdin/stdout)
MCP Server
  ↓ 调用插件
Calculator Plugin
  ↓ 执行计算
逐层返回结果
```

**错误重试机制**:

```cpp
int retry_count = 0;
while (retry_count <= config_.max_retry_count) {
    try {
        MCPResponse response = tool_manager_->executeTool(tool_name, arguments);
        return result;  // ✅ 成功，直接返回

    } catch (const std::exception& e) {
        retry_count++;

        if (retry_count <= config_.max_retry_count) {
            std::this_thread::sleep_for(
                std::chrono::milliseconds(config_.retry_delay_ms * retry_count)
            );  // 指数退避
        } else {
            result.error = "Tool call failed after retries";
            return result;  // ❌ 重试次数用尽
        }
    }
}
```

---

### 2.3 异步工具调用链⭐

**用户操作**: `agent.callToolAsync("sleep", args, callback)`

```mermaid
sequenceDiagram
    participant App as AI应用<br/>(主线程)
    participant Agent as MCPAgentIntegration<br/>(主线程)
    participant AsyncThread as 异步线程
    participant ToolMgr as MCPToolManager
    participant Client as MCPClient
    participant Server as MCP Server

    App->>Agent: callToolAsync("sleep", args, callback)
    activate Agent

    Agent->>Agent: 1. 检查 callback 有效性

    Agent->>AsyncThread: 2. 创建 detached 线程
    activate AsyncThread
    Note over AsyncThread: std::thread([...](){<br/>  ...<br/>}).detach()

    Agent-->>App: 3. 立即返回 (不等待)
    deactivate Agent

    Note over App: 主线程继续执行...

    AsyncThread->>Agent: 4. 调用 callTool() (同步)
    activate Agent

    Agent->>ToolMgr: executeTool("sleep", args)
    activate ToolMgr

    ToolMgr->>Client: callTool("sleep", args)
    activate Client

    Client->>Server: JSON-RPC 请求
    activate Server

    Server->>Server: 执行 sleep(2000ms)
    Note over Server: 睡眠 2 秒...

    Server-->>Client: 返回结果
    deactivate Server

    Client-->>ToolMgr: MCPResponse
    deactivate Client

    ToolMgr-->>Agent: result
    deactivate ToolMgr

    Agent-->>AsyncThread: ToolCallResult
    deactivate Agent

    AsyncThread->>AsyncThread: 5. 调用回调<br/>callback(result)

    Note over AsyncThread: 线程结束（detached）
    deactivate AsyncThread
```

**异步调用关键代码**:

```cpp
void MCPAgentIntegration::callToolAsync(
    const std::string& tool_name,
    const std::string& arguments,
    std::function<void(const ToolCallResult&)> callback) {

    // 1️⃣ 检查回调
    if (!callback) {
        LOG_ERROR("callToolAsync: callback is null");
        return;
    }

    // 2️⃣ 创建 detached 线程
    std::thread([this, tool_name, arguments, callback]() {
        // 3️⃣ 在新线程中同步调用
        ToolCallResult result = callTool(tool_name, arguments);

        // 4️⃣ 调用回调（在此线程执行）
        callback(result);

        // 5️⃣ 线程结束（detached 自动清理）
    }).detach();

    // 立即返回，不等待
}
```

**对比同步调用**:

| 特性       | callTool (同步) | callToolAsync (异步) |
| ---------- | --------------- | -------------------- |
| 返回时机   | 工具执行完成后  | 立即返回             |
| 阻塞主线程 | ✅ 是           | ❌ 否                |
| 线程       | 主线程          | 新创建的线程         |
| 回调执行   | -               | 在异步线程中         |
| 适用场景   | 快速工具        | 长时间运行的工具     |

---

## 3️⃣ 运行时状态管理

### 3.1 MCPAgentIntegration 状态机⭐⭐⭐

```mermaid
stateDiagram-v2
    [*] --> Created: 构造函数

    Created --> Initializing: initialize(config)

    Initializing --> Failed: 初始化失败
    Initializing --> Initialized: 初始化成功

    Failed --> [*]: 析构

    Initialized --> Connected: MCP连接成功
    Connected --> Disconnected: 连接失败/断开

    Disconnected --> Connected: 重新连接

    Connected --> RAGEnabled: RAG初始化成功
    RAGEnabled --> Connected: RAG关闭

    RAGEnabled --> ShuttingDown: shutdown()
    Connected --> ShuttingDown: shutdown()
    Disconnected --> ShuttingDown: shutdown()

    ShuttingDown --> Closed: 清理完成
    Closed --> [*]: 析构

    note right of Created
        initialized_ = false
        connected_ = false
        rag_initialized_ = false
    end note

    note right of Initialized
        initialized_ = true
        connected_ = false
        rag_initialized_ = false
    end note

    note right of Connected
        initialized_ = true
        connected_ = true
        rag_initialized_ = false
    end note

    note right of RAGEnabled
        initialized_ = true
        connected_ = true
        rag_initialized_ = true
    end note

    note right of Closed
        initialized_ = false
        connected_ = false
        rag_initialized_ = false
    end note
```

---

### 3.2 状态标志组合

```cpp
class MCPAgentIntegration {
private:
    std::atomic<bool> initialized_{false};      // 整体初始化
    std::atomic<bool> connected_{false};        // MCP 连接
    std::atomic<bool> rag_initialized_{false};  // RAG 初始化

public:
    // ====================================================================
    // 状态查询方法
    // ====================================================================

    bool isInitialized() const {
        return initialized_.load();
    }

    bool isAvailable() const {
        return initialized_.load() &&
               connected_.load() &&
               mcp_client_ &&
               mcp_client_->isConnected();
    }

    bool isRAGEnabled() const {
        return rag_initialized_.load() &&
               tool_retriever_ != nullptr;
    }
};
```

**8种状态组合**:

| initialized\_ | connected\_ | rag*initialized* | 状态描述                         |
| ------------- | ----------- | ---------------- | -------------------------------- |
| false         | false       | false            | **未初始化** （构造后）          |
| true          | false       | false            | **初始化但未连接** （降级模式）  |
| true          | true        | false            | **已连接，无RAG** （正常模式）   |
| true          | true        | true             | **已连接，有RAG** （完整模式）⭐ |
| true          | false       | true             | ❌ 不可能（连接是RAG前提）       |
| false         | true        | -                | ❌ 不可能（连接前必须初始化）    |
| false         | -           | true             | ❌ 不可能（RAG前必须初始化）     |

---

### 3.3 状态转换代码

#### initialize() - 状态转换

```cpp
bool MCPAgentIntegration::initialize(const MCPAgentConfig& config) {
    // 状态检查
    if (initialized_) {
        return true;  // 已初始化，直接返回
    }

    config_ = config;

    // ---- 状态转换 1: 未初始化 → 初始化 ----
    // (但还未连接)

    if (!config_.enable_mcp) {
        initialized_ = true;  // 降级模式
        return true;
    }

    if (config_.mcp_server_path.empty()) {
        initialized_ = true;  // 降级模式
        return true;
    }

    // ---- 状态转换 2: 连接 MCP ----
    if (!connectToMCPServer()) {
        initialized_ = true;  // 降级模式（初始化成功但未连接）
        return true;
    }

    // 此时: initialized_=true, connected_=true

    updateToolCache();

    // ---- 状态转换 3: 初始化 RAG（如果启用）----
    if (config_.rag_config.enabled) {
        initializeRAG();  // 设置 rag_initialized_=true
    }

    // 最终状态: initialized_=true, connected_=true, rag_initialized_=(根据配置)
    initialized_ = true;
    return true;
}
```

---

#### shutdown() - 状态回归

```cpp
void MCPAgentIntegration::shutdown() {
    if (!initialized_) {
        return;  // 未初始化，无需关闭
    }

    // ---- 状态转换 1: 关闭 RAG ----
    shutdownRAG();  // rag_initialized_ = false

    // ---- 状态转换 2: 断开 MCP ----
    disconnectFromMCPServer();  // connected_ = false

    // ---- 状态转换 3: 清空缓存 ----
    {
        std::lock_guard<std::mutex> lock(tool_cache_mutex_);
        tool_cache_.clear();
    }

    // ---- 状态转换 4: 标记未初始化 ----
    initialized_ = false;

    // 最终状态: 所有标志都是 false（回到构造后状态）
}
```

---

## 4️⃣ 实例化模式

### 4.1 单实例 vs 多实例

#### MCPAgentIntegration - 推荐单实例

**推荐方式**:

```cpp
// 全局单例（推荐）
class Application {
private:
    std::unique_ptr<MCPAgentIntegration> agent_;  // 单实例

public:
    void initialize() {
        agent_ = std::make_unique<MCPAgentIntegration>();
        agent_->initialize(config);
    }

    MCPAgentIntegration* getAgent() {
        return agent_.get();
    }
};
```

**为什么推荐单实例？**

- ✅ 避免重复连接 MCP Server
- ✅ 共享工具缓存
- ✅ 减少资源消耗（EmbeddingService HTTP连接池）
- ✅ 简化状态管理

---

**多实例场景**（不推荐，但可行）:

```cpp
// 多个 MCP Server 连接
MCPAgentIntegration agent1;  // 连接到 Server1
agent1.initialize(config1);

MCPAgentIntegration agent2;  // 连接到 Server2
agent2.initialize(config2);
```

**多实例开销**:

- 每个实例有独立的 MCPClient
- 每个实例有独立的通知线程
- 每个实例有独立的 ToolRetriever（重复索引）

---

### 4.2 对象分配位置

#### 栈分配 vs 堆分配

**栈分配**（局部变量）:

```cpp
void processRequest() {
    MCPAgentIntegration agent;  // 栈上分配
    agent.initialize(config);

    agent.callTool("calculator", args);

    // 函数结束时自动调用 ~MCPAgentIntegration()
}
```

**优点**:

- ✅ RAII 自动管理生命周期
- ✅ 无需手动 delete

**缺点**:

- ❌ 生命周期局限于函数scope
- ❌ 每次调用都重新初始化（开销大）

---

**堆分配**（推荐）:

```cpp
class AIAgent {
private:
    std::unique_ptr<MCPAgentIntegration> agent_;  // 堆上分配

public:
    AIAgent() {
        agent_ = std::make_unique<MCPAgentIntegration>();
    }

    void initialize() {
        agent_->initialize(config);
    }

    ~AIAgent() {
        agent_->shutdown();  // 手动关闭
        // unique_ptr 自动 delete
    }
};
```

**优点**:

- ✅ 生命周期灵活
- ✅ 可以跨函数使用
- ✅ 一次初始化，多次使用

---

## 5️⃣ 实际运行时示例

### 5.1 完整的 AI Agent 应用示例

```cpp
class MyAIAgent {
private:
    // ====================================================================
    // 成员变量
    // ====================================================================
    std::unique_ptr<MCPAgentIntegration> mcp_agent_;  // MCP 集成
    MCPAgentConfig config_;
    bool running_{false};

public:
    // ====================================================================
    // 初始化
    // ====================================================================
    bool initialize(const std::string& server_path) {
        // 1️⃣ 创建 MCPAgentIntegration
        mcp_agent_ = std::make_unique<MCPAgentIntegration>();

        // 2️⃣ 配置
        config_.mcp_server_path = server_path;
        config_.enable_mcp = true;
        config_.rag_config.enabled = true;
        config_.rag_config.api_key = std::getenv("DASHSCOPE_API_KEY");
        config_.rag_config.top_k = 5;

        // 3️⃣ 初始化
        if (!mcp_agent_->initialize(config_)) {
            std::cerr << "Failed to initialize MCP" << std::endl;
            return false;
        }

        running_ = true;
        std::cout << "AI Agent initialized" << std::endl;
        return true;
    }

    // ====================================================================
    // 处理用户查询
    // ====================================================================
    void handleQuery(const std::string& user_query) {
        if (!running_) {
            std::cout << "Agent not running" << std::endl;
            return;
        }

        std::cout << "\nUser: " << user_query << std::endl;

        // 1️⃣ RAG 检索相关工具
        auto relevant_tools = mcp_agent_->getRelevantTools(user_query);

        std::cout << "Relevant tools: ";
        for (const auto& tool : relevant_tools) {
            std::cout << tool.name << " ";
        }
        std::cout << std::endl;

        // 2️⃣ 假设选择第一个工具
        if (!relevant_tools.empty()) {
            std::string tool_name = relevant_tools[0].name;
            std::string arguments = generateArguments(user_query, tool_name);

            // 3️⃣ 调用工具
            auto result = mcp_agent_->callTool(tool_name, arguments);

            if (result.success) {
                std::cout << "Result: " << result.result << std::endl;
                std::cout << "Duration: " << result.duration_ms << "ms" << std::endl;
            } else {
                std::cout << "Error: " << result.error << std::endl;
            }
        }
    }

    // ====================================================================
    // 关闭
    // ====================================================================
    void shutdown() {
        if (!running_) {
            return;
        }

        std::cout << "Shutting down AI Agent..." << std::endl;
        mcp_agent_->shutdown();
        running_ = false;
        std::cout << "AI Agent stopped" << std::endl;
    }

    ~MyAIAgent() {
        shutdown();
    }

private:
    std::string generateArguments(const std::string& query,
                                  const std::string& tool_name) {
        // 简化：根据查询生成参数
        if (tool_name == "calculator") {
            // 提取表达式...
            return R"({"expression": "2+3"})";
        }
        return "{}";
    }
};

// ========================================================================
// 主函数
// ========================================================================
int main() {
    MyAIAgent agent;

    // 1️⃣ 初始化
    if (!agent.initialize("/usr/local/bin/mcp_server")) {
        return 1;
    }

    // 2️⃣ 处理查询
    agent.handleQuery("帮我计算 2 加 3");
    agent.handleQuery("今天北京的天气怎么样");
    agent.handleQuery("搜索最新的AI新闻");

    // 3️⃣ 关闭（析构函数自动调用）
    return 0;
}
```

**运行输出**:

```
AI Agent initialized

User: 帮我计算 2 加 3
Relevant tools: calculator math_solver
Result: {"content":[{"type":"text","text":"5"}]}
Duration: 42ms

User: 今天北京的天气怎么样
Relevant tools: weather forecast
Result: {"temperature": 15, "condition": "Sunny"}
Duration: 156ms

User: 搜索最新的AI新闻
Relevant tools: search http_get
Result: [...]
Duration: 324ms

Shutting down AI Agent...
AI Agent stopped
```

---

### 5.2 运行时对象内存布局

```
========================================================================
堆内存（Heap）
========================================================================

┌─────────────────────────────────────────────────────────────┐
│ MyAIAgent 对象                                               │
│ ┌─────────────────────────────────────────────────────────┐ │
│ │ mcp_agent_ (unique_ptr)  ────────────────┐              │ │
│ │ config_ (值类型)                         │              │ │
│ │ running_ (bool)                          │              │ │
│ └──────────────────────────────────────────┼──────────────┘ │
│                                            │                │
│    ┌───────────────────────────────────────┘                │
│    ↓                                                        │
│ ┌─────────────────────────────────────────────────────────┐ │
│ │ MCPAgentIntegration 对象                                 │ │
│ │ ┌─────────────────────────────────────────────────────┐ │ │
│ │ │ mcp_client_ (shared_ptr)  ──────────────┐          │ │ │
│ │ │ tool_manager_ (shared_ptr) ─────────────┼───┐      │ │ │
│ │ │ tool_retriever_ (unique_ptr) ───────────┼───┼──┐   │ │ │
│ │ │ config_ (值类型)                         │   │  │   │ │ │
│ │ │ tool_cache_ (vector)                     │   │  │   │ │ │
│ │ │ initialized_ (atomic<bool>)              │   │  │   │ │ │
│ │ │ connected_ (atomic<bool>)                │   │  │   │ │ │
│ │ │ rag_initialized_ (atomic<bool>)          │   │  │   │ │ │
│ │ │ tool_cache_mutex_ (mutex)                │   │  │   │ │ │
│ │ └──────────────────────────────────────────┼───┼──┼───┘ │ │
│ │                                            │   │  │     │ │
│ │    ┌───────────────────────────────────────┘   │  │     │ │
│ │    ↓                                            │  │     │ │
│ │ ┌────────────────────────────────────────────┐ │  │     │ │
│ │ │ MCPClient 对象 (引用计数=1)                │ │  │     │ │
│ │ │ - notification_thread_ (std::thread) ←──┐ │ │  │     │ │
│ │ │ - connected_ (atomic<bool>)             │ │ │  │     │ │
│ │ │ - child_pid_ (pid_t)                    │ │ │  │     │ │
│ │ │ - stdin_pipe / stdout_pipe              │ │ │  │     │ │
│ │ └────────────────────────────────────────────┘ │  │     │ │
│ │                                            │   │  │     │ │
│ │                   ┌────────────────────────┘   │  │     │ │
│ │                   ↓                            │  │     │ │
│ │ ┌────────────────────────────────────────────┐ │  │     │ │
│ │ │ MCPToolManager 对象 (引用计数=1)           │ │  │     │ │
│ │ │ - mcp_client_ (shared_ptr) ────────────────┼─┘  │     │ │
│ │ │ - tool_cache_ (vector)                     │    │     │ │
│ │ └────────────────────────────────────────────┘    │     │ │
│ │                                                   │     │ │
│ │                             ┌─────────────────────┘     │ │
│ │                             ↓                           │ │
│ │ ┌──────────────────────────────────────────────────────│ │
│ │ │ ToolRetriever 对象                                   │ │
│ │ │ ┌──────────────────────────────────────────────────┐ │ │
│ │ │ │ - EmbeddingService (组合对象)                     │ │ │
│ │ │ │   - HTTP线程池                                   │ │ │
│ │ │ │ - VectorIndex (组合对象)                          │ │ │
│ │ │ │   - tool_embeddings_ (vector<vector<float>>)     │ │ │
│ │ │ └──────────────────────────────────────────────────┘ │ │
│ │ └────────────────────────────────────────────────────┘ │ │
│ └─────────────────────────────────────────────────────────┘ │
└───────────────────────────────────────────────────────────┘

========================================================================
线程
========================================================================

主线程:
  - main()
  - MyAIAgent::handleQuery()
  - MCPAgentIntegration::callTool()

通知线程:
  - MCPClient::processNotificationsStdio()
  - while (connected_) { read stdout... }

HTTP线程池 (RAG):
  - EmbeddingService 异步请求
  - 调用 DashScope API
```

---

## 📝 Part 2 总结

**对象生命周期**:

- ✅ 创建顺序：底层→高层 (Client → ToolManager → Retriever)
- ✅ 销毁顺序：高层→底层 (Retriever → ToolManager → Client)
- ✅ 通知线程：`connect()`创建 → `disconnect()`销毁（`join()`等待）

**完整调用链**:

- ✅ RAG检索：App → Agent → Retriever → Embedding → DashScope → VectorIndex
- ✅ 同步调用：App → Agent → ToolManager → Client → Server → Plugin
- ✅ 异步调用：App → Agent → AsyncThread → (同步调用链)

**运行时状态**:

- ✅ 3个原子标志：`initialized_`, `connected_`, `rag_initialized_`
- ✅ 8种状态组合（4种有效）
- ✅ 状态机管理生命周期

**实例化模式**:

- ✅ 推荐单实例（全局或类成员）
- ✅ 堆分配 > 栈分配
- ✅ RAII 自动管理资源

**下一部分（如需要）可讲解**:

- 性能分析（调用耗时分布）
- 异常处理机制
- 配置最佳实践
- 调试技巧
