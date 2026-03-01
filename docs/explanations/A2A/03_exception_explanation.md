# exception.hpp 模块详解

> **模块位置**: Core Layer (核心层)  
> **文件路径**: `a2a/include/a2a/core/exception.hpp`  
> **文件大小**: 57 行  
> **配对文件**: 无（仅头文件）

---

## 第一部分：模块概述

### 1.1 模块定位和作用

`exception.hpp` 是A2A协议的**异常类定义模块**，定义了统一的异常处理机制。

**核心职责:**

- 定义A2A协议专用的异常类 `A2AException`
- 封装错误码和错误消息
- 支持请求ID追踪
- 继承C++标准异常体系

**解决的问题:**

- 提供统一的异常类型，避免使用通用异常
- 携带结构化的错误信息（错误码+消息+请求ID）
- 便于错误传播和捕获
- 支持错误追踪和调试

**架构位置:**

```
┌─────────────────────────────────────────┐
│         Examples (应用示例)              │
├─────────────────────────────────────────┤
│         Client/Server (业务逻辑)         │
├─────────────────────────────────────────┤
│         Models (数据模型)                │
├─────────────────────────────────────────┤
│         Core (核心协议)                  │
│      types.hpp                          │
│           ↓                             │
│      error_code.hpp                     │
│           ↓                             │
│      ┌──────────────┐  ← 你在这里        │
│      │exception.hpp │                   │
│      └──────────────┘                   │
│           ↓                             │
│      所有业务逻辑模块                     │
└─────────────────────────────────────────┘
```

**重要性级别:** ⭐⭐⭐⭐⭐ (基础)  
整个系统的异常处理基础，几乎所有错误都通过它传播。

---

### 1.2 前置知识要求

**必须掌握:**

- C++异常处理机制 (try-catch-throw)
- `std::runtime_error` 的使用
- `noexcept` 关键字
- 继承和多态

**推荐了解:**

- RAII (资源获取即初始化)
- 异常安全性保证
- 异常传播机制

**无需了解:**

- 自定义异常分配器
- 异常中立性的高级技巧

---

### 1.3 模块依赖关系

**依赖关系:**

```
标准库 (stdexcept, string)
    ↓
error_code.hpp (ErrorCode枚举)
    ↓
exception.hpp (本模块)
    ↓
所有业务模块 (a2a_client, task_manager, ...)
```

**特点:**

- ✅ **依赖error_code** - 需要ErrorCode枚举
- ✅ **继承std::runtime_error** - 集成标准异常体系
- ✅ **被广泛使用** - 所有错误处理都用它

---

## 第二部分：核心概念和术语

### 2.1 领域概念

#### 概念1: 异常 vs 错误码

**两种错误处理方式:**

| 方式       | 适用场景   | 优点           | 缺点                 |
| ---------- | ---------- | -------------- | -------------------- |
| **错误码** | 预期的错误 | 性能好、易控制 | 容易忽略、代码冗长   |
| **异常**   | 异常情况   | 强制处理、简洁 | 性能开销、控制流复杂 |

**A2A的选择:**

- 内部使用异常 (`A2AException`)
- 对外RPC使用错误码 (JSON-RPC error code)
- 最佳实践：在边界转换

---

#### 概念2: 请求ID (Request ID)

**定义:** 标识单次RPC请求的唯一ID

**作用:**

- 追踪错误发生的上下文
- 关联请求和响应
- 便于日志查询和调试

**示例:**

```
用户请求 (id: "req-123") → 处理出错 → 异常携带"req-123" → 日志记录 → 快速定位问题
```

---

#### 概念3: 异常继承体系

```
std::exception (C++标准)
    ↓
std::runtime_error (运行时错误)
    ↓
A2AException (A2A协议错误)
```

**继承std::runtime_error的好处:**

- 捕获所有标准异常的代码也能捕获A2AException
- 兼容现有C++异常处理代码
- 提供标准的 `what()` 方法

---

### 2.2 关键术语表

| 术语     | 英文             | 定义                     | 使用场景   |
| -------- | ---------------- | ------------------------ | ---------- |
| 异常     | Exception        | 程序异常情况的对象表示   | 错误传播   |
| 错误码   | Error Code       | 标识错误类型的枚举       | 分类错误   |
| 请求ID   | Request ID       | JSON-RPC请求的唯一标识   | 追踪上下文 |
| 异常安全 | Exception Safety | 代码在异常时的正确性保证 | RAII       |
| noexcept | noexcept         | 承诺函数不抛异常         | 性能优化   |

---

## 第三部分：数据结构详解

### 3.1 类: A2AException

**完整定义:**

```cpp
class A2AException : public std::runtime_error {
public:
    // 构造函数1: 消息 + 错误码
    A2AException(const std::string& message, ErrorCode code);

    // 构造函数2: 消息 + 错误码 + 请求ID
    A2AException(const std::string& message, ErrorCode code, const std::string& request_id);

    // 获取错误码
    ErrorCode error_code() const noexcept;

    // 获取请求ID
    const std::string& request_id() const noexcept;

    // 获取错误码的整数值
    int32_t error_code_value() const noexcept;

private:
    ErrorCode error_code_;      // 错误码
    std::string request_id_;    // 请求ID（可选）
};
```

**继承关系:**

```
A2AException
    继承自 std::runtime_error
        继承自 std::exception
```

---

### 3.2 成员变量详解

#### 成员1: error*code*

**类型:** `ErrorCode`

**作用:** 标识错误的类型

**特点:**

- 必需字段，构造时必须提供
- 不可修改（无setter）
- 用于错误分类和处理决策

**示例:**

```cpp
A2AException ex("Task not found", ErrorCode::TaskNotFound);
ErrorCode code = ex.error_code();  // ErrorCode::TaskNotFound
```

---

#### 成员2: request*id*

**类型:** `std::string`

**作用:** 记录发生错误的请求ID

**特点:**

- 可选字段，可为空
- 用于追踪和调试
- 与JSON-RPC的request ID对应

**示例:**

```cpp
// 有请求ID
A2AException ex("Error", ErrorCode::InternalError, "req-123");
std::string req_id = ex.request_id();  // "req-123"

// 无请求ID
A2AException ex2("Error", ErrorCode::InternalError);
std::string req_id2 = ex2.request_id();  // ""（空字符串）
```

---

### 3.3 构造函数详解

#### 构造函数1: 基础构造

**签名:**

```cpp
A2AException(const std::string& message, ErrorCode code);
```

**参数:**
| 参数 | 类型 | 说明 | 示例 |
|------|------|------|------|
| message | const std::string& | 错误描述信息 | "Task not found" |
| code | ErrorCode | 错误码 | ErrorCode::TaskNotFound |

**初始化列表:**

```cpp
: std::runtime_error(message)  // 调用基类构造
, error_code_(code)            // 初始化错误码
, request_id_()                // 空字符串
```

**使用场景:**

- 内部错误，无需关联请求ID
- 简单的错误抛出

**示例:**

```cpp
if (!task_exists) {
    throw A2AException("Task does not exist", ErrorCode::TaskNotFound);
}
```

---

#### 构造函数2: 带请求ID的构造

**签名:**

```cpp
A2AException(const std::string& message, ErrorCode code, const std::string& request_id);
```

**参数:**
| 参数 | 类型 | 说明 | 示例 |
|------|------|------|------|
| message | const std::string& | 错误描述 | "Invalid parameters" |
| code | ErrorCode | 错误码 | ErrorCode::InvalidParams |
| request_id | const std::string& | JSON-RPC请求ID | "req-456" |

**初始化列表:**

```cpp
: std::runtime_error(message)
, error_code_(code)
, request_id_(request_id)  // 记录请求ID
```

**使用场景:**

- RPC请求处理中的错误
- 需要追踪上下文的场景
- 便于日志关联

**示例:**

```cpp
void handle_request(const JsonRpcRequest& req) {
    try {
        process(req);
    } catch (const std::exception& e) {
        throw A2AException(e.what(), ErrorCode::InternalError, req.id());
    }
}
```

---

### 3.4 成员函数详解

#### 函数1: error_code()

**签名:**

```cpp
ErrorCode error_code() const noexcept;
```

**功能:** 获取错误码

**返回值:** `ErrorCode` 枚举值

**noexcept说明:**

- 不会抛出异常
- 保证异常安全
- 可在析构函数中安全调用

**使用示例:**

```cpp
try {
    client.send_message(params);
} catch (const A2AException& e) {
    ErrorCode code = e.error_code();
    if (code == ErrorCode::TaskNotFound) {
        std::cout << "Task not found, please check ID" << std::endl;
    }
}
```

---

#### 函数2: request_id()

**签名:**

```cpp
const std::string& request_id() const noexcept;
```

**功能:** 获取请求ID

**返回值:** `const std::string&` (常量引用，避免拷贝)

**特点:**

- 返回引用，不拷贝
- 可能为空字符串
- noexcept保证

**使用示例:**

```cpp
try {
    process_request();
} catch (const A2AException& e) {
    log_error("Request {} failed: {}",
              e.request_id().empty() ? "N/A" : e.request_id(),
              e.what());
}
```

---

#### 函数3: error_code_value()

**签名:**

```cpp
int32_t error_code_value() const noexcept;
```

**功能:** 获取错误码的整数值

**返回值:** `int32_t` (例如 -32001)

**使用场景:**

- 序列化到JSON-RPC响应
- 日志记录错误码数值
- HTTP状态码映射

**实现:**

```cpp
return static_cast<int32_t>(error_code_);
```

**示例:**

```cpp
JsonRpcError rpc_error{
    .code = ex.error_code_value(),  // -32001
    .message = ex.what()
};
```

---

#### 函数4: what() (继承自std::runtime_error)

**签名:**

```cpp
const char* what() const noexcept override;
```

**功能:** 获取错误消息字符串

**返回值:** 构造时传入的message

**示例:**

```cpp
A2AException ex("Task not found", ErrorCode::TaskNotFound);
std::cout << ex.what() << std::endl;
// 输出: Task not found
```

---

## 第四部分：API接口详解

### 4.1 公共接口清单

**构造函数:**

```cpp
A2AException(const std::string& message, ErrorCode code);
A2AException(const std::string& message, ErrorCode code, const std::string& request_id);
```

**访问器:**

```cpp
ErrorCode error_code() const noexcept;
const std::string& request_id() const noexcept;
int32_t error_code_value() const noexcept;
const char* what() const noexcept;  // 继承自std::exception
```

---

### 4.2 使用流程

**典型使用流程:**

```
1. 检测到错误条件
   ↓
2. 创建A2AException对象（选择合适的构造函数）
   ↓
3. 抛出异常 (throw)
   ↓
4. 异常传播到合适的捕获点
   ↓
5. 捕获异常 (catch)
   ↓
6. 提取错误信息（error_code(), what(), request_id()）
   ↓
7. 处理错误（记录日志、返回错误响应、重试等）
```

---

## 第五部分：实现细节

### 5.1 继承std::runtime_error的设计决策

**为什么选择std::runtime_error?**

**对比其他选择:**

| 基类                 | 优点                    | 缺点               | 适用场景         |
| -------------------- | ----------------------- | ------------------ | ---------------- |
| `std::exception`     | 最通用                  | 需要自己实现what() | 完全自定义异常   |
| `std::logic_error`   | 表示逻辑错误            | 语义不符           | 编程错误（断言） |
| `std::runtime_error` | ✅ 运行时错误、有what() | -                  | A2A场景 ✅       |

**选择runtime_error的理由:**

1. **语义匹配:** A2A错误是运行时发生的（网络、任务状态等）
2. **提供what():** 无需自己实现错误消息存储
3. **标准兼容:** 可被标准异常处理代码捕获

---

### 5.2 成员初始化顺序

**为什么使用初始化列表?**

```cpp
A2AException(const std::string& message, ErrorCode code)
    : std::runtime_error(message)  // 1. 先初始化基类
    , error_code_(code)            // 2. 再初始化成员变量
    , request_id_()                // 3. 按声明顺序初始化
{
    // 构造函数体（空）
}
```

**优点:**

- 效率更高（直接构造，无需先默认构造再赋值）
- 可初始化const成员和引用成员
- 明确初始化顺序

---

### 5.3 noexcept的使用

**为什么所有getter都是noexcept?**

```cpp
ErrorCode error_code() const noexcept { return error_code_; }
```

**理由:**

1. **异常安全:** 异常对象的访问器不应再抛异常
2. **性能优化:** 编译器可优化noexcept函数
3. **标准要求:** what()是noexcept，保持一致性
4. **析构安全:** 可在析构函数中安全调用

**反例（如果不是noexcept）:**

```cpp
A2AException ex(...);
// 假设error_code()可能抛异常
try {
    ErrorCode code = ex.error_code();  // 可能抛异常
} catch (...) {
    // 异常处理中又抛异常，程序逻辑混乱
}
```

---

### 5.4 错误消息的存储

**A2AException如何存储错误消息?**

```
A2AException
    ↓ 继承
std::runtime_error
    ↓ 内部存储
private:
    std::string msg_;  // 错误消息
```

**访问:**

```cpp
const char* what() const noexcept override {
    return msg_.c_str();
}
```

**优点:**

- 无需自己管理消息字符串
- 复用标准库实现
- 自动生命周期管理

---

## 第六部分：设计模式和最佳实践

### 6.1 使用的设计模式

#### 模式1: 异常分类 (Exception Hierarchy)

**实现:**

```
std::exception (通用异常)
    ├─ std::logic_error (逻辑错误)
    └─ std::runtime_error (运行时错误)
           └─ A2AException (A2A协议错误)
```

**优点:**

- 可按层次捕获异常
- 明确异常类型
- 集成标准体系

---

#### 模式2: 携带上下文信息 (Context Carrier)

**实现:**

```cpp
class A2AException {
    ErrorCode error_code_;     // 结构化错误码
    std::string request_id_;   // 上下文信息
};
```

**优点:**

- 异常携带丰富的调试信息
- 便于日志和监控
- 支持错误追踪

---

### 6.2 异常安全性保证

#### 等级1: 基本保证 (Basic Guarantee)

不泄漏资源，对象处于有效状态

```cpp
void process_task(AgentTask& task) {
    std::lock_guard<std::mutex> lock(mutex_);  // RAII锁
    // 即使抛异常，lock也会自动释放
    if (!validate(task)) {
        throw A2AException("Invalid task", ErrorCode::InvalidParams);
    }
}
```

#### 等级2: 强保证 (Strong Guarantee)

操作要么成功，要么状态不变

```cpp
void update_task_status(AgentTask& task, TaskState new_state) {
    TaskState old_state = task.status().state();  // 备份
    try {
        task.set_status(new_state);
        notify_observers(task);
    } catch (...) {
        task.set_status(old_state);  // 回滚
        throw;
    }
}
```

#### 等级3: 不抛异常保证 (No-throw Guarantee)

函数承诺不抛异常（noexcept）

```cpp
ErrorCode error_code() const noexcept {
    return error_code_;  // 绝不抛异常
}
```

---

### 6.3 编码最佳实践

#### 实践1: 按引用捕获

```cpp
// ✓ 推荐：按引用捕获
try {
    client.send_message(params);
} catch (const A2AException& e) {  // 引用，不拷贝
    log_error(e.what());
}

// ❌ 不推荐：按值捕获
catch (A2AException e) {  // 拷贝异常对象，开销大
    // ...
}
```

---

#### 实践2: 先捕获具体异常，再捕获通用异常

```cpp
try {
    process();
} catch (const A2AException& e) {
    // 处理A2A特定错误
    handle_a2a_error(e);
} catch (const std::exception& e) {
    // 处理其他标准异常
    handle_generic_error(e);
}
```

---

#### 实践3: 不要在异常消息中暴露敏感信息

```cpp
// ❌ 错误：暴露敏感信息
throw A2AException("Database password invalid: 'mypassword123'", ...);

// ✓ 正确：模糊处理
throw A2AException("Database authentication failed", ...);
```

---

### 6.4 SOLID原则应用

#### S - 单一职责原则 ✓

- `A2AException` 只负责封装错误信息
- 不涉及日志、网络、UI

#### L - 里氏替换原则 ✓

- 可替换 `std::runtime_error`
- 可被捕获为 `std::exception`

---

## 第七部分：使用示例

### 7.1 基本使用场景

#### 示例1: 最简单的抛出和捕获

```cpp
#include "a2a/core/exception.hpp"

// 抛出异常
void find_task(const std::string& task_id) {
    if (!task_exists(task_id)) {
        throw A2AException("Task not found", ErrorCode::TaskNotFound);
    }
}

// 捕获异常
try {
    find_task("task-123");
} catch (const A2AException& e) {
    std::cerr << "Error: " << e.what() << std::endl;
    std::cerr << "Code: " << e.error_code_value() << std::endl;
}
```

**输出:**

```
Error: Task not found
Code: -32001
```

---

#### 示例2: 带请求ID的异常

```cpp
void handle_rpc_request(const JsonRpcRequest& request) {
    try {
        // 解析参数
        auto params = parse_params(request.params());

        // 处理请求
        process(params);

    } catch (const json::parse_error& e) {
        // 转换为A2A异常，携带请求ID
        throw A2AException(
            "Failed to parse request parameters",
            ErrorCode::InvalidParams,
            request.id()  // 携带请求ID
        );
    }
}

// 调用方
try {
    handle_rpc_request(req);
} catch (const A2AException& e) {
    log_error("Request [{}] failed: {}",
              e.request_id(),
              e.what());
    // 输出: Request [req-456] failed: Failed to parse request parameters
}
```

---

#### 示例3: 错误码分类处理

```cpp
void handle_client_request() {
    try {
        auto response = client.send_message(params);
    } catch (const A2AException& e) {
        switch (e.error_code()) {
            case ErrorCode::TaskNotFound:
                std::cout << "任务不存在，请检查任务ID" << std::endl;
                break;

            case ErrorCode::InvalidParams:
                std::cout << "参数错误：" << e.what() << std::endl;
                break;

            case ErrorCode::InternalError:
                std::cout << "服务器错误，请稍后重试" << std::endl;
                break;

            default:
                std::cout << "未知错误: " << e.what() << std::endl;
        }
    }
}
```

---

### 7.2 高级使用场景

#### 场景1: 异常链（重新抛出）

```cpp
void high_level_operation() {
    try {
        low_level_operation();
    } catch (const DatabaseException& e) {
        // 捕获底层异常，转换为A2A异常
        throw A2AException(
            "Database operation failed: " + std::string(e.what()),
            ErrorCode::InternalError
        );
    }
}

// 调用方
try {
    high_level_operation();
} catch (const A2AException& e) {
    // 捕获A2A异常
    log_error(e.what());
}
```

---

#### 场景2: 异常转JSON-RPC响应

```cpp
JsonRpcResponse handle_request(const JsonRpcRequest& request) {
    try {
        // 处理请求
        auto result = process_request(request);
        return JsonRpcResponse::create_success(request.id(), result);

    } catch (const A2AException& e) {
        // 将异常转为JSON-RPC错误响应
        JsonRpcError error{
            .code = e.error_code_value(),
            .message = error_code_to_string(e.error_code()),
            .data = e.what()  // 详细错误消息放在data字段
        };

        return JsonRpcResponse(request.id(), error);
    }
}
```

**JSON输出:**

```json
{
  "jsonrpc": "2.0",
  "id": "req-001",
  "error": {
    "code": -32001,
    "message": "Task not found",
    "data": "Task with ID 'task-123' does not exist"
  }
}
```

---

#### 场景3: 重试逻辑

```cpp
template<typename Func>
auto retry_on_internal_error(Func func, int max_retries = 3) {
    for (int attempt = 0; attempt < max_retries; ++attempt) {
        try {
            return func();  // 尝试执行

        } catch (const A2AException& e) {
            if (e.error_code() != ErrorCode::InternalError ||
                attempt == max_retries - 1) {
                throw;  // 不是内部错误或已达最大重试次数，重新抛出
            }

            // 内部错误，重试
            log_info("Retry {}/{} due to internal error",
                     attempt + 1, max_retries);
            std::this_thread::sleep_for(std::chrono::seconds(1 << attempt));
        }
    }
}

// 使用
auto result = retry_on_internal_error([&]() {
    return client.send_message(params);
});
```

---

### 7.3 与其他模块配合

#### 与JsonRpcResponse配合

```cpp
#include "a2a/core/jsonrpc_response.hpp"

JsonRpcResponse create_error_response(const A2AException& ex, const std::string& req_id) {
    return JsonRpcResponse::create_error(
        req_id,
        ex.error_code(),
        ex.what()
    );
}
```

---

#### 与HttpClient配合

```cpp
void A2AClient::Impl::send_rpc_request(const JsonRpcRequest& request) {
    HttpResponse http_resp = http_client_->post(url, request.to_json());

    if (http_resp.status_code != 200) {
        throw A2AException(
            "HTTP request failed with status " + std::to_string(http_resp.status_code),
            ErrorCode::InternalError,
            request.id()
        );
    }

    // 解析响应...
}
```

---

## 第八部分：常见问题和陷阱

### 8.1 常见错误

#### 错误1: 按值捕获异常

```cpp
// ❌ 错误：按值捕获会切片
try {
    throw A2AException("Error", ErrorCode::InternalError);
} catch (std::runtime_error e) {  // 按值，丢失A2A特有信息
    // e.error_code() 无法调用！
}

// ✓ 正确：按引用捕获
catch (const std::runtime_error& e) {
    // 可以dynamic_cast回A2AException
    if (const auto* a2a_ex = dynamic_cast<const A2AException*>(&e)) {
        auto code = a2a_ex->error_code();
    }
}

// ✓ 更好：直接捕获A2AException
catch (const A2AException& e) {
    auto code = e.error_code();
}
```

---

#### 错误2: 忘记检查request_id()是否为空

```cpp
// ❌ 危险：可能为空
try {
    process();
} catch (const A2AException& e) {
    log_error("Request {} failed", e.request_id());  // 可能是空字符串
}

// ✓ 安全：检查是否为空
catch (const A2AException& e) {
    std::string req_id = e.request_id().empty() ? "N/A" : e.request_id();
    log_error("Request {} failed", req_id);
}
```

---

#### 错误3: 在noexcept函数中抛异常

```cpp
// ❌ 错误：noexcept函数不应抛异常
void cleanup() noexcept {
    if (error) {
        throw A2AException("Cleanup failed", ...);  // 调用std::terminate()
    }
}

// ✓ 正确：捕获所有异常
void cleanup() noexcept {
    try {
        dangerous_operation();
    } catch (...) {
        // 记录日志但不抛出
        log_error("Cleanup failed");
    }
}
```

---

### 8.2 性能陷阱

#### 陷阱1: 使用异常做控制流

```cpp
// ❌ 不推荐：用异常做正常控制流
while (true) {
    try {
        auto task = get_next_task();
        process(task);
    } catch (const A2AException& e) {
        if (e.error_code() == ErrorCode::TaskNotFound) {
            break;  // 没有更多任务
        }
    }
}

// ✓ 推荐：用返回值
while (auto task_opt = get_next_task()) {
    process(*task_opt);
}
```

**原因:** 异常有性能开销（栈展开、异常对象构造等）

---

### 8.3 常见问题解答

**Q1: 什么时候应该抛出A2AException？**

A: 满足以下条件时抛出：

1. 错误属于A2A协议范畴
2. 可以用ErrorCode分类
3. 需要向上传播错误
4. 不是正常的控制流

**不应抛出的情况:**

- 参数验证（返回bool更好）
- 正常的"未找到"逻辑（std::optional更好）
- 性能敏感路径

---

**Q2: A2AException vs std::runtime_error，应该用哪个？**

A:

- **内部代码:** 优先使用A2AException（携带错误码）
- **无ErrorCode映射:** 使用std::runtime_error
- **捕获:** 两者都可捕获为std::runtime_error

---

**Q3: 如何在异常中添加更多上下文？**

A: 方法：

1. 在消息中包含详细信息
2. 使用request_id字段
3. 记录日志（不放在异常对象中）

```cpp
// 方法1: 详细消息
throw A2AException(
    "Failed to cancel task 'task-123': task already completed",
    ErrorCode::TaskNotCancelable
);

// 方法2: 日志+异常
log_context("user_id", user_id);
log_context("task_id", task_id);
throw A2AException("Task not cancelable", ErrorCode::TaskNotCancelable);
```

---

**Q4: 异常中的request_id和日志中的request_id如何同步？**

A: 推荐使用线程局部存储或请求上下文：

```cpp
// 请求上下文
thread_local std::string current_request_id;

void handle_request(const JsonRpcRequest& req) {
    current_request_id = req.id();  // 设置当前请求ID

    try {
        process(req);
    } catch (const std::exception& e) {
        throw A2AException(e.what(), ErrorCode::InternalError, current_request_id);
    }
}
```

---

## 第九部分：与其他模块的关系

### 9.1 上游依赖

**直接依赖:**

```
A2AException
    ↑
error_code.hpp (ErrorCode枚举)
    ↑
std::runtime_error (标准库)
```

---

### 9.2 下游使用方

**被以下场景使用:**

```
exception.hpp
    ↓
├─ a2a_client.cpp (网络错误、RPC错误)
├─ task_manager.cpp (任务操作错误)
├─ http_client.cpp (HTTP错误)
├─ jsonrpc_request/response (序列化错误)
└─ ... (几乎所有模块的错误处理)
```

---

### 9.3 协作场景

#### 场景: 完整的错误传播链

```
1. 底层：libcurl错误
   ↓
2. HttpClient捕获，抛A2AException(InternalError)
   ↓
3. A2AClient捕获，添加请求ID重新抛出
   ↓
4. 用户代码捕获，转为JSON-RPC错误响应
   ↓
5. 返回给客户端
```

**代码示例:**

```cpp
// 1. libcurl错误
CURLcode res = curl_easy_perform(curl);
if (res != CURLE_OK) {
    throw std::runtime_error(curl_easy_strerror(res));
}

// 2. HttpClient捕获
try {
    perform_request();
} catch (const std::exception& e) {
    throw A2AException("HTTP request failed", ErrorCode::InternalError);
}

// 3. A2AClient添加请求ID
try {
    send_http_request();
} catch (const A2AException& e) {
    throw A2AException(e.what(), e.error_code(), request_id);
}

// 4. 用户代码转JSON-RPC
catch (const A2AException& e) {
    return JsonRpcResponse::create_error(e.request_id(), e.error_code(), e.what());
}
```

---

## 第十部分：测试和调试

### 10.1 单元测试

```cpp
#include <gtest/gtest.h>
#include "a2a/core/exception.hpp"

// 测试1: 基础构造
TEST(A2AExceptionTest, BasicConstruction) {
    A2AException ex("Test error", ErrorCode::TaskNotFound);

    EXPECT_STREQ(ex.what(), "Test error");
    EXPECT_EQ(ex.error_code(), ErrorCode::TaskNotFound);
    EXPECT_TRUE(ex.request_id().empty());
}

// 测试2: 带请求ID的构造
TEST(A2AExceptionTest, ConstructionWithRequestId) {
    A2AException ex("Test error", ErrorCode::InvalidParams, "req-123");

    EXPECT_STREQ(ex.what(), "Test error");
    EXPECT_EQ(ex.error_code(), ErrorCode::InvalidParams);
    EXPECT_EQ(ex.request_id(), "req-123");
}

// 测试3: error_code_value()
TEST(A2AExceptionTest, ErrorCodeValue) {
    A2AException ex("Error", ErrorCode::InternalError);
    EXPECT_EQ(ex.error_code_value(), -32603);
}

// 测试4: 可转换为std::exception
TEST(A2AExceptionTest, ConvertibleToStdException) {
    try {
        throw A2AException("Error", ErrorCode::ParseError);
    } catch (const std::exception& e) {
        EXPECT_STREQ(e.what(), "Error");
    }
}

// 测试5: noexcept保证
TEST(A2AExceptionTest, NoexceptGuarantee) {
    A2AException ex("Error", ErrorCode::InternalError);

    EXPECT_TRUE(noexcept(ex.error_code()));
    EXPECT_TRUE(noexcept(ex.request_id()));
    EXPECT_TRUE(noexcept(ex.error_code_value()));
    EXPECT_TRUE(noexcept(ex.what()));
}
```

---

### 10.2 调试技巧

#### 技巧1: 自定义异常日志

```cpp
void log_exception(const A2AException& ex, const std::string& context = "") {
    std::ostringstream oss;
    oss << "[A2A Exception]" << std::endl
        << "  Context: " << (context.empty() ? "N/A" : context) << std::endl
        << "  Message: " << ex.what() << std::endl
        << "  Error Code: " << ex.error_code_value()
        << " (" << error_code_to_string(ex.error_code()) << ")" << std::endl
        << "  Request ID: " << (ex.request_id().empty() ? "N/A" : ex.request_id()) << std::endl;

    std::cerr << oss.str();
}

// 使用
try {
    process();
} catch (const A2AException& ex) {
    log_exception(ex, "Processing user request");
}
```

**输出:**

```
[A2A Exception]
  Context: Processing user request
  Message: Task not found
  Error Code: -32001 (Task not found)
  Request ID: req-456
```

---

#### 技巧2: 异常断点

```cpp
// 在调试器中设置条件断点
catch (const A2AException& e) {
    // 在这里设置断点，条件：e.error_code() == ErrorCode::InternalError
    handle_error(e);
}
```

---

## 第十一部分：扩展和演进

### 11.1 可扩展点

#### 扩展1: 添加堆栈追踪

```cpp
class A2AException : public std::runtime_error {
public:
    // ... 现有接口

    const std::vector<std::string>& stack_trace() const noexcept {
        return stack_trace_;
    }

private:
    std::vector<std::string> stack_trace_;  // 堆栈信息
};
```

---

#### 扩展2: 添加错误分类方法

```cpp
class A2AException : public std::runtime_error {
public:
    // ... 现有接口

    bool is_client_error() const noexcept {
        return error_code_ == ErrorCode::ParseError ||
               error_code_ == ErrorCode::InvalidRequest ||
               error_code_ == ErrorCode::InvalidParams;
    }

    bool is_retryable() const noexcept {
        return error_code_ == ErrorCode::InternalError;
    }
};
```

---

### 11.2 未来改进方向

#### 改进1: 结构化错误数据

```cpp
class A2AException : public std::runtime_error {
public:
    // 添加结构化数据字段
    void set_data(const json& data) { data_ = data; }
    const json& data() const noexcept { return data_; }

private:
    json data_;  // JSON格式的附加数据
};
```

---

### 11.3 版本兼容性

**向后兼容策略:**

- 新增成员函数：向后兼容
- 修改构造函数签名：破坏性变更（需要主版本升级）
- 修改继承关系：破坏性变更

---

## 第十二部分：面试八股文

### 12.1 基础概念题

**Q1: A2AException的核心职责是什么？**

A: A2AException是A2A协议的异常类，核心职责包括：

1. 封装错误信息（消息、错误码、请求ID）
2. 集成C++标准异常体系（继承std::runtime_error）
3. 提供结构化的错误信息访问
4. 支持异常传播和捕获

在架构中，它是所有A2A错误的统一表示形式。

---

### 12.2 C++语言特性题

**Q1: 为什么A2AException继承std::runtime_error而不是std::exception？**

A:

**选择std::runtime_error的原因:**

1. **语义匹配:** A2A错误是运行时发生的（网络、数据等）
2. **提供what():** 无需自己实现错误消息存储和what()方法
3. **标准兼容:** 可被捕获为std::runtime_error或std::exception

**std::runtime_error vs std::logic_error:**

- runtime_error: 运行时才能检测的错误（外部条件）→ A2A
- logic_error: 编程逻辑错误（断言失败等）→ 不适用

---

**Q2: 为什么所有getter都标记为noexcept？**

A:

**原因:**

1. **异常安全:** 异常对象的访问器不应再抛异常
2. **性能优化:** 编译器可优化noexcept函数
3. **标准一致:** std::exception::what()是noexcept
4. **析构安全:** 可在析构函数中安全调用

**如果不是noexcept的风险:**

```cpp
A2AException ex(...);
try {
    log(ex.what());  // what()抛异常
} catch (...) {
    // 异常处理中又异常，逻辑混乱
}
```

---

### 12.3 设计模式题

**Q1: A2AException使用了哪些设计模式？**

A:

**1. 异常继承体系 (Exception Hierarchy)**

- 继承std::runtime_error
- 可按层次捕获

**2. 上下文携带者 (Context Carrier)**

- 携带ErrorCode、request_id
- 提供丰富的错误上下文

**3. 值对象 (Value Object)**

- 不可变（无setter）
- 线程安全

---

### 12.4 错误处理题

**Q1: 什么时候应该使用异常，什么时候使用错误码？**

A:

**使用异常:**

- 异常情况（不是正常流程）
- 需要传播多层
- 错误无法立即处理
- 示例：网络错误、JSON解析失败

**使用错误码/Optional:**

- 预期的失败情况
- 性能敏感路径
- 可立即处理的错误
- 示例：查找可能不存在的元素

**A2A的选择:**

- 内部使用异常
- RPC层转为错误码

---

### 12.5 实战题

**Q1: 如何设计异常安全的代码？**

A:

**基本保证 (Basic Guarantee):**

```cpp
void process() {
    Resource r(acquire());  // RAII
    dangerous_operation();
    // 即使抛异常，r也会自动释放
}
```

**强保证 (Strong Guarantee):**

```cpp
void update(Data& data) {
    Data backup = data;  // 备份
    try {
        modify(data);
    } catch (...) {
        data = backup;  // 回滚
        throw;
    }
}
```

**不抛保证 (No-throw Guarantee):**

```cpp
int get_value() noexcept {
    return value_;  // 简单操作，不抛异常
}
```

---

## 第十三部分：参考资料

### 13.1 相关标准和规范

- [C++ Exception Handling](https://en.cppreference.com/w/cpp/language/exceptions)
- [std::runtime_error](https://en.cppreference.com/w/cpp/error/runtime_error)
- [Exception Safety](https://en.cppreference.com/w/cpp/language/exceptions#Exception_safety)

### 13.2 相关代码

- **本模块:** `a2a/include/a2a/core/exception.hpp`
- **错误码:** `a2a/include/a2a/core/error_code.hpp`
- **使用示例:** `a2a/src/core/a2a_client.cpp`

### 13.3 进一步阅读

- Effective C++ (Item 13-15: Exception handling)
- C++ Coding Standards (Exception safety)
- More Effective C++ (Exceptions)

---

**文档版本:** v1.0  
**最后更新:** 2026-02-04  
**作者:** AI Assistant  
**适用A2A版本:** v0.3.0
