# LoadBalancer 负载均衡器详解 Part 3: 连接/权重策略详解

> 本文档详细讲解LeastConnections和WeightedRoundRobin两种策略的实现

---

## 📦 LeastConnectionsLoadBalancer 类

### 3.2.1 类的职责和定位

**职责**：选择当前连接数最少的实例

**算法原理**：

```
实例连接数:
  A: 5个连接
  B: 3个连接 ← 选择（最少）
  C: 8个连接

选择B后:
  A: 5个连接
  B: 4个连接 (自动+1)
  C: 8个连接
```

---

### 3.2.2 成员变量详解

**成员变量清单** ([load_balancer.h:88-90](file:///Users/panyihang/Downloads/Projects/-agent-communication/include/agent_rpc/load_balancer.h#L88-L90)):

| 变量名             | 类型                         | 作用                               |
| ------------------ | ---------------------------- | ---------------------------------- |
| endpoints*mutex*   | mutable mutex                | 保护endpoints*和connection_counts* |
| endpoints\_        | map<string, ServiceEndpoint> | endpoint_id → 实例                 |
| connection*counts* | map<string, int>             | endpoint_id → 连接数               |

**connection*counts*示例**：

```cpp
{
    "192.168.1.100:8080": 5,
    "192.168.1.101:8080": 3,
    "192.168.1.102:8080": 8
}
```

---

### 3.2.3 公共方法详解

##### 方法1: selectEndpoint()

**实现逐行分析** ([load_balancer.cpp:96-127](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/load_balancer.cpp#L96-L127)):

```cpp
96: ServiceEndpoint LeastConnectionsLoadBalancer::selectEndpoint(
97:     const std::vector<ServiceEndpoint>& endpoints) {

101:    std::lock_guard<std::mutex> lock(endpoints_mutex_);

    // ==== [步骤1] 查找最少连接 ====

103:    ServiceEndpoint* best_endpoint = nullptr;
104:    int min_connections = INT_MAX;

106:    for (const auto& endpoint : endpoints) {
107:        if (!endpoint.is_healthy) continue;
            // [跳过] 不健康实例

109:        std::string endpoint_id = endpoint.host + ":" + std::to_string(endpoint.port);
110:        int connections = connection_counts_[endpoint_id];
            // [查询] 当前连接数，默认0

112:        if (connections < min_connections) {
113:            min_connections = connections;
114:            best_endpoint = const_cast<ServiceEndpoint*>(&endpoint);
                // [更新] 找到更少连接的实例
115:        }
116:    }

118:    if (!best_endpoint) {
119:        throw std::runtime_error("No healthy endpoints available");
120:    }

    // ==== [步骤2] 增加连接计数 ====

123:    std::string endpoint_id = best_endpoint->host + ":" + std::to_string(best_endpoint->port);
124:    connection_counts_[endpoint_id]++;
        // [自动+1] 选中后立即增加

126:    return *best_endpoint;
127: }
```

**const_cast的使用**：

```cpp
best_endpoint = const_cast<ServiceEndpoint*>(&endpoint);
```

- `endpoint`是`const`引用
- 需要返回非const的`ServiceEndpoint`
- 实际上只读取，不修改

---

##### 方法2: incrementConnections(), decrementConnections()

**增加连接** ([load_balancer.cpp:161-164](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/load_balancer.cpp#L161-L164)):

```cpp
161: void LeastConnectionsLoadBalancer::incrementConnections(const std::string& endpoint_id) {
162:     std::lock_guard<std::mutex> lock(endpoints_mutex_);
163:     connection_counts_[endpoint_id]++;
164: }
```

**减少连接** ([load_balancer.cpp:166-172](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/load_balancer.cpp#L166-L172)):

```cpp
166: void LeastConnectionsLoadBalancer::decrementConnections(const std::string& endpoint_id) {
167:     std::lock_guard<std::mutex> lock(endpoints_mutex_);
168:     auto it = connection_counts_.find(endpoint_id);
169:     if (it != connection_counts_.end() && it->second > 0) {
170:         it->second--;
            // [减少] 避免负数
171:     }
172: }
```

**使用示例**：

```cpp
auto lb = std::make_unique<LeastConnectionsLoadBalancer>();

// 选择实例
auto endpoint = lb->selectEndpoint(endpoints);
// connection_counts_[endpoint_id] 自动+1

// 使用连接
auto response = callRpc(endpoint);

// ⚠️ 必须手动释放
lb->decrementConnections(endpoint.host + ":" + std::to_string(endpoint.port));
```

---

##### 方法3: updateEndpoints()

**实现分析** ([load_balancer.cpp:129-151](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/load_balancer.cpp#L129-L151)):

```cpp
129: void LeastConnectionsLoadBalancer::updateEndpoints(
130:     const std::vector<ServiceEndpoint>& endpoints) {

131:     std::lock_guard<std::mutex> lock(endpoints_mutex_);

    // ==== [步骤1] 构建当前实例集合 ====

133:     std::set<std::string> current_endpoints;
134:     for (const auto& endpoint : endpoints) {
135:         current_endpoints.insert(endpoint.host + ":" + std::to_string(endpoint.port));
136:     }

    // ==== [步骤2] 清理已下线实例的连接计数 ====

138:     auto it = connection_counts_.begin();
139:     while (it != connection_counts_.end()) {
140:         if (current_endpoints.find(it->first) == current_endpoints.end()) {
                // [不存在] 实例已下线

141:             it = connection_counts_.erase(it);
                // [删除] 清理统计数据
142:         } else {
143:             ++it;
144:         }
145:     }

    // ==== [步骤3] 更新endpoints_ map ====

148:     for (const auto& endpoint : endpoints) {
149:         endpoints_[endpoint.host + ":" + std::to_string(endpoint.port)] = endpoint;
150:     }
151: }
```

**清理的重要性**：

- 实例下线后，连接计数应该清除
- 避免内存泄漏

---

## 📦 WeightedRoundRobinLoadBalancer 类

### 3.2.1 类的职责和定位

**职责**：根据权重分配请求，实现平滑加权轮询

**平滑算法 vs 简单算法**：

**简单算法**（不平滑）：

```
权重: A=1, B=2, C=3
序列: C C C B B A
问题: C连续出现3次，突发流量
```

**平滑算法**：

```
权重: A=1, B=2, C=3
序列: C B C A B C
好处: 分布均匀，无突发
```

---

### 3.2.2 成员变量详解

**内部结构体** ([load_balancer.h:105-109](file:///Users/panyihang/Downloads/Projects/-agent-communication/include/agent_rpc/load_balancer.h#L105-L109)):

```cpp
105: struct WeightedEndpoint {
106:     ServiceEndpoint endpoint;
107:     int weight;           // 配置权重
108:     int current_weight;   // 当前权重（动态）
109: };
```

**成员变量** ([load_balancer.h:111-113](file:///Users/panyihang/Downloads/Projects/-agent-communication/include/agent_rpc/load_balancer.h#L111-L113)):

| 变量名              | 类型                     | 作用                    |
| ------------------- | ------------------------ | ----------------------- |
| endpoints*mutex*    | mutable mutex            | 保护weighted*endpoints* |
| weighted*endpoints* | vector<WeightedEndpoint> | 加权实例列表            |
| current*index*      | atomic<size_t>           | 当前索引（未使用）      |

**weight vs current_weight**：

- `weight`：静态配置（如A=1, B=2, C=3）
- `current_weight`：动态计算，每次选择后调整

---

### 3.2.3 公共方法详解

##### 方法1: selectEndpoint() - 平滑加权轮询算法

**实现逐行分析** ([load_balancer.cpp:177-211](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/load_balancer.cpp#L177-L211)):

```cpp
177: ServiceEndpoint WeightedRoundRobinLoadBalancer::selectEndpoint(
178:     const std::vector<ServiceEndpoint>& endpoints) {

182:     std::lock_guard<std::mutex> lock(endpoints_mutex_);

    // ==== [步骤1] 找到current_weight最大的实例 ====

189:     WeightedEndpoint* best_endpoint = nullptr;
190:     int max_current_weight = 0;

192:     for (auto& endpoint : weighted_endpoints_) {
193:         if (!endpoint.endpoint.is_healthy) continue;

        // [核心算法1] 每个实例的current_weight累加自己的weight
195:         endpoint.current_weight += endpoint.weight;

197:         if (endpoint.current_weight > max_current_weight) {
198:             max_current_weight = endpoint.current_weight;
199:             best_endpoint = &endpoint;
                // [记录] 当前最大的
200:         }
201:     }

203:     if (!best_endpoint) {
204:         throw std::runtime_error("No healthy endpoints available");
205:     }

    // ==== [步骤2] 选中后减去总权重 ====

208:     best_endpoint->current_weight -= best_endpoint->weight;
        // [核心算法2] 减去自己的weight
        // 注意：这里有BUG，应该减去total_weight

210:     return best_endpoint->endpoint;
211: }
```

**算法BUG**：

```cpp
// 当前实现 (line 208)
best_endpoint->current_weight -= best_endpoint->weight;

// 正确实现
int total_weight = 0;
for (auto& ep : weighted_endpoints_) {
    if (ep.endpoint.is_healthy) total_weight += ep.weight;
}
best_endpoint->current_weight -= total_weight;
```

**BUG导致的问题**：

```
权重: A=1, B=2, C=3

正确序列 (减去total_weight=6):
  C B C A B C

错误序列 (减去自己weight):
  C C C B B B A ...

问题: 高权重实例连续出现，不平滑！
```

---

**平滑算法详解（正确版本）**：

| 轮次 | A.cw | B.cw | C.cw | 选择          | 选中后cw | 说明          |
| ---- | ---- | ---- | ---- | ------------- | -------- | ------------- |
| 初始 | 0    | 0    | 0    | -             | -        | -             |
| 1    | 1    | 2    | 3    | **C** (max=3) | 1,2,-3   | C.cw = 3-6=-3 |
| 2    | 2    | 4    | 0    | **B** (max=4) | 2,-2,0   | B.cw = 4-6=-2 |
| 3    | 3    | 0    | 3    | **A or C**    | -        | 平局          |

---

##### 方法2: updateEndpoints()

**实现分析** ([load_balancer.cpp:213-237](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/load_balancer.cpp#L213-L237)):

```cpp
213: void WeightedRoundRobinLoadBalancer::updateEndpoints(
214:     const std::vector<ServiceEndpoint>& endpoints) {

215:     std::lock_guard<std::mutex> lock(endpoints_mutex_);

217:     weighted_endpoints_.clear();
218:     for (const auto& endpoint : endpoints) {
219:         WeightedEndpoint weighted_endpoint;
220:         weighted_endpoint.endpoint = endpoint;
221:         weighted_endpoint.weight = 1; // 默认权重为1
222:         weighted_endpoint.current_weight = 0;

        // ==== [从metadata中获取权重] ====

224:         auto it = endpoint.metadata.find("weight");
225:         if (it != endpoint.metadata.end()) {
226:             try {
227:                 weighted_endpoint.weight = std::stoi(it->second);
                    // [解析] "100" → 100
228:             } catch (...) {
229:                 weighted_endpoint.weight = 1;
                    // [异常] 解析失败，用默认值
230:             }
231:         }

233:         weighted_endpoints_.push_back(weighted_endpoint);
234:     }

236:     current_index_ = 0;
237: }
```

**权重配置示例**：

```cpp
ServiceEndpoint ep1;
ep1.host = "192.168.1.100";
ep1.port = 8080;
ep1.metadata["weight"] = "100";  // 权重100

ServiceEndpoint ep2;
ep2.host = "192.168.1.101";
ep2.port = 8080;
ep2.metadata["weight"] = "200";  // 权重200（2倍流量）
```

---

## 连接/权重策略对比

### LeastConnections vs WeightedRoundRobin

| 维度           | LeastConnections     | WeightedRoundRobin |
| -------------- | -------------------- | ------------------ |
| **考虑负载**   | ✅ 实时连接数        | ❌ 只看配置权重    |
| **配置要求**   | 无                   | 需要配置权重       |
| **使用复杂度** | 高（需手动释放连接） | 低（自动）         |
| **适用场景**   | 长连接、负载变化大   | 实例性能固定差异   |
| **动态适应**   | ✅ 自动平衡          | ❌ 权重固定        |

### 使用示例

#### 示例1：LeastConnections使用

```cpp
auto lb = std::make_unique<LeastConnectionsLoadBalancer>();

// RAII包装
class ConnectionGuard {
    LeastConnectionsLoadBalancer* lb_;
    std::string endpoint_id_;
public:
    ConnectionGuard(LeastConnectionsLoadBalancer* lb, const ServiceEndpoint& ep)
        : lb_(lb), endpoint_id_(ep.host + ":" + std::to_string(ep.port)) {}

    ~ConnectionGuard() {
        lb_->decrementConnections(endpoint_id_);
    }
};

// 使用
auto endpoint = lb->selectEndpoint(endpoints);
ConnectionGuard guard(lb.get(), endpoint);

// 调用RPC
auto response = callRpc(endpoint);

// guard析构时自动释放连接
```

#### 示例2：WeightedRoundRobin配置权重

```cpp
// 实例性能差异
ServiceEndpoint high_perf;
high_perf.host = "192.168.1.100";  // 高性能机器
high_perf.metadata["weight"] = "300";

ServiceEndpoint mid_perf;
mid_perf.host = "192.168.1.101";  // 中性能机器
mid_perf.metadata["weight"] = "200";

ServiceEndpoint low_perf;
low_perf.host = "192.168.1.102";  // 低性能机器
mid_perf.metadata["weight"] = "100";

// 流量分配: 3:2:1
// 每6个请求: high=3次, mid=2次, low=1次
```

---

## 设计亮点

### 亮点1：连接计数自动管理

```cpp
// selectEndpoint自动+1
connection_counts_[endpoint_id]++;

// 用户负责-1
lb->decrementConnections(endpoint_id);
```

**改进建议**：提供RAII封装

### 亮点2：metadata灵活配置权重

```cpp
endpoint.metadata["weight"] = "200";
```

**好处**：

- 不修改ServiceEndpoint结构
- 灵活扩展
- 向后兼容

---

## 下一部分

继续阅读：[Part 4: 哈希/响应时间策略详解（ConsistentHash、LeastResponseTime）](./05_LoadBalancer_Part4_Hash_ResponseTime.md)

本部分详细分析了LeastConnections和WeightedRoundRobin策略。下一部分将讲解ConsistentHash（一致性哈希）和LeastResponseTime（最少响应时间）策略。
