# LoadBalancer 负载均衡器详解 Part 2: 基础策略详解

> 本文档详细讲解RoundRobin和Random两种基础策略的实现

---

## 📦 RoundRobinLoadBalancer 类

### 3.2.1 类的职责和定位

**职责**：实现轮询（Round Robin）负载均衡策略

**轮询原理**：

```
请求序列: 1 2 3 4 5 6 7 8 ...
实例序列: A B C A B C A B ...
         └─┬─┘
          循环
```

---

### 3.2.2 成员变量详解

**成员变量清单** ([load_balancer.h:49-51](file:///Users/panyihang/Downloads/Projects/-agent-communication/include/agent_rpc/load_balancer.h#L49-L51)):

| 变量名             | 类型                    | 作用                   |
| ------------------ | ----------------------- | ---------------------- |
| current*index*     | atomic<size_t>          | 当前轮询索引           |
| endpoints*mutex*   | mutable mutex           | 保护healthy*endpoints* |
| healthy*endpoints* | vector<ServiceEndpoint> | 健康实例列表           |

---

**变量1: current*index***

**声明** ([load_balancer.h:49](file:///Users/panyihang/Downloads/Projects/-agent-communication/include/agent_rpc/load_balancer.h#L49)):

```cpp
std::atomic<size_t> current_index_{0};
```

**用途**：记录下次应该选择的索引

**为什么用atomic？**

- 支持多线程并发`fetch_add`
- 无锁操作，高性能
- 保证索引递增的原子性

**递增操作** ([load_balancer.cpp:31](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/load_balancer.cpp#L31)):

```cpp
31: size_t index = current_index_.fetch_add(1) % healthy_endpoints.size();
```

**工作原理**：

```cpp
// 初始: current_index_ = 0, endpoints.size() = 3

// 请求1
index = fetch_add(1);  // 返回0，current_index_变为1
index = 0 % 3 = 0;     // 选择endpoints[0]

// 请求2
index = fetch_add(1);  // 返回1，current_index_变为2
index = 1 % 3 = 1;     // 选择endpoints[1]

// 请求3
index = fetch_add(1);  // 返回2，current_index_变为3
index = 2 % 3 = 2;     // 选择endpoints[2]

// 请求4
index = fetch_add(1);  // 返回3，current_index_变为4
index = 3 % 3 = 0;     // 选择endpoints[0] (循环)
```

---

**变量2-3: endpoints*mutex*, healthy*endpoints***

**用途**：

- `healthy_endpoints_`：缓存健康实例列表
- `endpoints_mutex_`：保护列表的并发访问

**为什么需要缓存？**

- `selectEndpoint`每次过滤健康实例，无需缓存
- `updateEndpoints`和`markEndpointStatus`时更新缓存

---

### 3.2.3 公共方法详解

##### 方法1: selectEndpoint()

**实现逐行分析** ([load_balancer.cpp:11-33](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/load_balancer.cpp#L11-L33)):

```cpp
11: ServiceEndpoint RoundRobinLoadBalancer::selectEndpoint(
12:     const std::vector<ServiceEndpoint>& endpoints) {

    // ==== [步骤1] 检查输入 ====

13:     if (endpoints.empty()) {
14:         throw std::runtime_error("No endpoints available");
15:     }

16:     std::lock_guard<std::mutex> lock(endpoints_mutex_);
        // [加锁] 虽然这里没用healthy_endpoints_，但保持一致性

    // ==== [步骤2] 过滤健康实例 ====

19:     std::vector<ServiceEndpoint> healthy_endpoints;
20:     for (const auto& endpoint : endpoints) {
21:         if (endpoint.is_healthy) {
22:             healthy_endpoints.push_back(endpoint);
23:         }
24:     }

26:     if (healthy_endpoints.empty()) {
27:         throw std::runtime_error("No healthy endpoints available");
28:     }

    // ==== [步骤3] 轮询选择 ====

31:     size_t index = current_index_.fetch_add(1) % healthy_endpoints.size();
        // [原子递增] fetch_add返回旧值
        // [取模] 保证索引在范围内

32:     return healthy_endpoints[index];
33: }
```

**潜在问题**：

```cpp
// 场景：动态扩缩容
初始: 3个实例，current_index_=100
新增到: 5个实例

index = 100 % 3 = 1  // 旧大小
index = 100 % 5 = 0  // 新大小

// 问题：扩容后索引会跳跃，短期不均衡
// 解决：updateEndpoints时重置current_index_
```

---

##### 方法2: updateEndpoints()

**实现** ([load_balancer.cpp:35-39](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/load_balancer.cpp#L35-L39)):

```cpp
35: void RoundRobinLoadBalancer::updateEndpoints(
36:     const std::vector<ServiceEndpoint>& endpoints) {

37:     std::lock_guard<std::mutex> lock(endpoints_mutex_);
38:     healthy_endpoints_ = endpoints;
39:     current_index_ = 0;
        // [重置] 避免索引越界或不均衡
}
```

**为什么重置索引？**

- 实例数量变化，旧索引可能无效
- 重新开始轮询，保证公平

---

##### 方法3: markEndpointStatus()

**实现** ([load_balancer.cpp:41-49](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/load_balancer.cpp#L41-L49)):

```cpp
41: void RoundRobinLoadBalancer::markEndpointStatus(
42:     const std::string& endpoint_id, bool healthy) {

43:     std::lock_guard<std::mutex> lock(endpoints_mutex_);
44:     for (auto& endpoint : healthy_endpoints_) {
45:         if (endpoint.host + ":" + std::to_string(endpoint.port) == endpoint_id) {
                // [匹配] 构造endpoint_id进行比较

46:             endpoint.is_healthy = healthy;
47:             break;
48:         }
49:     }
}
```

**endpoint_id格式**：`host:port`，如`192.168.1.100:8080`

---

## 📦 RandomLoadBalancer 类

### 3.2.1 类的职责和定位

**职责**：实现随机负载均衡策略

**随机原理**：

```cpp
endpoints = [A, B, C]
index = random(0, 2)  // 0, 1, 或 2
return endpoints[index]
```

---

### 3.2.2 成员变量详解

**成员变量清单** ([load_balancer.h:66-69](file:///Users/panyihang/Downloads/Projects/-agent-communication/include/agent_rpc/load_balancer.h#L66-L69)):

| 变量名             | 类型                    | 作用         |
| ------------------ | ----------------------- | ------------ |
| endpoints*mutex*   | mutable mutex           | 保护列表     |
| healthy*endpoints* | vector<ServiceEndpoint> | 健康实例     |
| rd\_               | random_device           | 随机数种子   |
| gen\_              | mutable mt19937         | 随机数生成器 |

---

**变量3-4: rd*, gen***

**声明** ([load_balancer.h:68-69](file:///Users/panyihang/Downloads/Projects/-agent-communication/include/agent_rpc/load_balancer.h#L68-L69)):

```cpp
std::random_device rd_;
mutable std::mt19937 gen_;
```

**用途**：生成高质量随机数

**初始化** ([load_balancer.cpp:52](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/load_balancer.cpp#L52)):

```cpp
52: RandomLoadBalancer::RandomLoadBalancer() : gen_(rd_()) {}
    // [构造] 用rd_()作为种子初始化gen_
```

**为什么用mt19937而非rand()？**

| 方案    | 质量                   | 性能 | 周期      |
| ------- | ---------------------- | ---- | --------- |
| rand()  | 差（PRNG低质量）       | 快   | 2^31      |
| mt19937 | 好（Mersenne Twister） | 中   | 2^19937-1 |

**为什么gen\_是mutable？**

- `selectEndpoint`是const方法
- 但需要修改gen\_的内部状态（生成下一个随机数）

---

### 3.2.3 公共方法详解

##### 方法1: selectEndpoint()

**实现分析** ([load_balancer.cpp:54-76](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/load_balancer.cpp#L54-L76)):

```cpp
54: ServiceEndpoint RandomLoadBalancer::selectEndpoint(
55:     const std::vector<ServiceEndpoint>& endpoints) {

    // ==== [步骤1-2] 检查输入、过滤健康实例 ====
    // (与RoundRobin相同，省略)

    // ==== [步骤3] 随机选择 ====

74:     std::uniform_int_distribution<> dis(0, healthy_endpoints.size() - 1);
        // [分布] 均匀分布在[0, size-1]
        // 示例: size=3 → dis生成0, 1, 或 2

75:     return healthy_endpoints[dis(gen_)];
        // [生成] dis(gen_)生成随机索引
        // [返回] 对应实例
76: }
```

**uniform_int_distribution使用**：

```cpp
// 创建分布
std::uniform_int_distribution<> dis(0, 2);  // [0, 2]

// 每次调用dis(gen_)生成一个随机数
int r1 = dis(gen_);  // 可能是 1
int r2 = dis(gen_);  // 可能是 0
int r3 = dis(gen_);  // 可能是 2
```

---

## 基础策略对比

### RoundRobin vs Random

| 维度           | RoundRobin               | Random                 |
| -------------- | ------------------------ | ---------------------- |
| **状态**       | 有状态（current*index*） | 无状态（每次独立）     |
| **均衡性**     | 绝对均衡                 | 长期均衡，短期可能不均 |
| **可预测性**   | 可预测                   | 不可预测               |
| **实现复杂度** | 简单                     | 简单                   |
| **并发友好**   | atomic操作，友好         | 友好                   |

### 使用示例

#### 示例1：基本使用

```cpp
#include "agent_rpc/load_balancer.h"

// 创建实例列表
std::vector<ServiceEndpoint> endpoints = {
    {.host="192.168.1.100", .port=8080, .service_name="UserService"},
    {.host="192.168.1.101", .port=8080, .service_name="UserService"},
    {.host="192.168.1.102", .port=8080, .service_name="UserService"},
};

// ==== RoundRobin ====
auto roundRobin = std::make_unique<RoundRobinLoadBalancer>();

auto ep1 = roundRobin->selectEndpoint(endpoints);  // 192.168.1.100
auto ep2 = roundRobin->selectEndpoint(endpoints);  // 192.168.1.101
auto ep3 = roundRobin->selectEndpoint(endpoints);  // 192.168.1.102
auto ep4 = roundRobin->selectEndpoint(endpoints);  // 192.168.1.100 (循环)

// ==== Random ====
auto random = std::make_unique<RandomLoadBalancer>();

auto ep1 = random->selectEndpoint(endpoints);  // 随机，可能是101
auto ep2 = random->selectEndpoint(endpoints);  // 随机，可能是101（可能重复）
auto ep3 = random->selectEndpoint(endpoints);  // 随机，可能是100
```

#### 示例2：标记不健康实例

```cpp
auto lb = std::make_unique<RoundRobinLoadBalancer>();

// 标记192.168.1.101不健康
lb->markEndpointStatus("192.168.1.101:8080", false);

// 只会选择100和102
auto ep1 = lb->selectEndpoint(endpoints);  // 100或102
auto ep2 = lb->selectEndpoint(endpoints);  // 100或102

// 恢复健康
lb->markEndpointStatus("192.168.1.101:8080", true);
```

#### 示例3：动态更新实例列表

```cpp
auto lb = std::make_unique<RoundRobinLoadBalancer>();

// 初始3个实例
std::vector<ServiceEndpoint> endpoints = {...};  // A, B, C
lb->updateEndpoints(endpoints);

auto ep1 = lb->selectEndpoint(endpoints);  // A
auto ep2 = lb->selectEndpoint(endpoints);  // B

// 扩容到5个实例
endpoints.push_back({...});  // D
endpoints.push_back({...});  // E
lb->updateEndpoints(endpoints);

// 索引被重置，重新从A开始
auto ep3 = lb->selectEndpoint(endpoints);  // A (重新开始)
```

---

## 设计亮点

### 亮点1：atomic索引 (RoundRobin)

```cpp
std::atomic<size_t> current_index_;

size_t index = current_index_.fetch_add(1) % size;
```

**好处**：

- 无锁并发
- 高性能
- 简单可靠

**对比有锁方案**：

```cpp
// ❌ 有锁方案
std::mutex index_mutex_;
size_t current_index_;

size_t index;
{
    std::lock_guard lock(index_mutex_);
    index = current_index_++;
}
index = index % size;
```

### 亮点2：健康过滤

```cpp
std::vector<ServiceEndpoint> healthy_endpoints;
for (const auto& endpoint : endpoints) {
    if (endpoint.is_healthy) {
        healthy_endpoints.push_back(endpoint);
    }
}
```

**好处**：

- 自动跳过不健康实例
- 与CircuitBreaker配合
- 提高可用性

---

## 下一部分

继续阅读：[Part 3: 连接/权重策略详解（LeastConnections、WeightedRoundRobin）](./05_LoadBalancer_Part3_Advanced_Strategies.md)

本部分详细分析了RoundRobin和Random两种基础策略的实现。下一部分将讲解LeastConnections和WeightedRoundRobin二种更高级的策略。
