# ErrorMapper 错误映射系统详解

## 第一部分：模块概览

### 1.1 模块定位

**一句话总结**：ErrorMapper 是 A2A 错误码与 gRPC 状态码之间的双向映射器，确保协议边界的错误信息正确转换。

**核心职责**：

- 将 A2A 协议的 `ErrorCode` 枚举映射到 gRPC `StatusCode`
- 将 JSON-RPC 标准错误码（整数）映射到 gRPC 状态码
- 创建携带错误信息的 gRPC `Status` 对象
- 提供错误描述的可读文本

**在系统中的位置**：

```
A2A Response (Error) → ErrorMapper → gRPC Status → Client
```

### 1.2 快速参考卡片

| 属性     | 值                                                                                                                                                                                                                                                                |
| -------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 文件位置 | [error_mapper.h](file:///Users/panyihang/Downloads/Projects/-agent-communication/a2a_adapter/include/agent_rpc/a2a_adapter/error_mapper.h) + [error_mapper.cpp](file:///Users/panyihang/Downloads/Projects/-agent-communication/a2a_adapter/src/error_mapper.cpp) |
| 依赖项   | `a2a::ErrorCode`, `grpc::StatusCode`, `<string>`                                                                                                                                                                                                                  |
| 被依赖者 | `A2AAdapter`                                                                                                                                                                                                                                                      |
| 设计模式 | Static Utility Class (静态工具类)                                                                                                                                                                                                                                 |
| 复杂度   | ⭐⭐ (简单)                                                                                                                                                                                                                                                       |
| 代码行数 | 56 行(.h) + 110 行(.cpp) = 166 行                                                                                                                                                                                                                                 |
| 需求映射 | 8.4, 10.1                                                                                                                                                                                                                                                         |

---

## 第二部分：设计动机

### 2.1 要解决的问题

**问题域描述**：
A2A Adapter 作为协议桥接层，需要处理两套完全不同的错误体系：

- **A2A 协议**：基于 JSON-RPC 2.0 标准，使用 `ErrorCode` 枚举和整数错误码
- **gRPC 协议**：使用 `StatusCode` 枚举，遵循 HTTP 语义

当 A2A 服务返回错误时，必须正确映射到 gRPC 客户端能理解的状态码，否则：

- 客户端无法正确处理错误（如重试逻辑）
- 错误信息丢失或误导
- 监控告警无法正确分类错误

**没有这个模块会怎样**：

```cpp
// ❌ 没有统一映射的混乱情况
if (a2a_error == "TaskNotFound") {
    return grpc::Status(grpc::NOT_FOUND, "...");  // 手工映射，容易出错
}
// 重复的映射逻辑散落在各处
```

**设计目标**：

- **统一映射规则**：所有错误码转换集中在一处
- **双向支持**：支持枚举和整数两种 A2A 错误表示
- **类型安全**：使用强类型枚举而非字符串比较
- **易扩展**：添加新错误类型只需修改 switch 语句

### 2.2 设计约束与权衡

**选择的权衡**：

- ✅ **优先保证**：映射的正确性和完整性
- ⚖️ **适度权衡**：性能（简单的 switch 已足够快）
- ❌ **不追求**：动态映射表（配置文件驱动）

**为什么这样权衡**：

- 错误码映射是固定的协议规范，无需运行时配置
- 使用 `switch` 语句编译器可优化为跳转表，性能接近 O(1)
- 静态映射便于编译时检查，避免配置错误

---

## 第三部分：核心概念

### 3.1 关键数据结构

**A2A ErrorCode 枚举**（来自 A2A 库）：

```cpp
namespace a2a {
enum class ErrorCode {
    // JSON-RPC 标准错误
    ParseError = -32700,
    InvalidRequest = -32600,
    MethodNotFound = -32601,
    InvalidParams = -32602,
    InternalError = -32603,

    // A2A 特定错误
    TaskNotFound = -32001,
    TaskNotCancelable = -32002,
    UnsupportedOperation = -32003,
    ContentTypeNotSupported = -32004,
    PushNotificationNotSupported = -32005
};
}
```

**gRPC StatusCode 枚举**：

```cpp
namespace grpc {
enum StatusCode {
    OK = 0,
    CANCELLED = 1,
    INVALID_ARGUMENT = 3,
    NOT_FOUND = 5,
    UNIMPLEMENTED = 12,
    INTERNAL = 13,
    FAILED_PRECONDITION = 9,
    // ...
};
}
```

### 3.2 核心概念模型

**错误映射关系**：

```mermaid
graph LR
    A[A2A ErrorCode] -->|ErrorMapper| B[gRPC StatusCode]
    C[JSON-RPC Int] -->|ErrorMapper| B

    B --> D[gRPC Status Object]
    D --> E[Client Error Handling]
```

**映射表**：

| A2A ErrorCode                  | 整数值 | gRPC StatusCode       | 语义               |
| ------------------------------ | ------ | --------------------- | ------------------ |
| `ParseError`                   | -32700 | `INVALID_ARGUMENT`    | 请求解析失败       |
| `InvalidRequest`               | -32600 | `INVALID_ARGUMENT`    | 请求格式错误       |
| `MethodNotFound`               | -32601 | `UNIMPLEMENTED`       | RPC 方法不存在     |
| `InvalidParams`                | -32602 | `INVALID_ARGUMENT`    | 参数不合法         |
| `InternalError`                | -32603 | `INTERNAL`            | 服务器内部错误     |
| `TaskNotFound`                 | -32001 | `NOT_FOUND`           | 任务不存在         |
| `TaskNotCancelable`            | -32002 | `FAILED_PRECONDITION` | 任务状态不允许取消 |
| `UnsupportedOperation`         | -32003 | `UNIMPLEMENTED`       | 操作不支持         |
| `ContentTypeNotSupported`      | -32004 | `INVALID_ARGUMENT`    | 内容类型不支持     |
| `PushNotificationNotSupported` | -32005 | `UNIMPLEMENTED`       | 推送通知不支持     |

---

## 第四部分：API 接口详解

### 4.1 公共接口概览

ErrorMapper 提供 **3 个静态方法**：

- `mapToGrpcStatus()` - 枚举到状态码映射
- `createGrpcStatus()` - 创建完整 Status 对象
- `mapIntToGrpcStatus()` - 整数到状态码映射

### 4.2 方法详细说明

#### 方法 1：`mapToGrpcStatus()`

**签名**：

```cpp
static grpc::StatusCode mapToGrpcStatus(a2a::ErrorCode a2a_code);
```

**功能**：
将 A2A 的 `ErrorCode` 枚举映射到 gRPC 的 `StatusCode` 枚举。

**参数**：

- `a2a_code`: A2A 错误码枚举值

**返回值**：

- 对应的 gRPC `StatusCode`
- 如果无法识别，返回 `grpc::UNKNOWN`

**实现逻辑**：

```cpp
grpc::StatusCode ErrorMapper::mapToGrpcStatus(a2a::ErrorCode a2a_code) {
    switch (a2a_code) {
        case a2a::ErrorCode::ParseError:
            return grpc::StatusCode::INVALID_ARGUMENT;
        case a2a::ErrorCode::InvalidRequest:
            return grpc::StatusCode::INVALID_ARGUMENT;
        case a2a::ErrorCode::MethodNotFound:
            return grpc::StatusCode::UNIMPLEMENTED;
        // ... 更多映射
        default:
            return grpc::StatusCode::UNKNOWN;
    }
}
```

**使用示例**：

```cpp
a2a::ErrorCode error = a2a::ErrorCode::TaskNotFound;
grpc::StatusCode grpc_code = ErrorMapper::mapToGrpcStatus(error);
// grpc_code == grpc::NOT_FOUND
```

**设计亮点**：

- ✅ **编译时检查**：如果添加新的 `ErrorCode` 但忘记映射，编译器警告
- ✅ **性能优化**：switch 语句编译为跳转表，O(1) 时间复杂度
- ✅ **兜底策略**：未知错误返回 `UNKNOWN` 而非崩溃

---

#### 方法 2：`createGrpcStatus()`

**签名**：

```cpp
static grpc::Status createGrpcStatus(
    a2a::ErrorCode a2a_code,
    const std::string& message = "");
```

**功能**：
创建一个完整的 gRPC `Status` 对象，包含状态码和错误消息。

**参数**：

- `a2a_code`: A2A 错误码
- `message`: 可选的自定义错误消息（默认使用标准描述）

**返回值**：

- `grpc::Status` 对象

**实现逻辑**：

```cpp
grpc::Status ErrorMapper::createGrpcStatus(
    a2a::ErrorCode a2a_code,
    const std::string& message) {

    grpc::StatusCode grpc_code = mapToGrpcStatus(a2a_code);
    std::string error_message = message.empty()
        ? getErrorDescription(a2a_code)  // 使用默认描述
        : message;                        // 使用自定义消息

    return grpc::Status(grpc_code, error_message);
}
```

**使用示例**：

```cpp
// 使用默认错误消息
auto status = ErrorMapper::createGrpcStatus(
    a2a::ErrorCode::TaskNotFound
);
// status.error_code() == grpc::NOT_FOUND
// status.error_message() == "TaskNotFound"

// 使用自定义错误消息
auto status2 = ErrorMapper::createGrpcStatus(
    a2a::ErrorCode::TaskNotFound,
    "Task ID 'task-123' not found in database"
);
// status2.error_message() == "Task ID 'task-123' not found in database"
```

**设计亮点**：

- ✅ **便捷性**：一步创建完整的 Status 对象
- ✅ **灵活性**：支持默认和自定义消息
- ✅ **一致性**：确保状态码和消息匹配

---

#### 方法 3：`getErrorDescription()`

**签名**：

```cpp
static std::string getErrorDescription(a2a::ErrorCode a2a_code);
```

**功能**：
获取 A2A 错误码的可读描述文本。

**实现**：

```cpp
std::string ErrorMapper::getErrorDescription(a2a::ErrorCode a2a_code) {
    return a2a::error_code_to_string(a2a_code);  // 调用 A2A 库函数
}
```

**使用示例**：

```cpp
std::string desc = ErrorMapper::getErrorDescription(
    a2a::ErrorCode::InvalidParams
);
// desc == "InvalidParams"
```

---

#### 方法 4：`mapIntToGrpcStatus()`

**签名**：

```cpp
static grpc::StatusCode mapIntToGrpcStatus(int32_t error_code);
```

**功能**：
将整数形式的 JSON-RPC 错误码映射到 gRPC 状态码。

**为什么需要这个方法**：
某些场景下，错误码以整数形式传递（如从 JSON 解析），需要先转换到枚举再映射。

**实现逻辑**：

```cpp
grpc::StatusCode ErrorMapper::mapIntToGrpcStatus(int32_t error_code) {
    switch (error_code) {
        case -32700: return mapToGrpcStatus(a2a::ErrorCode::ParseError);
        case -32600: return mapToGrpcStatus(a2a::ErrorCode::InvalidRequest);
        case -32601: return mapToGrpcStatus(a2a::ErrorCode::MethodNotFound);
        // ... 更多映射
        default: return grpc::StatusCode::UNKNOWN;
    }
}
```

**使用示例**：

```cpp
int32_t json_error_code = -32001;  // 从 JSON 解析
grpc::StatusCode code = ErrorMapper::mapIntToGrpcStatus(json_error_code);
// code == grpc::NOT_FOUND (对应 TaskNotFound)
```

---

## 第五部分：实现原理

### 5.1 整体实现架构

**静态工具类模式**：

```cpp
class ErrorMapper {
public:
    // 所有方法都是静态的
    static grpc::StatusCode mapToGrpcStatus(...);
    static grpc::Status createGrpcStatus(...);
    // ...

    // 没有构造函数、成员变量
};
```

**为什么采用静态类**：

- ✅ 无状态：映射逻辑不需要存储任何状态
- ✅ 全局访问：任何地方都可直接调用 `ErrorMapper::mapXXX()`
- ✅ 性能：无需实例化对象
- ✅ 线程安全：无共享状态，天然线程安全

### 5.2 关键实现细节

#### 5.2.1 映射表的实现方式对比

**方案 1：当前使用的 switch 语句**

```cpp
switch (a2a_code) {
    case a2a::ErrorCode::ParseError:
        return grpc::INVALID_ARGUMENT;
    // ...
}
```

**方案 2：std::map 映射表**

```cpp
static const std::map<a2a::ErrorCode, grpc::StatusCode> mapping = {
    {a2a::ErrorCode::ParseError, grpc::INVALID_ARGUMENT},
    // ...
};
return mapping.at(a2a_code);
```

**方案 3：数组映射**

```cpp
static const grpc::StatusCode mapping[] = {
    /* index = ErrorCode value */ grpc::INVALID_ARGUMENT,
    // ...
};
return mapping[static_cast<int>(a2a_code)];
```

**对比分析**：

| 方案               | 时间复杂度 | 编译时检查 | 代码可读性 | 采用理由              |
| ------------------ | ---------- | ---------- | ---------- | --------------------- |
| **Switch（当前）** | O(1)       | ✅         | ⭐⭐⭐⭐⭐ | ✅ 最佳选择           |
| Map                | O(log n)   | ❌         | ⭐⭐⭐     | ❌ 性能稍差           |
| Array              | O(1)       | ❌         | ⭐⭐       | ❌ 枚举值负数无法索引 |

**选择 Switch 的原因**：

- 编译器可优化为跳转表，性能最优
- `case` 遗漏会产生编译警告
- 代码清晰，易于维护

---

#### 5.2.2 错误消息的生成策略

**代码片段**：

```cpp
std::string error_message = message.empty()
    ? getErrorDescription(a2a_code)  // 默认：使用 A2A 库提供的描述
    : message;                        // 自定义：使用调用者提供的消息
```

**设计选择**：

- **默认描述**：调用 `a2a::error_code_to_string()` 获取标准名称（如 "TaskNotFound"）
- **自定义消息**：允许调用者提供更详细的上下文信息

**示例对比**：

```cpp
// 默认消息
createGrpcStatus(a2a::ErrorCode::TaskNotFound);
// → "TaskNotFound"

// 自定义消息
createGrpcStatus(
    a2a::ErrorCode::TaskNotFound,
    "Task 'send-email-123' not found in Redis store"
);
// → "Task 'send-email-123' not found in Redis store"
```

**最佳实践**：

- ✅ **生产环境**：使用自定义消息提供详细上下文
- ✅ **测试环境**：可以使用默认消息快速定位错误类型

---

## 第六部分：使用指南

### 6.1 基础使用场景

#### 场景 1：在 A2AAdapter 中处理 A2A 异常

**需求**：
捕获 A2A 异常并转换为 gRPC Status 返回给客户端。

**完整代码示例**：

```cpp
#include "agent_rpc/a2a_adapter/a2a_adapter.h"
#include "agent_rpc/a2a_adapter/error_mapper.h"

bool A2AAdapter::processQuery(
    const AIQueryRequest& request,
    AIQueryResponse* response) {

    try {
        // 调用 A2A Client
        auto a2a_response = a2a_client_->send_message(params);
        // 正常处理...
        return true;

    } catch (const a2a::A2AException& e) {
        // ✅ 使用 ErrorMapper 转换错误
        auto* status = response->mutable_status();

        // 方法 1：手动设置
        status->set_code(
            static_cast<int>(ErrorMapper::mapToGrpcStatus(e.error_code()))
        );
        status->set_message(e.what());

        // 方法 2：使用 createGrpcStatus（更简洁）
        grpc::Status grpc_status = ErrorMapper::createGrpcStatus(
            e.error_code(),
            e.what()
        );
        status->set_code(grpc_status.error_code());
        status->set_message(grpc_status.error_message());

        return false;
    }
}
```

---

#### 场景 2：从整数错误码映射

**需求**：
解析 JSON 响应中的错误码（整数形式）并映射到 gRPC。

**完整代码示例**：

```cpp
#include <nlohmann/json.hpp>

void handleJsonRpcError(const std::string& json_response,
                        AIQueryResponse* response) {
    auto j = nlohmann::json::parse(json_response);

    if (j.contains("error")) {
        int32_t error_code = j["error"]["code"];
        std::string error_msg = j["error"]["message"];

        // ✅ 使用 mapIntToGrpcStatus 映射
        grpc::StatusCode grpc_code = ErrorMapper::mapIntToGrpcStatus(error_code);

        auto* status = response->mutable_status();
        status->set_code(static_cast<int>(grpc_code));
        status->set_message(error_msg);
    }
}

// JSON 示例：
// {
//   "error": {
//     "code": -32001,
//     "message": "Task not found"
//   }
// }
```

---

### 6.2 高级使用场景

#### 场景 3：错误日志和监控集成

**需求**：
在映射错误的同时记录日志和发送监控指标。

**完整代码示例**：

```cpp
#include "agent_rpc/a2a_adapter/a2a_metrics.h"

grpc::Status handleError(const a2a::A2AException& e,
                         const std::string& context) {
    // 映射错误
    auto grpc_status = ErrorMapper::createGrpcStatus(
        e.error_code(),
        e.what()
    );

    // 记录日志
    LOG_ERROR << "A2A Error in " << context
              << ": [" << ErrorMapper::getErrorDescription(e.error_code())
              << "] " << e.what();

    // 发送监控指标
    A2AMetrics::getInstance().recordQueryError(
        "agent-id",
        ErrorMapper::getErrorDescription(e.error_code())
    );

    // 根据错误类型进行特殊处理
    if (e.error_code() == a2a::ErrorCode::TaskNotFound) {
        // 特殊处理：任务不存在可能需要清理缓存
        clearTaskCache();
    }

    return grpc_status;
}
```

---

### 6.3 反模式（❌ 错误用法）

#### 反模式 1：硬编码错误码

**错误示例**：

```cpp
// ❌ 错误：硬编码 gRPC 状态码
if (error_happened) {
    status->set_code(5);  // 什么意思？NOT_FOUND？
    status->set_message("Task not found");
}
```

**为什么错误**：

- 魔法数字，可读性差
- 容易出错（5 对应 NOT_FOUND 不明显）
- 无法统一管理映射规则

**正确做法**：

```cpp
// ✅ 正确：使用 ErrorMapper
auto grpc_status = ErrorMapper::createGrpcStatus(
    a2a::ErrorCode::TaskNotFound,
    "Task not found"
);
status->set_code(grpc_status.error_code());
status->set_message(grpc_status.error_message());
```

---

#### 反模式 2：字符串比较错误类型

**错误示例**：

```cpp
// ❌ 错误：通过字符串判断错误类型
std::string error_type = e.what();
if (error_type.find("not found") != std::string::npos) {
    return grpc::Status(grpc::NOT_FOUND, error_type);
}
```

**为什么错误**：

- 字符串匹配不可靠（错误消息可能变化）
- 无法处理国际化
- 性能差

**正确做法**：

```cpp
// ✅ 正确：使用枚举比较
if (e.error_code() == a2a::ErrorCode::TaskNotFound) {
    // 类型安全、性能好
}
```

---

## 第七部分：设计模式与最佳实践

### 7.1 使用的设计模式

#### 模式 1：静态工具类（Static Utility Class）

**应用位置**：整个 `ErrorMapper` 类

**模式定义**：
只包含静态方法，无实例状态，作为函数库使用。

**实现特点**：

```cpp
class ErrorMapper {
public:
    // 只有静态方法
    static grpc::StatusCode mapToGrpcStatus(...);
    static grpc::Status createGrpcStatus(...);

    // 可以删除默认构造函数（可选）
    ErrorMapper() = delete;
};
```

**带来的好处**：

- ✅ **零开销**：无需实例化对象
- ✅ **全局可用**：任何地方直接调用
- ✅ **命名空间**：`ErrorMapper::` 提供清晰的命名空间

---

#### 模式 2：策略模式的简化版

**应用位置**：不同的映射方法

本质上，`mapToGrpcStatus` 和 `mapIntToGrpcStatus` 是两种不同的映射策略：

- 策略 A：从枚举映射
- 策略 B：从整数映射

虽然没有使用完整的策略模式（无策略接口），但思想是相似的。

---

### 7.2 编码最佳实践

#### 实践 1：使用 switch 而非 if-else 链

**体现位置**：

```cpp
switch (a2a_code) {  // ← switch 语句
    case a2a::ErrorCode::ParseError: ...
}

// ❌ 不要这样写
if (a2a_code == a2a::ErrorCode::ParseError) { ... }
else if (a2a_code == a2a::ErrorCode::InvalidRequest) { ... }
```

**原理**：

- Switch 可被编译器优化为跳转表（O(1)）
- If-else 链是线性查找（O(n)）

**效果**：

- 性能提升（大量分支时明显）
- 编译器可检测未处理的 case

---

#### 实践 2：提供兜底的 `default` 分支

**体现位置**：

```cpp
switch (a2a_code) {
    case a2a::ErrorCode::ParseError: ...
    // ...
    default:
        return grpc::StatusCode::UNKNOWN;  // ← 兜底处理
}
```

**原理**：
防御式编程，处理未知或未来新增的错误码。

**效果**：

- 避免返回未初始化的值
- 优雅降级而非崩溃

---

## 第八部分：依赖关系分析

### 8.1 对外依赖

**依赖的外部库/模块**：

| 依赖项                        | 用途             | 耦合度 | 替换难度           |
| ----------------------------- | ---------------- | ------ | ------------------ |
| `a2a::ErrorCode`              | A2A 错误枚举定义 | 高     | 困难（核心协议）   |
| `grpc::StatusCode`            | gRPC 状态码      | 高     | 困难（核心协议）   |
| `grpc::Status`                | gRPC 状态对象    | 高     | 困难（核心协议）   |
| `a2a::error_code_to_string()` | 错误描述获取     | 中     | 中等（可自己实现） |

**依赖图**：

```mermaid
graph TD
    ErrorMapper --> A2A_ErrorCode[a2a::ErrorCode]
    ErrorMapper --> gRPC_StatusCode[grpc::StatusCode]
    ErrorMapper --> gRPC_Status[grpc::Status]
    ErrorMapper -.调用.-> A2A_Util[a2a::error_code_to_string]
```

### 8.2 被依赖情况

**谁在使用这个模块**：

| 使用者       | 使用场景      | 调用频率 |
| ------------ | ------------- | -------- |
| `A2AAdapter` | 处理 A2A 异常 | 每次异常 |
| 测试代码     | 验证错误映射  | 测试时   |

**提供的抽象**：

- 统一的错误转换接口
- 屏蔽两种协议的差异

---

## 第九部分：关键代码走查

### 9.1 完整的错误处理流程

**序列图**：

```mermaid
sequenceDiagram
    participant Adapter as A2AAdapter
    participant Client as A2AClient
    participant Mapper as ErrorMapper
    participant Response as gRPC Response

    Adapter->>Client: send_message()
    Client-->>Adapter: 抛出 A2AException
    Adapter->>Adapter: catch (A2AException& e)
    Adapter->>Mapper: createGrpcStatus(e.error_code())
    Mapper->>Mapper: mapToGrpcStatus()
    Mapper->>Mapper: getErrorDescription()
    Mapper-->>Adapter: grpc::Status
    Adapter->>Response: set_code(), set_message()
    Response-->>Adapter: 错误已设置
```

**调用链详解**：

```
1. A2AClient 抛出异常: a2a::A2AException
   ├─ error_code() → a2a::ErrorCode::TaskNotFound
   └─ what() → "Task not found in store"

2. A2AAdapter捕获并调用: ErrorMapper::createGrpcStatus()
   ├─ 参数: error_code, message
   └─ 内部调用 mapToGrpcStatus()

3. mapToGrpcStatus() 执行映射:
   ├─ switch (TaskNotFound)
   └─ return grpc::NOT_FOUND

4. getErrorDescription() 获取描述:
   ├─ 调用 a2a::error_code_to_string()
   └─ return "TaskNotFound"

5. 构造 grpc::Status:
   ├─ StatusCode: NOT_FOUND
   └─ Message: "Task not found in store"

6. 设置到 Response:
   ├─ set_code(5)  // NOT_FOUND = 5
   └─ set_message("Task not found in store")
```

---

## 第十部分：测试与验证

### 10.1 如何测试这个模块

**测试策略**：

- **单元测试**：验证每个错误码的映射正确性
- **边界测试**：测试未知错误码的处理
- **集成测试**：验证在实际异常场景中的行为

**关键测试用例**：

#### 测试用例 1：所有错误码都能正确映射

```cpp
TEST(ErrorMapperTest, AllErrorCodesMap) {
    // JSON-RPC 标准错误
    EXPECT_EQ(grpc::INVALID_ARGUMENT,
              ErrorMapper::mapToGrpcStatus(a2a::ErrorCode::ParseError));
    EXPECT_EQ(grpc::INVALID_ARGUMENT,
              ErrorMapper::mapToGrpcStatus(a2a::ErrorCode::InvalidRequest));
    EXPECT_EQ(grpc::UNIMPLEMENTED,
              ErrorMapper::mapToGrpcStatus(a2a::ErrorCode::MethodNotFound));

    // A2A 特定错误
    EXPECT_EQ(grpc::NOT_FOUND,
              ErrorMapper::mapToGrpcStatus(a2a::ErrorCode::TaskNotFound));
    EXPECT_EQ(grpc::FAILED_PRECONDITION,
              ErrorMapper::mapToGrpcStatus(a2a::ErrorCode::TaskNotCancelable));
}
```

#### 测试用例 2：整数映射正确性

```cpp
TEST(ErrorMapperTest, IntegerMapping) {
    EXPECT_EQ(grpc::INVALID_ARGUMENT,
              ErrorMapper::mapIntToGrpcStatus(-32700));  // ParseError
    EXPECT_EQ(grpc::NOT_FOUND,
              ErrorMapper::mapIntToGrpcStatus(-32001));  // TaskNotFound
}
```

#### 测试用例 3：createGrpcStatus 创建正确对象

```cpp
TEST(ErrorMapperTest, CreateGrpcStatus) {
    auto status = ErrorMapper::createGrpcStatus(
        a2a::ErrorCode::TaskNotFound,
        "Custom message"
    );

    EXPECT_EQ(grpc::NOT_FOUND, status.error_code());
    EXPECT_EQ("Custom message", status.error_message());
}
```

#### 测试用例 4：默认消息

```cpp
TEST(ErrorMapperTest, DefaultMessage) {
    auto status = ErrorMapper::createGrpcStatus(
        a2a::ErrorCode::InvalidParams
    );

    EXPECT_EQ(grpc::INVALID_ARGUMENT, status.error_code());
    EXPECT_EQ("InvalidParams", status.error_message());
}
```

---

### 10.2 调试技巧

**常见问题排查**：

#### 问题 1：错误码映射不符合预期

**现象**：客户端收到的错误码不是预期的  
**排查步骤**：

1. 打印 A2A 原始错误码
2. 调用 `mapToGrpcStatus()` 查看映射结果
3. 检查是否使用了正确的方法（枚举 vs 整数）

```cpp
// 添加调试日志
LOG_DEBUG << "A2A ErrorCode: " << static_cast<int>(e.error_code());
LOG_DEBUG << "Mapped gRPC code: " << ErrorMapper::mapToGrpcStatus(e.error_code());
```

#### 问题 2：收到 UNKNOWN 错误

**原因**：遇到了未处理的错误码  
**解决**：

- 检查是否是新增的 A2A 错误码
- 如果是，添加到 `switch` 语句

---

## 第十一部分：扩展与定制

### 11.1 扩展点

#### 扩展点 1：添加新的错误码映射

**场景**：A2A 协议新增错误码

**步骤**：

1. 在 `mapToGrpcStatus()` 添加 `case`
2. 在 `mapIntToGrpcStatus()` 添加对应整数映射
3. 添加测试用例

**示例**：

```cpp
// 假设新增错误：RateLimitExceeded = -32006
grpc::StatusCode ErrorMapper::mapToGrpcStatus(a2a::ErrorCode a2a_code) {
    switch (a2a_code) {
        // ... 现有映射
        case a2a::ErrorCode::RateLimitExceeded:
            return grpc::StatusCode::RESOURCE_EXHAUSTED;  // ← 新增
        default:
            return grpc::StatusCode::UNKNOWN;
    }
}
```

---

#### 扩展点 2：自定义错误消息模板

**场景**：需要更结构化的错误消息

**方案**：

```cpp
class ErrorMessageFormatter {
public:
    static std::string format(a2a::ErrorCode code,
                             const std::string& context,
                             const std::string& details) {
        std::ostringstream oss;
        oss << "[" << ErrorMapper::getErrorDescription(code) << "] "
            << "Context: " << context << ", "
            << "Details: " << details;
        return oss.str();
    }
};

// 使用
auto message = ErrorMessageFormatter::format(
    a2a::ErrorCode::TaskNotFound,
    "processQuery",
    "Task ID: task-123"
);
// → "[TaskNotFound] Context: processQuery, Details: Task ID: task-123"
```

---

## 第十二部分：FAQ 与陷阱

### 12.1 常见问题

**Q1: 为什么有些不同的 A2A 错误映射到同一个 gRPC 状态码？**

A: 这是正常的。例如：

- `ParseError`, `InvalidRequest`, `InvalidParams` 都映射到 `INVALID_ARGUMENT`
- 原因：gRPC 状态码粒度较粗，A2A 错误码更细致

如需区分，可以通过 `error_message` 字段传递详细信息。

---

**Q2: 可以自定义映射规则吗？**

A: 不建议。映射规则基于协议语义，修改可能导致客户端误解错误类型。

如确需自定义，建议：

```cpp
// 包装 ErrorMapper 而非修改
grpc::StatusCode MyCustomMapper::map(a2a::ErrorCode code) {
    if (code == a2a::ErrorCode::TaskNotFound) {
        return grpc::CANCELLED;  // 自定义映射
    }
    return ErrorMapper::mapToGrpcStatus(code);  // 其他使用默认
}
```

---

**Q3: `mapIntToGrpcStatus()` 和 `mapToGrpcStatus()` 有性能差异吗？**

A: 理论上有微小差异：

- `mapToGrpcStatus()`：一次 switch
- `mapIntToGrpcStatus()`：先转枚举，再 switch（两次 switch）

但实际可忽略不计，编译器优化后性能几乎相同。

---

### 12.2 常见陷阱

#### 陷阱 1：忘记处理 UNKNOWN

**表现**：
测试通过，但生产环境出现未知错误导致客户端无法正确处理。

**原因**：
`default` 分支返回 `UNKNOWN`，客户端可能没有处理这个通用错误。

**避免**：

```cpp
// 客户端应该处理 UNKNOWN
if (status.error_code() == grpc::UNKNOWN) {
    LOG_ERROR << "Unknown A2A error: " << status.error_message();
    // 通用错误处理
}
```

---

#### 陷阱 2：混淆错误码和状态码

**错误示例**：

```cpp
// ❌ 错误：A2A 错误码是负数
if (error == grpc::NOT_FOUND) { ... }  // grpc::NOT_FOUND = 5

// A2A 的 TaskNotFound = -32001，不等于 5！
```

**正确做法**：

```cpp
// ✅ 正确：使用 ErrorMapper 映射
if (ErrorMapper::mapToGrpcStatus(a2a_error) == grpc::NOT_FOUND) { ... }
```

---

## 第十三部分：性能考虑

### 13.1 性能特征

**时间复杂度**：

- `mapToGrpcStatus()`: **O(1)** - switch 跳转表
- `createGrpcStatus()`: **O(1)** + 字符串拷贝
- `mapIntToGrpcStatus()`: **O(1)** - 两次 switch

**空间复杂度**：

- **O(1)** - 静态方法无状态

**性能基准测试**（估算）：

```
mapToGrpcStatus:     ~2-5 ns   (纳秒级)
createGrpcStatus:    ~50-100 ns (包含字符串操作)
```

### 13.2 优化建议

#### 优化 1：避免不必要的 Status 创建

```cpp
// ❌ 低效：总是创建 Status 对象
auto status = ErrorMapper::createGrpcStatus(code);
if (status.error_code() == grpc::NOT_FOUND) { ... }

// ✅ 高效：直接比较
if (ErrorMapper::mapToGrpcStatus(code) == grpc::NOT_FOUND) { ... }
```

---

#### 优化 2：缓存错误消息（如果重复使用）

```cpp
// 如果同一错误码频繁创建 Status
static const std::string cached_msg =
    ErrorMapper::getErrorDescription(a2a::ErrorCode::TaskNotFound);

// 使用缓存的消息
return grpc::Status(grpc::NOT_FOUND, cached_msg);
```

---

## 第十四部分：与相关模块对比

### 14.1 与其他错误处理方案对比

| 特性         | ErrorMapper | 异常转换器 | 错误码映射表 |
| ------------ | ----------- | ---------- | ------------ |
| **类型安全** | ✅ 枚举     | ⭐⭐⭐     | ❌ 字符串键  |
| **性能**     | ⭐⭐⭐⭐⭐  | ⭐⭐⭐     | ⭐⭐⭐⭐     |
| **易扩展**   | ⭐⭐⭐⭐    | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐   |
| **编译检查** | ✅          | ❌         | ❌           |
| **代码量**   | 少          | 中         | 少           |

**何时选择 ErrorMapper**：

- ✅ 错误类型固定（协议规范）
- ✅ 需要编译时检查
- ✅ 追求性能

---

## 第十五部分：总结与学习检查

### 15.1 核心要点回顾

**必须记住的 5 个要点**：

1. **ErrorMapper 是协议桥接器**
   - 连接 A2A 和 gRPC 两种错误体系
   - 确保错误信息正确传递

2. **映射表基于协议语义**
   - JSON-RPC 标准错误 → gRPC 通用错误
   - A2A 特定错误 → gRPC 对应错误

3. **三个核心方法**
   - `mapToGrpcStatus()` - 枚举映射
   - `createGrpcStatus()` - 创建完整 Status
   - `mapIntToGrpcStatus()` - 整数映射

4. **使用 switch 的设计**
   - 性能优化（跳转表）
   - 编译时检查（case 遗漏）
   - 清晰易维护

5. **静态工具类模式**
   - 无状态、全局可用
   - 零开销、线程安全

### 15.2 学习检查清单

完成本模块学习后，您应该能够：

- [x] 解释 ErrorMapper 的作用和位置
- [x] 列举完整的错误码映射表
- [x] 使用三个核心 API 方法
- [x] 理解为什么使用 switch 而非 map
- [x] 在异常处理中正确使用 ErrorMapper
- [x] 添加新的错误码映射
- [x] 识别常见的使用错误

### 15.3 下一步学习建议

**推荐继续学习**：

1. **RetryPolicy**（下一个模块）
   - 学习如何基于错误类型决定重试策略
   - 理解哪些错误应该重试

2. **A2A Core Exception**（依赖库）
   - 深入了解 `a2a::A2AException` 的设计
   - 查看 A2A 协议的错误定义

**实践建议**：

1. **练习 1：完整的错误处理流程**
   - 模拟 A2A 异常并正确转换
   - 验证客户端收到的状态码

2. **练习 2：添加自定义错误**
   - 假设新增错误类型
   - 完成映射代码和测试

---

**文档版本**：v1.0  
**最后更新**：2026-02-06  
**上一个模块**：[A2AConfig](01_A2AConfig_explanation.md)  
**下一个模块**：[RetryPolicy](03_RetryPolicy_explanation.md)
