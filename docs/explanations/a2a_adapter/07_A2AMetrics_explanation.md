# A2AMetrics 指标收集器详解

## 第一部分：模块概览

### 1.1 模块定位

**一句话总结**：A2AMetrics 是单例模式的指标收集器，使用原子变量记录 A2A 适配器的查询、任务、Agent 和连接指标，提供线程安全的统计和 JSON 导出功能。

**核心职责**：

- 收集查询指标（总数、成功、失败、延迟）
- 收集任务指标（创建、完成、活跃数）
- 收集 Agent 指标（注册、健康、路由）
- 收集连接指标（连接尝试、消息、流量）
- 提供线程安全的计数器（atomic）
- 导出 JSON 格式的指标数据
- 支持指标重置

**在系统中的位置**：

```
A2AAdapter → A2AMetrics (singleton)
         ↓
     Metrics Export (JSON)
```

### 1.2 快速参考卡片

| 属性     | 值                                                                                                                                                                                                                                                            |
| -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 文件位置 | [a2a_metrics.h](file:///Users/panyihang/Downloads/Projects/-agent-communication/a2a_adapter/include/agent_rpc/a2a_adapter/a2a_metrics.h) + [a2a_metrics.cpp](file:///Users/panyihang/Downloads/Projects/-agent-communication/a2a_adapter/src/a2a_metrics.cpp) |
| 依赖项   | `std::atomic`, `std::mutex`, `std::chrono`                                                                                                                                                                                                                    |
| 被依赖者 | `A2AAdapter`, 所有 A2A 相关组件                                                                                                                                                                                                                               |
| 设计模式 | Singleton Pattern, RAII (ScopedTimer)                                                                                                                                                                                                                         |
| 复杂度   | ⭐⭐⭐ (中等)                                                                                                                                                                                                                                                 |
| 代码行数 | 222 行(.h) + 214 行(.cpp) = 436 行                                                                                                                                                                                                                            |
| 需求映射 | 10.5                                                                                                                                                                                                                                                          |

---

## 第二部分：设计动机

### 2.1 要解决的问题

**问题域描述**：
在生产环境中运行 A2A 适配器时，需要监控各种运行时指标：

**监控需求**：

1. **查询性能**：查询量、成功率、平均延迟
2. **任务状态**：活跃任务数、完成率
3. **Agent 健康**：注册的 Agent 数量、健康状态
4. **连接稳定性**：连接成功率、消息流量
5. **实时访问**：多个线程并发记录指标
6. **数据导出**：以标准格式（JSON）导出供监控系统使用

**没有这个模块会怎样**：

```cpp
// ❌ 分散的计数器，难以管理
static int query_count = 0;  // 线程不安全！
static int task_count = 0;   // 分散在各处

// 无法统一导出
// 无法保证线程安全
// 无法重置指标
```

**设计目标**：

- **集中管理**：所有指标在一处收集
- **线程安全**：支持多线程并发记录
- **高性能**：使用原子变量避免锁开销
- **易用性**：单例模式全局访问
- **可导出**：标准 JSON 格式

### 2.2 设计约束与权衡

**选择的权衡**：

- ✅ **优先保证**：线程安全、性能（atomic）
- ⚖️ **适度权衡**：灵活性（固定的指标类型）
- ❌ **不追求**：持久化（仅内存存储）

**为什么这样权衡**：

- 原子变量提供无锁的线程安全（性能最优）
- 固定指标类型简化设计（满足当前需求）
- 内存存储足够（可外部定期导出持久化）

---

## 第三部分：核心概念

### 3.1 关键数据结构

#### 主类：`A2AMetrics`（单例）

```cpp
class A2AMetrics {
public:
    static A2AMetrics& getInstance();  // 单例访问

    // 记录方法
    void recordQueryRequest(agent_id, streaming);
    void recordQueryComplete(agent_id, duration_ms, success);
    void recordTaskCreated(task_id);
    // ... 更多记录方法

    // 查询方法
    uint64_t getTotalQueries() const;
    double getAverageQueryLatency() const;
    std::string exportJson() const;
    void reset();

private:
    A2AMetrics() = default;  // 私有构造
    // ... 原子计数器
};
```

**指标分类**：

| 类别      | 计数器                    | 说明                   |
| --------- | ------------------------- | ---------------------- |
| **查询**  | `total_queries_`          | 查询总数               |
|           | `successful_queries_`     | 成功查询               |
|           | `failed_queries_`         | 失败查询               |
|           | `streaming_queries_`      | 流式查询               |
|           | `total_query_latency_ms_` | 总延迟（计算平均值用） |
| **任务**  | `total_tasks_`            | 任务总数               |
|           | `active_tasks_`           | 活跃任务               |
|           | `completed_tasks_`        | 完成任务               |
|           | `failed_tasks_`           | 失败任务               |
| **Agent** | `registered_agents_`      | 注册的 Agent           |
|           | `healthy_agents_`         | 健康的 Agent           |
|           | `routing_decisions_`      | 路由决策次数           |
| **连接**  | `connection_attempts_`    | 连接尝试               |
|           | `successful_connections_` | 成功连接               |
|           | `messages_sent_`          | 发送的消息             |
|           | `messages_received_`      | 接收的消息             |
|           | `bytes_sent_`             | 发送字节数             |
|           | `bytes_received_`         | 接收字节数             |

---

#### 辅助类：`ScopedTimer`（独立类）

```cpp
class ScopedTimer {
public:
    ScopedTimer(std::function<void(int64_t)> callback);
    ~ScopedTimer();  // 析构时调用callback传入耗时

private:
    std::function<void(int64_t)> callback_;
    std::chrono::steady_clock::time_point start_;
};
```

**RAII 计时器**：

- 构造时记录开始时间
- 析构时计算耗时并调用回调
- 自动计时，无需手动停止

---

### 3.2 核心概念模型

**单例访问模式**：

```mermaid
flowchart LR
    A[线程1] --> B[getInstance]
    C[线程2] --> B
    D[线程3] --> B
    B --> E[static instance<br/>Magic Static]
    E --> F[记录指标]
```

**指标记录流程**：

```mermaid
flowchart TD
    A[调用 recordQueryRequest] --> B[total_queries_++]
    B --> C{streaming?}
    C -->|是| D[streaming_queries_++]
    C -->|否| E[完成]
    D --> E

    style B fill:#e1f5ff
    style D fill:#ffe1f5
```

**JSON 导出结构**：

```json
{
  "queries": {
    "total": 1000,
    "successful": 980,
    "failed": 20,
    "streaming": 500,
    "average_latency_ms": 125.5
  },
  "tasks": {
    "total": 500,
    "active": 10,
    "completed": 480,
    "failed": 10
  },
  "agents": {
    "registered": 5,
    "healthy": 4,
    "routing_decisions": 200
  },
  "connections": {
    "attempts": 100,
    "successful": 98,
    "messages_sent": 2000,
    "messages_received": 1800,
    "bytes_sent": 1048576,
    "bytes_received": 983040
  }
}
```

---

## 第四部分：API 接口详解

### 4.1 公共接口概览

**单例访问**：

- `getInstance()` - 获取单例实例

**查询指标**：

- `recordQueryRequest(agent_id, streaming)` - 记录查询请求
- `recordQueryComplete(agent_id, duration_ms, success)` - 记录查询完成
- `recordQueryError(agent_id, error_type)` - 记录查询错误

**任务指标**：

- `recordTaskCreated(task_id)` - 记录任务创建
- `recordTaskStateChange(task_id, from, to)` - 记录状态变更
- `recordTaskComplete(task_id, duration_ms, success)` - 记录任务完成

**Agent 指标**：

- `recordAgentRegistered(agent_id)` - 记录 Agent 注册
- `recordAgentUnregistered(agent_id)` - 记录 Agent 注销
- `recordAgentHealthCheck(agent_id, healthy)` - 记录健康检查
- `recordAgentRouting(from, to, skill)` - 记录路由决策

**连接指标**：

- `recordConnectionAttempt(url, success)` - 记录连接尝试
- `recordMessageSent(type, size)` - 记录消息发送
- `recordMessageReceived(type, size)` - 记录消息接收

**查询与导出**：

- `getTotalQueries()` - 获取查询总数
- `getAverageQueryLatency()` - 获取平均延迟
- `exportJson()` - 导出JSON
- `reset()` - 重置所有指标

---

### 4.2 方法详细说明

#### 方法 1：`getInstance()`（静态）

**签名**：

```cpp
static A2AMetrics& getInstance();
```

**功能**：
获取单例实例（线程安全）。

**实现逻辑**：

```cpp
A2AMetrics& A2AMetrics::getInstance() {
    static A2AMetrics instance;  // C++11 Magic Static
    return instance;
}
```

**Magic Static 保证**：

- C++11 起，静态局部变量的初始化是线程安全的
- 编译器生成隐式的互斥保护
- 首次调用时初始化，后续直接返回

**使用示例**：

```cpp
// 全局任意位置访问
auto& metrics = A2AMetrics::getInstance();
metrics.recordQueryRequest("agent-1", false);
```

---

#### 方法 2：`recordQueryRequest()`

**签名**：

```cpp
void recordQueryRequest(const std::string& agent_id, bool streaming);
```

**功能**：
记录一次查询请求的开始。

**实现逻辑**：

```cpp
void A2AMetrics::recordQueryRequest(
    const std::string& /*agent_id*/,  // 参数未使用（预留）
    bool streaming) {

    total_queries_++;  // 原子递增
    if (streaming) {
        streaming_queries_++;
    }
}
```

**线程安全性**：

- ✅ `total_queries_` 是 `std::atomic<uint64_t>`
- ✅ `++` 操作是原子的
- ✅ 无需额外锁

**使用示例**：

```cpp
// 开始处理查询
auto& metrics = A2AMetrics::getInstance();
metrics.recordQueryRequest("agent-ai", request.streaming());

// ... 处理查询 ...
```

---

#### 方法 3：`recordQueryComplete()`

**签名**：

```cpp
void recordQueryComplete(
    const std::string& agent_id,
    int64_t duration_ms,
    bool success);
```

**功能**：
记录查询完成，更新延迟和成功/失败计数。

**实现逻辑**：

```cpp
void A2AMetrics::recordQueryComplete(
    const std::string& /*agent_id*/,
    int64_t duration_ms,
    bool success) {

    // 累加总延迟（用于计算平均值）
    total_query_latency_ms_ += duration_ms;

    if (success) {
        successful_queries_++;
    } else {
        failed_queries_++;
    }
}
```

**配合 ScopedTimer 使用**：

```cpp
void handleQuery() {
    auto& metrics = A2AMetrics::getInstance();
    metrics.recordQueryRequest("agent-1", false);

    // 自动计时
    ScopedTimer timer([&](int64_t duration_ms) {
        metrics.recordQueryComplete("agent-1", duration_ms, true);
    });

    // ... 处理逻辑 ...
}  // 析构时自动调用 recordQueryComplete
```

---

#### 方法 4：`recordTaskCreated()`

**签名**：

```cpp
void recordTaskCreated(const std::string& task_id);
```

**功能**：
记录任务创建，增加总数和活跃数。

**实现逻辑**：

```cpp
void A2AMetrics::recordTaskCreated(const std::string& /*task_id*/) {
    total_tasks_++;
    active_tasks_++;
}
```

**活跃任务追踪**：

- `active_tasks_` 在创建时 `++`
- 在完成时 `--`（见 `recordTaskComplete`）

---

#### 方法 5：`recordTaskComplete()`

**签名**：

```cpp
void recordTaskComplete(
    const std::string& task_id,
    int64_t duration_ms,
    bool success);
```

**功能**：
记录任务完成，减少活跃数，增加完成/失败数。

**实现逻辑**：

```cpp
void A2AMetrics::recordTaskComplete(
    const std::string& /*task_id*/,
    int64_t /*duration_ms*/,  // 参数未使用（可扩展）
    bool success) {

    // 减少活跃任务（防止下溢）
    if (active_tasks_ > 0) {
        active_tasks_--;
    }

    if (success) {
        completed_tasks_++;
    } else {
        failed_tasks_++;
    }
}
```

**边界保护**：

- 检查 `active_tasks_ > 0` 防止下溢
- 原子变量的比较和递减不是原子的整体操作，但在这里可接受（统计数据允许小误差）

---

#### 方法 6：`getAverageQueryLatency()`

**签名**：

```cpp
double getAverageQueryLatency() const;
```

**功能**：
计算平均查询延迟（毫秒）。

**实现逻辑**：

```cpp
double A2AMetrics::getAverageQueryLatency() const {
    uint64_t total = total_queries_.load();
    if (total == 0) {
        return 0.0;  // 避免除零
    }
    return static_cast<double>(total_query_latency_ms_.load()) / total;
}
```

**计算公式**：

```
平均延迟 = 总延迟 / 查询总数
```

**使用示例**：

```cpp
auto& metrics = A2AMetrics::getInstance();
double avg_latency = metrics.getAverageQueryLatency();
std::cout << "平均延迟: " << avg_latency << " ms\n";
```

---

#### 方法 7：`exportJson()`

**签名**：

```cpp
std::string exportJson() const;
```

**功能**：
将所有指标导出为 JSON 字符串（手动构造）。

**实现逻辑**（关键部分）：

```cpp
std::string A2AMetrics::exportJson() const {
    std::lock_guard<std::mutex> lock(mutex_);  // 🔍 导出时加锁

    std::ostringstream oss;
    oss << "{\n";
    oss << "  \"queries\": {\n";
    oss << "    \"total\": " << total_queries_.load() << ",\n";
    oss << "    \"successful\": " << successful_queries_.load() << ",\n";
    oss << "    \"failed\": " << failed_queries_.load() << ",\n";
    oss << "    \"streaming\": " << streaming_queries_.load() << ",\n";
    oss << "    \"average_latency_ms\": " << std::fixed << std::setprecision(2)
        << getAverageQueryLatency() << "\n";
    oss << "  },\n";
    // ... 任务、Agent、连接指标 ...
    oss << "}";

    return oss.str();
}
```

**为什么手动构造 JSON**：

- 避免依赖第三方库（`nlohmann/json`）
- 简单且高效
- 格式固定，无需灵活性

**为什么加锁**：

- 虽然原子变量读取是线程安全的
- 但要保证整个 JSON 数据的**一致性快照**
- 避免读取到中间状态（如 total 和 successful 来自不同时刻）

---

#### 方法 8：`reset()`

**签名**：

```cpp
void reset();
```

**功能**：
重置所有指标为零。

**实现逻辑**：

```cpp
void A2AMetrics::reset() {
    std::lock_guard<std::mutex> lock(mutex_);

    // 查询指标
    total_queries_ = 0;
    successful_queries_ = 0;
    failed_queries_ = 0;
    streaming_queries_ = 0;
    total_query_latency_ms_ = 0;

    // 任务指标
    total_tasks_ = 0;
    active_tasks_ = 0;
    completed_tasks_ = 0;
    failed_tasks_ = 0;

    // Agent 指标
    registered_agents_ = 0;
    healthy_agents_ = 0;
    routing_decisions_ = 0;

    // 连接指标
    connection_attempts_ = 0;
    successful_connections_ = 0;
    messages_sent_ = 0;
    messages_received_ = 0;
    bytes_sent_ = 0;
    bytes_received_ = 0;
}
```

**为什么加锁**：

- 保证所有计数器**原子性地**重置
- 避免重置过程中其他线程读取到不一致的状态

---

## 第五部分：实现原理

### 5.1 整体实现架构

**单例模式实现**：

```
静态局部变量（Magic Static）
     ↓
A2AMetrics 单例实例
     ↓
原子计数器（无锁并发）
     ↓
mutex 保护（导出/重置）
```

### 5.2 关键实现细节

#### 5.2.1 原子变量的选择

**代码片段**：

```cpp
private:
    std::atomic<uint64_t> total_queries_{0};
    std::atomic<uint64_t> successful_queries_{0};
    // ... 所有计数器都是 atomic
```

**为什么使用 atomic**：

| 方案         | 优点           | 缺点           |
| ------------ | -------------- | -------------- |
| **atomic**   | 无锁，性能最优 | 不支持复杂操作 |
| **mutex**    | 支持复杂操作   | 性能开销大     |
| **普通变量** | 无开销         | 线程不安全     |

**结论**：计数器操作简单（`++`），atomic 最合适。

---

#### 5.2.2 Magic Static 单例

**代码片段**：

```cpp
A2AMetrics& A2AMetrics::getInstance() {
    static A2AMetrics instance;  // ← Magic Static
    return instance;
}
```

**C++11 前后对比**：

```cpp
// C++11 之前（需要手动加锁）
A2AMetrics& getInstance() {
    static std::mutex mutex;
    static A2AMetrics* instance = nullptr;

    std::lock_guard<std::mutex> lock(mutex);
    if (!instance) {
        instance = new A2AMetrics();
    }
    return *instance;
}

// C++11 及之后（编译器自动保证线程安全）
A2AMetrics& getInstance() {
    static A2AMetrics instance;  // 线程安全！
    return instance;
}
```

**Magic Static 优势**：

- 编译器自动生成初始化锁
- 代码简洁
- 性能优秀（无额外开销）

---

#### 5.2.3 JSON 手动构造

**代码片段**：

```cpp
std::ostringstream oss;
oss << "{\n";
oss << "  \"queries\": {\n";
oss << "    \"total\": " << total_queries_.load() << ",\n";
// ...
```

**为什么不用 nlohmann/json**：

```cpp
// 如果使用库（增加依赖）
#include <nlohmann/json.hpp>

json j;
j["queries"]["total"] = total_queries_.load();
return j.dump(2);  // 美化输出
```

**手动构造的优势**：

- ✅ 无外部依赖
- ✅ 格式完全可控
- ✅ 性能略好（无解析开销）
- ⚠️ 维护成本稍高

---

#### 5.2.4 ScopedTimer 的 RAII

**代码片段**：

```cpp
class ScopedTimer {
public:
    ScopedTimer(std::function<void(int64_t)> callback)
        : callback_(std::move(callback))
        , start_(std::chrono::steady_clock::now()) {}

    ~ScopedTimer() {
        auto end = std::chrono::steady_clock::now();
        auto duration = std::chrono::duration_cast<std::chrono::milliseconds>(
            end - start_).count();
        if (callback_) {
            callback_(duration);
        }
    }

private:
    std::function<void(int64_t)> callback_;
    std::chrono::steady_clock::time_point start_;
};
```

**RAII 自动计时**：

```cpp
void processRequest() {
    ScopedTimer timer([](int64_t ms) {
        std::cout << "Took " << ms << " ms\n";
    });

    // ... 处理逻辑 ...

}  // 析构时自动调用 callback，传入耗时
```

**为什么使用 steady_clock**：

- `steady_clock` 单调递增，不受系统时间调整影响
- `system_clock` 可能因 NTP 同步而回退

---

## 第六部分：使用指南

### 6.1 基础使用场景

#### 场景 1：记录查询指标

**需求**：记录查询请求和完成情况

**完整代码示例**：

```cpp
#include "agent_rpc/a2a_adapter/a2a_metrics.h"

void handleQuery(const Request& req) {
    auto& metrics = A2AMetrics::getInstance();

    // 记录请求
    metrics.recordQueryRequest(req.agent_id(), req.is_streaming());

    try {
        // 处理查询（计时）
        auto start = std::chrono::steady_clock::now();

        auto response = processQuery(req);

        auto end = std::chrono::steady_clock::now();
        auto duration = std::chrono::duration_cast<std::chrono::milliseconds>(
            end - start).count();

        // 记录成功
        metrics.recordQueryComplete(req.agent_id(), duration, true);

    } catch (const std::exception& e) {
        // 记录失败
        metrics.recordQueryError(req.agent_id(), e.what());
    }
}
```

---

#### 场景 2：使用 ScopedTimer 自动计时

**需求**：简化计时代码

**完整代码示例**：

```cpp
void handleQuery(const Request& req) {
    auto& metrics = A2AMetrics::getInstance();
    metrics.recordQueryRequest(req.agent_id(), false);

    // ✅ 使用 RAII 自动计时
    ScopedTimer timer([&](int64_t duration_ms) {
        metrics.recordQueryComplete(req.agent_id(), duration_ms, true);
    });

    // 处理查询
    auto response = processQuery(req);

    // 函数结束时自动记录耗时
}
```

---

### 6.2 高级使用场景

#### 场景 3：导出指标到监控系统

**需求**：定期导出指标供 Prometheus/Grafana 使用

**完整代码示例**：

```cpp
#include <fstream>
#include <thread>

void metricsExportLoop() {
    while (true) {
        std::this_thread::sleep_for(std::chrono::seconds(60));  // 每分钟

        auto& metrics = A2AMetrics::getInstance();
        std::string json = metrics.exportJson();

        // 写入文件供监控系统读取
        std::ofstream file("/var/run/a2a_metrics.json");
        file << json;
        file.close();

        std::cout << "Metrics exported\n";
    }
}

// 启动后台线程
std::thread export_thread(metricsExportLoop);
export_thread.detach();
```

---

#### 场景 4：计算成功率

**需求**：实时监控查询成功率

**完整代码示例**：

```cpp
void printQueryStats() {
    auto& metrics = A2AMetrics::getInstance();

    uint64_t total = metrics.getTotalQueries();
    uint64_t successful = metrics.getSuccessfulQueries();
    uint64_t failed = metrics.getFailedQueries();

    if (total > 0) {
        double success_rate = (static_cast<double>(successful) / total) * 100.0;
        std::cout << "查询成功率: " << std::fixed << std::setprecision(2)
                  << success_rate << "%\n";
        std::cout << "平均延迟: " << metrics.getAverageQueryLatency() << " ms\n";
    }
}

// 输出:
// 查询成功率: 98.00%
// 平均延迟: 125.50 ms
```

---

### 6.3 反模式（❌ 错误用法）

#### 反模式 1：创建多个实例

**错误示例**：

```cpp
// ❌ 错误：试图创建实例
A2AMetrics metrics;  // 编译错误！构造函数私有
```

**正确做法**：

```cpp
// ✅ 正确：使用单例
auto& metrics = A2AMetrics::getInstance();
```

---

#### 反模式 2：不使用 ScopedTimer

**错误示例**：

```cpp
// ❌ 错误：手动计时容易遗漏
auto start = std::chrono::steady_clock::now();

processQuery();

// 忘记记录耗时！
```

**正确做法**：

```cpp
// ✅ 正确：RAII 自动记录
ScopedTimer timer([&](int64_t ms) {
    metrics.recordQueryComplete(agent_id, ms, true);
});

processQuery();
```

---

## 第七部分：设计模式与最佳实践

### 7.1 使用的设计模式

#### 模式 1：单例模式（Singleton Pattern）

**应用位置**：`A2AMetrics` 类

**为什么使用**：

- 全局只需一个指标收集器
- 所有组件共享同一份数据
- 避免创建多个实例导致数据分散

**模式实现**：

```cpp
class A2AMetrics {
public:
    static A2AMetrics& getInstance() {
        static A2AMetrics instance;  // Magic Static
        return instance;
    }

private:
    A2AMetrics() = default;  // 私有构造
    A2AMetrics(const A2AMetrics&) = delete;  // 禁止拷贝
    A2AMetrics& operator=(const A2AMetrics&) = delete;  // 禁止赋值
};
```

---

#### 模式 2：RAII 模式

**应用位置**：`ScopedTimer` 类

**为什么使用**：

- 自动管理资源（时间测量）
- 异常安全（即使抛异常也会调用析构函数）
- 简化代码（无需手动停止计时）

**模式实现**：

```cpp
class ScopedTimer {
public:
    ScopedTimer(callback) : start_(now()) {}

    ~ScopedTimer() {
        auto duration = now() - start_;
        callback_(duration);  // 自动调用
    }
};
```

---

### 7.2 编码最佳实践

#### 实践 1：原子变量无锁并发

**体现位置**：所有计数器

```cpp
std::atomic<uint64_t> total_queries_{0};

void recordQueryRequest(...) {
    total_queries_++;  // 原子操作，无需锁
}
```

**原理**：原子变量提供无锁的线程安全递增

**效果**：高性能并发计数

---

#### 实践 2：读写一致性快照

**体现位置**：`exportJson()` 和 `reset()`

```cpp
std::string exportJson() const {
    std::lock_guard<std::mutex> lock(mutex_);  // 读取时加锁
    // 确保所有计数器的值来自同一时刻
    return constructJson();
}
```

**原理**：虽然单个原子变量读取是线程安全的，但多个变量需要互斥保证一致性

**效果**：导出的 JSON 数据是一致的快照

---

## 第八部分：总结与学习检查

### 8.1 核心要点回顾

**必须记住的 5 个要点**：

1. **单例模式**：使用 Magic Static 实现线程安全单例
2. **原子计数器**：所有指标使用 `std::atomic` 保证无锁并发
3. **手动 JSON**：使用 `std::ostringstream` 手动构造 JSON（无外部依赖）
4. **RAII 计时**：`ScopedTimer` 独立类实现自动计时
5. **一致性快照**：导出和重置时加锁保证数据一致性

### 8.2 学习检查清单

完成本模块学习后，您应该能够：

- [ ] 解释单例模式的 Magic Static 实现
- [ ] 说出为什么使用原子变量而非互斥锁
- [ ] 理解为什么 exportJson 需要加锁
- [ ] 使用 ScopedTimer 自动记录操作耗时
- [ ] 编写正确记录查询和任务指标的代码

### 8.3 下一步学习建议

**推荐继续学习**：

- `A2AAdapter`：了解如何在主适配器中集成指标收集
- 监控系统集成：将 JSON 指标对接到 Prometheus/Grafana

**实践建议**：

- 练习1：扩展添加自定义指标（如特定错误类型计数）
- 练习2：实现指标持久化到文件或数据库
- 练习3：集成到现有监控系统
