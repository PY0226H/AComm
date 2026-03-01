# error_code.hpp 模块详解 (Part 2)

> 续前文 [Part 1](./02_error_code_explanation_part1.md)

---

## 第六部分：设计模式和最佳实践

### 6.1 使用的设计模式

#### 模式1: 枚举作为错误分类器 (Enumeration Pattern)

**应用:**

```cpp
enum class ErrorCode : int32_t {
    ParseError = -32700,
    // ...
};
```

**优点:**

- 类型安全：无法传入任意整数
- 自文档化：枚举名就是错误含义
- 编译时检查：拼写错误会被发现

---

#### 模式2: 策略模式的变体 (错误码映射)

**实现:**

```cpp
const char* error_code_to_string(ErrorCode code) {
    switch (code) {
        case ErrorCode::ParseError: return "Parse error";
        // ...
    }
}
```

**特点:**

- 集中化的映射逻辑
- 易于维护和扩展
- 单一数据源（single source of truth）

---

### 6.2 编码最佳实践

#### 实践1: 显式指定底层类型

```cpp
enum class ErrorCode : int32_t {  // 显式指定为int32_t
    // ...
};
```

**理由:**

- 确保跨平台一致性（int大小可能不同）
- 符合JSON-RPC规范（整数类型）
- 明确内存占用（4字节）

---

#### 实践2: 错误码分组

```cpp
// JSON-RPC standard errors
ParseError = -32700,
// ...

// A2A specific errors
TaskNotFound = -32001,
// ...
```

**理由:**

- 提高代码可读性
- 区分标准错误和自定义错误
- 便于未来扩展

---

#### 实践3: 提供default分支

```cpp
switch (code) {
    // ... 所有case
    default:
        return "Unknown error";  // 兜底处理
}
```

**理由:**

- 防止未来新增错误码时遗漏映射
- 提供安全的降级行为
- 避免返回nullptr导致崩溃

---

### 6.3 SOLID原则应用

#### S - 单一职责原则 ✓

- `error_code.hpp`只负责错误码定义
- 不涉及异常抛出、错误处理、日志记录

#### O - 开闭原则 ⚠️

- 新增错误码需要修改代码
- 但这是类型系统的固有限制
- 通过注释预留扩展空间

#### I - 接口隔离原则 ✓

- 只提供必需的错误码和转换函数
- 没有多余的接口

---

## 第七部分：使用示例

### 7.1 基本使用场景

#### 示例1: 在异常中使用

```cpp
#include "a2a/core/error_code.hpp"
#include "a2a/core/exception.hpp"

// 抛出异常并携带错误码
void process_request(const std::string& json_str) {
    try {
        json j = json::parse(json_str);
    } catch (const json::parse_error& e) {
        throw A2AException("JSON parse failed", ErrorCode::ParseError);
    }
}

// 捕获并处理
try {
    process_request(user_input);
} catch (const A2AException& e) {
    std::cerr << "Error [" << static_cast<int>(e.error_code()) << "]: "
              << error_code_to_string(e.error_code()) << std::endl;
    // 输出: Error [-32700]: Parse error
}
```

---

#### 示例2: 在JSON-RPC响应中使用

```cpp
#include "a2a/core/jsonrpc_response.hpp"

// 创建错误响应
JsonRpcError error{
    .code = static_cast<int32_t>(ErrorCode::TaskNotFound),
    .message = error_code_to_string(ErrorCode::TaskNotFound),
    .data = "Task ID: task-123"
};

JsonRpcResponse response("req-001", error);

// 序列化为JSON
std::string json = response.to_json();
```

**JSON输出:**

```json
{
  "jsonrpc": "2.0",
  "id": "req-001",
  "error": {
    "code": -32001,
    "message": "Task not found",
    "data": "Task ID: task-123"
  }
}
```

---

#### 示例3: 错误码分类处理

```cpp
void handle_error(const A2AException& e) {
    ErrorCode code = e.error_code();

    // 区分客户端错误和服务端错误
    if (code == ErrorCode::ParseError ||
        code == ErrorCode::InvalidRequest ||
        code == ErrorCode::InvalidParams) {
        // 客户端错误 - 返回400
        log_info("Client error: {}", error_code_to_string(code));
        return 400;
    } else if (code == ErrorCode::InternalError) {
        // 服务端错误 - 返回500
        log_error("Server error: {}", error_code_to_string(code));
        alert_ops_team();
        return 500;
    } else {
        // 业务错误 - 返回200但包含错误信息
        return 200;
    }
}
```

---

### 7.2 边界情况处理

#### 边界1: 未知错误码

```cpp
ErrorCode unknown_code = static_cast<ErrorCode>(-99999);
const char* desc = error_code_to_string(unknown_code);
// desc = "Unknown error"

// 建议：记录日志以便调试
log_warning("Unknown error code: {}", static_cast<int>(unknown_code));
```

---

#### 边界2: 错误码转换为整数

```cpp
ErrorCode code = ErrorCode::TaskNotFound;

// 显式转换（推荐）
int32_t code_value = static_cast<int32_t>(code);
std::cout << "Error code: " << code_value << std::endl;
// 输出: Error code: -32001

// 在JSON中使用
json j;
j["error"]["code"] = static_cast<int32_t>(code);
```

---

### 7.3 错误处理策略

#### 策略1: 分层错误处理

```cpp
// 底层：抛出详细异常
void database_query() {
    if (connection_lost) {
        throw DatabaseException("Connection lost");
    }
}

// 中层：转换为A2A错误
void get_task(const std::string& task_id) {
    try {
        return database_query();
    } catch (const DatabaseException& e) {
        throw A2AException("Database error", ErrorCode::InternalError);
    }
}

// 顶层：返回JSON-RPC错误
JsonRpcResponse handle_request(const JsonRpcRequest& req) {
    try {
        return process(req);
    } catch (const A2AException& e) {
        return JsonRpcResponse::create_error(
            req.id(),
            e.error_code(),
            error_code_to_string(e.error_code())
        );
    }
}
```

---

#### 策略2: 重试策略

```cpp
A2AResponse send_with_retry(const MessageSendParams& params, int max_retries = 3) {
    for (int i = 0; i < max_retries; ++i) {
        try {
            return client.send_message(params);
        } catch (const A2AException& e) {
            ErrorCode code = e.error_code();

            // 可重试的错误
            if (code == ErrorCode::InternalError) {
                log_info("Retry {}/{} due to internal error", i+1, max_retries);
                std::this_thread::sleep_for(std::chrono::seconds(1 << i));
                continue;
            }

            // 不可重试的错误
            if (code == ErrorCode::InvalidParams ||
                code == ErrorCode::MethodNotFound) {
                log_error("Non-retryable error: {}", error_code_to_string(code));
                throw;
            }
        }
    }
    throw A2AException("Max retries exceeded", ErrorCode::InternalError);
}
```

---

## 第八部分：常见问题和陷阱

### 8.1 常见错误

#### 错误1: 使用整数而非枚举

```cpp
// ❌ 错误写法
throw A2AException("Error", -32001);  // 编译错误：期望ErrorCode

// ✓ 正确写法
throw A2AException("Error", ErrorCode::TaskNotFound);
```

---

#### 错误2: 忘记处理Unknown error

```cpp
// ❌ 危险写法
const char* desc = error_code_to_string(code);
// 假设desc永远不是"Unknown error"

// ✓ 安全写法
const char* desc = error_code_to_string(code);
if (std::strcmp(desc, "Unknown error") == 0) {
    log_warning("Unexpected error code: {}", static_cast<int>(code));
}
```

---

#### 错误3: 错误码范围冲突

```cpp
// ❌ 错误：使用了JSON-RPC保留的范围
enum class MyErrorCode : int32_t {
    CustomError = -32650  // 与InvalidRequest接近，可能冲突
};

// ✓ 正确：使用实现层范围
enum class MyErrorCode : int32_t {
    CustomError = -32010  // 安全的自定义范围
};
```

---

### 8.2 性能陷阱

#### 陷阱1: 频繁字符串比较

```cpp
// ❌ 低效
for (auto& error : errors) {
    if (error_code_to_string(error.code) == "Task not found") {
        // ...
    }
}

// ✓ 高效：直接比较枚举
for (auto& error : errors) {
    if (error.code == ErrorCode::TaskNotFound) {
        // ...
    }
}
```

---

### 8.3 常见问题解答

**Q1: 为什么错误码是负数？**

A: JSON-RPC 2.0规范要求错误码必须是负整数，以区别于：

- HTTP状态码（正数）
- 业务成功代码（正数或0）
- 保持与标准的兼容性

---

**Q2: 如何新增自定义错误码？**

A: 步骤如下：

1. 在enum定义中添加新值（使用-32006或更小的值）
2. 在`error_code_to_string`中添加对应case
3. 更新文档说明新错误的含义和使用场景

```cpp
// 1. 添加枚举值
enum class ErrorCode : int32_t {
    // ... 现有错误码
    QuotaExceeded = -32006  // 新增
};

// 2. 添加映射
const char* error_code_to_string(ErrorCode code) {
    switch (code) {
        // ... 现有case
        case ErrorCode::QuotaExceeded:
            return "Quota exceeded";
    }
}
```

---

**Q3: ParseError和InvalidRequest有什么区别？**

A:

- **ParseError**: JSON本身格式错误，无法解析
  - 例如：`{"key": "value`（缺少闭合括号）
- **InvalidRequest**: JSON合法，但不符合JSON-RPC 2.0规范
  - 例如：`{"method": "test"}`（缺少jsonrpc字段）

---

**Q4: 错误码可以自定义吗？**

A:

- ✅ 可以在-32000到-32099范围内自定义
- ❌ 不要使用-32700到-32600（JSON-RPC标准保留）
- ✅ 确保不与现有A2A错误码冲突

---

**Q5: 如何国际化错误消息？**

A: 当前`error_code_to_string`返回英文，国际化方案：

```cpp
class ErrorMessageProvider {
    std::map<std::string, std::map<ErrorCode, std::string>> messages_;

public:
    std::string get_message(ErrorCode code, const std::string& lang = "en") {
        if (messages_[lang].count(code)) {
            return messages_[lang][code];
        }
        return error_code_to_string(code);  // 降级到英文
    }
};

// 使用
ErrorMessageProvider provider;
provider.load("zh-CN", {
    {ErrorCode::TaskNotFound, "任务未找到"},
    {ErrorCode::InvalidParams, "参数无效"}
});

std::string msg = provider.get_message(ErrorCode::TaskNotFound, "zh-CN");
// msg = "任务未找到"
```

---

## 第九部分：与其他模块的关系

### 9.1 上游依赖

**直接依赖:**

```
error_code.hpp
    ↑
C++ 标准库 (cstdint)
```

**特点:**

- ✅ 零项目内部依赖
- ✅ 极简依赖（只有cstdint）

---

### 9.2 下游使用方

**被以下模块使用:**

```
error_code.hpp
    ↓
├─ exception.hpp (A2AException携带ErrorCode)
├─ jsonrpc_response.hpp (JsonRpcError使用错误码)
├─ a2a_client.cpp (异常处理)
├─ task_manager.cpp (任务错误)
└─ ... (所有错误处理位置)
```

---

### 9.3 协作场景

#### 场景1: 客户端请求错误处理

```
用户代码
  ↓
A2AClient.send_message()
  ↓
HttpClient.post()  → 网络错误
  ↓
抛出 A2AException(ErrorCode::InternalError)
  ↓
用户捕获异常
  ↓
error_code_to_string() 获取描述
  ↓
显示错误消息给用户
```

---

#### 场景2: 服务端错误响应

```
收到请求
  ↓
JsonRpcRequest.from_json()  → JSON无效
  ↓
抛出异常(ErrorCode::ParseError)
  ↓
TaskManager捕获
  ↓
JsonRpcResponse.create_error(ErrorCode::ParseError)
  ↓
返回JSON-RPC错误响应
```

---

## 第十部分：测试和调试

### 10.1 单元测试建议

```cpp
#include <gtest/gtest.h>
#include "a2a/core/error_code.hpp"

// 测试1: 错误码值正确
TEST(ErrorCodeTest, StandardErrorCodes) {
    EXPECT_EQ(static_cast<int32_t>(ErrorCode::ParseError), -32700);
    EXPECT_EQ(static_cast<int32_t>(ErrorCode::InvalidRequest), -32600);
    EXPECT_EQ(static_cast<int32_t>(ErrorCode::MethodNotFound), -32601);
}

// 测试2: A2A错误码值正确
TEST(ErrorCodeTest, A2AErrorCodes) {
    EXPECT_EQ(static_cast<int32_t>(ErrorCode::TaskNotFound), -32001);
    EXPECT_EQ(static_cast<int32_t>(ErrorCode::TaskNotCancelable), -32002);
}

// 测试3: 错误描述正确
TEST(ErrorCodeTest, ErrorDescriptions) {
    EXPECT_STREQ(error_code_to_string(ErrorCode::ParseError), "Parse error");
    EXPECT_STREQ(error_code_to_string(ErrorCode::TaskNotFound), "Task not found");
}

// 测试4: 未知错误码
TEST(ErrorCodeTest, UnknownErrorCode) {
    ErrorCode unknown = static_cast<ErrorCode>(-99999);
    EXPECT_STREQ(error_code_to_string(unknown), "Unknown error");
}

// 测试5: 所有错误码都有描述
TEST(ErrorCodeTest, AllCodesHaveDescriptions) {
    std::vector<ErrorCode> all_codes = {
        ErrorCode::ParseError,
        ErrorCode::InvalidRequest,
        ErrorCode::MethodNotFound,
        ErrorCode::InvalidParams,
        ErrorCode::InternalError,
        ErrorCode::TaskNotFound,
        ErrorCode::TaskNotCancelable,
        ErrorCode::UnsupportedOperation,
        ErrorCode::ContentTypeNotSupported,
        ErrorCode::PushNotificationNotSupported
    };

    for (auto code : all_codes) {
        const char* desc = error_code_to_string(code);
        EXPECT_STRNE(desc, "Unknown error");
        EXPECT_GT(std::strlen(desc), 0);
    }
}
```

---

### 10.2 调试技巧

#### 技巧1: 打印错误码和描述

```cpp
void log_error(ErrorCode code, const std::string& context) {
    std::cerr << "[ERROR] "
              << "Code: " << static_cast<int32_t>(code)
              << " (" << error_code_to_string(code) << ") "
              << "Context: " << context
              << std::endl;
}

// 使用
try {
    process();
} catch (const A2AException& e) {
    log_error(e.error_code(), e.what());
    // 输出: [ERROR] Code: -32001 (Task not found) Context: Task ID invalid
}
```

---

#### 技巧2: 错误统计

```cpp
class ErrorStatistics {
    std::map<ErrorCode, int> error_counts_;

public:
    void record(ErrorCode code) {
        error_counts_[code]++;
    }

    void print_stats() {
        std::cout << "Error Statistics:" << std::endl;
        for (const auto& [code, count] : error_counts_) {
            std::cout << "  " << error_code_to_string(code)
                      << ": " << count << std::endl;
        }
    }
};

// 使用
ErrorStatistics stats;
stats.record(ErrorCode::TaskNotFound);
stats.record(ErrorCode::InvalidParams);
stats.record(ErrorCode::TaskNotFound);
stats.print_stats();
// 输出:
// Error Statistics:
//   Task not found: 2
//   Invalid params: 1
```

---

## 第十一部分：扩展和演进

### 11.1 可扩展点

#### 扩展点1: 新增错误码

当前使用-32001到-32005，可扩展到-32099：

```cpp
enum class ErrorCode : int32_t {
    // ... 现有错误码

    // 新增错误码（预留）
    RateLimitExceeded = -32006,
    AuthenticationRequired = -32007,
    PermissionDenied = -32008
};
```

---

#### 扩展点2: 错误分类

可以添加辅助函数判断错误类型：

```cpp
bool is_client_error(ErrorCode code) {
    return code == ErrorCode::ParseError ||
           code == ErrorCode::InvalidRequest ||
           code == ErrorCode::InvalidParams;
}

bool is_server_error(ErrorCode code) {
    return code == ErrorCode::InternalError;
}

bool is_not_found_error(ErrorCode code) {
    return code == ErrorCode::TaskNotFound ||
           code == ErrorCode::MethodNotFound;
}
```

---

### 11.2 未来改进方向

#### 改进1: 结构化错误信息

```cpp
struct ErrorInfo {
    ErrorCode code;
    std::string message;
    std::string description;
    bool is_retryable;
    int http_status;
};

const ErrorInfo& get_error_info(ErrorCode code) {
    static const std::map<ErrorCode, ErrorInfo> error_infos = {
        {ErrorCode::TaskNotFound, {
            .code = ErrorCode::TaskNotFound,
            .message = "Task not found",
            .description = "The requested task does not exist",
            .is_retryable = false,
            .http_status = 404
        }},
        // ...
    };
    return error_infos.at(code);
}
```

---

#### 改进2: 错误码本地化

支持多语言错误消息：

```cpp
const char* error_code_to_string(ErrorCode code, const std::string& locale = "en") {
    // 实现多语言支持
}
```

---

### 11.3 版本兼容性

**向后兼容策略:**

- 新增错误码：向后兼容（旧客户端视为Unknown error）
- 修改错误码值：破坏性变更（需要主版本升级）
- 修改错误描述：兼容（仅影响显示）

---

## 第十二部分：面试八股文

### 12.1 基础概念题

**Q1: A2A协议定义了哪些错误码？它们的作用是什么？**

A: A2A错误码分为两类：

**JSON-RPC标准错误（5个）:**

- ParseError (-32700): JSON解析错误
- InvalidRequest (-32600): 请求格式不符合规范
- MethodNotFound (-32601): 方法不存在
- InvalidParams (-32602): 参数无效
- InternalError (-32603): 服务器内部错误

**A2A扩展错误（5个）:**

- TaskNotFound (-32001): 任务不存在
- TaskNotCancelable (-32002): 任务不可取消
- UnsupportedOperation (-32003): 不支持的操作
- ContentTypeNotSupported (-32004): 内容类型不支持
- PushNotificationNotSupported (-32005): 推送通知不支持

作用：标准化错误分类，提供统一的错误处理机制。

---

### 12.2 设计决策题

**Q1: 为什么error_code_to_string返回const char\*而不是std::string？**

A: 性能和设计考虑：

**返回const char\*的优点:**

1. 零开销：字符串字面量，无内存分配
2. 编译时常量：存储在只读数据段
3. inline友好：简单类型易于内联优化

**返回std::string的缺点:**

1. 需要动态内存分配
2. 每次调用都创建新对象
3. 增加函数调用开销

**权衡:**

- 错误描述是静态的，不需要动态构造
- 调用频率可能很高（错误处理路径）
- 返回const char\*是最优选择

---

### 12.3 协议规范题

**Q1: JSON-RPC 2.0对错误码有什么规定？A2A如何遵循？**

A:

**JSON-RPC 2.0规范:**

- 错误码必须是整数
- -32768到-32000为预留范围
- -32700到-32600为标准错误
- -32000到-32099为实现层自定义范围

**A2A遵循方式:**

1. 使用int32_t作为底层类型
2. 标准错误使用规范定义的值（-32700等）
3. 自定义错误使用-32001到-32005（实现层范围）
4. 保持错误码为负数

---

### 12.4 错误处理题

**Q1: 如何区分可重试和不可重试的错误？**

A:

**不可重试错误（客户端问题）:**

- ParseError: JSON格式错误
- InvalidRequest: 请求格式错误
- InvalidParams: 参数错误
- MethodNotFound: 方法不存在

→ 重试无意义，需要修正请求

**可重试错误（临时性问题）:**

- InternalError: 服务器临时故障
- 某些网络错误

→ 可以使用指数退避重试

**实现:**

```cpp
bool is_retryable(ErrorCode code) {
    return code == ErrorCode::InternalError;
}
```

---

### 12.5 实现细节题

**Q1: switch-case如何被编译器优化？**

A:

**编译器优化:**

```cpp
// 源代码
switch (code) {
    case ErrorCode::ParseError: return "Parse error";
    case ErrorCode::TaskNotFound: return "Task not found";
    // ...
}

// 可能优化为跳转表
static const char* table[] = {
    [-32700] = "Parse error",
    [-32001] = "Task not found",
    // ...
};
return table[code];
```

**性能特点:**

- 时间复杂度：O(1)
- 比if-else快（O(n)）
- 比哈希表简单且快

---

## 第十三部分：参考资料

### 13.1 相关标准和规范

- [JSON-RPC 2.0 Specification](https://www.jsonrpc.org/specification) - 错误码规范
- [A2A Protocol Documentation](../../a2a-protocol.md) - 错误处理章节
- [HTTP Status Codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status) - 对比参考

### 13.2 相关代码

- **本模块:** `a2a/include/a2a/core/error_code.hpp`
- **异常类:** `a2a/include/a2a/core/exception.hpp`
- **JSON-RPC响应:** `a2a/include/a2a/core/jsonrpc_response.hpp`

### 13.3 进一步阅读

- Effective C++ (Item 2: Prefer enum class)
- JSON-RPC 2.0规范深度解读
- 分布式系统中的错误处理最佳实践

---

**文档版本:** v1.0 (Part 2/2)  
**最后更新:** 2026-02-04  
**作者:** AI Assistant  
**适用A2A版本:** v0.3.0
