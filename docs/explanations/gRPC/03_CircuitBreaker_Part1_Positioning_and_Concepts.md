# CircuitBreaker 熔断器详解 Part 1: 模块定位与核心概念

> 本文档是CircuitBreaker模块的第一部分，涵盖**模块定位**和**核心概念**

---

## 第1部分：模块定位

### 1.1 问题背景

**没有熔断器会怎样？**

在分布式RPC系统中，如果没有熔断器保护，会面临以下严重问题：

1. **雪崩效应 (Cascading Failure)**：

   ```
   服务A → 服务B (慢/超时) → 服务C (被拖慢)

   结果：
   - 服务B故障导致服务A的线程被占满
   - 服务A无法响应其他请求
   - 所有依赖服务A的服务都被拖垮
   - 整个系统崩溃
   ```

2. **资源耗尽**：
   - 线程池被耗尽：等待超时的线程占满线程池
   - 连接池被耗尽：hang住的连接不释放
   - 内存溢出：大量请求堆积

3. **无效重试**：
   - 明知服务已故障，还持续发送请求
   - 浪费资源，加剧故障

4. **恢复困难**：
   - 故障服务恢复后，立即被大量请求淹没
   - 恢复 → 再次崩溃 → 循环

**真实案例**：

- **AWS S3故障 (2017)**：一个服务的故障导致整个Region的服务雪崩
- **GitHub故障 (2018)**：数据库故障引发全站瘫痪

**现有方案的不足**：

- 超时：只能等待，无法快速失败
- 简单重试：加剧雪崩
- 手动降级：反应慢，需人工介入

---

### 1.2 模块职责

**CircuitBreaker模块的核心职责**：

> 自动检测服务故障，快速失败，防止雪崩，并在服务恢复后自动恢复调用。

**✅ CircuitBreaker负责**：

- 监控请求成功/失败
- 自动状态转换（关闭🔄开启🔄半开）
- 快速失败：熔断后直接拒绝请求
- 自动恢复：定期尝试探测服务是否恢复
- 统计信息：失败率、请求数等

**❌ CircuitBreaker不负责**：

- 服务发现：查找服务实例
- 负载均衡：选择哪个实例
- 重试逻辑：重试策略由调用者控制
- 降级逻辑：提供fallback数据（需业务层实现）

**在Agent-Communication中的定位**：

- **核心组件层**：第二层，介于基础设施和RPC通信层之间
- **依赖关系**：仅依赖Logger
- **被依赖**：RpcClient使用熔断器保护远程调用

---

### 1.3 依赖关系

#### 依赖关系图

```mermaid
graph TD
    CircuitBreaker[CircuitBreaker模块] --> Logger[Logger模块]
    CircuitBreaker --> StdLib[C++标准库]

    RpcClient[RpcClient] --> CircuitBreaker
    LoadBalancer[LoadBalancer] -.可选.-> CircuitBreaker

    style CircuitBreaker fill:#FF6B6B,stroke:#C92A2A,color:#fff
    style Logger fill:#4CAF50,stroke:#2E7D32,color:#fff
    style RpcClient fill:#2196F3,stroke:#0D47A1,color:#fff
```

#### 上游依赖

**项目内依赖**：

| 模块            | 用途                       | 必需?        |
| --------------- | -------------------------- | ------------ |
| Logger          | 记录状态转换日志           | 是           |
| rpc_framework.h | 包含头文件（但未实际使用） | 否（可移除） |

**C++标准库依赖**：

| 组件            | 用途               |
| --------------- | ------------------ |
| std::atomic     | 无锁状态存储       |
| std::mutex      | 保护统计数据       |
| std::chrono     | 时间管理           |
| std::map        | 存储多个熔断器     |
| std::shared_ptr | 熔断器的共享所有权 |

#### 下游依赖

**谁使用CircuitBreaker？**

1. **RpcClient**：保护每个服务的调用

   ```cpp
   auto cb = CircuitBreakerManager::getInstance()
       .getCircuitBreaker("UserService");

   try {
       cb->execute([&]() {
           return stub_->Login(context, request);
       });
   } catch (std::runtime_error& e) {
       // 熔断，使用降级逻辑
       return DefaultResponse();
   }
   ```

2. **LoadBalancer**（可选）：结合使用
   ```cpp
   // 选择实例时跳过熔断的实例
   for (auto& endpoint : endpoints) {
       auto cb = getCB(endpoint.service_name);
       if (cb->getState() != CircuitState::OPEN) {
           return endpoint;  // 选择未熔断的
       }
   }
   ```

---

## 第2部分：核心概念与数据结构

### 2.1 核心概念定义

#### 概念1：三态机 (Three-State Machine)

**定义**：熔断器有三种状态，根据请求的成功/失败自动转换。

**状态枚举** ([circuit_breaker.h:10-14](file:///Users/panyihang/Downloads/Projects/-agent-communication/include/agent_rpc/circuit_breaker.h#L10-L14)):

```cpp
enum class CircuitState {
    CLOSED,     // 关闭状态 - 正常请求
    OPEN,       // 开启状态 - 熔断，拒绝请求
    HALF_OPEN   // 半开状态 - 尝试恢复
};
```

---

**状态详解**：

##### 1. CLOSED (关闭状态)

**含义**：熔断器关闭，**允许所有请求通过**（正常工作）

**行为**：

- ✅ 所有请求正常执行
- 📊 统计失败次数和失败率
- ⚠️ 若失败达到阈值 → 转换到OPEN

**类比**：电路正常工作，电流畅通

---

##### 2. OPEN (开启状态)

**含义**：熔断器开启，**拒绝所有请求**（快速失败）

**行为**：

- ❌ 直接抛异常，不调用目标服务
- ⏱️ 等待超时时间（如60秒）
- 🔄 超时后 → 转换到HALF_OPEN尝试恢复

**类比**：电路断开，保护下游设备

**为什么不是立即关闭？**

- 给服务恢复时间
- 避免恢复后立即被压垮

---

##### 3. HALF_OPEN (半开状态)

**含义**：探测状态，**允许少量请求通过**（尝试恢复）

**行为**：

- ⚡ 允许N个（如3个）请求通过
- ✅ 若N个都成功 → 转换到CLOSED（恢复）
- ❌ 若有失败 → 转换回OPEN（继续熔断）

**类比**：尝试性地合上电路，测试是否安全

**为什么需要HALF_OPEN？**

- 自动恢复：无需人工介入
- 渐进式恢复：不会一下子放大量请求

---

**状态转换图**：

```mermaid
stateDiagram-v2
    [*] --> CLOSED

    CLOSED --> OPEN: 失败次数>=阈值<br/>或失败率>=阈值

    OPEN --> HALF_OPEN: 超时时间后

    HALF_OPEN --> CLOSED: 成功次数>=阈值<br/>(如连续3次成功)
    HALF_OPEN --> OPEN: 任何失败

    note right of CLOSED
        正常状态
        允许所有请求
    end note

    note right of OPEN
        熔断状态
        拒绝所有请求
    end note

    note right of HALF_OPEN
        恢复探测
        允许少量请求
    end note
```

---

#### 概念2：快速失败 (Fail Fast)

**定义**：当服务不可用时，立即返回失败，而不是等待超时。

**对比**：

| 方案     | 超时时间         | 资源占用     | 用户体验       |
| -------- | ---------------- | ------------ | -------------- |
| 无熔断器 | 30秒（等待超时） | 线程阻塞30秒 | 很差           |
| 有熔断器 | <1ms（直接拒绝） | 立即释放     | 失败快，可降级 |

**示例**：

```cpp
// 无熔断器
try {
    return callService();  // 等待30秒超时
} catch (...) {
    return fallback();     // 30秒后才执行降级
}

// 有熔断器
try {
    return cb->execute([&]() { return callService(); });
} catch (std::runtime_error& e) {
    return fallback();     // <1ms执行降级
}
```

**好处**：

- 快速响应用户
- 节省资源（线程、连接）
- 防止雪崩

---

#### 概念3：失败阈值 (Failure Threshold)

**定义**：触发熔断的条件，有两种方式

##### 方式1：失败次数阈值

**配置** ([circuit_breaker.h:18](file:///Users/panyihang/Downloads/Projects/-agent-communication/include/agent_rpc/circuit_breaker.h#L18)):

```cpp
int failure_threshold = 5;  // 连续失败5次触发熔断
```

**触发条件**：

```cpp
if (stats_.failed_requests >= config_.failure_threshold) {
    transitionToOpen();  // 开启熔断
}
```

**适用场景**：

- 低流量服务：请求少，用失败次数更敏感
- 严格保护：不容许多次失败

---

##### 方式2：失败率阈值

**配置** ([circuit_breaker.h:22-23](file:///Users/panyihang/Downloads/Projects/-agent-communication/include/agent_rpc/circuit_breaker.h#L22-L23)):

```cpp
double failure_rate_threshold = 0.5; // 失败率>=50%触发
int min_request_count = 10;          // 至少10个请求才计算失败率
```

**触发条件**：

```cpp
// 必须先有足够的请求量
if (total_requests >= min_request_count) {
    failure_rate = failed / total;
    if (failure_rate >= failure_rate_threshold) {
        transitionToOpen();
    }
}
```

**适用场景**：

- 高流量服务：用失败率更稳定
- 允许偶尔失败：如1000个请求中有500个失败才熔断

**两种方式的关系**：

- 当前实现：**同时检查**，满足任一条件即熔断
- 建议：根据场景二选一，或提供配置

---

#### 概念4：超时时间 (Timeout)

##### timeout（熔断超时）

**配置** ([circuit_breaker.h:20](file:///Users/panyihang/Downloads/Projects/-agent-communication/include/agent_rpc/circuit_breaker.h#L20)):

```cpp
std::chrono::milliseconds timeout = std::chrono::milliseconds(60000); // 60秒
```

**用途**：OPEN状态持续多久后尝试HALF_OPEN

**时间轴**：

```
故障发生 → OPEN → 60秒 → HALF_OPEN → 探测
```

**配置建议**：

- 短期故障（如网络抖动）：30秒
- 长期故障（如服务重启）：60-120秒
- 依赖服务的恢复时间

---

##### half_open_timeout（半开超时）

**配置** ([circuit_breaker.h:21](file:///Users/panyihang/Downloads/Projects/-agent-communication/include/agent_rpc/circuit_breaker.h#L21)):

```cpp
std::chrono::milliseconds half_open_timeout = std::chrono::milliseconds(30000);
```

**用途**：HALF_OPEN状态持续多久

**当前实现注意**：

- 代码中**未使用**这个配置
- HALF_OPEN通过成功/失败次数转换，而非超时

---

#### 概念5：自动恢复 (Auto Recovery)

**流程**：

```
1. 服务故障 → OPEN
2. 等待timeout（如60秒）
3. 自动转换到HALF_OPEN
4. 发送success_threshold个请求（如3个）
5. 若都成功 → CLOSED（完全恢复）
   若有失败 → OPEN（继续等待）
```

**无需人工介入**：

- 自动检测
- 自动恢复
- 提高可用性

---

### 2.2 数据结构

#### CircuitBreakerConfig 结构体

**定义** ([circuit_breaker.h:17-24](file:///Users/panyihang/Downloads/Projects/-agent-communication/include/agent_rpc/circuit_breaker.h#L17-L24)):

```cpp
struct CircuitBreakerConfig {
    int failure_threshold = 5;
    int success_threshold = 3;
    std::chrono::milliseconds timeout = std::chrono::milliseconds(60000);
    std::chrono::milliseconds half_open_timeout = std::chrono::milliseconds(30000);
    double failure_rate_threshold = 0.5;
    int min_request_count = 10;
};
```

**字段详解**：

| 字段                   | 默认值  | 作用                   |
| ---------------------- | ------- | ---------------------- |
| failure_threshold      | 5       | 失败N次触发熔断        |
| success_threshold      | 3       | 半开状态N次成功恢复    |
| timeout                | 60000ms | 熔断持续时间           |
| half_open_timeout      | 30000ms | 半开超时（未使用）     |
| failure_rate_threshold | 0.5     | 失败率>=50%触发        |
| min_request_count      | 10      | 计算失败率的最小请求数 |

---

#### CircuitBreakerStats 结构体

**定义** ([circuit_breaker.h:27-35](file:///Users/panyihang/Downloads/Projects/-agent-communication/include/agent_rpc/circuit_breaker.h#L27-L35)):

```cpp
struct CircuitBreakerStats {
    int total_requests = 0;
    int successful_requests = 0;
    int failed_requests = 0;
    int rejected_requests = 0;
    std::chrono::steady_clock::time_point last_failure_time;
    std::chrono::steady_clock::time_point last_success_time;
    double current_failure_rate = 0.0;
};
```

**用途**：统计熔断器的运行情况

**字段说明**：

| 字段                 | 作用             |
| -------------------- | ---------------- |
| total_requests       | 总请求数         |
| successful_requests  | 成功请求数       |
| failed_requests      | 失败请求数       |
| rejected_requests    | 熔断拒绝的请求数 |
| last_failure_time    | 最后一次失败时间 |
| last_success_time    | 最后一次成功时间 |
| current_failure_rate | 当前失败率       |

**统计用途**：

- 监控：导出到Metrics系统
- 调试：查看熔断原因
- 调优：调整配置参数

---

## 下一部分

继续阅读：[Part 2: CircuitBreaker类详解](./03_CircuitBreaker_Part2_Class.md)

本部分涵盖了CircuitBreaker模块的定位、核心概念（三态机、快速失败、阈值、超时、自动恢复）和数据结构。下一部分将详细分析CircuitBreaker类的所有成员变量和方法实现。
