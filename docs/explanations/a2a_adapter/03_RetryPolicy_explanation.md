# RetryPolicy 重试策略详解

## 第一部分：模块概览

### 1.1 模块定位

**一句话总结**：RetryPolicy 是一个通用的重试策略引擎，实现了带指数退避和抖动的智能重试机制，用于提升系统容错能力。

**核心职责**：

- 为失败的操作提供自动重试机制
- 实现指数退避（Exponential Backoff）算法避免雪崩
- 添加随机抖动（Jitter）防止重试风暴
- 支持自定义重试条件判断
- 记录重试统计信息（尝试次数、最后错误）

**在系统中的位置**：

```
Operation (可能失败) → RetryPolicy → 自动重试 → 成功/最终失败
```

### 1.2 快速参考卡片

| 属性     | 值                                                                                                                                                     |
| -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 文件位置 | [retry_policy.h](file:///Users/panyihang/Downloads/Projects/-agent-communication/a2a_adapter/include/agent_rpc/a2a_adapter/retry_policy.h)（仅头文件） |
| 依赖项   | `<functional>`, `<chrono>`, `<thread>`, `<random>`, `<string>`                                                                                         |
| 被依赖者 | 可被任何需要重试的组件使用（潜在）                                                                                                                     |
| 设计模式 | Template Method, Strategy Pattern                                                                                                                      |
| 复杂度   | ⭐⭐⭐ (中等)                                                                                                                                          |
| 代码行数 | 174 行（Header-Only）                                                                                                                                  |
| 需求映射 | 10.2, Task 15                                                                                                                                          |

---

## 第二部分：设计动机

### 2.1 要解决的问题

**问题域描述**：
分布式系统中的操作经常因为网络波动、服务暂时不可用等瞬时故障而失败。如果每次失败都直接返回错误：

- 用户体验差（需要手动重试）
- 成功率低（瞬时故障导致请求失败）
- 系统脆弱（无法应对网络抖动）

手工编写重试逻辑会导致：

```cpp
// ❌ 散落在各处的重试代码
for (int i = 0; i < 3; ++i) {
    try {
        return doOperation();
    } catch (...) {
        std::this_thread::sleep_for(std::chrono::seconds(1));
    }
}
```

**问题**：

- 代码重复
- 退避策略简陋（固定延迟）
- 可能引发重试风暴（所有客户端同时重试）
- 缺乏统计信息

**设计目标**：

- **通用性**：支持任何返回 `T` 类型的操作
- **智能退避**：指数增长延迟，避免频繁重试
- **防止风暴**：添加随机抖动，错开重试时间
- **可配置**：灵活的重试次数、延迟、条件
- **信息丰富**：返回尝试次数和错误信息

### 2.2 设计约束与权衡

**选择的权衡**：

- ✅ **优先保证**：易用性、通用性、防雪崩
- ⚖️ **适度权衡**：性能（引入随机数生成）
- ❌ **不追求**：跨线程状态管理、持久化重试队列

**为什么这样权衡**：

- 使用模板支持任意操作类型
- 采用 Header-Only 设计降低集成成本
- 重试是低频操作，随机数开销可接受
- 不持久化简化设计（适用于瞬时故障）

---

## 第三部分：核心概念

### 3.1 关键数据结构

#### 配置结构：`RetryConfig`

```cpp
struct RetryConfig {
    int max_retries = 3;              // 最大重试次数（不含首次）
    int initial_delay_ms = 100;       // 初始延迟（毫秒）
    int max_delay_ms = 10000;         // 最大延迟上限
    double backoff_multiplier = 2.0;  // 退避倍数
    bool add_jitter = true;           // 是否添加抖动
    double jitter_factor = 0.1;       // 抖动系数（±10%）
};
```

**字段详解**：

| 字段                 | 类型     | 默认值  | 说明                             |
| -------------------- | -------- | ------- | -------------------------------- |
| `max_retries`        | `int`    | `3`     | 失败后最多重试3次（总共4次尝试） |
| `initial_delay_ms`   | `int`    | `100`   | 第一次重试前等待100ms            |
| `max_delay_ms`       | `int`    | `10000` | 延迟不超过10秒                   |
| `backoff_multiplier` | `double` | `2.0`   | 每次延迟翻倍                     |
| `add_jitter`         | `bool`   | `true`  | 启用随机抖动                     |
| `jitter_factor`      | `double` | `0.1`   | 抖动范围为 ±10%                  |

**延迟计算示例**（以默认配置为例）：

```
第1次尝试: 立即执行
第1次重试: 延迟 100ms  × (0.9~1.1)  = 90~110ms
第2次重试: 延迟 200ms  × (0.9~1.1)  = 180~220ms
第3次重试: 延迟 400ms  × (0.9~1.1)  = 360~440ms
第4次重试: 延迟 800ms  × (0.9~1.1)  = 720~880ms
```

---

#### 结果结构：`RetryResult<T>`

```cpp
template<typename T>
struct RetryResult {
    bool success = false;       // 是否最终成功
    T value;                    // 操作返回值（成功时有效）
    int attempts = 0;           // 总尝试次数
    std::string last_error;     // 最后一次的错误信息
};
```

**字段详解**：

| 字段         | 类型     | 说明                              |
| ------------ | -------- | --------------------------------- |
| `success`    | `bool`   | `true` 表示操作最终成功           |
| `value`      | `T`      | 成功时包含操作的返回值            |
| `attempts`   | `int`    | 记录总共尝试了几次（包括重试）    |
| `last_error` | `string` | 失败时保存最后一次异常的 `what()` |

---

### 3.2 核心概念模型

**重试流程图**：

```mermaid
flowchart TD
    Start[开始执行] --> Try[尝试执行操作]
    Try -->|成功| Success[返回成功结果]
    Try -->|异常| Check{是否尝试<br/>次数达到上限?}
    Check -->|是| Fail[返回失败结果]
    Check -->|否| ShouldRetry{should_retry<br/>判断是否重试?}
    ShouldRetry -->|否| Fail
    ShouldRetry -->|是| CalcDelay[计算延迟时间]
    CalcDelay --> AddJitter[添加随机抖动]
    AddJitter --> Sleep[等待延迟]
    Sleep --> UpdateDelay[更新下次延迟<br/>delay *= multiplier]
    UpdateDelay --> Try

    Success --> End[结束]
    Fail --> End
```

**关键概念解释**：

- **指数退避（Exponential Backoff）**：每次重试的延迟呈指数增长，避免频繁重试加剧服务压力
- **抖动（Jitter）**：在延迟基础上添加随机偏移，防止多个客户端同时重试造成"惊群效应"
- **重试条件（Retry Predicate）**：可自定义判断逻辑，决定某个异常是否值得重试
- **最大延迟上限**：防止延迟无限增长

---

## 第四部分：API 接口详解

### 4.1 公共接口概览

`RetryPolicy` 类提供的主要方法：

- **构造函数**：`RetryPolicy(config)`
- **execute()**：执行带返回值的操作
- **executeVoid()**：执行无返回值的操作
- **getConfig() / setConfig()**：配置管理

### 4.2 方法详细说明

#### 方法 1：构造函数

**签名**：

```cpp
explicit RetryPolicy(const RetryConfig& config = RetryConfig{});
```

**功能**：
创建重试策略实例，使用指定配置或默认配置。

**参数**：

- `config`: 重试配置（可选，默认使用 `RetryConfig` 默认值）

**使用示例**：

```cpp
// 使用默认配置
RetryPolicy policy;

// 自定义配置
RetryConfig config;
config.max_retries = 5;
config.initial_delay_ms = 200;
RetryPolicy policy2(config);
```

---

#### 方法 2：`execute<T>()`

**签名**：

```cpp
template<typename T>
RetryResult<T> execute(
    std::function<T()> operation,
    std::function<bool(const std::exception&)> should_retry = nullptr
);
```

**功能**：
执行一个可能失败的操作，失败时自动重试，最终返回结果。

**参数**：

- `operation`: 要执行的操作（Lambda 或函数对象），返回类型 `T`
- `should_retry`: 可选的重试判断器，决定遇到某个异常时是否重试
  - 返回 `true` 表示应该重试
  - 返回 `false` 表示立即停止（不可恢复的错误）
  - `nullptr` 表示所有异常都重试

**返回值**：

- `RetryResult<T>` 包含操作结果和统计信息

**实现逻辑**（简化版）：

```cpp
template<typename T>
RetryResult<T> RetryPolicy::execute(
    std::function<T()> operation,
    std::function<bool(const std::exception&)> should_retry) {

    RetryResult<T> result;
    int delay_ms = config_.initial_delay_ms;

    for (int attempt = 0; attempt <= config_.max_retries; ++attempt) {
        result.attempts = attempt + 1;

        try {
            result.value = operation();  // 执行操作
            result.success = true;
            return result;               // 成功，直接返回

        } catch (const std::exception& e) {
            result.last_error = e.what();

            // 检查是否应该重试
            if (attempt >= config_.max_retries) break;
            if (should_retry && !should_retry(e)) break;

            // 计算延迟（带抖动）
            int actual_delay = delay_ms;
            if (config_.add_jitter) {
                actual_delay = applyJitter(delay_ms);
            }

            // 等待
            std::this_thread::sleep_for(std::chrono::milliseconds(actual_delay));

            // 更新下次延迟
            delay_ms = std::min(
                static_cast<int>(delay_ms * config_.backoff_multiplier),
                config_.max_delay_ms
            );
        }
    }

    return result;  // 失败，返回错误信息
}
```

**使用示例**：

```cpp
RetryPolicy policy;

// 示例1：基础使用
auto result = policy.execute<std::string>([]() {
    return callRemoteService();  // 可能抛出异常
});

if (result.success) {
    std::cout << "成功: " << result.value << "\n";
    std::cout << "尝试次数: " << result.attempts << "\n";
} else {
    std::cerr << "失败: " << result.last_error << "\n";
}

// 示例2：自定义重试条件
auto result2 = policy.execute<int>(
    []() { return riskyOperation(); },
    [](const std::exception& e) {
        // 只重试网络错误，不重试逻辑错误
        std::string msg = e.what();
        return msg.find("connection") != std::string::npos ||
               msg.find("timeout") != std::string::npos;
    }
);
```

**时间复杂度**：

- 最坏情况：O(max_retries)，每次都失败并重试
- 最好情况：O(1)，首次成功

**线程安全性**：

- ⚠️ `RetryPolicy` 实例不是线程安全的（有 `rng_` 成员）
- 建议每个线程使用独立的 `RetryPolicy` 实例

---

#### 方法 3：`executeVoid()`

**签名**：

```cpp
RetryResult<bool> executeVoid(
    std::function<void()> operation,
    std::function<bool(const std::exception&)> should_retry = nullptr
);
```

**功能**：
执行一个无返回值的操作（如写入、更新），失败时自动重试。

**参数**：

- `operation`: 无返回值的操作
- `should_retry`: 重试判断器（同 `execute()`）

**返回值**：

- `RetryResult<bool>`，成功时 `value = true`

**实现原理**：

```cpp
RetryResult<bool> executeVoid(
    std::function<void()> operation,
    std::function<bool(const std::exception&)> should_retry) {

    // 包装为返回 bool 的操作
    return execute<bool>(
        [&operation]() {
            operation();  // 执行原操作
            return true;   // 成功返回 true
        },
        should_retry
    );
}
```

**使用示例**：

```cpp
RetryPolicy policy;

auto result = policy.executeVoid([]() {
    updateDatabase();  // 可能抛出异常的写操作
});

if (result.success) {
    LOG_INFO << "更新成功，尝试了 " << result.attempts << " 次";
} else {
    LOG_ERROR << "更新失败: " << result.last_error;
}
```

---

#### 方法 4：配置管理

**签名**：

```cpp
const RetryConfig& getConfig() const;
void setConfig(const RetryConfig& config);
```

**功能**：
获取或更新重试策略配置。

**使用示例**：

```cpp
RetryPolicy policy;

// 获取当前配置
auto config = policy.getConfig();
std::cout << "Max retries: " << config.max_retries << "\n";

// 运行时修改配置
RetryConfig new_config;
new_config.max_retries = 10;
new_config.add_jitter = false;
policy.setConfig(new_config);
```

---

## 第五部分：实现原理

### 5.1 整体实现架构

**Header-Only 设计**：

- 所有实现都在 `.h` 文件
- 模板类无法分离声明和实现
- 便于集成，无需编译额外的 `.cpp`

**核心算法**：

1. **指数退避算法**
2. **随机抖动生成器**
3. **异常捕获和条件判断**

### 5.2 关键实现细节

#### 5.2.1 指数退避算法

**代码片段**：

```cpp
int delay_ms = config_.initial_delay_ms;

for (int attempt = 0; attempt <= config_.max_retries; ++attempt) {
    try {
        // 执行操作...
    } catch (...) {
        // 等待延迟
        std::this_thread::sleep_for(std::chrono::milliseconds(delay_ms));

        // 更新下次延迟：指数增长
        delay_ms = std::min(
            static_cast<int>(delay_ms * config_.backoff_multiplier),
            config_.max_delay_ms  // ← 上限保护
        );
    }
}
```

**算法分析**：

- **第 n 次重试延迟**：`initial_delay * multiplier^n`
- **上限保护**：`min(calculated_delay, max_delay)`
- **默认序列**：100ms → 200ms → 400ms → 800ms → ...

**为什么使用指数退避**：

- ✅ 快速响应：初始延迟短，瞬时故障快速恢复
- ✅ 减轻压力：延迟增长，避免持续故障时频繁重试
- ✅ 符合实践：业界标准（AWS、Google Cloud 都采用）

---

#### 5.2.2 随机抖动实现

**代码片段**：

```cpp
// 添加抖动
if (config_.add_jitter) {
    std::uniform_real_distribution<double> dist(
        1.0 - config_.jitter_factor,  // 0.9
        1.0 + config_.jitter_factor   // 1.1
    );
    actual_delay = static_cast<int>(delay_ms * dist(rng_));
    // 例如：delay_ms=100, 实际延迟为 90~110ms
}
```

**抖动的作用**：

**无抖动的问题**：

```
客户端 A: 失败 → 等待 100ms → 重试
客户端 B: 失败 → 等待 100ms → 重试  ← 同时重试！
客户端 C: 失败 → 等待 100ms → 重试
```

→ 造成"惊群效应"，服务器瞬时压力峰值

**有抖动的效果**：

```
客户端 A: 失败 → 等待  95ms → 重试
客户端 B: 失败 → 等待 103ms → 重试  ← 错开时间
客户端 C: 失败 → 等待 107ms → 重试
```

→ 重试请求分散，服务器压力平滑

**抖动系数选择**：

- `jitter_factor = 0.1`（±10%）：适中，既有随机性又不偏离太多
- 过小（如 0.01）：随机性不足，仍可能同时重试
- 过大（如 0.5）：延迟不可预测，可能过长或过短

---

#### 5.2.3 重试条件判断

**代码片段**：

```cpp
try {
    result.value = operation();
    result.success = true;
    return result;

} catch (const std::exception& e) {
    result.last_error = e.what();

    // 检查1：达到最大重试次数
    if (attempt >= config_.max_retries) {
        break;  // 停止重试
    }

    // 检查2：用户自定义判断
    if (should_retry && !should_retry(e)) {
        break;  // 用户认为不应重试
    }

    // 继续重试...
}
```

**判断逻辑**：

1. **首先检查次数**：避免无限重试
2. **然后检查条件**：调用用户提供的 `should_retry` 函数
3. **两者都通过**：才继续重试

**短路优化**：

```cpp
if (should_retry && !should_retry(e))
    //     ↑            ↑
    //   先检查        should_retry 非空才调用
    //   是否为 nullptr
```

---

## 第六部分：使用指南

### 6.1 基础使用场景

#### 场景 1：重试网络请求

**需求**：
调用远程 API，遇到网络错误时自动重试。

**完整代码示例**：

```cpp
#include "agent_rpc/a2a_adapter/retry_policy.h"
#include <iostream>
#include <stdexcept>

std::string callRemoteAPI(const std::string& endpoint) {
    // 模拟网络请求
    static int call_count = 0;
    call_count++;

    if (call_count < 3) {
        throw std::runtime_error("Connection timeout");
    }
    return "Success response";
}

int main() {
    RetryPolicy policy;

    auto result = policy.execute<std::string>([]() {
        return callRemoteAPI("/api/data");
    });

    if (result.success) {
        std::cout << "✅ 成功: " << result.value << "\n";
        std::cout << "📊 尝试次数: " << result.attempts << "\n";
    } else {
        std::cerr << "❌ 失败: " << result.last_error << "\n";
        std::cerr << "📊 总尝试: " << result.attempts << "\n";
    }

    return 0;
}

// 输出：
// ✅ 成功: Success response
// 📊 尝试次数: 3
```

---

#### 场景 2：重试数据库操作

**需求**：
更新数据库，遇到锁冲突时重试。

**完整代码示例**：

```cpp
void updateDatabase(int user_id, const std::string& data) {
    // 模拟数据库操作
    static bool locked = true;
    if (locked) {
        locked = false;
        throw std::runtime_error("Database locked");
    }
    // 成功更新
}

int main() {
    RetryPolicy policy;

    auto result = policy.executeVoid([]() {
        updateDatabase(123, "new_value");
    });

    if (result.success) {
        LOG_INFO << "数据库更新成功";
    } else {
        LOG_ERROR << "数据库更新失败: " << result.last_error;
    }
}
```

---

### 6.2 高级使用场景

#### 场景 3：自定义重试条件

**需求**：
只重试网络相关的错误，业务逻辑错误不重试。

**完整代码示例**：

```cpp
#include "agent_rpc/a2a_adapter/retry_policy.h"

// 自定义重试判断函数
bool isRetryableError(const std::exception& e) {
    std::string msg = e.what();

    // 可重试：网络错误
    if (msg.find("connection") != std::string::npos ||
        msg.find("timeout") != std::string::npos ||
        msg.find("unavailable") != std::string::npos) {
        return true;
    }

    // 不可重试：业务错误
    if (msg.find("invalid") != std::string::npos ||
        msg.find("unauthorized") != std::string::npos) {
        return false;
    }

    // 默认可重试
    return true;
}

int main() {
    RetryPolicy policy;

    auto result = policy.execute<std::string>(
        []() { return processRequest(); },
        isRetryableError  // ← 自定义判断
    );

    if (!result.success) {
        if (result.attempts == 1) {
            LOG_ERROR << "首次失败（错误不可重试）";
        } else {
            LOG_ERROR << "重试 " << result.attempts << " 次后仍失败";
        }
    }
}
```

---

#### 场景 4：配置化重试策略

**需求**：
根据环境（开发/生产）使用不同的重试配置。

**完整代码示例**：

```cpp
enum class Environment { Dev, Prod };

RetryConfig getRetryConfig(Environment env) {
    RetryConfig config;

    if (env == Environment::Dev) {
        // 开发环境：快速失败
        config.max_retries = 1;
        config.initial_delay_ms = 50;
        config.add_jitter = false;  // 便于调试

    } else {  // Production
        // 生产环境：更多重试
        config.max_retries = 5;
        config.initial_delay_ms = 200;
        config.max_delay_ms = 30000;  // 最多等待30秒
        config.add_jitter = true;
    }

    return config;
}

int main() {
    auto config = getRetryConfig(Environment::Prod);
    RetryPolicy policy(config);

    // 使用配置化的策略
    auto result = policy.execute<int>([]() {
        return criticalOperation();
    });
}
```

---

#### 场景 5：集成监控指标

**需求**：
记录重试次数到监控系统。

**完整代码示例**：

```cpp
#include "agent_rpc/a2a_adapter/a2a_metrics.h"

template<typename T>
RetryResult<T> monitoredRetry(
    RetryPolicy& policy,
    std::function<T()> operation,
    const std::string& operation_name) {

    auto& metrics = A2AMetrics::getInstance();
    auto start = std::chrono::steady_clock::now();

    auto result = policy.execute<T>(operation);

    auto end = std::chrono::steady_clock::now();
    auto duration_ms = std::chrono::duration_cast<std::chrono::milliseconds>(
        end - start).count();

    // 记录指标
    if (result.success) {
        metrics.recordQueryComplete(operation_name, duration_ms, true);
        if (result.attempts > 1) {
            LOG_WARN << operation_name << " 成功，但重试了 "
                     << (result.attempts - 1) << " 次";
        }
    } else {
        metrics.recordQueryError(operation_name, result.last_error);
        LOG_ERROR << operation_name << " 失败，尝试了 "
                  << result.attempts << " 次";
    }

    return result;
}

// 使用
int main() {
    RetryPolicy policy;
    auto result = monitoredRetry<std::string>(
        policy,
        []() { return fetchData(); },
        "fetch_user_data"
    );
}
```

---

### 6.3 反模式（❌ 错误用法）

#### 反模式 1：对所有错误无差别重试

**错误示例**：

```cpp
// ❌ 错误：对所有错误都重试
auto result = policy.execute<int>([]() {
    if (user_not_found) {
        throw std::runtime_error("User not found");  // 逻辑错误
    }
    return query_database();
});
// 用户不存在是逻辑错误，重试无意义
```

**为什么错误**：

- 浪费时间和资源
- 可能触发限流或封禁
- 延迟错误反馈给用户

**正确做法**：

```cpp
// ✅ 正确：只重试瞬时故障
auto result = policy.execute<int>(
    []() { return query_database(); },
    [](const std::exception& e) {
        // 只重试数据库连接错误，不重试业务错误
        return isRetryableError(e);
    }
);
```

---

#### 反模式 2：重试次数设置过high

**错误示例**：

```cpp
// ❌ 错误：过多重试
RetryConfig config;
config.max_retries = 100;  // 太多了！
RetryPolicy policy(config);
```

**为什么错误**：

- 请求延迟过高（用户体验差）
- 可能掩盖真正的问题
- 资源浪费

**正确做法**：

```cpp
// ✅ 推荐：3-5次重试
RetryConfig config;
config.max_retries = 3;  // 适中
```

**经验值**：

- 网络请求：3-5 次
- 数据库操作：1-3 次
- 关键业务：可适当增加到 5-10 次

---

#### 反模式 3：忘记设置最大延迟

**错误示例**：

```cpp
// ❌ 错误：未设置 max_delay
RetryConfig config;
config.max_retries = 10;
config.backoff_multiplier = 2.0;
// max_delay 使用默认 10000ms (10秒)

// 第10次重试延迟 = 100 * 2^9 = 51200ms (51秒)
// 但会被截断到 10秒
```

**潜在问题**：
如果 `max_delay` 设得太大或忘记设置，延迟可能过长。

**正确做法**：

```cpp
// ✅ 正确：明确设置合适的上限
RetryConfig config;
config.max_retries = 10;
config.backoff_multiplier = 2.0;
config.max_delay_ms = 5000;  // 最多等待5秒
```

---

## 第七部分：设计模式与最佳实践

### 7.1 使用的设计模式

#### 模式 1：模板方法模式（Template Method）

**应用位置**：`execute()` 方法

**模式结构**：

```cpp
// 算法框架（模板）
template<typename T>
RetryResult<T> execute(...) {
    for (...) {
        try {
            return operation();  // ← 调用用户提供的操作
        } catch (...) {
            if (!should_retry(...)) break;  // ← 调用用户提供的判断
            // 重试逻辑...
        }
    }
}
```

**带来的好处**：

- ✅ **算法复用**：重试框架固定，操作可变
- ✅ **扩展性**：用户只需提供操作和判断逻辑

---

#### 模式 2：策略模式（Strategy Pattern）

**应用位置**：`should_retry` 参数

**模式结构**：

```cpp
// 策略接口（函数对象）
std::function<bool(const std::exception&)> should_retry;

// 具体策略1：重试所有错误
should_retry = nullptr;

// 具体策略2：只重试网络错误
should_retry = defaultShouldRetry;

// 具体策略3：自定义
should_retry = [](const exception& e) { /* 自定义逻辑 */ };
```

**带来的好处**：

- ✅ **灵活性**：重试条件可插拔
- ✅ **可测试性**：不同策略独立测试

---

### 7.2 编码最佳实践

#### 实践 1：使用 RAII 管理随机数生成器

**体现位置**：

```cpp
class RetryPolicy {
private:
    std::mt19937 rng_;  // ← 成员变量，生命周期与对象绑定

public:
    RetryPolicy(...) : rng_(std::random_device{}()) {}  // 构造时初始化
};
```

**原理**：

- 随机数生成器状态保存在对象中
- 对象销毁时自动清理
- 避免每次调用都创建生成器（性能差）

---

#### 实践 2：使用 `std::chrono` 实现高精度延迟

**体现位置**：

```cpp
std::this_thread::sleep_for(std::chrono::milliseconds(delay_ms));
//                          ↑ 使用 chrono 类型
```

**对比其他方案**：

```cpp
// ❌ C 风格：精度秒级
sleep(delay_ms / 1000);

// ❌ POSIX：可移植性差
usleep(delay_ms * 1000);

// ✅ C++11 chrono：高精度、可移植
std::this_thread::sleep_for(std::chrono::milliseconds(delay_ms));
```

---

#### 实践 3：提供辅助函数简化使用

**体现位置**：

```cpp
// 辅助函数：判断错误是否可重试
inline bool isRetryableError(const std::string& error_message);

// 辅助函数：默认重试策略
inline bool defaultShouldRetry(const std::exception& e);
```

**好处**：

- 用户无需自己编写常见的判断逻辑
- 统一行为，减少错误

---

## 第八部分：依赖关系分析

### 8.1 对外依赖

**依赖的外部库/模块**：

| 依赖项         | 用途                               | 类型   |
| -------------- | ---------------------------------- | ------ |
| `<functional>` | `std::function` 包装操作和判断逻辑 | 标准库 |
| `<chrono>`     | 时间类型和延迟                     | 标准库 |
| `<thread>`     | `sleep_for` 实现延迟               | 标准库 |
| `<random>`     | 随机数生成器（抖动）               | 标准库 |
| `<string>`     | 错误消息                           | 标准库 |

**依赖图**：

```mermaid
graph TD
    RetryPolicy --> STL_Functional[std::function]
    RetryPolicy --> STL_Chrono[std::chrono]
    RetryPolicy --> STL_Thread[std::this_thread]
    RetryPolicy --> STL_Random[std::mt19937]
```

**评估**：

- ✅ **零外部依赖**：只依赖 C++11 标准库
- ✅ **可移植性强**：任何 C++11 编译器都支持
- ✅ **轻量级**：无需链接额外库

### 8.2 被依赖情况

**当前使用情况**：

- ⚠️ **潜在使用**：模块设计为通用组件，但当前代码中未显式使用
- ✅ **预期使用位置**：
  - `A2AAdapter::processQuery()` - 重试失败的查询
  - `A2AClient` - 重试网络请求
  - 任何需要容错的操作

---

## 第九部分：关键代码走查

### 9.1 完整的重试流程走查

**示例操作**：

```cpp
RetryPolicyconfig;
config.max_retries = 2;
config.initial_delay_ms = 100;
config.backoff_multiplier = 2.0;
config.add_jitter = false;  // 简化演示

RetryPolicy policy(config);

auto result = policy.execute<int>([]() {
    static int attempt = 0;
    attempt++;
    if (attempt < 3) {
        throw std::runtime_error("Temporary failure");
    }
    return 42;
});
```

**详细执行流程**：

```
=== 第1次尝试（attempt=0） ===
1. attempts = 1
2. 执行 operation()
3. 抛出异常: "Temporary failure"
4. 捕获异常，last_error = "Temporary failure"
5. 检查：attempt(0) < max_retries(2)? ✅ 是
6. 检查：should_retry? (nullptr，跳过)
7. 计算延迟：delay_ms = 100
8. 等待 100ms
9. 更新延迟：delay_ms = 100 * 2.0 = 200

=== 第2次尝试（attempt=1） ===
10. attempts = 2
11. 执行 operation()
12. 抛出异常: "Temporary failure"
13. last_error = "Temporary failure"
14. 检查：attempt(1) < max_retries(2)? ✅ 是
15. 计算延迟：delay_ms = 200
16. 等待 200ms
17. 更新延迟：delay_ms = 200 * 2.0 = 400

=== 第3次尝试（attempt=2） ===
18. attempts = 3
19. 执行 operation()
20. 返回值：42
21. success = true
22. 返回 result

=== 结果 ===
result.success = true
result.value = 42
result.attempts = 3
result.last_error = "Temporary failure"（最后一次的错误）
```

**总耗时**：`100ms + 200ms` = **300ms**

---

### 9.2 抖动计算详解

**代码**：

```cpp
std::uniform_real_distribution<double> dist(
    1.0 - config_.jitter_factor,  // 0.9
    1.0 + config_.jitter_factor   // 1.1
);
actual_delay = static_cast<int>(delay_ms * dist(rng_));
```

**计算示例**（假设 `delay_ms = 100`, `jitter_factor = 0.1`）：

```
随机数范围：[0.9, 1.1]
可能的结果：
  - 随机数 = 0.90 → 实际延迟 = 100 * 0.90 =  90ms
  - 随机数 = 0.95 → 实际延迟 = 100 * 0.95 =  95ms
  - 随机数 = 1.00 → 实际延迟 = 100 * 1.00 = 100ms
  - 随机数 = 1.05 → 实际延迟 = 100 * 1.05 = 105ms
  - 随机数 = 1.10 → 实际延迟 = 100 * 1.10 = 110ms

分布：均匀分布在 [90ms, 110ms]
```

**分布可视化**：

```
延迟概率分布（jitter_factor = 0.1）:
      |
概率  |     ┌─────────┐
      |     │         │
      |─────┘         └─────
      |
      +──────────────────── 延迟
           90  100  110 (ms)
```

---

## 第十部分：测试与验证

### 10.1 如何测试这个模块

**测试策略**：

- **单元测试**：验证重试逻辑、延迟计算
- **集成测试**：与实际服务集成
- **压力测试**：验证抖动是否有效分散重试

**关键测试用例**：

#### 测试用例 1：成功不重试

```cpp
TEST(RetryPolicyTest, SuccessNoRetry) {
    RetryPolicy policy;
    int call_count = 0;

    auto result = policy.execute<int>([&call_count]() {
        call_count++;
        return 42;
    });

    EXPECT_TRUE(result.success);
    EXPECT_EQ(42, result.value);
    EXPECT_EQ(1, result.attempts);  // 只调用1次
    EXPECT_EQ(1, call_count);
}
```

#### 测试用例 2：重试直到成功

```cpp
TEST(RetryPolicyTest, RetryUntilSuccess) {
    RetryPolicy policy;
    int call_count = 0;

    auto result = policy.execute<std::string>([&call_count]() {
        call_count++;
        if (call_count < 3) {
            throw std::runtime_error("Fail");
        }
        return "Success";
    });

    EXPECT_TRUE(result.success);
    EXPECT_EQ("Success", result.value);
    EXPECT_EQ(3, result.attempts);
}
```

#### 测试用例 3：达到最大重试次数

```cpp
TEST(RetryPolicyTest, MaxRetriesExceeded) {
    RetryConfig config;
    config.max_retries = 2;
    RetryPolicy policy(config);

    auto result = policy.execute<int>([]() {
        throw std::runtime_error("Always fail");
        return 0;
    });

    EXPECT_FALSE(result.success);
    EXPECT_EQ(3, result.attempts);  // 1次初始 + 2次重试
    EXPECT_EQ("Always fail", result.last_error);
}
```

#### 测试用例 4：自定义重试判断

```cpp
TEST(RetryPolicyTest, CustomShouldRetry) {
    RetryPolicy policy;
    int call_count = 0;

    auto result = policy.execute<int>(
        [&call_count]() {
            call_count++;
            if (call_count == 1) {
                throw std::runtime_error("retryable error");
            } else if (call_count == 2) {
                throw std::runtime_error("fatal error");
            }
            return 42;
        },
        [](const std::exception& e) {
            return std::string(e.what()).find("retryable") != std::string::npos;
        }
    );

    EXPECT_FALSE(result.success);
    EXPECT_EQ(2, result.attempts);  // 第2次因为判断不重试而停止
}
```

---

### 10.2 调试技巧

**问题 1：不知道重试了几次**

**解决**：

```cpp
auto result = policy.execute<int>(operation);
LOG_DEBUG << "操作执行了 " << result.attempts << " 次";
if (result.success && result.attempts > 1) {
    LOG_WARN << "成功但经过了 " << (result.attempts - 1) << " 次重试";
}
```

**问题 2：想知道每次重试的延迟**

**解决**：在 `execute()` 中添加日志（需修改源码）：

```cpp
// 在等待前添加
LOG_DEBUG << "第 " << attempt << " 次重试，延迟 " << actual_delay << "ms";
std::this_thread::sleep_for(...);
```

**问题 3：怀疑抖动范围不合理**

**解决**：验证生成的随机数范围

```cpp
RetryConfig config;
config.jitter_factor = 0.1;

std::mt19937 rng(std::random_device{}());
std::uniform_real_distribution<double> dist(0.9, 1.1);

// 生成100个样本
for (int i = 0; i < 100; ++i) {
    double jitter = dist(rng);
    std::cout << jitter << "\n";  // 应该分布在 [0.9, 1.1]
}
```

---

## 第十一部分：扩展与定制

### 11.1 扩展点

#### 扩展点 1：自定义延迟策略

**场景**：使用线性退避而非指数退避

**方案**：

```cpp
class LinearRetryPolicy : public RetryPolicy {
public:
    template<typename T>
    RetryResult<T> executeLinear(
        std::function<T()> operation,
        int linear_increment_ms = 100) {

        RetryResult<T> result;
        int delay_ms = config_.initial_delay_ms;

        for (int attempt = 0; attempt <= config_.max_retries; ++attempt) {
            result.attempts = attempt + 1;

            try {
                result.value = operation();
                result.success = true;
                return result;
            } catch (const std::exception& e) {
                result.last_error = e.what();
                if (attempt >= config_.max_retries) break;

                std::this_thread::sleep_for(
                    std::chrono::milliseconds(delay_ms));

                // 线性增长
                delay_ms += linear_increment_ms;  // ← 非指数
            }
        }

        return result;
    }
};

// 使用
LinearRetryPolicy policy;
auto result = policy.executeLinear<int>(operation, 50);
// 延迟序列：100ms, 150ms, 200ms, 250ms...
```

---

#### 扩展点 2：带回调的重试

**场景**：每次重试前通知监控系统

**方案**：

```cpp
template<typename T>
RetryResult<T> executeWithCallback(
    RetryPolicy& policy,
    std::function<T()> operation,
    std::function<void(int)> on_retry) {  // ← 回调

    // 包装操作，添加回调
    int attempt_count = 0;
    auto wrapped_operation = [&]() -> T {
        if (attempt_count > 0) {
            on_retry(attempt_count);  // 触发回调
        }
        attempt_count++;
        return operation();
    };

    return policy.execute<T>(wrapped_operation);
}

// 使用
auto result = executeWithCallback<int>(
    policy,
    []() { return doWork(); },
    [](int attempt) {
        LOG_WARN << "正在进行第 " << attempt << " 次重试";
        Metrics::recordRetry("operation", attempt);
    }
);
```

---

### 11.2定制建议

#### 定制需求 1：超时重试

**场景**：不仅重试异常，还要重试超时操作

**方案**：

```cpp
template<typename T>
RetryResult<T> executeWithTimeout(
    RetryPolicy& policy,
    std::function<T()> operation,
    std::chrono::milliseconds timeout) {

    return policy.execute<T>([&]() -> T {
        std::packaged_task<T()> task(operation);
        auto future = task.get_future();

        std::thread thread(std::move(task));

        if (future.wait_for(timeout) == std::future_status::timeout) {
            thread.detach();
            throw std::runtime_error("Operation timeout");
        }

        thread.join();
        return future.get();
    });
}
```

---

## 第十二部分：FAQ 与陷阱

### 12.1 常见问题

**Q1: 重试次数是总次数还是重试次数？**

A: `max_retries` 是**重试次数**（失败后的额外尝试），不包括首次。

```
max_retries = 3 表示：
- 第1次：初始尝试
- 第2次：第1次重试
- 第3次：第2次重试
- 第4次：第3次重试
总共尝试 4 次
```

---

**Q2: 为什么有时延迟比预期长？**

A: 可能的原因：

1. **抖动**：`jitter_factor = 0.1` 会使延迟 ±10%
2. **操作本身耗时**：延迟只是等待时间，不含操作执行时间
3. **系统调度**：`sleep_for` 可能被系统延迟唤醒

---

**Q3: `RetryPolicy` 是线程安全的吗？**

A: **不是**。`RetryPolicy` 有成员变量 `rng_`（随机数生成器状态），多线程共享同一实例会有数据竞争。

**解决方案**：

```cpp
// 方案 1：每个线程独立的实例
thread_local RetryPolicy policy;

// 方案 2：使用局部变量
void threadFunction() {
    RetryPolicy policy;  // 栈上创建
    // ...
}
```

---

### 12.2 常见陷阱

#### 陷阱 1：操作有副作用但仍重试

**问题**：

```cpp
// ❌ 危险：每次重试都会发送邮件
auto result = policy.execute<bool>([]() {
    sendEmail(user);  // 副作用：发送邮件
    return updateDatabase(user);
});
// 如果重试3次，用户会收到3封邮件！
```

**解决**：

```cpp
// ✅ 正确：分离幂等和非幂等操作
bool updated = policy.execute<bool>([]() {
    return updateDatabase(user);  // 幂等操作
}).value;

if (updated) {
    sendEmail(user);  // 副作用放在重试外
}
```

---

#### 陷阱 2：在异常中修改共享状态

**问题**：

```cpp
// ❌ 错误：异常中修改状态
int error_count = 0;
auto result = policy.execute<int>([&error_count]() {
    error_count++;  // 每次重试都会增加
    if (error_count < 5) throw std::runtime_error("Fail");
    return 42;
});
// error_count 不能准确反映真实错误次数
```

**解决**：

```cpp
// ✅ 正确：使用 RetryResult 的统计信息
auto result = policy.execute<int>([]() { ... });
LOG_INFO << "实际尝试次数: " << result.attempts;
```

---

## 第十三部分：性能考虑

### 13.1 性能特征

**时间复杂度**：

- **最好情况**：O(1) - 首次成功
- **最坏情况**：O(n) - 重试 n 次全部失败
- **平均延迟**：取决于配置，例如默认配置失败后总延迟约 `100+200+400 = 700ms`

**空间复杂度**：

- O(1) - 固定内存（`RetryResult`、局部变量）

**性能开销**：

- 随机数生成：~50ns（每次重试）
- 线程休眠：取决于延迟配置
- 异常捕获：~1-10μs

### 13.2 优化建议

#### 优化 1：减少不必要的重试

```cpp
// ❌ 低效：重试所有错误
auto result = policy.execute<int>(operation);

// ✅ 高效：只重试可恢复的错误
auto result = policy.execute<int>(operation, defaultShouldRetry);
```

#### 优化 2：使用合适的初始延迟

```cpp
// ❌ 不合理：初始延迟过长
config.initial_delay_ms = 5000;  // 第一次重试等5秒

// ✅ 合理：快速响应瞬时故障
config.initial_delay_ms = 100;   // 100ms
```

---

## 第十四部分：总结与学习检查

### 14.1 核心要点回顾

1. **RetryPolicy 是通用容错机制**
   - 适用于任何可能失败的操作
   - 通过模板支持各种返回类型

2. **三大核心算法**
   - 指数退避：避免频繁重试
   - 随机抖动：防止重试风暴
   - 条件判断：智能决策是否重试

3. **两个核心数据结构**
   - `RetryConfig`：配置重试行为
   - `RetryResult<T>`：返回执行结果和统计

4. **Header-Only 设计**
   - 零外部依赖
   - 易集成、高性能

5. **最佳实践**
   - 只重试瞬时故障
   - 设置合理的重试次数（3-5次）
   - 注意操作的幂等性

### 14.2 学习检查清单

- [x] 理解指数退避和抖动的原理
- [x] 能够配置 RetryPolicy 参数
- [x] 使用 execute() 和 executeVoid()
- [x] 编写自定义重试判断逻辑
- [x] 理解 RetryResult 的字段含义
- [x] 识别可重试和不可重试的错误
- [x] 避免副作用操作的重试陷阱

### 14.3 下一步学习建议

**推荐继续学习**：

1. **RequestAdapter**（下一个模块）
   - 将学到的重试策略应用到请求处理
   - 理解如何集成到实际业务中

2. **分布式系统容错理论**
   - 学习 Circuit Breaker 模式
   - 了解限流和降级策略

**实践建议**：

1. **练习 1：实现一个带重试的HTTP客户端**
2. **练习 2：为数据库操作添加重试**
3. **练习 3：测试抖动的分散效果**

---

**文档版本**：v1.0  
**最后更新**：2026-02-06  
**上一个模块**：[ErrorMapper](02_ErrorMapper_explanation.md)  
**下一个模块**：[RequestAdapter](04_RequestAdapter_explanation.md)
