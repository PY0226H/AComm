# Metrics 监控系统详解 Part 1: 模块定位与核心概念

> 本文档是Metrics模块的第一部分，涵盖**模块定位**和**核心概念与数据结构**

---

## 第1部分：模块定位

### 1.1 问题背景

**没有监控系统会怎样？**

在生产环境的RPC系统中，如果没有监控和指标收集，会面临以下关键问题：

1. **系统运行状态未知**：
   - 不知道服务的QPS（每秒请求数）
   - 不知道响应时间分布（P50、P95、P99）
   - 无法判断系统是否健康

2. **性能问题难以发现**：
   - 响应时间逐渐变慢，但无数据支撑
   - 内存泄漏无法及时发现
   - CPU飙升时不知道原因

3. **容量规划困难**：
   - 不知道何时需要扩容
   - 资源使用率未知，可能过度分配或不足

4. **故障排查无依据**：
   - 系统出问题时，无历史数据对比
   - 不知道问题从何时开始 - 无法量化影响范围

5. **SLA（服务等级协议）无法保证**：
   - 无法证明"99.9%的请求在100ms内完成"
   - 缺乏数据支撑的承诺

**现有方案的不足**：

- 手动统计：人工记录，不及时、易出错
- 简单日志：需要事后分析，无实时性
- 第三方监控：通用方案，无法满足RPC特定需求

### 1.2 模块职责

**Metrics模块的核心职责**：

> 提供高性能的、多类型的、Prometheus兼容的指标收集和导出能力，专注于RPC系统的监控需求。

**✅ Metrics负责**：

- 提供4种标准指标类型（Counter、Gauge、Histogram、Summary）
- 高性能无锁或细粒度锁的指标更新
- 按名称和标签管理指标
- 导出Prometheus和JSON格式
- 预定义RPC相关指标（请求数、延迟、错误率等）
- 系统资源监控（内存、CP U）

**❌ Metrics不负责**：

- 指标的可视化（需要Grafana等）
- 告警规则（需要Prometheus Alertmanager）
- 指标的长期存储（需要时序数据库）
- 分布式追踪（需要Tracing系统）
- 日志聚合（Logger模块负责）

**在整个Agent-Communication系统中的定位**：

- **基础设施层**：第二层，仅依赖Logger
- **被动收集**：其他模块主动上报指标
- **实时性**：支持实时查询当前指标值

### 1.3 依赖关系

#### 依赖关系图

```mermaid
graph TD
    Metrics[Metrics模块] --> Logger[Logger模块]
    Metrics --> StdLib[C++标准库]

    RpcServer[RpcServer] --> Metrics
    RpcClient[RpcClient] --> Metrics
    CircuitBreaker[CircuitBreaker] --> Metrics
    LoadBalancer[LoadBalancer] --> Metrics
    RpcFramework[RpcFramework] --> Metrics

    Prometheus[Prometheus] -.抓取.-> Metrics
    Grafana[Grafana] -.可视化.-> Prometheus

    style Metrics fill:#FF9800,stroke:#E65100,color:#fff
    style Logger fill:#4CAF50,stroke:#2E7D32,color:#fff
    style Prometheus fill:#E91E63,stroke:#880E4F,color:#fff
```

#### 上游依赖

**项目内依赖**：

| 模块   | 用途           | 必需?                  |
| ------ | -------------- | ---------------------- |
| Logger | 记录初始化日志 | 可选（仅一处LOG_INFO） |

**C++标准库依赖**：

| 组件            | 用途               |
| --------------- | ------------------ |
| std::atomic     | 无锁指标更新       |
| std::mutex      | 保护复杂数据结构   |
| std::map        | 存储标签、指标集合 |
| std::vector     | 存储桶、分位数     |
| std::shared_ptr | 指标的共享所有权   |

**为什么依赖很少？**

- Metrics是被动收集，不主动操作其他模块
- 使用atomic最大化性能，减少锁依赖

#### 下游依赖

**谁使用Metrics？**

1. **RpcServer**：记录请求处理指标

   ```cpp
   auto start = now();
   handleRequest(req);
   Metrics::getInstance().recordRpcRequest(service, method, duration(start));
   ```

2. **RpcClient**：记录客户端请求指标

   ```cpp
   Metrics::getInstance().recordRpcRequest(...);
   Metrics::getInstance().recordRpcError(...);
   ```

3. **CircuitBreaker**：记录熔断器状态

   ```cpp
   onCircuitOpen() {
       Metrics::getInstance().recordRpcError(...);
   }
   ```

4. **外部监控系统**：
   - Prometheus定期抓取`/metrics`端点
   - Grafana根据Prometheus数据绘制图表

---

## 第2部分：核心概念与数据结构

### 2.1 核心概念定义

#### 概念1：指标类型 (MetricType)

**定义**：指标类型定义了数据的统计特性和使用场景。

**枚举定义** ([metrics.h:17-22](file:///Users/panyihang/Downloads/Projects/-agent-communication/include/agent_rpc/metrics.h#L17-L22)):

```cpp
enum class MetricType {
    COUNTER,    // 计数器：只增不减
    GAUGE,      // 仪表盘：可增可减
    HISTOGRAM,  // 直方图：分布统计
    SUMMARY     // 摘要：分位数统计
};
```

**类型详解**：

| 类型          | 特性             | 典型用途           | 示例                                  |
| ------------- | ---------------- | ------------------ | ------------------------------------- |
| **COUNTER**   | 单调递增，只能加 | 累计事件总数       | 请求总数、错误总数                    |
| **GAUGE**     | 可增可减         | 当前状态值         | 当前连接数、内存使用量                |
| **HISTOGRAM** | 值分布到桶中     | 延迟分布、大小分布 | 请求耗时（<10ms: 100, <50ms: 200...） |
| **SUMMARY**   | 计算分位数       | 精确百分位数       | P50延迟=12ms, P99=95ms                |

**类比理解**：

- **COUNTER** = 计步器：只会增加，不会减少
- **GAUGE** = 温度计：上下波动
- **HISTOGRAM** = 身高分布图：统计有多少人在各个身高区间
- **SUMMARY** = 成绩排名：计算第50%、90%学生的分数

**使用场景对比**：

```cpp
// COUNTER：记录累计请求数
counter->increment();  // 请求+1

// GAUGE：记录当前连接数
gauge->increment();    // 新连接
gauge->decrement();    // 断开连接

// HISTOGRAM：记录请求延迟分布
histogram->observe(request_duration);
// 自动统计：<10ms有多少, <50ms有多少...

// SUMMARY：计算请求延迟的P95、P99
summary->observe(request_duration);
// 精确计算：95%的请求<Xms，99%的请求<Yms
```

#### 概念2：标签 (Labels)

**定义**：标签是附加在指标上的键值对，用于多维度统计。

**数据结构** ([metrics.h:28](file:///Users/panyihang/Downloads/Projects/-agent-communication/include/agent_rpc/metrics.h#L28)):

```cpp
std::map<std::string, std::string> labels;
```

**为什么需要标签？**

没有标签的指标：

```
rpc_requests_total = 10000  // 总请求数
```

问题：无法区分不同服务、不同方法的请求数。

有标签的指标：

```
rpc_requests_total{service="UserService", method="Login"} = 5000
rpc_requests_total{service="UserService", method="Logout"} = 2000
rpc_requests_total{service="PaymentService", method="Pay"} = 3000
```

优点：可以按服务、按方法独立统计。

**Prometheus查询示例**：

```promql
# 查询UserService的总请求数
sum(rpc_requests_total{service="UserService"})

# 查询Login方法的请求率
rate(rpc_requests_total{method="Login"}[5m])
```

#### 概念3：直方图桶 (HistogramBucket)

**定义**：将观察值分组到预定义的范围（桶）中，统计每个桶的数量。

**结构定义** ([metrics.h:32-35](file:///Users/panyihang/Downloads/Projects/-agent-communication/include/agent_rpc/metrics.h#L32-L35)):

```cpp
struct HistogramBucket {
    double upper_bound;              // 桶的上限
    std::atomic<uint64_t> count{0};  // 落入此桶的观察值数量
};
```

**桶的工作原理**：

假设桶定义为：`[0.01, 0.05, 0.1, 0.5, 1.0, +∞]`

```
观察值      落入的桶（累计！）
-------    ------------------
0.005      → bucket{0.01}: +1
            bucket{0.05}: +1
            bucket{0.1}:  +1
            ...所有桶都+1（累计性质）

0.025      → bucket{0.05}: +1
            bucket{0.1}:  +1
            ...后续桶都+1

0.08       → bucket{0.1}:  +1
            bucket{0.5}:  +1
            ...

2.5        → bucket{+∞}:  +1
```

**为什么是累计的？**

- 方便计算百分位数：如果`bucket{0.1}=1000`，说明≤0.1秒的请求有1000个
- Prometheus规范要求

**默认桶设置** ([metrics.h:106](file:///Users/panyihang/Downloads/Projects/-agent-communication/include/agent_rpc/metrics.h#L106)):

```cpp
{0.005, 0.01, 0.025, 0.05, 0.075, 0.1, 0.25, 0.5, 0.75, 1.0, 2.5, 5.0, 7.5, 10.0, INFINITY}
```

- 适合延迟监控（秒级）
- 细粒度在0-1秒，粗粒度在1秒以上

#### 概念4：分位数 (Quantile)

**定义**：将观察值排序后，处于特定百分比位置的值。

**常用分位数**：

- P50 (中位数)：50%的值 ≤ 此值
- P90：90%的值 ≤ 此值
- P95：95%的值 ≤ 此值
- P99：99%的值 ≤ 此值

**示例**：

100个请求耗时（已排序）：

```
1ms, 2ms, 3ms, ..., 50ms, ..., 90ms, ..., 100ms
```

分位数查询：

- P50 = 50ms（第50个值）
- P90 = 90ms（第90个值）
- P99 = 99ms（第99个值）

**Histogram vs Summary**：

| 维度     | Histogram          | Summary               |
| -------- | ------------------ | --------------------- |
| 存储     | 存储桶计数         | 存储原始值（最近N个） |
| 计算时机 | 查询时计算分位数   | 实时计算分位数        |
| 精度     | 近似（桶粒度决定） | 精确                  |
| 内存     | O(桶数量)          | O(保留值数量)         |
| 聚合     | 可跨实例聚合       | 不可聚合（已聚合）    |
| 性能     | 更快               | 稍慢（需排序）        |
| 使用场景 | 大规模分布式       | 单实例、精确分位数    |

**推荐**：

- 大多数情况用Histogram（可聚合）
- 需要精确分位数且单实例时用Summary

### 2.2 枚举和常量

#### MetricType枚举

已在2.1节详细说明。

#### 默认直方图桶

**定义位置** ([metrics.h:106](file:///Users/panyihang/Downloads/Projects/-agent-communication/include/agent_rpc/metrics.h#L106)):

```cpp
{0.005, 0.01, 0.025, 0.05, 0.075, 0.1, 0.25, 0.5, 0.75, 1.0, 2.5, 5.0, 7.5, 10.0, INFINITY}
```

**设计理由**：

- 覆盖范围：5ms - 10秒
- 细粒度：0-1秒内有10个桶，满足大多数API延迟需求
- 粗粒度：1秒以上桶较大，因为慢请求不需要太细
- INFINITY：捕获所有超时值

#### 默认Summary分位数

**定义位置** ([metrics.h:137](file:///Users/panyihang/Downloads/Projects/-agent-communication/include/agent_rpc/metrics.h#L137)):

```cpp
{0.5, 0.9, 0.95, 0.99}
```

**常用分位数**：

- 0.5 (P50)：中位数，代表"典型"请求
- 0.9 (P90)：90%用户的体验
- 0.95 (P95)：SLA常用指标
- 0.99 (P99)：尾延迟，发现异常

### 2.3 数据结构

#### MetricValue结构体

**定义** ([metrics.h:25-29](file:///Users/panyihang/Downloads/Projects/-agent-communication/include/agent_rpc/metrics.h#L25-L29)):

```cpp
struct MetricValue {
    double value;                                        // 指标值
    std::chrono::system_clock::time_point timestamp;     // 时间戳
    std::map<std::string, std::string> labels;           // 标签
};
```

**用途**：

- 表示某个时间点的指标快照
- 当前代码中未直接使用（预留扩展）

**字段说明**：

- `value`: 指标的数值
- `timestamp`: 采样时间
- `labels`: 指标的维度标签

#### HistogramBucket结构体

已在2.1节详细说明。

---

## 下一部分

继续阅读：[Part 2: Metric接口与CounterMetric类详解](./02_Metrics_Part2_Counter.md)

本部分涵盖了Metrics模块的定位、核心概念（4种指标类型、标签、桶、分位数）和数据结构。下一部分将详细分析Metric接口和CounterMetric类的所有成员变量和方法实现。
