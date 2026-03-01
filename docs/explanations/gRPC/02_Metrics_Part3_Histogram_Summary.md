# Metrics 监控系统详解 Part 3: Histogram与Summary类详解

> 本文档详细讲解HistogramMetric和SummaryMetric类的实现

---

## 📦 HistogramMetric 类

### 3.2.1 类的职责和定位

**职责**：统计观察值的分布，通过桶（bucket）记录落在各个范围内的数量

**为什么需要Histogram？**

- 了解数据分布：如请求延迟的分布情况
- 计算近似分位数：P50、P95、P99
- 可跨实例聚合：多个服务实例的直方图可以合并

**核心概念**：

- **观察值**：每次observe()的输入
- **桶**：预定义的范围，如[0, 0.01), [0.01, 0.05), ...
- **累计计数**：每个桶记录 ≤ 上限的观察值总数

---

### 3.2.2 成员变量详解

**成员变量清单** ([metrics.h:123-129](file:///Users/panyihang/Downloads/Projects/-agent-communication/include/agent_rpc/metrics.h#L123-L129)):

| 变量名         | 类型                    | 作用             |
| -------------- | ----------------------- | ---------------- |
| name\_         | string                  | 指标名称         |
| description\_  | string                  | 指标描述         |
| labels\_       | map                     | 标签             |
| buckets\_      | vector<HistogramBucket> | 桶列表           |
| sum\_          | atomic<double>          | 所有观察值的总和 |
| count\_        | atomic<uint64_t>        | 观察值总数       |
| buckets*mutex* | mutex                   | 保护buckets\_    |

---

**变量4: buckets\_**

**声明** ([metrics.h:126](file:///Users/panyihang/Downloads/Projects/-agent-communication/include/agent_rpc/metrics.h#L126)):

```cpp
std::vector<HistogramBucket> buckets_;
```

**用途**：存储所有桶及其计数

**HistogramBucket结构** (已定义在Part1):

```cpp
struct HistogramBucket {
    double upper_bound;              // 桶的上限
    std::atomic<uint64_t> count{0};  // 累计计数
};
```

**初始化** ([metrics.cpp:107-111](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/metrics.cpp#L107-L111)):

```cpp
107:     for (double bucket : buckets) {
             // [遍历] 构造参数传入的桶上限列表

108:         HistogramBucket b;
             // [创建] 桶对象

109:         b.upper_bound = bucket;
             // [设置] 上限
             // [count] 默认初始化为0

110:         buckets_.push_back(b);
             // [添加] 加入vector
111:     }
```

**为什么用vector而非array?**

- 桶数量运行时确定（可自定义）
- vector动态大小更灵活

**线程安全**：

- `buckets_`本身被`buckets_mutex_`保护
- 每个bucket的count是atomic，支持并发更新

---

**变量5: sum\_**

**声明** ([metrics.h:127](file:///Users/panyihang/Downloads/Projects/-agent-communication/include/agent_rpc/metrics.h#L127)):

```cpp
std::atomic<double> sum_{0.0};
```

**用途**：所有观察值的总和

**作用**：

- 计算平均值：`average = sum / count`
- Prometheus导出：`_sum`后缀

**为什么需要sum？**

```
// 观察值：1.2, 0.5, 3.0
count = 3
sum = 1.2 + 0.5 + 3.0 = 4.7
average = 4.7 / 3 = 1.57
```

---

**变量6: count\_**

**声明** ([metrics.h:128](file:///Users/panyihang/Downloads/Projects/-agent-communication/include/agent_rpc/metrics.h#L128)):

```cpp
std::atomic<uint64_t> count_{0};
```

**用途**：观察值总数

**为什么用uint64_t而非double？**

- 计数是整数，uint64_t更精确
- 防止浮点误差累积

---

**变量7: buckets*mutex***

**声明** ([metrics.h:129](file:///Users/panyihang/Downloads/Projects/-agent-communication/include/agent_rpc/metrics.h#L129)):

```cpp
mutable std::mutex buckets_mutex_;
```

**为什么需要mutex？**

- buckets\_是vector，非线程安全容器
- observe()会遍历并更新所有桶
- getBuckets()会复制vector

**为什么是mutable？**

- 允许在const方法（如toString, getBuckets）中加锁
- const方法需要读取buckets\_，也需要锁保护

---

### 3.2.3 构造函数详解

**实现分析** ([metrics.cpp:99-112](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/metrics.cpp#L99-L112)):

```cpp
99:  HistogramMetric::HistogramMetric(const std::string& name,
100:                                  const std::string& description,
101:                                  const std::vector<double>& buckets,
102:                                  const std::map<std::string, std::string>& labels)
103:     : name_(name)
104:     , description_(description)
105:     , labels_(labels) {
          // [成员初始化] name, description, labels
          // [sum_, count_] 自动初始化为0

106:     // 构造桶列表
107:     for (double bucket : buckets) {
108:         HistogramBucket b;
109:         b.upper_bound = bucket;
110:         buckets_.push_back(b);
111:     }
112: }
```

**桶的排序要求**：

- Prometheus要求桶必须递增排序
- 当前实现未强制排序，依赖调用者保证
- **潜在bug**：如果传入乱序桶，结果会错误

**改进建议**：

```cpp
// 构造函数中添加排序
std::vector<double> sorted_buckets = buckets;
std::sort(sorted_buckets.begin(), sorted_buckets.end());
for (double bucket : sorted_buckets) {
    // ...
}
```

---

### 3.2.4 公共方法详解

##### 方法1: observe()

**函数签名** ([metrics.h:116](file:///Users/panyihang/Downloads/Projects/-agent-communication/include/agent_rpc/metrics.h#L116)):

```cpp
void observe(double value);
```

**功能**：记录一个观察值

**实现逐行分析** ([metrics.cpp:161-171](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/metrics.cpp#L161-L171)):

```cpp
161: void HistogramMetric::observe(double value) {
     // ==== [步骤1] 更新sum和count（无锁） ====

162:     sum_.fetch_add(value);
         // [累加] 总和 += value
         // [原子] 无需锁

163:     count_.fetch_add(1);
         // [计数] +1

     // ==== [步骤2] 更新桶计数（有锁） ====

165:     std::lock_guard<std::mutex> lock(buckets_mutex_);
         // [加锁] 保护buckets_的遍历

166:     for (auto& bucket : buckets_) {
             // [遍历] 所有桶

167:         if (value <= bucket.upper_bound) {
                 // [判断] 值是否 ≤ 桶上限
                 // [累计性质] 所有上限≥value的桶都要+1

168:             bucket.count.fetch_add(1);
                 // [atomic] bucket.count本身是atomic
                 // [疑问] 为什么有锁还用atomic？
                 //   答：getBuckets()可能在没有锁时读取count
169:         }
170:     }
171: }
```

**累计性质示例**：

```
桶定义：[0.01, 0.05, 0.1, 0.5, +∞]
观察值：0.03

更新过程：
- 0.03 <= 0.01? No
- 0.03 <= 0.05? Yes → bucket[0.05].count += 1
- 0.03 <= 0.1?  Yes → bucket[0.1].count  += 1
- 0.03 <= 0.5?  Yes → bucket[0.5].count  += 1
- 0.03 <= +∞?   Yes → bucket[+∞].count   += 1

结果：4个桶都+1（所有≥0.03的桶）
```

**为什么所有桶都要加？** - Prometheus要求累计直方图

- 便于计算分位数：`bucket{le="0.1"}`表示≤0.1的总数

**性能优化思考**：

- 当前：遍历所有桶，O(桶数量)
- 优化：二分查找找到第一个≥value的桶，然后更新后续所有桶
- 权衡：桶数量通常不多（10-20个），优化意义不大

---

##### 方法2-3: getSum(), getCount()

**声明** ([metrics.h:117-118](file:///Users/panyihang/Downloads/Projects/-agent-communication/include/agent_rpc/metrics.h#L117-L118)):

```cpp
double getSum() const { return sum_.load(); }
uint64_t getCount() const { return count_.load(); }
```

**inline实现**：直接返回atomic变量，无需锁。

---

##### 方法4: getBuckets()

**实现** ([metrics.cpp:173-176](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/metrics.cpp#L173-L176)):

```cpp
173: std::vector<HistogramBucket> HistogramMetric::getBuckets() const {
174:     std::lock_guard<std::mutex> lock(buckets_mutex_);
         // [加锁] 保护vector的拷贝

175:     return buckets_;
         // [拷贝] 返回整个vector的副本
         // [性能] 拷贝所有桶，可能较慢
176: }
```

**为什么返回副本而非const引用？**

- 线程安全：返回引用后无法持续保护
- 使用者可能在其他线程访问
- 拷贝成本可接受（桶数量少）

---

##### 方法5: reset()

**实现** ([metrics.cpp:178-186](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/metrics.cpp#L178-L186)):

```cpp
178: void HistogramMetric::reset() {
179:     sum_.store(0.0);
180:     count_.store(0);

181:     std::lock_guard<std::mutex> lock(buckets_mutex_);
182:     for (auto& bucket : buckets_) {
183:         bucket.count.store(0);
184:     }
185: }
```

**重置所有数据**：sum, count, 所有桶的count。

---

##### 方法6: toString()

**功能**：导出为Prometheus格式

**实现分析** ([metrics.cpp:114-159](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/metrics.cpp#L114-L159)):

```cpp
114: std::string HistogramMetric::toString() const {
115:     std::stringstream ss;

    // ==== [HELP和TYPE] ====

116:     ss << "# HELP " << name_ << " " << description_ << std::endl;
117:     ss << "# TYPE " << name_ << " histogram" << std::endl;

    // ==== [输出所有桶] ====

120:     std::lock_guard<std::mutex> lock(buckets_mutex_);
         // [锁] 遍历桶时加锁

121:     for (const auto& bucket : buckets_) {
122:         ss << name_ << "_bucket{le=\"" << bucket.upper_bound << "\"";
             // [格式] metric_bucket{le="上限"
             // [le] "less than or equal"缩写

123:         if (!labels_.empty()) {
124:             for (const auto& pair : labels_) {
125:                 ss << "," << pair.first << "=\"" << pair.second << "\"";
                     // [追加标签] ,key="value"
126:             }
127:         }
128:         ss << "} " << bucket.count.load() << std::endl;
             // [输出] } count
129:     }

    // ==== [输出_count] ====

132:     ss << name_ << "_count";
         // [后缀] _count表示总观察数

133-142: // [标签] 如果有，输出标签
143:     ss << " " << count_.load() << std::endl;

    // ==== [输出_sum] ====

145:     ss << name_ << "_sum";
146-155: // [标签] 同上
156:     ss << " " << sum_.load() << std::endl;

158:     return ss.str();
159: }
```

**输出示例**：

```prometheus
# HELP rpc_duration_ms RPC request duration in milliseconds
# TYPE rpc_duration_ms histogram
rpc_duration_ms_bucket{le="0.01"} 100
rpc_duration_ms_bucket{le="0.05"} 250
rpc_duration_ms_bucket{le="0.1"} 500
rpc_duration_ms_bucket{le="0.5"} 900
rpc_duration_ms_bucket{le="+Inf"} 1000
rpc_duration_ms_count 1000
rpc_duration_ms_sum 450.5
```

**从这个输出可以推导**：

- P50 ≈ 0.05秒（500个值≤0.1，250个≤0.05）
- P90 ≈ 0.5秒（900个值≤0.5）
- 平均延迟 = 450.5 / 1000 = 0.45秒

---

## 📦 SummaryMetric 类

### 3.2.1 类的职责和定位

**职责**：计算观察值的精确分位数

**Histogram vs Summary（再次对比）**：

```
Histogram:
  observe(0.05) → 更新桶
  查询时：根据桶计算近似P95

Summary:
  observe(0.05) → 存储原始值
  实时计算精确P95
```

---

### 3.2.2 成员变量详解

**成员变量清单** ([metrics.h:156-164](file:///Users/panyihang/Downloads/Projects/-agent-communication/include/agent_rpc/metrics.h#L156-L164)):

| 变量名                        | 类型               | 作用                          |
| ----------------------------- | ------------------ | ----------------------------- |
| name*, description*, labels\_ | -                  | 同前                          |
| quantiles\_                   | vector<double>     | 要计算的分位数列表            |
| values\_                      | vector<double>     | 存储的观察值                  |
| quantile*values*              | map<double,double> | 计算出的分位数结果            |
| sum*, count*                  | atomic             | 总和、总数                    |
| values*mutex*                 | mutex              | 保护values*和quantile_values* |

---

**变量4: quantiles\_**

**声明** ([metrics.h:159](file:///Users/panyihang/Downloads/Projects/-agent-communication/include/agent_rpc/metrics.h#L159)):

```cpp
std::vector<double> quantiles_;
```

**用途**：存储要计算的分位数，如`{0.5, 0.9, 0.95, 0.99}`

**初始化** ([metrics.cpp:196](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/metrics.cpp#L196)):

```cpp
196: , quantiles_(quantiles) {
```

---

**变量5: values\_**

**声明** ([metrics.h:160](file:///Users/panyihang/Downloads/Projects/-agent-communication/include/agent_rpc/metrics.h#L160)):

```cpp
std::vector<double> values_;
```

**用途**：存储最近的观察值（用于计算分位数）

**内存管理** ([metrics.cpp:254-256](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/metrics.cpp#L254-L256)):

```cpp
254:     if (values_.size() > 1000) {
255:         values_.erase(values_.begin());
             // [限制] 只保留最近1000个值
             // [FIFO] 删除最老的（第一个）
256:     }
```

**为什么限制1000个？**

- 内存控制：避免无限增长
- 性能考虑：排序1000个值可接受
- 滑动窗口：只关注最近的数据

**权衡**：

- 更大窗口：更准确，但更耗内存和CPU
- 更小窗口：更快，但可能不准确

---

**变量6: quantile*values***

**声明** ([metrics.h:161](file:///Users/panyihang/Downloads/Projects/-agent-communication/include/agent_rpc/metrics.h#L161)):

```cpp
std::map<double, double> quantile_values_;
```

**用途**：存储计算出的分位数结果

**示例**：

```cpp
{
    0.5:  0.025,  // P50 = 25ms
    0.9:  0.08,   // P90 = 80ms
    0.95: 0.12,   // P95 = 120ms
    0.99: 0.25    // P99 = 250ms
}
```

**更新时机**：每次observe()后调用updateQuantiles()

---

### 3.2.3 公共方法详解

##### 方法1: observe()

**实现分析** ([metrics.cpp:246-259](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/metrics.cpp#L246-259)):

```cpp
246: void SummaryMetric::observe(double value) {
     // ==== [步骤1] 更新sum和count ====

247:     sum_.fetch_add(value);
248:     count_.fetch_add(1);

     // ==== [步骤2] 存储观察值 ====

250:     std::lock_guard<std::mutex> lock(values_mutex_);
251:     values_.push_back(value);
         // [存储] 添加到values_列表

     /// ==== [步骤3] 限制values_大小 ====

254:     if (values_.size() > 1000) {
255:         values_.erase(values_.begin());
             // [删除最老] FIFO队列
256:     }

     // ==== [步骤4] 重新计算分位数 ====

258:     updateQuantiles();
         // [更新] 基于新的values_计算分位数
259: }
```

**性能考虑**：

- 每次observe()都调用updateQuantiles()
- updateQuantiles()涉及排序，O(n log n)
- 频繁observe时可能成为瓶颈

**优化建议**：

```cpp
//定期更新而非每次
static int observe_count = 0;
if (++observe_count % 100 == 0) {
    updateQuantiles();  // 每100次observe更新一次
}
```

---

##### 方法2: updateQuantiles() (私有)

**实现逐行分析** ([metrics.cpp:275-296](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/metrics.cpp#L275-L296)):

```cpp
275: void SummaryMetric::updateQuantiles() {
276:     if (values_.empty()) {
277:         return;
             // [边界] 无值时直接返回
278:     }

     // ==== [步骤1] 排序values_ ====

280:     std::vector<double> sorted_values = values_;
         // [拷贝] 避免修改原values_（虽然也可以）

281:     std::sort(sorted_values.begin(), sorted_values.end());
         // [排序] 从小到大
         // [复杂度] O(n log n)，n=values_.size()

     // ==== [步骤2] 清空旧结果 ====

283:     quantile_values_.clear();
         // [清空] 准备计算新的分位数

     // ==== [步骤3] 计算每个分位数 ====

284:     for (double quantile : quantiles_) {
285:         if (quantile < 0.0 || quantile > 1.0) {
286:             continue;
                 // [验证] 分位数必须在[0, 1]
287:         }

289:         size_t index = static_cast<size_t>(quantile * (sorted_values.size() - 1));
             // [计算索引]
             // 例：P50，1000个值
             // index = 0.5 * (1000 - 1) = 499.5 → 499
             // sorted_values[499]就是中位数

290:         if (index >= sorted_values.size()) {
291:             index = sorted_values.size() - 1;
                 // [边界保护] 防止越界
292:         }

294:         quantile_values_[quantile] = sorted_values[index];
             // [保存] 分位数 → 对应值
295:     }
296: }
```

**分位数计算示例**：

```cpp
// 观察值（已排序）：[1, 2, 3, 4, 5, 6, 7, 8, 9, 10] (10个)
size = 10

// P50 (中位数)
index = 0.5 * (10 - 1) = 4.5 → 4
value = sorted_values[4] = 5  // 第5个值

// P90
index = 0.9 * (10 - 1) = 8.1 → 8
value = sorted_values[8] = 9  // 第9个值

// P99
index = 0.99 * (10 - 1) = 8.91 → 8
value = sorted_values[8] = 9  // 第9个值（样本少，P99≈P90）
```

**插值问题**：

- 当前实现：直接取整，不插值
- 更精确：线性插值
  ```cpp
  // P50，10个值
  float exact_index = 0.5 * (10 - 1) = 4.5
  if (exact_index是小数) {
      int low = floor(exact_index);   // 4
      int high = ceil(exact_index);   // 5
      float fraction = exact_index - low;  // 0.5
      value = sorted_values[low] * (1 - fraction) +
              sorted_values[high] * fraction;
      // = 5 * 0.5 + 6 * 0.5 = 5.5
  }
  ```

---

##### 方法3-5: getSum(), getCount(), get Quantiles()

常规getter，略。

---

##### 方法6: toString()

**输出格式** ([metrics.cpp:199-244](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/metrics.cpp#L199-L244)):

```prometheus
# HELP request_duration Request duration summary
# TYPE request_duration summary
request_duration{quantile="0.5"} 0.025
request_duration{quantile="0.9"} 0.08
request_duration{quantile="0.95"} 0.12
request_duration{quantile="0.99"} 0.25
request_duration_count 1000
request_duration_sum 450.5
```

**与Histogram的区别**：

- Histogram：桶（bucket），标签是`le`
- Summary：分位数（quantile），标签是`quantile`

---

## Histogram vs Summary 最终对比

| 维度     | Histogram           | Summary                | 推荐                 |
| -------- | ------------------- | ---------------------- | -------------------- |
| 存储     | 桶计数              | 原始值（最近N个）      | -                    |
| 内存     | O(桶数)             | O(N)                   | Histogram            |
| CPU      | O(桶数) per observe | O(N log N) per observe | Histogram            |
| 精度     | 近似                | 精确                   | Summary（如果需要）  |
| 聚合     | ✅ 可跨实例         | ❌ 不可聚合            | Histogram            |
| 分位数   | 查询时计算          | 实时计算               | -                    |
| 使用场景 | 大规模分布式        | 单实例精确监控         | Histogram（90%场景） |

**推荐**：

- 默认使用Histogram（可聚合、性能好）
- 只有需要精确分位数且单实例时用Summary

---

## 下一部分

继续阅读：[Part 4: MetricsCollector与Metrics管理类](./02_Metrics_Part4_Collectors.md)

本部分详细分析了HistogramMetric和SummaryMetric类。下一部分将讲解MetricsCollector（管理所有指标）和Metrics（高层API）类。
