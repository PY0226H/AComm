# LoadBalancer 负载均衡器详解 Part 1: 模块定位与核心概念

> 本文档是LoadBalancer模块的第一部分，涵盖**模块定位**和**6种负载均衡策略**的核心概念

---

## 第1部分：模块定位

### 1.1 问题背景

**没有负载均衡会怎样？**

在分布式RPC系统中，一个服务通常有多个实例：

```
UserService:
  - Instance 1: 192.168.1.100:8080
  - Instance 2: 192.168.1.101:8080
  - Instance 3: 192.168.1.102:8080
```

**问题1：如何选择实例？**

```cpp
// ❌ 总是选择第一个
auto endpoint = endpoints[0];
// 问题：第一个实例负载100%，其他实例闲置

// ❌ 随机选择（简单但不均衡）
auto endpoint = endpoints[rand() % endpoints.size()];
// 问题：可能连续多次选到同一个实例
```

**问题2：不同场景的需求不同**

- **无状态服务**：任意实例都可以，追求均衡
- **有状态服务**：同一用户应该访问同一实例（会话保持）
- **性能差异**：高性能实例应该处理更多请求
- **实例故障**：应该避开不健康的实例

**问题3：动态变化的环境**

- 新实例加入（扩容）
- 旧实例下线（缩容）
- 实例性能波动
- 网络延迟变化

**真实案例**：

- **AWS ELB**：Application Load Balancer支持多种算法
- **Nginx**：支持轮询、加权轮询、IP Hash等
- **Kubernetes**：Service使用轮询+会话亲和性

---

### 1.2 模块职责

**LoadBalancer模块的核心职责**：

> 根据不同策略，从多个服务实例中智能选择一个最优实例。

**✅ LoadBalancer负责**：

- 实现6种负载均衡策略
- 过滤不健康的实例
- 动态更新实例列表
- 记录实例统计（连接数、响应时间等）

**❌ LoadBalancer不负责**：

- 服务发现：查找所有实例（ServiceRegistry负责）
- 健康检查：判断实例健康（RpcClient负责）
- 熔断保护：故障隔离（CircuitBreaker负责）
- 实际调用：发起RPC请求（RpcClient负责）

**在Agent-Communication中的定位**：

- **核心组件层**：第二层
- **依赖关系**：仅依赖Logger和ServiceEndpoint
- **被依赖**：RpcClient使用LoadBalancer选择实例

---

### 1.3 依赖关系

#### 依赖关系图

```mermaid
graph TD
    LoadBalancer[LoadBalancer模块] --> Logger[Logger模块]
    LoadBalancer --> ServiceEndpoint[ServiceEndpoint结构]

    RpcClient[RpcClient] --> LoadBalancer
    RpcClient --> ServiceRegistry[ServiceRegistry]
    ServiceRegistry --> ServiceEndpoint

    style LoadBalancer fill:#FF9800,stroke:#E65100,color:#fff
    style Logger fill:#4CAF50,stroke:#2E7D32,color:#fff
    style RpcClient fill:#2196F3,stroke:#0D47A1,color:#fff
```

#### 上游依赖

**项目内依赖**：

| 模块            | 用途                    | 必需? |
| --------------- | ----------------------- | ----- |
| Logger          | 记录选择日志            | 是    |
| ServiceEndpoint | 服务实例信息            | 是    |
| rpc_framework.h | 包含ServiceEndpoint定义 | 是    |

**C++标准库依赖**：

| 组件        | 用途                     |
| ----------- | ------------------------ |
| std::atomic | 无锁计数器（轮询索引）   |
| std::mutex  | 保护实例列表             |
| std::map    | 存储连接计数、统计信息   |
| std::random | 随机数生成（Random策略） |

---

## 第2部分：核心概念与6种策略

### 2.1 LoadBalancer接口

**接口定义** ([load_balancer.h:20-35](file:///Users/panyihang/Downloads/Projects/-agent-communication/include/agent_rpc/load_balancer.h#L20-L35)):

```cpp
20: class LoadBalancer {
21: public:
22:     virtual ~LoadBalancer() = default;

24:     virtual ServiceEndpoint selectEndpoint(
25:         const std::vector<ServiceEndpoint>& endpoints) = 0;

28:     virtual void updateEndpoints(
29:         const std::vector<ServiceEndpoint>& endpoints) = 0;

31:     virtual void markEndpointStatus(
32:         const std::string& endpoint_id, bool healthy) = 0;

34:     virtual std::string getStrategyName() const = 0;
35: };
```

**4个纯虚函数**：

| 方法               | 作用             |
| ------------------ | ---------------- |
| selectEndpoint     | 选择一个实例     |
| updateEndpoints    | 更新实例列表     |
| markEndpointStatus | 标记实例健康状态 |
| getStrategyName    | 返回策略名称     |

**设计模式**：策略模式（Strategy Pattern）

---

### 2.2 策略枚举

**枚举定义** ([load_balancer.h:10-17](file:///Users/panyihang/Downloads/Projects/-agent-communication/include/agent_rpc/load_balancer.h#L10-L17)):

```cpp
10: enum class LoadBalanceStrategy {
11:     ROUND_ROBIN,        // 轮询
12:     RANDOM,             // 随机
13:     LEAST_CONNECTIONS,  // 最少连接
14:     WEIGHTED_ROUND_ROBIN, // 加权轮询
15:     CONSISTENT_HASH,    // 一致性哈希
16:     LEAST_RESPONSE_TIME // 最少响应时间
17: };
```

---

### 2.3 六种策略详解

#### 策略1: ROUND_ROBIN (轮询)

**算法**：依次选择每个实例，循环往复

**示例**：

```
实例: [A, B, C]

请求1 → A
请求2 → B
请求3 → C
请求4 → A (循环)
请求5 → B
...
```

**实现方式**：

```cpp
current_index_.fetch_add(1) % endpoints.size()
```

**优点**：

- ✅ 简单高效
- ✅ 绝对均衡（每个实例请求数相同）
- ✅ 无状态（无需记忆）

**缺点**：

- ❌ 不考虑实例性能差异
- ❌ 不考虑实际负载

**适用场景**：

- 实例性能相同
- 无状态服务
- 默认策略

---

#### 策略2: RANDOM (随机)

**算法**：随机选择一个实例

**示例**：

```
实例: [A, B, C]

请求1 → B (随机)
请求2 → B (可能重复)
请求3 → A
请求4 → C
...
```

**实现方式**：

```cpp
std::uniform_int_distribution<> dis(0, endpoints.size() - 1);
return endpoints[dis(gen_)];
```

**优点**：

- ✅ 实现简单
- ✅ 避免"羊群效应"（集中访问某个实例）
- ✅ 长期看接近均衡

**缺点**：

- ❌ 短期可能不均衡
- ❌ 连续请求可能选到同一实例

**适用场景**：

- 简单分散流量
- 对均衡性要求不高
- 避免轮询的"可预测性"

---

#### 策略3: LEAST_CONNECTIONS (最少连接)

**算法**：选择当前连接数最少的实例

**示例**：

```
实例连接数:
  A: 5个连接
  B: 3个连接 ← 选择
  C: 8个连接

下次请求:
  A: 5个连接
  B: 4个连接
  C: 7个连接 (假设释放了1个)
```

**实现方式**：

```cpp
// 查找最少连接
for (auto& endpoint : endpoints) {
    int connections = connection_counts_[endpoint_id];
    if (connections < min_connections) {
        min_connections = connections;
        best_endpoint = endpoint;
    }
}
// 选中后连接数+1
connection_counts_[endpoint_id]++;
```

**优点**：

- ✅ 考虑实际负载
- ✅ 长连接场景效果好
- ✅ 自动平衡慢实例

**缺点**：

- ❌ 需要维护连接计数
- ❌ 需要主动调用`decrementConnections`释放

**适用场景**：

- 长连接场景（WebSocket、持久连接）
- 请求处理时间差异大
- 实例性能有差异

**使用要求**：

```cpp
auto lb = LeastConnectionsLoadBalancer();
auto endpoint = lb->selectEndpoint(endpoints);

// 使用连接
doRpcCall(endpoint);

// ⚠️ 必须手动释放
lb->decrementConnections(endpoint_id);
```

---

#### 策略4: WEIGHTED_ROUND_ROBIN (加权轮询)

**算法**：根据权重分配请求，高权重实例处理更多请求

**示例**：

```
实例权重:
  A: weight=1
  B: weight=2
  C: weight=3

请求序列 (平滑加权轮询):
  C, B, C, A, B, C

权重比 = 1:2:3
实际分配: A=1次, B=2次, C=3次 (每6次请求)
```

**权重来源**：

```cpp
endpoint.metadata["weight"] = "100";  // ServiceEndpoint的metadata
```

**实现方式（平滑加权轮询）**：

```cpp
// 每个实例的current_weight累加自己的weight
endpoint.current_weight += endpoint.weight;

// 选择current_weight最大的
best_endpoint = max(current_weight);

// 选中后减去总权重
best_endpoint.current_weight -= total_weight;
```

**平滑算法示例** (权重1:2:3):

| 轮次 | A权重 | B权重 | C权重 | 选择  | 选中后权重      |
| ---- | ----- | ----- | ----- | ----- | --------------- |
| 1    | 1     | 2     | 3     | C     | A=1, B=2, C=-3  |
| 2    | 2     | 4     | 0     | **B** | A=2, B=-2, C=0  |
| 3    | 3     | 0     | 3     | **C** | A=3, B=0, C=-3  |
| 4    | 4     | 2     | 0     | **A** | A=-2, B=2, C=0  |
| 5    | -1    | 4     | 3     | **B** | A=-1, B=-2, C=3 |
| 6    | 0     | 0     | 6     | **C** | A=0, B=0, C=0   |

结果序列：C, B, C, A, B, C ✅ 分布均匀

**优点**：

- ✅ 考虑实例性能差异
- ✅ 平滑算法避免突发（不会连续选高权重）
- ✅ 灵活配置权重

**缺点**：

- ❌ 需要配置权重
- ❌ 权重调整需要重启或动态更新

**适用场景**：

- 实例性能有明显差异
- 需要精确控制流量分配
- 灰度发布（新版本低权重）

---

#### 策略5: CONSISTENT_HASH (一致性哈希)

**算法**：根据请求key的哈希值选择实例，同key总是路由到同一实例

**核心概念**：

- **哈希环**：0 ~ 2^32-1 的环
- **虚拟节点**：每个实例映射到150个虚拟节点
- **顺时针查找**：key的hash值顺时针找到第一个节点

**示例**：

```
哈希环 (简化):
  0 ─────── A1 ─────── C1 ─────── B1 ─────── 2^32
             ↑          ↑          ↑
          实例A      实例C      实例B
        (虚拟节点)  (虚拟节点)  (虚拟节点)

请求:
  hash("user123") = 1000 → 顺时针找到 A1 → 选择实例A
  hash("user456") = 5000 → 顺时针找到 C1 → 选择实例C
```

**虚拟节点的作用**：

```
无虚拟节点 (只有3个实际节点):
  A ──────────────────────────── B ────── C

  问题：B和C之间距离很大，B会处理大量请求

有虚拟节点 (每个实例150个虚拟节点):
  A1 C1 B1 A2 C2 B2 A3 ... (分布更均匀)

  好处：负载更均衡
```

**实现方式**：

```cpp
// 构建哈希环
for (auto& endpoint : endpoints) {
    for (int i = 0; i < 150; ++i) {  // 150个虚拟节点
        string key = endpoint_id + "#" + to_string(i);
        hash_ring_.push_back({key, endpoint, hash(key)});
    }
}
sort(hash_ring_);  // 按hash值排序

// 查找
uint32_t hash_value = hash(request_key);
auto it = lower_bound(hash_ring_, hash_value);  // 二分查找
if (it == hash_ring_.end()) {
    it = hash_ring_.begin();  // 环形，回到起点
}
return it->endpoint;
```

**优点**：

- ✅ **会话保持**：同一用户总是路由到同一实例
- ✅ **最小化迁移**：实例变化时，只影响少量key
- ✅ **分布均匀**：虚拟节点保证均衡

**缺点**：

- ❌ 需要请求key（用户ID、会话ID等）
- ❌ 构建哈希环有开销
- ❌ 内存占用较大（虚拟节点）

**适用场景**：

- **有状态服务**：缓存、会话
- **分布式缓存**：Redis集群
- **需要会话保持**：同一用户访问同一实例

**实例变化影响**：

```
原: 3个实例，100个key均匀分布
  A: 33个key
  B: 33个key
  C: 34个key

新增D实例:
  A: 25个key (-8个迁移到D)
  B: 25个key (-8个迁移到D)
  C: 25个key (-9个迁移到D)
  D: 25个key

只有25%的key迁移，75%保持不变 ✅
```

---

#### 策略6: LEAST_RESPONSE_TIME (最少响应时间)

**算法**：选择平均响应时间最短的实例

**示例**：

```
实例响应时间:
  A: 平均50ms
  B: 平均30ms ← 选择
  C: 平均80ms
```

**响应时间计算** (移动平均)：

```cpp
// 每次请求后更新
new_avg = old_avg * 0.8 + new_response_time * 0.2
```

**移动平均示例**：

```
初始: avg=0

请求1: 100ms → avg = 0*0.8 + 100*0.2 = 20ms
请求2: 50ms  → avg = 20*0.8 + 50*0.2 = 26ms
请求3: 80ms  → avg = 26*0.8 + 80*0.2 = 36.8ms
请求4: 40ms  → avg = 36.8*0.8 + 40*0.2 = 37.44ms
```

**优点**：

- ✅ **动态适应**：自动识别慢实例
- ✅ **考虑网络延迟**：就近选择快速实例
- ✅ **平滑响应**：移动平均避免抖动

**缺点**：

- ❌ **需要反馈**：必须调用`updateResponseTime`
- ❌ **冷启动问题**：新实例没有统计数据
- ❌ **复杂度高**：维护统计信息

**适用场景**：

- 实例性能动态变化
- 跨地域部署（网络延迟差异大）
- 需要最优性能

**使用要求**：

```cpp
auto start = now();
auto response = callService(endpoint);
auto duration = now() - start;

// ⚠️ 必须主动更新响应时间
lb->updateResponseTime(endpoint_id, duration);
```

---

## 第2.4 策略对比

| 策略                   | 复杂度 | 均衡性     | 会话保持   | 适应性     | 使用场景           |
| ---------------------- | ------ | ---------- | ---------- | ---------- | ------------------ |
| **RoundRobin**         | 低     | ⭐⭐⭐⭐⭐ | ❌         | ❌         | 默认、无状态       |
| **Random**             | 低     | ⭐⭐⭐     | ❌         | ❌         | 简单分散           |
| **LeastConnections**   | 中     | ⭐⭐⭐⭐   | ❌         | ⭐⭐⭐     | 长连接、负载感知   |
| **WeightedRoundRobin** | 中     | ⭐⭐⭐⭐   | ❌         | ⭐⭐       | 性能差异、灰度发布 |
| **ConsistentHash**     | 高     | ⭐⭐⭐⭐   | ⭐⭐⭐⭐⭐ | ⭐⭐       | 有状态、缓存       |
| **LeastResponseTime**  | 高     | ⭐⭐⭐⭐   | ❌         | ⭐⭐⭐⭐⭐ | 性能优先、跨地域   |

**选择建议**：

- 简单场景：RoundRobin
- 需要会话保持：ConsistentHash
- 实例性能差异：WeightedRoundRobin或LeastResponseTime
- 长连接：LeastConnections
- 追求极致性能：LeastResponseTime

---

## 下一部分

继续阅读：[Part 2: 基础策略详解（RoundRobin、Random）](./05_LoadBalancer_Part2_Basic_Strategies.md)

本部分涵盖了LoadBalancer模块的定位、6种策略的核心概念和对比。下一部分将详细分析RoundRobin和Random两种基础策略的实现。
