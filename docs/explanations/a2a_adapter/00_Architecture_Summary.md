# A2A Adapter 架构综合总结

> **文档版本**: v1.0  
> **创建日期**: 2026-02-07  
> **涵盖模块**: 全部 8 个核心模块

---

## 📖 目录

1. [架构概览](#架构概览)
2. [模块关系图](#模块关系图)
3. [数据流分析](#数据流分析)
4. [核心组件详解](#核心组件详解)
5. [API 索引](#api-索引)
6. [集成指南](#集成指南)
7. [最佳实践](#最佳实践)
8. [常见问题](#常见问题)

---

## 第一部分：架构概览

### 1.1 系统定位

**A2A Adapter** 是 gRPC 服务与 A2A Orchestrator 之间的协议适配层，负责：

- **协议转换**：gRPC ↔ A2A 双向转换
- **请求适配**：将 gRPC `AIQueryRequest` 转换为 A2A `MessageSendParams`
- **响应适配**：将 A2A `A2AResponse` (Task/Message) 转换为 gRPC `AIQueryResponse`
- **流式支持**：解析 SSE 流并转换为 gRPC 流式事件
- **错误映射**：A2A 错误码 → gRPC 状态码
- **任务管理**：包装 A2A TaskManager 提供 RPC 友好接口
- **指标收集**：收集查询、任务、连接等运行时指标

### 1.2 整体架构

```mermaid
graph TB
    subgraph "gRPC Layer"
        A[AIService]
    end

    subgraph "A2A Adapter Layer"
        B[A2AAdapter<br/>门面]
        C[RequestAdapter<br/>请求转换]
        D[ResponseAdapter<br/>响应转换]
        E[TaskManagerWrapper<br/>任务管理]
        F[A2AMetrics<br/>指标收集]
        G[A2AConfig<br/>配置管理]
        H[ErrorMapper<br/>错误映射]
        I[RetryPolicy<br/>重试策略]
    end

    subgraph "A2A SDK Layer"
        J[A2AClient]
        K[TaskManager]
    end

    subgraph "External Services"
        L[A2A Orchestrator]
    end

    A --> B
    B --> C
    B --> D
    B --> J
    B --> G
    C --> I
    D --> H
    E --> K
    B --> F
    J --> L
    K --> L

    style B fill:#e1f5ff,stroke:#0066cc,stroke-width:3px
    style F fill:#fff4e1,stroke:#ff9900
    style E fill:#f0f0f0,stroke:#666666
```

### 1.3 分层架构

| 层级       | 组件                                                    | 职责                     |
| ---------- | ------------------------------------------------------- | ------------------------ |
| **门面层** | `A2AAdapter`                                            | 统一入口，协调所有子组件 |
| **转换层** | `RequestAdapter`, `ResponseAdapter`                     | 协议双向转换             |
| **管理层** | `TaskManagerWrapper`                                    | 任务生命周期管理         |
| **支撑层** | `A2AConfig`, `ErrorMapper`, `RetryPolicy`, `A2AMetrics` | 配置、错误、重试、指标   |
| **通信层** | `A2AClient`, `TaskManager`                              | 与 Orchestrator 通信     |

---

## 第二部分：模块关系图

### 2.1 依赖关系

```mermaid
graph LR
    A[A2AAdapter] --> B[RequestAdapter]
    A --> C[ResponseAdapter]
    A --> D[A2AClient]
    A --> E[A2AConfig]

    B --> F[RetryPolicy]
    C --> G[ErrorMapper]

    H[TaskManagerWrapper] --> I[TaskManager]
    H --> J[TaskStateValidator]

    K[A2AMetrics] -.-> A
    K -.-> H

    style A fill:#e1f5ff,stroke:#0066cc,stroke-width:3px
    style K fill:#fff4e1,stroke:#ff9900
```

**依赖说明**：

- **强依赖** (实线)：直接调用或组合
- **弱依赖** (虚线)：可选的集成（如指标收集）

### 2.2 模块职责矩阵

| 模块               | 配置 | 转换 | 通信 | 管理 | 监控 | 验证 |
| ------------------ | :--: | :--: | :--: | :--: | :--: | :--: |
| A2AAdapter         |  ✅  |  ✅  |  ✅  |  —   |  ✅  |  —   |
| RequestAdapter     |  —   |  ✅  |  —   |  —   |  —   |  —   |
| ResponseAdapter    |  —   |  ✅  |  —   |  —   |  —   |  —   |
| TaskManagerWrapper |  —   |  —   |  —   |  ✅  |  —   |  ✅  |
| A2AConfig          |  ✅  |  —   |  —   |  —   |  —   |  ✅  |
| ErrorMapper        |  —   |  ✅  |  —   |  —   |  —   |  —   |
| RetryPolicy        |  ✅  |  —   |  ✅  |  —   |  —   |  —   |
| A2AMetrics         |  —   |  —   |  —   |  —   |  ✅  |  —   |

---

## 第三部分：数据流分析

### 3.1 同步查询流程

```mermaid
sequenceDiagram
    participant S as gRPC Service
    participant A as A2AAdapter
    participant RA as RequestAdapter
    participant C as A2AClient
    participant O as Orchestrator
    participant RSP as ResponseAdapter
    participant M as A2AMetrics

    S->>A: processQuery(request, response)
    A->>M: recordQueryRequest()
    A->>RA: convertToA2A(request)
    RA-->>A: MessageSendParams
    A->>C: send_message(params)
    C->>O: HTTP POST /messages
    O-->>C: A2AResponse (Task/Message)
    C-->>A: A2AResponse
    A->>RSP: convertFromA2A(a2a_resp, response)
    RSP-->>A: (填充 response)
    A->>M: recordQueryComplete(duration, success)
    A-->>S: true
```

**关键步骤**：

1. **请求转换** (L86-87)：`RequestAdapter::convertToA2A()`
2. **发送请求** (L90)：`A2AClient::send_message()`
3. **响应转换** (L93)：`ResponseAdapter::convertFromA2A()`
4. **计算耗时** (L96-99)：`steady_clock` 测量
5. **指标记录** (贯穿始终)：`A2AMetrics::record*()`

### 3.2 流式查询流程

```mermaid
sequenceDiagram
    participant S as gRPC Service
    participant A as A2AAdapter
    participant C as A2AClient
    participant O as Orchestrator
    participant RSP as ResponseAdapter

    S->>A: processQueryStreaming(request, callback)
    A->>C: send_message_streaming(params, lambda)

    loop SSE 流式传输
        O-->>C: data: {"result":{"type":"chunk",...}}
        C->>A: lambda(event_line)
        A->>A: 解析 SSE + JSON
        A->>RSP: buildStreamEvent(content, type)
        RSP-->>A: AIStreamEvent
        A->>S: callback(event)
    end

    O-->>C: [流结束]
    A->>RSP: buildStreamEvent("", "complete")
    A->>S: callback(complete_event)
```

**SSE 解析步骤** (L159-238)：

1. 移除换行符 (`\n`, `\r\n`)
2. 提取 `data: ` 后的 JSON
3. 解析 JSON（容错处理）
4. 根据 `type` 分发事件：
   - `chunk` → `partial`
   - `stream_start` → `status`
   - `error` → `error`

### 3.3 任务管理流程

```mermaid
flowchart TD
    A[创建任务] --> B[generateUniqueTaskId]
    B --> C{ID 冲突?}
    C -->|是| B
    C -->|否| D[created_task_ids_.insert]
    D --> E[TaskManager.create_task]
    E --> F[trackContextTask]

    G[更新状态] --> H[getTask 获取当前状态]
    H --> I[TaskStateValidator.isValidTransition]
    I --> J{合法?}
    J -->|否| K[抛异常]
    J -->|是| L[TaskManager.update_status]
    L --> M[触发回调]

    N[查询历史] --> O[context_to_tasks_ 查映射]
    O --> P[遍历 task_ids]
    P --> Q[store.get_history]
    Q --> R[合并消息]
```

---

## 第四部分：核心组件详解

### 4.1 A2AAdapter（门面）

**核心方法**：

| 方法                             | 说明         | 返回值 |
| -------------------------------- | ------------ | ------ |
| `initialize(config)`             | 初始化适配器 | `bool` |
| `processQuery(req, resp)`        | 同步查询     | `bool` |
| `processQueryAsync(req, cb)`     | 异步查询     | `void` |
| `processQueryStreaming(req, cb)` | 流式查询     | `void` |
| `isAvailable()`                  | 检查可用性   | `bool` |

**设计模式**：Facade Pattern, RAII

**关键实现**：

- 双层异常捕获（`A2AException` → 通用异常）
- SSE 流式解析（健壮的 JSON 容错）
- 性能测量（`steady_clock`）

---

### 4.2 RequestAdapter（请求转换）

**转换映射**：

| gRPC 字段    | A2A 字段          | 说明                                                  |
| ------------ | ----------------- | ----------------------------------------------------- |
| `request_id` | 生成 `message_id` | 格式: `msg-<hex_timestamp>-<counter>`                 |
| `query`      | `parts[0].text`   | 文本转 TextPart                                       |
| `context_id` | `context_id`      | 直接复制（可选）                                      |
| `agent_id`   | `agent_id`        | 直接复制                                              |
| `streaming`  | (影响调用方式)    | 决定调用 `send_message` 还是 `send_message_streaming` |

**ID 生成**：

- 十六进制时间戳 + 计数器
- 非原子计数器（建议单线程或每线程独立实例）

---

### 4.3 ResponseAdapter（响应转换）

**类型分发**：

```cpp
if (a2a_response.is_task()) {
    // Task 处理：反向遍历历史找 Agent 消息
    for (auto it = history.rbegin(); it != history.rend(); ++it) {
        if (it->role() == MessageRole::Agent) {
            answer = extractTextContent(*it);
            break;
        }
    }
} else if (a2a_response.is_message()) {
    // Message 处理：直接提取
    answer = extractTextContent(message);
}
```

**Part 处理**：

- `part->kind() == PartKind::Text` → `dynamic_cast<TextPart*>`
- 多个 Part 用换行连接

---

### 4.4 TaskManagerWrapper（任务管理）

**核心功能**：

1. **ID 唯一性**：`unordered_set<string>` + 冲突重试
2. **状态验证**：`TaskStateValidator` 强制状态机规则
3. **Context 映射**：`unordered_map<context_id, vector<task_id>>`
4. **统计功能**：
   - 总任务数：`atomic<size_t>`
   - 活跃任务：创建时 `++`，完成时 `--`

**状态机**：

```
Submitted → Running → {Completed, Failed, Canceled}
Submitted → {Canceled, Rejected}
```

---

### 4.5 A2AMetrics（指标收集）

**指标类别**：

| 类别  | 计数器                                                     | 说明       |
| ----- | ---------------------------------------------------------- | ---------- |
| 查询  | `total_queries_`, `successful_queries_`, `failed_queries_` | 查询统计   |
| 任务  | `total_tasks_`, `active_tasks_`, `completed_tasks_`        | 任务统计   |
| Agent | `registered_agents_`, `healthy_agents_`                    | Agent 健康 |
| 连接  | `connection_attempts_`, `messages_sent_`, `bytes_sent_`    | 网络流量   |

**设计特点**：

- Singleton（Magic Static）
- 原子计数器（无锁并发）
- 手动 JSON 导出（无外部依赖）
- `ScopedTimer` RAII 计时

---

## 第五部分：API 索引

### 5.1 公共接口速查

#### A2AAdapter

```cpp
// 初始化
bool initialize(const A2AConfig& config);
void shutdown();
bool isAvailable() const;

// 查询
bool processQuery(const AIQueryRequest& req, AIQueryResponse* resp);
void processQueryAsync(const AIQueryRequest& req, CallbackFunc cb);
void processQueryStreaming(const AIQueryRequest& req, StreamCallbackFunc cb);
```

#### RequestAdapter

```cpp
MessageSendParams convertToA2A(const AIQueryRequest& request);
std::string generateMessageId();  // msg-<hex>-<counter>
```

#### ResponseAdapter

```cpp
void convertFromA2A(const A2AResponse& a2a_resp,
                   const std::string& request_id,
                   AIQueryResponse* rpc_resp);
std::string extractTextContent(const AgentMessage& msg);
void buildStreamEvent(const std::string& data,
                     const std::string& context_id,
                     const std::string& type,
                     AIStreamEvent* event);
```

#### TaskManagerWrapper

```cpp
// 任务操作
AgentTask createTask(const std::string& context_id = "");
AgentTask getTask(const std::string& task_id);
bool taskExists(const std::string& task_id);
AgentTask cancelTask(const std::string& task_id);

// 状态管理
bool updateTaskState(const std::string& task_id, TaskState state, ...);
TaskState getTaskState(const std::string& task_id);
void setStateChangeCallback(TaskStateCallback cb);

// 历史查询
std::vector<AgentMessage> getHistory(const std::string& context_id, int max = 0);
std::vector<std::string> getTasksByContext(const std::string& context_id);

// 统计
size_t getTotalTasksCreated() const;
size_t getActiveTaskCount() const;
```

#### A2AMetrics

```cpp
// 单例访问
static A2AMetrics& getInstance();

// 查询指标
void recordQueryRequest(const std::string& agent_id, bool streaming);
void recordQueryComplete(const std::string& agent_id, int64_t ms, bool success);

// 任务指标
void recordTaskCreated(const std::string& task_id);
void recordTaskComplete(const std::string& task_id, int64_t ms, bool success);

// 导出
std::string exportJson() const;
void reset();
```

---

## 第六部分：集成指南

### 6.1 快速开始

**步骤 1：初始化配置**

```cpp
#include "agent_rpc/a2a_adapter/a2a_adapter.h"
#include "agent_rpc/a2a_adapter/a2a_config.h"

// 创建配置
A2AConfig config;
config.orchestrator_url = "http://localhost:8080";
config.default_agent_id = "agent-general";
config.enable_streaming = true;
config.max_retries = 3;
config.timeout_ms = 30000;

// 验证配置
if (!config.validate()) {
    std::cerr << "配置验证失败，使用了默认值\n";
}
```

**步骤 2：初始化适配器**

```cpp
A2AAdapter adapter;
if (!adapter.initialize(config)) {
    std::cerr << "初始化失败\n";
    return 1;
}

std::cout << "A2A Adapter 已就绪\n";
```

**步骤 3：处理查询**

```cpp
// 构建请求
AIQueryRequest request;
request.set_request_id("req-123");
request.set_query("What is artificial intelligence?");
request.set_agent_id("agent-general");

// 同步查询
AIQueryResponse response;
if (adapter.processQuery(request, &response)) {
    std::cout << "Answer: " << response.answer() << "\n";
    std::cout << "Time: " << response.processing_time_ms() << " ms\n";
} else {
    std::cerr << "Error [" << response.status().code() << "]: "
              << response.status().message() << "\n";
}
```

### 6.2 集成到 gRPC Service

```cpp
class AIServiceImpl final : public AIService::Service {
private:
    A2AAdapter adapter_;

public:
    bool Initialize() {
        A2AConfig config;
        config.orchestrator_url = "http://orchestrator:8080";
        return adapter_.initialize(config);
    }

    Status Query(ServerContext* ctx,
                const AIQueryRequest* req,
                AIQueryResponse* resp) override {

        // 检查适配器可用性
        if (!adapter_.isAvailable()) {
            return Status(StatusCode::UNAVAILABLE, "A2A adapter not ready");
        }

        // 处理查询
        if (!adapter_.processQuery(*req, resp)) {
            return Status(StatusCode::INTERNAL, resp->status().message());
        }

        return Status::OK;
    }

    Status QueryStreaming(ServerContext* ctx,
                         const AIQueryRequest* req,
                         ServerWriter<AIStreamEvent>* writer) override {

        adapter_.processQueryStreaming(*req,
            [writer](const AIStreamEvent& event) {
                writer->Write(event);
            });

        return Status::OK;
    }
};
```

### 6.3 集成指标收集

```cpp
// 在查询处理中记录指标
void ProcessQueryWithMetrics(A2AAdapter& adapter,
                            const AIQueryRequest& req,
                            AIQueryResponse* resp) {
    auto& metrics = A2AMetrics::getInstance();

    // 记录请求
    metrics.recordQueryRequest(req.agent_id(), req.streaming());

    // 处理查询（自动计时）
    ScopedTimer timer([&](int64_t duration_ms) {
        bool success = (resp->status().code() == 0);
        metrics.recordQueryComplete(req.agent_id(), duration_ms, success);
    });

    bool result = adapter.processQuery(req, resp);

    if (!result) {
        metrics.recordQueryError(req.agent_id(), "query_failed");
    }
}

// 定期导出指标
void ExportMetricsLoop() {
    while (true) {
        std::this_thread::sleep_for(std::chrono::seconds(60));

        auto& metrics = A2AMetrics::getInstance();
        std::string json = metrics.exportJson();

        // 写入文件或发送到监控系统
        std::ofstream file("/var/metrics/a2a_metrics.json");
        file << json;
    }
}
```

---

## 第七部分：最佳实践

### 7.1 配置管理

**✅ 推荐做法**：

```cpp
// 使用配置文件或环境变量
A2AConfig config;
config.orchestrator_url = getenv("A2A_ORCHESTRATOR_URL");
config.timeout_ms = std::stoi(getenv("A2A_TIMEOUT_MS"));

// 验证配置
if (!config.validate()) {
    // 记录警告但继续（已应用默认值）
    LOG(WARNING) << "配置验证失败，使用默认值";
}
```

**❌ 避免**：

```cpp
// 硬编码 URL
A2AConfig config;
config.orchestrator_url = "http://localhost:8080";  // 生产环境会失败
```

### 7.2 错误处理

**✅ 推荐做法**：

```cpp
AIQueryResponse response;
if (!adapter.processQuery(request, &response)) {
    int code = response.status().code();
    std::string msg = response.status().message();

    if (code == -1) {
        // 系统错误
        LOG(ERROR) << "系统错误: " << msg;
        // 考虑重启或重新初始化
    } else {
        // A2A 错误
        LOG(WARNING) << "A2A 错误 [" << code << "]: " << msg;
        // 返回给客户端
    }

    return false;
}
```

### 7.3 资源管理

**✅ 推荐做法**：

```cpp
class MyService {
private:
    A2AAdapter adapter_;

public:
    ~MyService() {
        adapter_.shutdown();  // RAII 会自动调用，但显式调用更清晰
    }
};
```

### 7.4 线程安全

**✅ 推荐做法**：

```cpp
// A2AAdapter 不是线程安全的，每个线程独立实例
thread_local A2AAdapter thread_adapter;

// 或使用锁保护
std::mutex adapter_mutex;
A2AAdapter global_adapter;

void HandleRequest() {
    std::lock_guard<std::mutex> lock(adapter_mutex);
    global_adapter.processQuery(...);
}
```

**指标收集是线程安全的**：

```cpp
// A2AMetrics 是单例且线程安全，可并发调用
auto& metrics = A2AMetrics::getInstance();
metrics.recordQueryRequest(...);  // 多线程安全
```

---

## 第八部分：常见问题

### Q1: 为什么 `processQuery` 返回 `false`？

**可能原因**：

1. **未初始化**：忘记调用 `initialize()`
2. **Orchestrator 不可用**：检查 URL 和服务状态
3. **A2A 异常**：查看 `response.status().message()` 获取详情

**解决方法**：

```cpp
if (!adapter.processQuery(req, &resp)) {
    std::cerr << "错误: " << resp.status().message() << "\n";

    // 检查是否是连接错误
    if (resp.status().message().find("not be running") != std::string::npos) {
        std::cerr << "提示: 请确认 Orchestrator 正在运行\n";
    }
}
```

### Q2: 流式查询收不到事件？

**可能原因**：

1. **未启用流式**：`config.enable_streaming = false`
2. **SSE 格式错误**：Orchestrator 返回格式不符合
3. **JSON 解析失败**：事件数据格式错误

**调试方法**：

```cpp
// 检查配置
std::cout << "Streaming enabled: " << config.enable_streaming << "\n";

// 在 lambda 中添加日志
adapter.processQueryStreaming(request,
    [](const std::string& event_line) {
        std::cout << "收到事件: " << event_line << "\n";  // 调试输出
        // ... 解析逻辑
    });
```

### Q3: 如何实现超时控制？

**当前实现**：

- A2AClient 本身支持超时（`config.timeout_ms`）
- 适配器层未额外实现超时

**扩展方案**：

```cpp
// 使用 std::future 实现超时
auto future = std::async(std::launch::async, [&]() {
    return adapter.processQuery(req, &resp);
});

if (future.wait_for(std::chrono::seconds(30)) == std::future_status::timeout) {
    std::cerr << "查询超时\n";
    return false;
}

return future.get();
```

### Q4: 任务 ID 冲突怎么办？

**内置机制**：

- `TaskManagerWrapper::createTask()` 自动重试最多 100 次
- 使用时间戳 + 随机数，冲突概率极低

**如果仍然冲突**：

```cpp
try {
    auto task = wrapper.createTask(context_id);
} catch (const std::runtime_error& e) {
    if (std::string(e.what()).find("unique task ID") != std::string::npos) {
        // ID 生成失败，可能是系统时间问题
        LOG(ERROR) << "任务 ID 生成失败: " << e.what();
    }
}
```

### Q5: 如何监控适配器性能？

**使用 A2AMetrics**：

```cpp
// 获取统计信息
auto& metrics = A2AMetrics::getInstance();

std::cout << "总查询数: " << metrics.getTotalQueries() << "\n";
std::cout << "成功率: " <<
    (metrics.getSuccessfulQueries() * 100.0 / metrics.getTotalQueries()) << "%\n";
std::cout << "平均延迟: " << metrics.getAverageQueryLatency() << " ms\n";
std::cout << "活跃任务: " << metrics.getActiveTasks() << "\n";

// 导出完整指标
std::string json = metrics.exportJson();
```

---

## 总结

### 核心要点

1. **A2AAdapter 是门面**：整合所有子组件，提供统一接口
2. **双向转换**：RequestAdapter (RPC→A2A)、ResponseAdapter (A2A→RPC)
3. **三种模式**：同步、异步（待完善）、流式（SSE + JSON）
4. **任务管理**：ID 唯一性、状态机验证、Context 映射
5. **指标收集**：单例、原子计数器、线程安全
6. **错误处理**：双层异常捕获、友好错误消息
7. **流式解析**：健壮的 SSE 和 JSON 容错处理

### 学习路径

**入门**：

1. [A2AConfig](file:///Users/panyihang/Downloads/Projects/-agent-communication/docs/explanations/a2a_adapter/01_A2AConfig_explanation.md) - 配置管理
2. [A2AAdapter](file:///Users/panyihang/Downloads/Projects/-agent-communication/docs/explanations/a2a_adapter/08_A2AAdapter_explanation.md) - 主适配器

**进阶**：3. [RequestAdapter](file:///Users/panyihang/Downloads/Projects/-agent-communication/docs/explanations/a2a_adapter/04_RequestAdapter_explanation.md) - 请求转换 4. [ResponseAdapter](file:///Users/panyihang/Downloads/Projects/-agent-communication/docs/explanations/a2a_adapter/05_ResponseAdapter_explanation.md) - 响应转换

**深入**：5. [TaskManagerWrapper](file:///Users/panyihang/Downloads/Projects/-agent-communication/docs/explanations/a2a_adapter/06_TaskManagerWrapper_explanation.md) - 任务管理 6. [A2AMetrics](file:///Users/panyihang/Downloads/Projects/-agent-communication/docs/explanations/a2a_adapter/07_A2AMetrics_explanation.md) - 指标收集

**完整**：7. [ErrorMapper](file:///Users/panyihang/Downloads/Projects/-agent-communication/docs/explanations/a2a_adapter/02_ErrorMapper_explanation.md) - 错误映射 8. [RetryPolicy](file:///Users/panyihang/Downloads/Projects/-agent-communication/docs/explanations/a2a_adapter/03_RetryPolicy_explanation.md) - 重试策略

---

**文档完成日期**: 2026-02-07  
**版本**: v1.0  
**维护者**: A2A Adapter Team
