# LoadBalancer 负载均衡器详解 Part 4: 哈希/响应时间策略详解

> 本文档详细讲解ConsistentHash和LeastResponseTime两种高级策略的实现

---

## 📦 ConsistentHashLoadBalancer 类

### 3.2.1 类的职责和定位

**职责**：根据请求key实现一致性哈希，保证会话亲和性

**核心问题**：

```
用户A第1次请求 → 实例1 (有会话数据)
用户A第2次请求 → 实例2 (没有会话数据) ❌

需要: 用户A总是路由到实例1 ✅
```

**一致性哈希解决方案**：

```
hash(user_id) → 哈希值 → 哈希环查找 → 实例
同一user_id → 同一哈希值 → 同一实例
```

---

### 3.2.2 成员变量详解

**内部结构体** ([load_balancer.h:132-136](file:///Users/panyihang/Downloads/Projects/-agent-communication/include/agent_rpc/load_balancer.h#L132-L136)):

```cpp
132: struct HashNode {
133:     std::string key;          // 虚拟节点key:"192.168.1.100:8080#0"
134:     ServiceEndpoint endpoint; // 实际实例
135:     uint32_t hash;            // 哈希值
136: };
```

**成员变量** ([load_balancer.h:142-145](file:///Users/panyihang/Downloads/Projects/-agent-communication/include/agent_rpc/load_balancer.h#L142-L145)):

| 变量名         | 类型                         | 作用                    |
| -------------- | ---------------------------- | ----------------------- |
| virtual*nodes* | int                          | 虚拟节点数量（默认150） |
| ring*mutex*    | mutable mutex                | 保护哈希环              |
| hash*ring*     | vector<HashNode>             | 哈希环（已排序）        |
| endpoints\_    | map<string, ServiceEndpoint> | endpoint_id → 实例      |

---

**虚拟节点示例**：

```
实例A: 192.168.1.100:8080
  虚拟节点: A#0, A#1, A#2, ..., A#149 (150个)

实例B: 192.168.1.101:8080
  虚拟节点: B#0, B#1, B#2, ..., B#149 (150个)

总计: 300个虚拟节点均匀分布在哈希环上
```

---

### 3.2.3 核心方法详解

##### 方法1: buildHashRing() - 构建哈希环

**实现逐行分析** ([load_balancer.cpp:309-334](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/load_balancer.cpp#L309-L334)):

```cpp
309: void ConsistentHashLoadBalancer::buildHashRing() {
310:     hash_ring_.clear();

    // ==== [步骤1] 为每个健康实例创建虚拟节点 ====

312:     for (const auto& pair : endpoints_) {
313:         if (!pair.second.is_healthy) continue;
            // [跳过] 不健康实例

        // ==== [步骤2] 创建150个虚拟节点 ====

316:         for (int i = 0; i < virtual_nodes_; ++i) {
317:             std::string virtual_key = pair.first + "#" + std::to_string(i);
                // [虚拟key] "192.168.1.100:8080#0"
                // endpoint_id + "#" + 序号

318:             uint32_t hash_value = hash(virtual_key);
                // [哈希] 计算虚拟节点的哈希值

320:             HashNode node;
321:             node.key = virtual_key;
322:             node.endpoint = pair.second;
323:             node.hash = hash_value;

325:             hash_ring_.push_back(node);
326:         }
327:     }

    // ==== [步骤3] 按哈希值排序 ====

330:     std::sort(hash_ring_.begin(), hash_ring_.end(),
331:               [](const HashNode& a, const HashNode& b) {
332:                   return a.hash < b.hash;
                    // [升序] 小到大排列
333:               });
334: }
```

**哈希环示例**（简化）：

```
构建前 (乱序):
  {key:"A#0", hash:9000}
  {key:"B#0", hash:2000}
  {key:"A#1", hash:5000}
  {key:"B#1", hash:7000}

构建后 (排序):
  [0] {key:"B#0", hash:2000} → 实例B
  [1] {key:"A#1", hash:5000} → 实例A
  [2] {key:"B#1", hash:7000} → 实例B
  [3] {key:"A#0", hash:9000} → 实例A

哈希环:
  0 ────── 2000(B) ────── 5000(A) ────── 7000(B) ────── 9000(A) ────── 2^32
                                                                      ↓
                                                                   (循环)
```

---

##### 方法2: hash() - 哈希函数

**实现** ([load_balancer.cpp:336-343](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/load_balancer.cpp#L336-L343)):

```cpp
336: uint32_t ConsistentHashLoadBalancer::hash(const std::string& key) {
    // 简单的哈希函数，实际应用中可以使用更好的哈希算法
338:     uint32_t hash = 0;
339:     for (char c : key) {
340:         hash = hash * 31 + c;
            // [多项式滚动哈希]
341:     }
342:     return hash;
343: }
```

**算法解释**：

```cpp
key = "user123"

hash = 0
hash = 0 * 31 + 'u' = 117
hash = 117 * 31 + 's' = 3627 + 115 = 3742
hash = 3742 * 31 + 'e' = 116002 + 101 = 116103
...
```

**改进建议**：使用专业哈希函数

```cpp
// MurmurHash3
#include <murmur3.h>
uint32_t hash_value = murmur3(key.data(), key.size(), seed);

// std::hash
std::hash<std::string> hasher;
uint32_t hash_value = hasher(key);
```

---

##### 方法3: findEndpoint() - 查找实例

**实现逐行分析** ([load_balancer.cpp:345-362](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/load_balancer.cpp#L345-L362)):

```cpp
345: ServiceEndpoint ConsistentHashLoadBalancer::findEndpoint(uint32_t hash_value) {
346:     if (hash_ring_.empty()) {
347:         throw std::runtime_error("Hash ring is empty");
348:     }

    // ==== [二分查找] 第一个hash >= hash_value的节点 ====

351:     auto it = std::lower_bound(hash_ring_.begin(), hash_ring_.end(), hash_value,
352:                               [](const HashNode& node, uint32_t value) {
353:                                   return node.hash < value;
                                    // [比较器] node.hash < value返回true
354:                               });

    // ==== [环形处理] 如果没找到，回到起点 ====

357:     if (it == hash_ring_.end()) {
358:         it = hash_ring_.begin();
            // [循环] 哈希环是环形的，末尾连接到起点
359:     }

361:     return it->endpoint;
362: }
```

**lower_bound查找示例**：

```
hash_ring (已排序):
  [0] hash=1000
  [1] hash=3000
  [2] hash=5000
  [3] hash=8000

查询: hash_value=4000
  lower_bound → it指向[2] (5000)
  返回: it->endpoint

查询: hash_value=9000
  lower_bound → it=end() (没有>=9000的)
  环形处理 → it=begin() → [0] (1000)
  返回: it->endpoint
```

---

##### 方法4: selectEndpointByKey() - 根据key选择

**实现** ([load_balancer.cpp:273-287](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/load_balancer.cpp#L273-L287)):

```cpp
273: ServiceEndpoint ConsistentHashLoadBalancer::selectEndpointByKey(
274:     const std::string& key,
275:     const std::vector<ServiceEndpoint>& endpoints) {

279:     std::lock_guard<std::mutex> lock(ring_mutex_);

281:     if (hash_ring_.empty()) {
282:         throw std::runtime_error("Hash ring is empty");
283:     }

285:     uint32_t hash_value = hash(key);
        // [哈希] 计算key的哈希值

286:     return findEndpoint(hash_value);
        // [查找] 二分查找+环形处理
287: }
```

**使用示例**：

```cpp
auto lb = std::make_unique<ConsistentHashLoadBalancer>();

// 用户ID作为key
std::string user_id = "user12345";
auto endpoint = lb->selectEndpointByKey(user_id, endpoints);

// 同一用户总是路由到同一实例
auto ep1 = lb->selectEndpointByKey("user123", endpoints);  // 实例A
auto ep2 = lb->selectEndpointByKey("user123", endpoints);  // 实例A (相同)
auto ep3 = lb->selectEndpointByKey("user456", endpoints);  // 实例B (可能不同)
```

---

## 📦 LeastResponseTimeLoadBalancer 类

### 3.2.1 类的职责和定位

**职责**：选择平均响应时间最短的实例

**核心思想**：

```
实例响应时间记录:
  A: [50ms, 60ms, 55ms] → 平均55ms
  B: [30ms, 35ms, 32ms] → 平均32ms ← 选择
  C: [80ms, 90ms, 85ms] → 平均85ms
```

---

### 3.2.2 成员变量详解

**内部结构体** ([load_balancer.h:164-169](file:///Users/panyihang/Downloads/Projects/-agent-communication/include/agent_rpc/load_balancer.h#L164-L169)):

```cpp
164: struct EndpointStats {
165:     ServiceEndpoint endpoint;
166:     std::chrono::milliseconds avg_response_time{0};  // 平均响应时间
167:     int request_count{0};                             // 请求计数
168:     std::chrono::steady_clock::time_point last_update; // 最后更新时间
169: };
```

**成员变量** ([load_balancer.h:171-172](file:///Users/panyihang/Downloads/Projects/-agent-communication/include/agent_rpc/load_balancer.h#L171-L172)):

| 变量名          | 类型                       | 作用                   |
| --------------- | -------------------------- | ---------------------- |
| stats*mutex*    | mutable mutex              | 保护endpoint*stats*    |
| endpoint*stats* | map<string, EndpointStats> | endpoint_id → 统计信息 |

---

### 3.2.3 公共方法详解

##### 方法1: selectEndpoint()

**实现分析** ([load_balancer.cpp:367-402](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/load_balancer.cpp#L367-L402)):

```cpp
367: ServiceEndpoint LeastResponseTimeLoadBalancer::selectEndpoint(
368:     const std::vector<ServiceEndpoint>& endpoints) {

372:     std::lock_guard<std::mutex> lock(stats_mutex_);

374:     ServiceEndpoint* best_endpoint = nullptr;
375:     std::chrono::milliseconds min_response_time = std::chrono::milliseconds::max();

    // ==== [遍历所有健康实例] ====

377:     for (const auto& endpoint : endpoints) {
378:         if (!endpoint.is_healthy) continue;

380:         std::string endpoint_id = endpoint.host + ":" + std::to_string(endpoint.port);
381:         auto it = endpoint_stats_.find(endpoint_id);

        // ==== [情况1] 新实例，没有统计数据 ====

383:         if (it == endpoint_stats_.end()) {
385:             if (best_endpoint == nullptr) {
386:                 best_endpoint = const_cast<ServiceEndpoint*>(&endpoint);
                    // [优先选择] 新实例（冷启动）
387:             }
388:         } else {

            // ==== [情况2] 有统计数据 ====

389:             auto response_time = calculateAverageResponseTime(endpoint_id);
390:             if (response_time < min_response_time) {
391:                 min_response_time = response_time;
392:                 best_endpoint = const_cast<ServiceEndpoint*>(&endpoint);
393:             }
394:         }
395:     }

397:     if (!best_endpoint) {
398:         throw std::runtime_error("No healthy endpoints available");
399:     }

401:     return *best_endpoint;
402: }
```

**冷启动处理**：

- 新实例没有统计数据
- 优先选择新实例（给予机会）
- 积累数据后，根据实际响应时间选择

---

##### 方法2: updateResponseTime() - 更新响应时间

**实现逐行分析** ([load_balancer.cpp:431-447](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/load_balancer.cpp#L431-L447)):

```cpp
431: void LeastResponseTimeLoadBalancer::updateResponseTime(
432:     const std::string& endpoint_id,
433:     std::chrono::milliseconds response_time) {

434:     std::lock_guard<std::mutex> lock(stats_mutex_);

435:     auto& stats = endpoint_stats_[endpoint_id];
436:     stats.request_count++;
437:     stats.last_update = std::chrono::steady_clock::now();

    // ==== [移动平均算法] ====

440:     if (stats.avg_response_time.count() == 0) {
            // [首次] 直接使用
441:         stats.avg_response_time = response_time;
442:     } else {
            // [后续] 加权移动平均
443:         stats.avg_response_time = std::chrono::milliseconds(
444:             (stats.avg_response_time.count() * 0.8) + (response_time.count() * 0.2)
445:         );
446:     }
447: }
```

**移动平均详解**：

```
公式: new_avg = old_avg * 0.8 + new_value * 0.2

示例:
  初始: avg=0

  请求1: 100ms
    avg = 0 * 0.8 + 100 * 0.2 = 20ms

  请求2: 50ms
    avg = 20 * 0.8 + 50 * 0.2 = 16 + 10 = 26ms

  请求3: 80ms
    avg = 26 * 0.8 + 80 * 0.2 = 20.8 + 16 = 36.8ms

  请求4: 40ms
    avg = 36.8 * 0.8 + 40 * 0.2 = 29.44 + 8 = 37.44ms
```

**为什么用0.8和0.2？**

- 0.8：历史权重（保留趋势）
- 0.2：新值权重（响应变化）
- 平衡：既稳定又能适应新变化

**权重对比**：

| 权重比  | 响应速度 | 稳定性 | 适用场景     |
| ------- | -------- | ------ | ------------ |
| 0.9:0.1 | 慢       | 高     | 稳定环境     |
| 0.8:0.2 | 中       | 中     | 通用（默认） |
| 0.5:0.5 | 快       | 低     | 快速适应环境 |

---

## 哈希/响应时间策略对比

### ConsistentHash vs LeastResponseTime

| 维度               | ConsistentHash | LeastResponseTime  |
| ------------------ | -------------- | ------------------ |
| **目标**           | 会话保持       | 性能优化           |
| **需要key**        | ✅ 必须        | ❌ 不需要          |
| **动态适应**       | ❌ 固定映射    | ✅ 动态选择        |
| **数据结构复杂度** | 高（哈希环）   | 中（统计map）      |
| **使用要求**       | 提供key        | 反馈响应时间       |
| **适用场景**       | 缓存、会话     | 跨地域、性能差异大 |

---

## 使用示例

### 示例1：ConsistentHash会话保持

```cpp
auto lb = std::make_unique<ConsistentHashLoadBalancer>(150);  // 150个虚拟节点

// 更新实例列表（触发buildHashRing）
lb->updateEndpoints(endpoints);

// 用户请求
std::string session_id = req.getCookie("sid");
auto endpoint = lb->selectEndpointByKey(session_id, endpoints);

// 同一session_id总是路由到同一实例
// 实例的会话数据保持一致
```

### 示例2：LeastResponseTime性能监控

```cpp
auto lb = std::make_unique<LeastResponseTimeLoadBalancer>();

// 选择实例
auto endpoint = lb->selectEndpoint(endpoints);

// 记录请求时间
auto start = std::chrono::steady_clock::now();
auto response = callRpc(endpoint);
auto end = std::chrono::steady_clock::now();

// 计算响应时间
auto duration = std::chrono::duration_cast<std::chrono::milliseconds>(end - start);

// ⚠️ 必须反馈响应时间
std::string endpoint_id = endpoint.host + ":" + std::to_string(endpoint.port);
lb->updateResponseTime(endpoint_id, duration);
```

---

## 设计亮点

### 亮点1：虚拟节点均衡分布

```cpp
for (int i = 0; i < 150; ++i) {
    virtual_key = endpoint_id + "#" + i;
}
```

**效果**：

- 2个实例：300个虚拟节点
- 均匀分布，负载均衡
- 实例变化时，最小化数据迁移

### 亮点2：移动平均平滑响应

```cpp
avg = old_avg * 0.8 + new * 0.2
```

**效果**：

- 避免单次抖动
- 保留历史趋势
- 适应新变化

---

## 下一部分

继续阅读：[Part 5: 使用示例、工厂模式与总结](./05_LoadBalancer_Part5_Usage_Summary.md)

本部分详细分析了ConsistentHash（一致性哈希）和LeastResponseTime（最少响应时间）策略。下一部分将讲解LoadBalancerFactory工厂模式、完整使用示例和模块总结。
