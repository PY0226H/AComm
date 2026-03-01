# Metrics 监控系统详解 Part 4: MetricsCollector与Metrics管理类

> 本文档详细讲解MetricsCollector和Metrics两个管理类的实现

---

## 📦 MetricsCollector 类

### 3.2.1 类的职责和定位

**职责**：管理所有指标实例，提供指标的创建、查询、删除和导出功能

**为什么需要Collector？**

- 统一管理：所有指标在一个地方注册
- 避免重复：同名同标签的指标返回同一实例
- 批量导出：一次性导出所有指标

**设计模式**：

- 单例模式：全局唯一实例
- 注册表模式：维护指标的注册表

---

### 3.2.2 成员变量详解

**成员变量清单** ([metrics.h:213-214](file:///Users/panyihang/Downloads/Projects/-agent-communication/include/agent_rpc/metrics.h#L213-L214)):

| 变量名         | 类型                            | 作用          |
| -------------- | ------------------------------- | ------------- |
| metrics*mutex* | mutable std::mutex              | 保护metrics\_ |
| metrics\_      | map<string, shared_ptr<Metric>> | 指标注册表    |

---

**变量1: metrics\_**

**声明** ([metrics.h:214](file:///Users/panyihang/Downloads/Projects/-agent-communication/include/agent_rpc/metrics.h#L214)):

```cpp
std::map<std::string, std::shared_ptr<Metric>> metrics_;
```

**用途**：指标注册表，key是指标的唯一标识

**key的生成** ([metrics.cpp:454-461](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/metrics.cpp#L454-L461)):

```cpp
454: std::string MetricsCollector::generateMetricKey(
455:     const std::string& name,
456:     const std::map<std::string, std::string>& labels) const {
457:     std::string key = name;
         // [基础] 从name开始

458:     for (const auto& pair : labels) {
459:         key += "|" + pair.first + "=" + pair.second;
             // [追加] |key=value格式
460:     }
461:     return key;
}
```

**Key示例**：

```cpp
// 无标签
generateMetricKey("rpc_requests_total", {})
→ "rpc_requests_total"

// 有标签
generateMetricKey("rpc_requests_total",
    {{"service", "UserService"}, {"method", "Login"}})
→ "rpc_requests_total|method=Login|service=UserService"
```

**为什么用这种key格式？**

- 唯一性：包含name和所有标签
- 简单：字符串拼接
- 缺点：假设标签值不含"|"字符（未转义）

**类型选择**：

- value用`shared_ptr<Metric>`：多处共享同一指标
- map而非unordered_map：有序，导出时稳定

---

**变量2: metrics*mutex***

**为什么是mutable？**

- 允许在const方法（exportPrometheus, exportJson）中加锁
- const方法需要遍历metrics\_，也需要保护

---

### 3.2.3 公共方法详解

##### 方法1: getInstance()

**函数签名** ([metrics.h:170](file:///Users/panyihang/Downloads/Projects/-agent-communication/include/agent_rpc/metrics.h#L170)):

```cpp
static MetricsCollector& getInstance();
```

**实现** ([metrics.cpp:299-302](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/metrics.cpp#L299-L302)):

```cpp
299: MetricsCollector& MetricsCollector::getInstance() {
300:     static MetricsCollector instance;
         // [Meyers Singleton] 线程安全的单例

301:     return instance;
302: }
```

**单例模式**：与Logger相同，Meyers Singleton。

---

##### 方法2: createCounter()

**功能**：创建或返回已存在的Counter指标

**实现逐行分析** ([metrics.cpp:304-319](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/metrics.cpp#L304-L319)):

```cpp
304: std::shared_ptr<CounterMetric> MetricsCollector::createCounter(
305:     const std::string& name,
306:     const std::string& description,
307:     const std::map<std::string, std::string>& labels) {

     // ==== [步骤1] 加锁 ====

308:     std::lock_guard<std::mutex> lock(metrics_mutex_);
         // [保护] metrics_的查找和插入

     // ==== [步骤2] 生成key并查找 ====

309:     std::string key = generateMetricKey(name, labels);
310:     auto it = metrics_.find(key);

     // ==== [步骤3] 如果已存在，返回 ====

311:     if (it != metrics_.end()) {
312:         return std::static_pointer_cast<CounterMetric>(it->second);
             // [类型转换] Metric* → CounterMetric*
             // [假设] 调用者保证同一key不会创建不同类型
             // [风险] 如果先createCounter后createGauge，会crash
313:     }

     // ==== [步骤4] 创建新指标 ====

315:     auto metric = std::make_shared<CounterMetric>(name, description, labels);
         // [创建] CounterMetric实例

316:     metrics_[key] = metric;
         // [注册] 添加到注册表

318:     return metric;
319: }
```

**防重复机制**：

- 如果同名同标签的指标已存在，直接返回
- 避免创建重复指标

**类型安全问题**：

```cpp
// 潜在bug
auto counter = collector.createCounter("test", "", {});
auto gauge = collector.createGauge("test", "", {});
// 第二次会返回counter（类型错误！）
// static_pointer_cast不检查类型
```

**改进建议**：

```cpp
if (it != metrics_.end()) {
    auto counter = std::dynamic_pointer_cast<CounterMetric>(it->second);
    if (!counter) {
        throw std::runtime_error("Metric exists but with different type");
    }
    return counter;
}
```

---

##### 方法3-5: createGauge(), createHistogram(), createSummary()

**实现模式**：与createCounter()完全相同

**代码位置**：

- createGauge: [metrics.cpp:321-336](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/metrics.cpp#L321-L336)
- createHistogram: [metrics.cpp:338-354](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/metrics.cpp#L338-L354)
- createSummary: [metrics.cpp:356-372](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/metrics.cpp#L356-L372)

---

##### 方法6: getMetric()

**功能**：根据名称查找指标（忽略标签）

**实现** ([metrics.cpp:374-384](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/metrics.cpp#L374-L384)):

```cpp
374: std::shared_ptr<Metric> MetricsCollector::getMetric(const std::string& name) {
375:     std::lock_guard<std::mutex> lock(metrics_mutex_);

377:     for (const auto& pair : metrics_) {
378:         if (pair.second->getName() == name) {
379:             return pair.second;
                 // [返回] 第一个匹配的
380:         }
381:     }

383:     return nullptr;
         // [未找到] 返回空指针
384: }
```

**问题**：

- 如果同名指标有多个（不同标签），只返回第一个
- 更好的设计：返回vector或要求提供完整labels

---

##### 方法7: getAllMetrics()

**实现** ([metrics.cpp:386-395](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/metrics.cpp#L386-L395)):

```cpp
386: std::vector<std::shared_ptr<Metric>> MetricsCollector::getAllMetrics() {
387:     std::lock_guard<std::mutex> lock(metrics_mutex_);

389:     std::vector<std::shared_ptr<Metric>> result;
390:     for (const auto& pair : metrics_) {
391:         result.push_back(pair.second);
392:     }

394:     return result;
395: }
```

**拷贝语义**：

- 返回vector副本（包含shared_ptr）
- shared_ptr拷贝不会拷贝指标对象本身

---

##### 方法8: removeMetric()

**实现** ([metrics.cpp:397-408](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/metrics.cpp#L397-L408)):

```cpp
397: void MetricsCollector::removeMetric(const std::string& name) {
398:     std::lock_guard<std::mutex> lock(metrics_mutex_);

400:     auto it = metrics_.begin();
401:     while (it != metrics_.end()) {
402:         if (it->second->getName() == name) {
403:             it = metrics_.erase(it);
                 // [删除] erase返回下一个迭代器
404:         } else {
405:             ++it;
406:         }
407:     }
408: }
```

**删除所有同名指标**：

- 会删除所有名称匹配的指标（不论标签）

---

##### 方法9: exportPrometheus()

**功能**：导出所有指标为Prometheus格式

**实现** ([metrics.cpp:410-419](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/metrics.cpp#L410-L419)):

```cpp
410: std::string MetricsCollector::exportPrometheus() const {
411:     std::lock_guard<std::mutex> lock(metrics_mutex_);

413:     std::stringstream ss;
414:     for (const auto& pair : metrics_) {
415:         ss << pair.second->toString() << std::endl;
             // [调用] 每个指标的toString()
             // [拼接] 所有指标的输出
416:     }

418:     return ss.str();
419: }
```

**输出示例**：

```prometheus
# HELP rpc_requests_total Total number of RPC requests
# TYPE rpc_requests_total counter
rpc_requests_total 12345

# HELP active_connections Number of active connections
# TYPE active_connections gauge
active_connections 42

# HELP rpc_duration_ms RPC request duration
# TYPE rpc_duration_ms histogram
rpc_duration_ms_bucket{le="0.01"} 100
...
```

---

##### 方法10: exportJson()

**实现** ([metrics.cpp:421-452](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/metrics.cpp#L421-L452)):

```cpp
421: std::string MetricsCollector::exportJson() const {
422:     std::lock_guard<std::mutex> lock(metrics_mutex_);

424:     std::stringstream ss;
425:     ss << "{" << std::endl;
426:     ss << "  \"metrics\": [" << std::endl;

428:     bool first = true;
429:     for (const auto& pair : metrics_) {
430:         if (!first) ss << "," << std::endl;

431:         ss << "    {" << std::endl;
432:         ss << "      \"name\": \"" << pair.second->getName() << "\"," << std::endl;
433:         ss << "      \"type\": \"" << static_cast<int>(pair.second->getType()) << "\"," << std::endl;
434:         ss << "      \"description\": \"" << pair.second->getDescription() << "\"," << std::endl;
435:         ss << "      \"labels\": {";

437:         bool label_first = true;
438:         for (const auto& label_pair : pair.second->getLabels()) {
439:             if (!label_first) ss << ",";
440:             ss << "\"" << label_pair.first << "\": \"" << label_pair.second << "\"";
441:             label_first = false;
442:         }
443:         ss << "}" << std::endl;
444:         ss << "    }";
445:         first = false;
446:     }

448:     ss << std::endl << "  ]" << std::endl;
449:     ss << "}" << std::endl;

451:     return ss.str();
452: }
```

**输出示例**：

```json
{
  "metrics": [
    {
      "name": "rpc_requests_total",
      "type": "0",
      "description": "Total number of RPC requests",
      "labels": {}
    },
    {
      "name": "active_connections",
      "type": "1",
      "description": "Number of active connections",
      "labels": { "service": "UserService" }
    }
  ]
}
```

**注意**：

- type用数字表示（0=COUNTER, 1=GAUGE, ...）
- 未包含指标的值（只有元数据）
- 实际应用中可能需要包含value

---

## 📦 Metrics 类

### 3.2.1 类的职责和定位

**职责**：提供面向RPC场景的高层API，管理预定义的指标

**MetricsCollector vs Metrics**：

| 类               | 职责                 | 使用者     |
| ---------------- | -------------------- | ---------- |
| MetricsCollector | 通用指标管理（低层） | 框架开发者 |
| Metrics          | RPC专用API（高层）   | 应用开发者 |

**Metrics的优势**：

- 预定义RPC相关指标（请求数、延迟等）
- 简化API：`recordRpcRequest()`而非手动操作指标
- 业务友好：不需要了解指标细节

---

### 3.2.2 成员变量详解

**成员变量清单** ([metrics.h:263-269](file:///Users/panyihang/Downloads/Projects/-agent-communication/include/agent_rpc/metrics.h#L263-L269)):

| 变量名                    | 类型                        | 作用          |
| ------------------------- | --------------------------- | ------------- |
| rpc*request_counter*      | shared_ptr<CounterMetric>   | RPC请求计数器 |
| rpc*duration_histogram*   | shared_ptr<HistogramMetric> | RPC延迟直方图 |
| rpc*error_counter*        | shared_ptr<CounterMetric>   | RPC错误计数器 |
| active*connections_gauge* | shared_ptr<GaugeMetric>     | 活跃连接数    |
| message*counter*          | shared_ptr<CounterMetric>   | 消息计数器    |
| memory*usage_gauge*       | shared_ptr<GaugeMetric>     | 内存使用量    |
| cpu*usage_gauge*          | shared_ptr<GaugeMetric>     | CPU使用率     |

**所有指标都是shared_ptr**：

- 指向MetricsCollector中注册的指标
- 多处共享同一实例

---

### 3.2.3 公共方法详解

##### 方法1: getInstance()

**实现** ([metrics.cpp:464-467](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/metrics.cpp#L464-L467)):

单例模式，与MetricsCollector相同。

---

##### 方法2: initialize()

**功能**：初始化所有预定义指标

**实现** ([metrics.cpp:469-472](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/metrics.cpp#L469-L472)):

```cpp
469: void Metrics::initialize() {
470:     initializeDefaultMetrics();
         // [调用] 创建所有预定义指标

471:     LOG_INFO("Metrics system initialized");
         // [日志] 唯一一处依赖Logger
472: }
```

---

##### 方法3: initializeDefaultMetrics() (私有)

**实现分析** ([metrics.cpp:592-615](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/metrics.cpp#L592-L615)):

```cpp
592: void Metrics::initializeDefaultMetrics() {
     // ==== [指标1] RPC请求计数器 ====

594:     rpc_request_counter_ = MetricsCollector::getInstance().createCounter(
595:         "rpc_requests_total", "Total number of RPC requests");

     // ==== [指标2] RPC延迟直方图 ====

597:     rpc_duration_histogram_ = MetricsCollector::getInstance().createHistogram(
598:         "rpc_duration_ms", "RPC request duration in milliseconds",
599:         {0.1, 0.5, 1.0, 2.5, 5.0, 10.0, 25.0, 50.0, 100.0, 250.0, 500.0, 1000.0, 2500.0, 5000.0, 10000.0});
         // [桶] 0.1ms - 10000ms，覆盖大部分RPC场景

     // ==== [指标3-7] 其他指标 ====

601:     rpc_error_counter_ = MetricsCollector::getInstance().createCounter(...);
604:     active_connections_gauge_ = MetricsCollector::getInstance().createGauge(...);
607:     message_counter_ = MetricsCollector::getInstance().createCounter(...);
610:     memory_usage_gauge_ = MetricsCollector::getInstance().createGauge(...);
613:     cpu_usage_gauge_ = MetricsCollector::getInstance().createGauge(...);
615: }
```

**一次性创建所有指标**：

- 避免运行时创建的开销
- 确保指标名称统一

---

##### 方法4: recordRpcRequest()

**功能**：记录一次RPC请求

**实现** ([metrics.cpp:474-489](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/metrics.cpp#L474-L489)):

```cpp
474: void Metrics::recordRpcRequest(const std::string& service,
475:                                const std::string& method,
476:                                double duration_ms) {
     // ==== [指标1] 请求计数+1 ====

477:     if (!rpc_request_counter_) {
478:         rpc_request_counter_ = MetricsCollector::getInstance().createCounter(
479:             "rpc_requests_total", "Total number of RPC requests");
             // [懒初始化] 如果未初始化，创建
480:     }
481:     rpc_request_counter_->increment();

     // ==== [指标2] 记录延迟 ====

482:     if (!rpc_duration_histogram_) {
483:         rpc_duration_histogram_ = MetricsCollector::getInstance().createHistogram(
484:             "rpc_duration_ms", "RPC request duration in milliseconds",
485:             {0.1, 0.5, 1.0, 2.5, 5.0, 10.0, 25.0, 50.0, 100.0, 250.0, 500.0, 1000.0, 2500.0, 5000.0, 10000.0});
486:     }
488:     rpc_duration_histogram_->observe(duration_ms);
         // [观察] 记录延迟到直方图
489: }
```

**使用示例**：

```cpp
auto start = std::chrono::steady_clock::now();
handleRequest(req);
auto duration = std::chrono::duration_cast<std::chrono::milliseconds>(
    std::chrono::steady_clock::now() - start).count();
Metrics::getInstance().recordRpcRequest("UserService", "Login", duration);
```

**问题**：

- 参数service和method未使用（应该作为标签）
- 改进：使用带标签的指标
  ```cpp
  auto counter = collector.createCounter("rpc_requests_total", "",
      {{"service", service}, {"method", method}});
  counter->increment();
  ```

---

##### 方法5-10: 其他record方法

**模式相同**：

- 检查指标是否初始化
- 调用指标的方法（increment, observe, set等）

**方法列表**：

- recordRpcResponse: [metrics.cpp:491-493](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/metrics.cpp#L491-L493) (空实现)
- recordRpcError: [metrics.cpp:495-502](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/metrics.cpp#L495-L502)
- recordConnection: [metrics.cpp:504-512](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/metrics.cpp#L504-L512)
- recordDisconnection: [metrics.cpp:514-518](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/metrics.cpp#L514-L518)
- recordMessageSent/Received: [metrics.cpp:520-536](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/metrics.cpp#L520-L536)
- recordMemoryUsage: [metrics.cpp:538-545](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/metrics.cpp#L538-L545)
- recordCpuUsage: [metrics.cpp:547-554](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/metrics.cpp#L547-L554)

---

##### 方法11-12: exportPrometheus(), exportJson()

**实现** ([metrics.cpp:584-590](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/metrics.cpp#L584-L590)):

```cpp
584: std::string Metrics::exportPrometheus() const {
585:     return MetricsCollector::getInstance().exportPrometheus();
         // [委托] 直接调用MetricsCollector
586: }

588: std::string Metrics::exportJson() const {
589:     return MetricsCollector::getInstance().exportJson();
590: }
```

**为什么提供这两个方法？**

- 便利性：使用Metrics的用户不需要知道MetricsCollector
- 封装：隐藏底层实现

---

## MetricsCollector vs Metrics 对比

| 维度     | MetricsCollector         | Metrics          |
| -------- | ------------------------ | ---------------- |
| 定位     | 通用指标管理器           | RPC专用门面      |
| 使用者   | 框架开发者               | 应用开发者       |
| API      | create/get/remove/export | record\*/export  |
| 指标类型 | 所有类型                 | RPC相关          |
| 单例     | ✅                       | ✅               |
| 依赖     | 无                       | MetricsCollector |

**使用选择**：

- 应用层：优先使用Metrics（更简单）
- 框架层：使用MetricsCollector（更灵活）

---

## 下一部分

继续阅读：[Part 5: 使用示例、设计模式与总结](./02_Metrics_Part5_Usage_Summary.md)

本部分详细分析了MetricsCollector和Metrics两个管理类。下一部分是最后一部分，将展示使用示例、设计模式分析和模块总结。
