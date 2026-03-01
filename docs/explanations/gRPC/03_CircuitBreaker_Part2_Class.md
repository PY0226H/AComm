# CircuitBreaker 熔断器详解 Part 2: CircuitBreaker类详解

> 本文档详细讲解CircuitBreaker类的所有成员变量和方法实现

---

## 第3部分：详细类设计 - CircuitBreaker类

### 类关系图

```mermaid
classDiagram
    class CircuitBreaker {
        -CircuitBreakerConfig config_
        -atomic~CircuitState~ state_
        -mutex stats_mutex_
        -CircuitBreakerStats stats_
        -time_point last_state_change_

        +execute(Func) auto
        +recordSuccess() void
        +recordFailure() void
        +isRequestAllowed() bool
        +getState() CircuitState
        +reset() void

        -transitionToOpen() void
        -transitionToHalfOpen() void
        -transitionToClosed() void
        -updateFailureRate() void
        -shouldAttemptReset() bool
    }

    class CircuitBreakerManager {
        <<singleton>>
        -map circuit_breakers_
        -mutex circuit_breakers_mutex_

        +getInstance() CircuitBreakerManager&
        +getCircuitBreaker(name) shared_ptr
        +removeCircuitBreaker(name) void
        +getAllStates() map
        +resetAll() void
    }

    CircuitBreakerManager --> CircuitBreaker : manages
```

---

## 📦 CircuitBreaker 类

### 3.2.1 类的职责和定位

**职责**：实现单个服务的熔断逻辑，管理状态转换和统计

**为什么需要这个类？**

- 封装熔断逻辑：三态机的实现
- 统计管理：记录成功/失败/拒绝
- 模板方法：`execute()`包装任意函数调用

---

### 3.2.2 成员变量详解

**成员变量清单** ([circuit_breaker.h:78-83](file:///Users/panyihang/Downloads/Projects/-agent-communication/include/agent_rpc/circuit_breaker.h#L78-L83)):

| 变量名             | 类型                 | 作用             |
| ------------------ | -------------------- | ---------------- |
| config\_           | CircuitBreakerConfig | 配置参数         |
| state\_            | atomic<CircuitState> | 当前状态         |
| stats*mutex*       | mutable mutex        | 保护stats\_      |
| stats\_            | CircuitBreakerStats  | 统计信息         |
| last*state_change* | time_point           | 最后状态变更时间 |

---

**变量1: config\_**

**声明** ([circuit_breaker.h:78](file:///Users/panyihang/Downloads/Projects/-agent-communication/include/agent_rpc/circuit_breaker.h#L78)):

```cpp
CircuitBreakerConfig config_;
```

**用途**：存储熔断器的配置参数

**初始化** ([circuit_breaker.cpp:10](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/circuit_breaker.cpp#L10)):

```cpp
10: : config_(config)
```

**可变性**：可通过`updateConfig()`修改

---

**变量2: state\_**

**声明** ([circuit_breaker.h:79](file:///Users/panyihang/Downloads/Projects/-agent-communication/include/agent_rpc/circuit_breaker.h#L79)):

```cpp
std::atomic<CircuitState> state_{CircuitState::CLOSED};
```

**类型选择**：

- **为什么用atomic？**
  - 无锁读取状态（getState()）
  - 多线程安全
  - 高性能

**初始值**：CLOSED（正常状态）

**线程安全**：

- 读取：`getState()` 无需锁
- 修改：在`transitionToXxx()`中，持有`stats_mutex_`时修改

---

**变量3: stats*mutex***

**声明** ([circuit_breaker.h:80](file:///Users/panyihang/Downloads/Projects/-agent-communication/include/agent_rpc/circuit_breaker.h#L80)):

```cpp
mutable std::mutex stats_mutex_;
```

**用途**：保护`stats_`和`last_state_change_`

**为什么是mutable？**

- 允许在const方法（`getStats()`）中加锁

**保护范围**：

- `stats_`的所有字段
- `last_state_change_`
- `state_`的修改（虽然atomic，但在修改stats时一起保护）

---

**变量4: stats\_**

**声明** ([circuit_breaker.h:81](file:///Users/panyihang/Downloads/Projects/-agent-communication/include/agent_rpc/circuit_breaker.h#L81)):

```cpp
CircuitBreakerStats stats_;
```

**用途**：存储统计信息

**更新时机**：

- `recordSuccess()`: 更新成功计数
- `recordFailure()`: 更新失败计数
- `execute()`: 更新拒绝计数（熔断时）

---

**变量5: last*state_change***

**声明** ([circuit_breaker.h:82](file:///Users/panyihang/Downloads/Projects/-agent-communication/include/agent_rpc/circuit_breaker.h#L82)):

```cpp
std::chrono::steady_clock::time_point last_state_change_;
```

**用途**：记录最后一次状态变更的时间

**用途场景**：

- 计算OPEN状态持续时间
- 判断是否应该转换到HALF_OPEN

**初始化** ([circuit_breaker.cpp:12](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/circuit_breaker.cpp#L12)):

```cpp
12: , last_state_change_(std::chrono::steady_clock::now()) {
```

---

### 3.2.3 构造函数详解

**实现分析** ([circuit_breaker.cpp:9-13](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/circuit_breaker.cpp#L9-L13)):

```cpp
9:  CircuitBreaker::CircuitBreaker(const CircuitBreakerConfig& config)
10:     : config_(config)
          // [初始化] 配置

11:     , state_(CircuitState::CLOSED)
          // [初始状态] CLOSED（正常）

12:     , last_state_change_(std::chrono::steady_clock::now()) {
          // [时间戳] 当前时间
13: }
```

**默认参数**：

```cpp
explicit CircuitBreaker(const CircuitBreakerConfig& config = CircuitBreakerConfig{});
```

- 可使用默认配置创建

---

### 3.2.4 公共方法详解

##### 方法1: execute<Func>() - 核心模板方法

**函数签名** ([circuit_breaker.h:44-45](file:///Users/panyihang/Downloads/Projects/-agent-communication/include/agent_rpc/circuit_breaker.h#L44-L45)):

```cpp
template<typename Func>
auto execute(Func&& func) -> decltype(func());
```

**功能**：包装函数调用，自动处理熔断逻辑

**实现逐行分析** ([circuit_breaker.h:87-104](file:///Users/panyihang/Downloads/Projects/-agent-communication/include/agent_rpc/circuit_breaker.h#L87-L104)):

```cpp
87: auto CircuitBreaker::execute(Func&& func) -> decltype(func()) {
    // [模板] 接受任意可调用对象
    // [返回类型] 与func()的返回类型相同
    // [完美转发] std::forward保留值类别

    // ==== [步骤1] 检查是否允许请求 ====

88:     if (!isRequestAllowed()) {
            // [判断] 当前状态是否允许请求

89:         {
90:             std::lock_guard<std::mutex> lock(stats_mutex_);
91:             stats_.rejected_requests++;
                // [统计] 拒绝计数+1
92:         }

93:         throw std::runtime_error("Circuit breaker is open");
            // [快速失败] 抛异常，不执行func
            // [用户处理] 调用者捕获,执行降级逻辑
94:     }

    // ==== [步骤2] 执行目标函数 ====

96:     try {
97:         auto result = func();
             // [调用] 执行实际业务逻辑
             // [可能异常] func()内部可能抛异常

98:         recordSuccess();
             // [成功] 记录成功，可能触发状态转换

99:         return result;
             // [返回] 返回func()的结果

100:     } catch (...) {
             // [捕获] 任何异常

101:         recordFailure();
             // [失败] 记录失败，可能触发熔断

102:         throw;
             // [重新抛出] 让调用者处理
103:     }
104: }
```

**模板推导示例**：

```cpp
// 示例1: 返回int
int result = cb->execute([]() { return 42; });
// decltype(func()) = int

// 示例2: 返回void
cb->execute([]() { std::cout << "Hello"; });
// decltype(func()) = void

// 示例3: lambda捕获
std::string msg = "test";
auto res = cb->execute([&msg]() {
    return callService(msg);
});
```

**设计亮点**：

1. **模板方法模式**：将熔断逻辑包装在通用模板中
2. **RAII异常安全**：无论成功失败都会记录统计
3. **完美转发**：支持lambda、函数指针、函数对象

---

##### 方法2: recordSuccess()

**实现逐行分析** ([circuit_breaker.cpp:35-49](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/circuit_breaker.cpp#L35-L49)):

```cpp
35: void CircuitBreaker::recordSuccess() {
36:     std::lock_guard<std::mutex> lock(stats_mutex_);
        // [加锁] 保护stats_的修改

    // ==== [步骤1] 更新统计 ====

38:     stats_.total_requests++;
39:     stats_.successful_requests++;
40:     stats_.last_success_time = std::chrono::steady_clock::now();

    // ==== [步骤2] 重新计算失败率 ====

42:     updateFailureRate();
        // [更新] 可能触发OPEN（如果失败率仍高）

    // ==== [步骤3] 检查HALF_OPEN恢复条件 ====

45:     if (state_ == CircuitState::HALF_OPEN &&
46:         stats_.successful_requests >= config_.success_threshold) {
            // [判断] 半开状态 且 成功次数>=阈值（如3）

47:         transitionToClosed();
            // [恢复] 转换到CLOSED，完全恢复
48:     }
49: }
```

**HALF_OPEN恢复逻辑**：

```
HALF_OPEN状态：
- 第1次成功：successful_requests=1 (< 3)
- 第2次成功：successful_requests=2 (< 3)
- 第3次成功：successful_requests=3 (= 3) → CLOSED
```

---

##### 方法3: recordFailure()

**实现分析** ([circuit_breaker.cpp:51-64](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/circuit_breaker.cpp#L51-L64)):

```cpp
51: void CircuitBreaker::recordFailure() {
52:     std::lock_guard<std::mutex> lock(stats_mutex_);

    // ==== [更新统计] ====

54:     stats_.total_requests++;
55:     stats_.failed_requests++;
56:     stats_.last_failure_time = std::chrono::steady_clock::now();

    // ==== [重新计算失败率] ====

58:     updateFailureRate();
        // [可能触发] CLOSED → OPEN

    // ==== [检查失败次数阈值] ====

61:     if (stats_.failed_requests >= config_.failure_threshold) {
            // [判断] 失败次数>=阈值（如5次）

62:         transitionToOpen();
            // [熔断] 立即开启熔断
63:     }
64: }
```

**两种熔断触发方式**：

1. 失败次数：`failed_requests >= failure_threshold`
2. 失败率：在`updateFailureRate()`中检查

---

##### 方法4: isRequestAllowed()

**功能**：判断当前是否允许请求通过

**实现逐行分析** ([circuit_breaker.cpp:66-88](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/circuit_breaker.cpp#L66-L88)):

```cpp
66: bool CircuitBreaker::isRequestAllowed() {
67:     std::lock_guard<std::mutex> lock(stats_mutex_);
        // [加锁] 保护state_和stats_的访问

69:     switch (state_) {
        // [三态机] 根据当前状态判断

        // ==== [CLOSED状态] ====

70:         case CircuitState::CLOSED:
71:             return true;
                // [允许] 正常状态，允许所有请求

        // ==== [OPEN状态] ====

73:         case CircuitState::OPEN:
74:             if (shouldAttemptReset()) {
                    // [检查] 是否超过timeout

75:                 transitionToHalfOpen();
                    // [转换] OPEN → HALF_OPEN

76:                 return true;
                    // [允许] 第一个探测请求通过
77:             }
78:             return false;
                // [拒绝] 仍在熔断中

        // ==== [HALF_OPEN状态] ====

81:         case CircuitState::HALF_OPEN:
83:             return stats_.total_requests < config_.success_threshold;
                // [限流] 只允许success_threshold个请求
                // [示例] success_threshold=3，允许3个请求
                // total_requests: 0→允许, 1→允许, 2→允许, 3→拒绝

85:         default:
86:             return false;
87:     }
88: }
```

**HALF_OPEN限流机制**：

```
success_threshold = 3

请求1: total_requests=0 < 3 → 允许 → total_requests=1
请求2: total_requests=1 < 3 → 允许 → total_requests=2
请求3: total_requests=2 < 3 → 允许 → total_requests=3
请求4: total_requests=3 >= 3 → 拒绝
```

**问题**：

- total_requests在HALF_OPEN时reset为0（line 125）
- 但limit检查应该用successful_requests而非total_requests
- 当前实现：允许3个请求（无论成败）
- 更好实现：允许3个成功或1个失败

---

##### 方法5-7: getState(), getStats(), reset()

**getState()** ([circuit_breaker.h:57](file:///Users/panyihang/Downloads/Projects/-agent-communication/include/agent_rpc/circuit_breaker.h#L57)):

```cpp
CircuitState getState() const { return state_; }
```

- inline实现
- atomic读取，无需锁

**getStats()** ([circuit_breaker.cpp:90-93](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/circuit_breaker.cpp#L90-L93)):

```cpp
90: CircuitBreakerStats CircuitBreaker::getStats() const {
91:     std::lock_guard<std::mutex> lock(stats_mutex_);
92:     return stats_;
         // [拷贝] 返回副本
93: }
```

**reset()** ([circuit_breaker.cpp:95-103](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/circuit_breaker.cpp#L95-L103)):

```cpp
95: void CircuitBreaker::reset() {
96:     std::lock_guard<std::mutex> lock(stats_mutex_);

98:     stats_ = CircuitBreakerStats{};
        // [清空] 所有统计归零

99:     state_ = CircuitState::CLOSED;
        // [重置] 回到CLOSED状态

100:    last_state_change_ = std::chrono::steady_clock::now();
101:    LOG_INFO("Circuit breaker reset");
103: }
```

---

### 3.2.5 私有方法详解

##### 方法1: transitionToOpen()

**实现** ([circuit_breaker.cpp:110-116](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/circuit_breaker.cpp#L110-L116)):

```cpp
110: void CircuitBreaker::transitionToOpen() {
111:     if (state_ != CircuitState::OPEN) {
             // [防重复] 避免重复转换

112:         state_ = CircuitState::OPEN;
113:         last_state_change_ = std::chrono::steady_clock::now();
             // [记录] 转换时间（用于计算timeout）

114:         LOG_WARN("Circuit breaker opened due to failures");
115:     }
116: }
```

**调用时机**：

- `recordFailure()`: 失败次数>=阈值
- `updateFailureRate()`: 失败率>=阈值

---

##### 方法2: transitionToHalfOpen()

**实现** ([circuit_breaker.cpp:118-129](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/circuit_breaker.cpp#L118-L129)):

```cpp
118: void CircuitBreaker::transitionToHalfOpen() {
119:     if (state_ != CircuitState::HALF_OPEN) {
120:         state_ = CircuitState::HALF_OPEN;
121:         last_state_change_ = std::chrono::steady_clock::now();

        // ==== [重置计数] ====

124:         stats_.successful_requests = 0;
125:         stats_.total_requests = 0;
             // [重置] 清空计数，准备探测
             // [注意] failed_requests未清空

127:         LOG_INFO("Circuit breaker half-opened for testing");
128:     }
129: }
```

**为什么只重置部分字段？**

- successful_requests: 清零，重新计数探测成功
- total_requests: 清零，限制探测请求数
- failed_requests: **不清零**，保留历史信息

---

##### 方法3: transitionToClosed()

**实现** ([circuit_breaker.cpp:131-141](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/circuit_breaker.cpp#L131-L141)):

```cpp
131: void CircuitBreaker::transitionToClosed() {
132:     if (state_ != CircuitState::CLOSED) {
133:         state_ = CircuitState::CLOSED;
134:         last_state_change_ = std::chrono::steady_clock::now();

137:         stats_ = CircuitBreakerStats{};
             // [完全重置] 所有统计归零
             // [理由] 服务已恢复，重新开始统计

139:         LOG_INFO("Circuit breaker closed - service recovered");
140:     }
141: }
```

---

##### 方法4: updateFailureRate()

**实现** ([circuit_breaker.cpp:143-152](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/circuit_breaker.cpp#L143-L152)):

```cpp
143: void CircuitBreaker::updateFailureRate() {
144:     if (stats_.total_requests >= config_.min_request_count) {
             // [前提] 至少有min_request_count个请求
             // [原因] 请求太少时失败率不准确
             // [示例] min_request_count=10

145:         stats_.current_failure_rate =
146:             static_cast<double>(stats_.failed_requests) / stats_.total_requests;
             // [计算] 失败率 = 失败数 / 总数

148:         if (stats_.current_failure_rate >= config_.failure_rate_threshold) {
                 // [判断] 失败率>=阈值（如0.5即50%）

149:             transitionToOpen();
                 // [熔断] 触发熔断
150:         }
151:     }
152: }
```

**示例**：

```
min_request_count = 10
failure_rate_threshold = 0.5

场景1: total=5, failed=3
→ total < 10, 不计算失败率（样本不足）

场景2: total=10, failed=6
→ 失败率 = 6/10 = 0.6 >= 0.5 → 熔断

场景3: total=100, failed=49
→ 失败率 = 49/100 = 0.49 < 0.5 → 不熔断
```

---

##### 方法5: shouldAttemptReset()

**实现** ([circuit_breaker.cpp:154-159](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/circuit_breaker.cpp#L154-L159)):

```cpp
154: bool CircuitBreaker::shouldAttemptReset() {
155:     auto now = std::chrono::steady_clock::now();
156:     auto time_since_open = now - last_state_change_;
         // [计算] OPEN状态持续时间

158:     return time_since_open >= config_.timeout;
         // [判断] 是否超过timeout（如60秒）
159: }
```

**时间轴**：

```
t=0s: transitionToOpen() → last_state_change_
...
t=59s: shouldAttemptReset() → false (59秒 < 60秒)
t=60s: shouldAttemptReset() → true  (60秒 >= 60秒)
→ transitionToHalfOpen()
```

---

## 状态转换完整流程

### 流程1: 正常到熔断 (CLOSED → OPEN)

```cpp
// 初始状态：CLOSED
cb->execute([&]() { return callService(); });
  → callService() 失败 (抛异常)
  → recordFailure()
    → stats_.failed_requests++ (假设从4→5)
    → if (5 >= failure_threshold=5)
      → transitionToOpen()
        → state_ = OPEN
        → LOG_WARN("Circuit breaker opened")
```

### 流程2: 熔断到恢复 (OPEN → HALF_OPEN → CLOSED)

```cpp
// 状态：OPEN，已持续60秒

// 第1个请求
cb->execute([&]() { return callService(); });
  → isRequestAllowed()
    → case OPEN:
      → shouldAttemptReset() → true (60秒>=timeout)
      → transitionToHalfOpen()
      → return true
  → callService() 成功
  → recordSuccess()
    → stats_.successful_requests=1 (< 3)

// 第2个请求（类似）
→ successful_requests=2

// 第3个请求
→ successful_requests=3 (= success_threshold)
→ transitionToClosed()
```

---

## 下一部分

继续阅读：[Part 3: CircuitBreakerManager与使用示例](./03_CircuitBreaker_Part3_Manager_Usage.md)

本部分详细分析了CircuitBreaker类的所有成员变量和方法。下一部分将讲解CircuitBreakerManager（管理多个熔断器）和实战使用示例。
