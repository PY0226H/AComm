# Metrics 监控系统详解 Part 2: Metric接口与Counter/Gauge类

> 本文档详细讲解Metric接口、CounterMetric类和GaugeMetric类

---

## 第3部分：详细类设计 - Metric接口与基础指标类

### 类关系图

```mermaid
classDiagram
    class Metric {
        <<interface>>
        +getType()* MetricType
        +getName()* string
        +getDescription()* string
        +getLabels()* map
        +toString()* string
    }

    class CounterMetric {
        -string name_
        -string description_
        -map labels_
        -atomic~double~ value_
        +increment(value) void
        +set(value) void
        +get() double
        +reset() void
        +toString() string
    }

    class GaugeMetric {
        -string name_
        -string description_
        -map labels_
        -atomic~double~ value_
        +set(value) void
        +increment(value) void
        +decrement(value) void
        +get() double
        +reset() void
        +toString() string
    }

    Metric <|-- CounterMetric
    Metric <|-- GaugeMetric
```

---

## 📦 Metric 接口类

### 3.2.1 类的职责和定位

**职责**：定义所有指标类的通用接口

**为什么需要这个接口？**

- 多态：MetricsCollector可以统一管理不同类型的指标
- 扩展性：可以轻松添加新的指标类型
- 类型安全：通过虚函数确保所有指标实现必要方法

**设计模式**：接口模式（纯虚基类）

---

### 3.2.2 接口定义

**声明位置** ([metrics.h:38-46](file:///Users/panyihang/Downloads/Projects/-agent-communication/include/agent_rpc/metrics.h#L38-L46)):

```cpp
38: class Metric {
39: public:
40:     virtual ~Metric() = default;
        // [虚析构] 接口类必须有虚析构函数

41:     virtual MetricType getType() const = 0;
        // [纯虚] 返回指标类型

42:     virtual std::string getName() const = 0;
        // [纯虚] 返回指标名称

43:     virtual std::string getDescription() const = 0;
        // [纯虚] 返回指标描述

44:     virtual std::map<std::string, std::string> getLabels() const = 0;
        // [纯虚] 返回标签

45:     virtual std::string toString() const = 0;
        // [纯虚] 导出为Prometheus格式
46: };
```

**为什么没有value相关的接口？**

- 不同指标类型的值操作不同（Counter只增，Gauge可增减）
- 避免强制所有子类实现不适用的方法

---

## 📦 CounterMetric 类

### 3.2.1 类的职责和定位

**职责**：实现单调递增的计数器指标

**为什么需要Counter？**

- 统计累计事件：请求总数、错误总数、消息总数
- 单调性：只增不减，适合计算速率（rate）

**使用场景**：

- RPC请求总数
- 错误总数
- 发送/接收的消息数

---

### 3.2.2 成员变量详解

**成员变量清单** ([metrics.h:68-71](file:///Users/panyihang/Downloads/Projects/-agent-communication/include/agent_rpc/metrics.h#L68-L71)):

| 变量名        | 类型               | 作用     |
| ------------- | ------------------ | -------- |
| name\_        | std::string        | 指标名称 |
| description\_ | std::string        | 指标描述 |
| labels\_      | map<string,string> | 标签     |
| value\_       | atomic<double>     | 当前值   |

---

**变量1: name\_**

**声明** ([metrics.h:68](file:///Users/panyihang/Downloads/Projects/-agent-communication/include/agent_rpc/metrics.h#L68)):

```cpp
std::string name_;
```

**用途**：指标的唯一标识符，如`"rpc_requests_total"`

**约定**：

- Prometheus命名规范：小写+下划线
- 后缀`_total`表示计数器

**初始化** ([metrics.cpp:14](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/metrics.cpp#L14)):

```cpp
14: : name_(name)
```

---

**变量2: description\_**

**用途**：人类可读的描述，如`"Total number of RPC requests"`

**在Prometheus输出中的作用**：

```prometheus
# HELP rpc_requests_total Total number of RPC requests
```

---

**变量3: labels\_**

**用途**：多维度标签，如`{service="UserService", method="Login"}`

**为什么用map？**

- 键值对存储，天然符合标签语义
- 有序（std::map），输出稳定

---

**变量4: value\_**

**声明** ([metrics.h:71](file:///Users/panyihang/Downloads/Projects/-agent-communication/include/agent_rpc/metrics.h#L71)):

```cpp
std::atomic<double> value_{0.0};
```

**类型选择**：

- **为什么用atomic<double>？**
  - 无锁更新，高性能
  - 线程安全
  - 支持浮点数（某些场景需要，如加权计数）

**初始化**：

- 原地初始化为0.0
- `{0.0}`语法：C++11列表初始化

**线程安全**：

- ✅ 完全线程安全
- atomic保证读写的原子性

**内存占用**：

- sizeof(std::atomic<double>) = 8 bytes（x86-64）

---

### 3.2.3 构造函数详解

**函数签名** ([metrics.h:51-53](file:///Users/panyihang/Downloads/Projects/-agent-communication/include/agent_rpc/metrics.h#L51-L53)):

```cpp
CounterMetric(const std::string& name,
              const std::string& description = "",
              const std::map<std::string, std::string>& labels = {});
```

**实现分析** ([metrics.cpp:11-17](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/metrics.cpp#L11-L17)):

```cpp
11: CounterMetric::CounterMetric(const std::string& name,
12:                              const std::string& description,
13:                              const std::map<std::string, std::string>& labels)
14:     : name_(name)
          // [初始化] 指标名称

15:     , description_(description)
          // [初始化] 描述

16:     , labels_(labels) {
          // [初始化] 标签
          // [value_] 自动初始化为0.0（声明时已指定）
17: }
```

**设计要点**：

- 默认参数：description和labels可选
- value\_无需显式初始化（已在声明时初始化）

---

### 3.2.4 公共方法详解

##### 方法1: increment()

**函数签名** ([metrics.h:62](file:///Users/panyihang/Downloads/Projects/-agent-communication/include/agent_rpc/metrics.h#L62)):

```cpp
void increment(double value = 1.0);
```

**功能**：增加计数器的值

**实现分析** ([metrics.cpp:40-42](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/metrics.cpp#L40-L42)):

```cpp
40: void CounterMetric::increment(double value) {
41:     value_.fetch_add(value);
        // [原子操作] fetch_add是atomic的方法
        // [语义] 原子地执行：old_value = value_; value_ += value; return old_value;
        // [线程安全] 多线程可同时调用，不会丢失更新
        // [性能] 无锁，比mutex快得多
42: }
```

**fetch_add详解**：

```cpp
// fetch_add的伪代码
double fetch_add(double val) {
    // 原子地执行以下操作
    double old = this->value_;
    this->value_ += val;
    return old;  // 返回旧值（虽然这里未使用）
}
```

**为什么不用mutex？**

```cpp
// 如果用mutex（性能差）
void increment(double value) {
    std::lock_guard<std::mutex> lock(mutex_);
    value_ += value;
}
```

- fetch_add是CPU级别的原子指令，极快
- mutex需要系统调用，慢得多

**复杂度**：O(1)

---

##### 方法2: set()

**实现** ([metrics.cpp:44-46](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/metrics.cpp#L44-L46)):

```cpp
44: void CounterMetric::set(double value) {
45:     value_.store(value);
        // [原子写入] 设置为指定值
        // [注意] Counter应该只递增，set()打破了这个约定
        // [用途] 重新初始化或从持久化恢复
46: }
```

**设计争议**：

- Counter理论上只应increment
- 提供set()是为了灵活性（如恢复状态）
- 使用者需自行保证单调性

---

##### 方法3: get()

**声明** ([metrics.h:64](file:///Users/panyihang/Downloads/Projects/-agent-communication/include/agent_rpc/metrics.h#L64)):

```cpp
double get() const { return value_.load(); }
```

**inline实现**：

- load()：原子读取
- const方法：不修改状态

---

##### 方法4: reset()

**实现** ([metrics.cpp:48-50](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/metrics.cpp#L48-L50)):

```cpp
48: void CounterMetric::reset() {
49:     value_.store(0.0);
        // [重置] 归零
        // [用途] 测试、重新开始统计
50: }
```

---

##### 方法5: toString()

**功能**：导出为Prometheus格式

**实现分析** ([metrics.cpp:19-38](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/metrics.cpp#L19-L38)):

```cpp
19: std::string CounterMetric::toString() const {
20:     std::stringstream ss;

    // ==== [步骤1] 输出HELP（描述） ====

21:     ss << "# HELP " << name_ << " " << description_ << std::endl;
        // [格式] # HELP metric_name description
        // [示例] # HELP rpc_requests_total Total number of RPC requests

    // ==== [步骤2] 输出TYPE ====

22:     ss << "# TYPE " << name_ << " counter" << std::endl;
        // [格式] # TYPE metric_name counter
        // [作用] 告诉Prometheus这是counter类型

    // ==== [步骤3] 输出指标名称 ====

24:     ss << name_;
        // [输出] 指标名称

    // ==== [步骤4] 输出标签（如果有） ====

25:     if (!labels_.empty()) {
26:         ss << "{";
            // [开始] 标签块

27:         bool first = true;
28:         for (const auto& pair : labels_) {
29:             if (!first) ss << ",";
                // [分隔] 第二个标签开始加逗号

30:             ss << pair.first << "=\"" << pair.second << "\"";
                // [格式] key="value"
                // [示例] service="UserService"

31:             first = false;
32:         }
33:         ss << "}";
            // [结束] 标签块
34:     }

    // ==== [步骤5] 输出值 ====

35:     ss << " " << value_.load() << std::endl;
        // [格式] 空格 + 数值 + 换行
        // [原子读取] load()确保读到一致的值

37:     return ss.str();
38: }
```

**输出示例**：

无标签：

```prometheus
# HELP rpc_requests_total Total number of RPC requests
# TYPE rpc_requests_total counter
rpc_requests_total 12345
```

有标签：

```prometheus
# HELP rpc_requests_total Total number of RPC requests
# TYPE rpc_requests_total counter
rpc_requests_total{service="UserService",method="Login"} 5000
```

---

## 📦 GaugeMetric 类

### 3.2.1 类的职责和定位

**职责**：实现可增可减的仪表盘指标

**Counter vs Gauge**：

| 维度           | Counter  | Gauge      |
| -------------- | -------- | ---------- |
| 操作           | 只能增加 | 可增可减   |
| 语义           | 累计值   | 当前值     |
| 示例           | 请求总数 | 当前连接数 |
| Prometheus查询 | rate()   | 直接取值   |

---

### 3.2.2 成员变量详解

**成员变量清单** ([metrics.h:95-98](file:///Users/panyihang/Downloads/Projects/-agent-communication/include/agent_rpc/metrics.h#L95-L98)):

与CounterMetric完全相同：

- name*, description*, labels*, value*

**为什么重复定义？**

- 类独立性：每个类自包含
- 未使用继承共享数据：避免复杂的继承层次

---

### 3.2.3 构造函数

**实现** ([metrics.cpp:53-59](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/metrics.cpp#L53-L59)):

完全类似CounterMetric，不再赘述。

---

### 3.2.4 公共方法详解

##### 方法1: set()

**实现** ([metrics.cpp:82-84](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/metrics.cpp#L82-L84)):

```cpp
82: void GaugeMetric::set(double value) {
83:     value_.store(value);
        // [设置] 直接设置为指定值
        // [用途] 更新当前状态，如内存使用量
84: }
```

**使用场景**：

```cpp
// 定期更新内存使用量
gauge->set(getCurrentMemoryUsage());
```

---

##### 方法2: increment()

**实现** ([metrics.cpp:86-88](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/metrics.cpp#L86-L88)):

```cpp
86: void GaugeMetric::increment(double value) {
87:     value_.fetch_add(value);
        // [增加] 与Counter的increment相同
88: }
```

**用途**：

```cpp
// 新连接建立
gauge->increment();  // +1
```

---

##### 方法3: decrement()

**实现** ([metrics.cpp:90-92](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/metrics.cpp#L90-L92)):

```cpp
90: void GaugeMetric::decrement(double value) {
91:     value_.fetch_sub(value);
        // [减少] 原子减法
        // [实现] fetch_sub等价于fetch_add(-value)
92: }
```

**使用场景**：

```cpp
// 连接断开
gauge->decrement();  // -1
```

**Counter vs Gauge对比**：

```cpp
// Counter：只有increment
counter->increment();

// Gauge：有increment和decrement
gauge->increment();
gauge->decrement();
gauge->set(value);
```

---

##### 方法4-5: get(), reset()

与CounterMetric相同。

---

##### 方法6: toString()

**实现** ([metrics.cpp:61-80](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/metrics.cpp#L61-L80)):

与CounterMetric几乎相同，唯一区别：

```cpp
64: ss << "# TYPE " << name_ << " gauge" << std::endl;
    // [类型] "gauge"而非"counter"
```

**输出示例**：

```prometheus
# HELP active_connections Number of active connections
# TYPE active_connections gauge
active_connections 42
```

---

## Counter vs Gauge 总结

### 操作对比

| 方法        | Counter | Gauge | 说明              |
| ----------- | ------- | ----- | ----------------- |
| increment() | ✅      | ✅    | 增加值            |
| decrement() | ❌      | ✅    | Gauge独有         |
| set()       | ⚠️      | ✅    | Counter有但不推荐 |
| get()       | ✅      | ✅    | 读取当前值        |
| reset()     | ✅      | ✅    | 重置为0           |

### 使用决策

**什么时候用Counter？**

- 统计累计事件
- 需要计算速率（rate, irate）
- 永远不会减少（如请求总数）

**什么时候用Gauge？**

- 表示当前状态
- 值会上下波动（如连接数、队列长度）
- 需要直接查看当前值

---

## 下一部分

继续阅读：[Part 3: Histogram与Summary类详解](./02_Metrics_Part3_Histogram_Summary.md)

本部分详细分析了Metric接口、CounterMetric和GaugeMetric类的所有成员变量和方法。下一部分将讲解更复杂的Histogram和Summary指标类。
