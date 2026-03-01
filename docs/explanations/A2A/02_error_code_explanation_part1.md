# error_code.hpp 模块详解 (Part 1)

> **模块位置**: Core Layer (核心层)  
> **文件路径**: `a2a/include/a2a/core/error_code.hpp`  
> **文件大小**: 57 行  
> **配对文件**: 无（仅头文件）

---

## 第一部分：模块概述

### 1.1 模块定位和作用

`error_code.hpp` 是A2A协议的**错误码定义模块**，定义了所有可能的错误类型。

**核心职责:**

- 定义符合JSON-RPC 2.0规范的标准错误码
- 定义A2A协议特有的扩展错误码
- 提供错误码到描述字符串的转换函数
- 为异常处理和错误传播提供统一的错误分类

**解决的问题:**

- 标准化错误分类，避免使用任意的错误码
- 提供人类可读的错误描述
- 遵循JSON-RPC 2.0规范，确保协议兼容性
- 区分系统级错误和业务级错误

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
│      ┌──────────────┐  ← 你在这里        │
│      │error_code.hpp│                   │
│      └──────────────┘                   │
│           ↓                             │
│      exception.hpp                      │
└─────────────────────────────────────────┘
```

**重要性级别:** ⭐⭐⭐⭐⭐ (基础)  
错误处理的基石，被异常类和所有错误处理逻辑使用。

---

### 1.2 前置知识要求

**必须掌握:**

- C++ `enum class` (强类型枚举)
- JSON-RPC 2.0协议基础
- 错误码的概念

**推荐了解:**

- HTTP状态码体系
- 异常处理机制
- inline函数的作用

**无需了解:**

- 复杂的错误恢复策略
- 分布式系统的错误传播

---

### 1.3 模块依赖关系

**依赖关系:**

```
标准库 (cstdint)
    ↓
error_code.hpp (本模块) ← 零项目内部依赖
    ↓
exception.hpp, jsonrpc_response.hpp, ... (所有错误处理模块)
```

**特点:**

- ✅ **零项目内部依赖** - 只依赖C++标准库
- ✅ **被异常类使用** - A2AException携带ErrorCode
- ✅ **被RPC响应使用** - JsonRpcResponse包含错误码

---

## 第二部分：核心概念和术语

### 2.1 领域概念

#### 概念1: JSON-RPC 2.0标准错误码

**定义:** JSON-RPC 2.0规范预定义的标准错误码范围

**标准错误码范围:** `-32768` 到 `-32000`

**A2A使用的标准错误码:**

| 错误码 | 名称           | 含义         | 触发场景                   |
| ------ | -------------- | ------------ | -------------------------- |
| -32700 | ParseError     | JSON解析错误 | 接收到无效的JSON           |
| -32600 | InvalidRequest | 无效请求     | 请求格式不符合JSON-RPC规范 |
| -32601 | MethodNotFound | 方法未找到   | 调用不存在的方法           |
| -32602 | InvalidParams  | 参数无效     | 参数类型或值不合法         |
| -32603 | InternalError  | 内部错误     | 服务器内部错误             |

---

#### 概念2: A2A扩展错误码

**定义:** A2A协议定义的业务特定错误码

**扩展错误码范围:** `-32099` 到 `-32000` (JSON-RPC保留给实现层使用)

**A2A扩展错误码:**

| 错误码 | 名称                         | 含义             | 业务场景             |
| ------ | ---------------------------- | ---------------- | -------------------- |
| -32001 | TaskNotFound                 | 任务不存在       | 查询不存在的任务ID   |
| -32002 | TaskNotCancelable            | 任务无法取消     | 尝试取消已完成的任务 |
| -32003 | UnsupportedOperation         | 不支持的操作     | Agent不支持某功能    |
| -32004 | ContentTypeNotSupported      | 不支持的内容类型 | 文件类型不被接受     |
| -32005 | PushNotificationNotSupported | 不支持推送通知   | Agent不支持推送功能  |

---

#### 概念3: 错误码的负数约定

**为什么使用负数？**

- JSON-RPC 2.0规范规定错误码必须是负整数
- 避免与HTTP状态码（正数）混淆
- 遵循行业标准，提高兼容性

---

### 2.2 关键术语表

| 术语       | 英文           | 定义               | 使用场景           |
| ---------- | -------------- | ------------------ | ------------------ |
| 错误码     | ErrorCode      | 标识错误类型的整数 | 异常、RPC响应      |
| 解析错误   | ParseError     | JSON格式错误       | 请求体不是合法JSON |
| 无效请求   | InvalidRequest | 请求格式错误       | 缺少必需字段       |
| 方法未找到 | MethodNotFound | RPC方法不存在      | 调用未实现的方法   |
| 参数无效   | InvalidParams  | 参数不合法         | 类型错误或值超范围 |
| 内部错误   | InternalError  | 服务器异常         | 未预期的系统错误   |

---

## 第三部分：数据结构详解

### 3.1 枚举类型: ErrorCode

**完整定义:**

```cpp
enum class ErrorCode : int32_t {
    // JSON-RPC standard errors (-32700 ~ -32603)
    ParseError = -32700,
    InvalidRequest = -32600,
    MethodNotFound = -32601,
    InvalidParams = -32602,
    InternalError = -32603,

    // A2A specific errors (-32001 ~ -32005)
    TaskNotFound = -32001,
    TaskNotCancelable = -32002,
    UnsupportedOperation = -32003,
    ContentTypeNotSupported = -32004,
    PushNotificationNotSupported = -32005
};
```

**底层类型:** `int32_t` (32位有符号整数)

**选择int32_t的理由:**

- JSON-RPC 2.0要求错误码是整数
- int32_t确保跨平台一致性
- 足够的范围表示所有错误码

---

### 3.2 标准错误码详解

#### 错误1: ParseError (-32700)

**定义:** JSON解析失败

**典型场景:**

```json
// 请求体
{"jsonrpc": "2.0", "method": "test"  // 缺少闭合括号
```

**触发条件:**

- JSON格式不合法（缺少引号、括号不匹配等）
- 编码问题（非UTF-8）
- 请求体为空或截断

**处理建议:**

- 返回HTTP 400 Bad Request
- 记录原始请求体用于调试
- 不重试（客户端问题）

**示例:**

```cpp
try {
    json j = json::parse(request_body);
} catch (const json::parse_error& e) {
    throw A2AException("JSON parse error", ErrorCode::ParseError);
}
```

---

#### 错误2: InvalidRequest (-32600)

**定义:** JSON-RPC请求格式不符合规范

**典型场景:**

```json
// 缺少必需字段
{ "method": "test" } // 缺少jsonrpc字段
```

**触发条件:**

- 缺少`jsonrpc`字段
- `jsonrpc`字段值不是"2.0"
- 缺少`method`字段
- 字段类型错误（如method是数字而非字符串）

**与ParseError的区别:**

- ParseError: JSON语法错误
- InvalidRequest: JSON合法但不符合JSON-RPC规范

**示例:**

```cpp
if (!request.has_field("jsonrpc")) {
    throw A2AException("Missing jsonrpc field", ErrorCode::InvalidRequest);
}
if (request["jsonrpc"] != "2.0") {
    throw A2AException("Invalid jsonrpc version", ErrorCode::InvalidRequest);
}
```

---

#### 错误3: MethodNotFound (-32601)

**定义:** 请求的RPC方法不存在

**典型场景:**

```json
{
  "jsonrpc": "2.0",
  "method": "task/delete", // A2A不支持此方法
  "id": "1"
}
```

**A2A支持的方法:**

- `message/send`
- `message/stream`
- `tasks/get`
- `tasks/cancel`

**处理建议:**

- 检查方法名拼写
- 查看Agent Card确认支持的方法
- 考虑功能降级（使用替代方法）

**示例:**

```cpp
if (!A2AMethods::is_valid_method(method)) {
    throw A2AException("Method not found: " + method,
                      ErrorCode::MethodNotFound);
}
```

---

#### 错误4: InvalidParams (-32602)

**定义:** 方法参数无效

**典型场景:**

```json
{
  "method": "tasks/get",
  "params": {
    "id": 123 // 应该是字符串而非数字
  }
}
```

**触发条件:**

- 参数类型错误
- 缺少必需参数
- 参数值超出有效范围
- 业务规则验证失败

**示例:**

```cpp
if (!params.has_field("id")) {
    throw A2AException("Missing required param: id",
                      ErrorCode::InvalidParams);
}
if (!params["id"].is_string()) {
    throw A2AException("Param 'id' must be string",
                      ErrorCode::InvalidParams);
}
```

---

#### 错误5: InternalError (-32603)

**定义:** 服务器内部错误

**典型场景:**

- 数据库连接失败
- 内存不足
- 依赖服务不可用
- 未捕获的异常

**特点:**

- 客户端无法修复
- 需要服务端排查
- 通常应该记录详细日志

**处理建议:**

- 返回HTTP 500 Internal Server Error
- 记录完整堆栈信息
- 告警通知运维人员
- 考虑降级或熔断

**示例:**

```cpp
try {
    process_task(task);
} catch (const std::exception& e) {
    log_error("Unexpected error: {}", e.what());
    throw A2AException("Internal server error",
                      ErrorCode::InternalError);
}
```

---

### 3.3 A2A扩展错误码详解

#### 错误6: TaskNotFound (-32001)

**定义:** 请求的任务不存在

**典型场景:**

```cpp
AgentTask task = client.get_task("non-existent-task-id");
// 抛出 A2AException with ErrorCode::TaskNotFound
```

**触发条件:**

- 任务ID不存在
- 任务已被删除
- 任务ID拼写错误
- 访问其他用户的任务（权限问题也可能返回此错误）

**处理建议:**

```cpp
try {
    auto task = task_store->get_task(task_id);
} catch (const A2AException& e) {
    if (e.error_code() == ErrorCode::TaskNotFound) {
        // 可能是用户输入错误，提示重新输入
        return "Task not found. Please check the task ID.";
    }
}
```

---

#### 错误7: TaskNotCancelable (-32002)

**定义:** 任务处于不可取消的状态

**典型场景:**

```cpp
AgentTask task;
task.set_status(TaskState::Completed);

// 尝试取消已完成的任务
client.cancel_task(task.id());
// 抛出 A2AException with ErrorCode::TaskNotCancelable
```

**可取消/不可取消状态:**

```
可取消:
- Submitted (已提交)
- Running (运行中)

不可取消:
- Completed (已完成)
- Failed (已失败)
- Canceled (已取消)
- Rejected (已拒绝)
```

**处理建议:**

```cpp
if (task.is_terminal()) {
    throw A2AException("Cannot cancel terminal task",
                      ErrorCode::TaskNotCancelable);
}
```

---

#### 错误8: UnsupportedOperation (-32003)

**定义:** Agent不支持请求的操作

**典型场景:**

- Agent不支持流式响应，但收到`message/stream`请求
- Agent不支持文件上传，但消息包含FilePart
- Agent不支持某种输入模式

**使用AgentCard声明能力:**

```cpp
AgentCard card;
card.set_capabilities({
    .streaming = false,  // 不支持流式
    .task_management = true
});
```

**示例:**

```cpp
if (method == "message/stream" && !agent_card.capabilities().streaming) {
    throw A2AException("Streaming not supported",
                      ErrorCode::UnsupportedOperation);
}
```

---

#### 错误9: ContentTypeNotSupported (-32004)

**定义:** 不支持的内容类型

**典型场景:**

```cpp
// Agent只支持文本，但收到图片
FilePart part("image.png", "image/png", image_data);
message.add_part(std::move(part));
// Agent返回 ErrorCode::ContentTypeNotSupported
```

**检查支持的类型:**

```cpp
auto input_modes = agent_card.default_input_modes();
// ["text", "application/json"]

if (mime_type == "image/png" &&
    std::find(input_modes.begin(), input_modes.end(), "image/*") == input_modes.end()) {
    throw A2AException("Image content not supported",
                      ErrorCode::ContentTypeNotSupported);
}
```

---

#### 错误10: PushNotificationNotSupported (-32005)

**定义:** Agent不支持推送通知

**典型场景:**

```json
{
  "method": "tasks/pushNotificationConfig/set",
  "params": { "url": "https://callback.example.com" }
}
// Agent不支持推送，返回此错误
```

**检查推送能力:**

```cpp
if (!agent_card.capabilities().push_notifications) {
    throw A2AException("Push notifications not supported",
                      ErrorCode::PushNotificationNotSupported);
}
```

---

## 第四部分：API接口详解

### 4.1 公共接口清单

**枚举类型:**

```cpp
enum class ErrorCode : int32_t { ... };
```

**转换函数:**

```cpp
const char* error_code_to_string(ErrorCode code);
```

---

### 4.2 error_code_to_string 详解

**函数签名:**

```cpp
inline const char* error_code_to_string(ErrorCode code);
```

**功能描述:**
将ErrorCode枚举转换为人类可读的描述字符串

**参数说明:**
| 参数名 | 类型 | 说明 | 必需性 |
|--------|------|------|--------|
| code | ErrorCode | 错误码枚举值 | 必需 |

**返回值:**

- 类型: `const char*`
- 成功: 返回对应的错误描述字符串
- 未匹配: 返回 `"Unknown error"`

**为什么返回const char\*而非std::string:**

1. **性能优化** - 避免字符串拷贝和内存分配
2. **编译时常量** - 字符串字面量存储在只读数据段
3. **inline友好** - 不涉及复杂对象构造，易于内联

**映射表:**

```
ParseError              → "Parse error"
InvalidRequest          → "Invalid request"
MethodNotFound          → "Method not found"
InvalidParams           → "Invalid params"
InternalError           → "Internal error"
TaskNotFound            → "Task not found"
TaskNotCancelable       → "Task not cancelable"
UnsupportedOperation    → "Unsupported operation"
ContentTypeNotSupported → "Content type not supported"
PushNotificationNotSupported → "Push notification not supported"
其他                    → "Unknown error"
```

**使用示例:**

```cpp
ErrorCode code = ErrorCode::TaskNotFound;
const char* desc = error_code_to_string(code);
std::cout << "Error: " << desc << std::endl;
// 输出: Error: Task not found

// 在异常消息中使用
throw A2AException(error_code_to_string(code), code);
```

**线程安全性:** ✅ 线程安全 (返回静态字符串常量)

**性能考虑:**

- 时间复杂度: O(1) (switch-case编译为跳转表)
- 空间复杂度: O(1) (字符串字面量)
- 无内存分配

---

## 第五部分：实现细节

### 5.1 实现文件概览

**注意:** `error_code.hpp` 是纯头文件实现，所有代码都内联。

**为什么使用inline:**

- `error_code_to_string` 函数很简单，适合内联
- 避免链接错误（头文件被多个编译单元包含）
- 编译器可以优化掉函数调用开销

---

### 5.2 switch-case的实现优化

**编译器优化:**
现代编译器会将switch-case优化为跳转表：

```cpp
// 源代码
switch (code) {
    case ErrorCode::ParseError: return "Parse error";
    case ErrorCode::InvalidRequest: return "Invalid request";
    // ...
}

// 编译器优化为跳转表（伪代码）
static const char* jump_table[] = {
    [-32700] = "Parse error",
    [-32600] = "Invalid request",
    // ...
};
return jump_table[code];
```

**性能分析:**

- 无论错误码数量，查找时间都是O(1)
- 比if-else链快得多（O(n)）
- 比哈希表简单且快（无哈希计算）

---

### 5.3 错误码的数值选择

**JSON-RPC 2.0规范:**

```
-32768 to -32000: 预留给JSON-RPC规范
-32000 to -32099: 预留给实现层（服务器定义）
-32099 to -32768: 未使用
-32600 to -32603: 标准错误
```

**A2A的选择:**

- 标准错误: 使用JSON-RPC定义的值
- 扩展错误: 使用-32001 ~ -32005 (实现层范围)
- 错误码连续: 便于未来扩展

**为什么从-32001开始:**

- -32000可能被其他实现使用
- 留出-32099到-32006的空间给未来错误

---

文档未完待续，请查看 Part 2...

---

**文档版本:** v1.0 (Part 1)  
**最后更新:** 2026-02-04  
**作者:** AI Assistant  
**适用A2A版本:** v0.3.0
