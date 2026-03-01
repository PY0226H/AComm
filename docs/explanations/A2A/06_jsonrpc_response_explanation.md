# jsonrpc_response.hpp + .cpp 模块详解

> **模块位置**: Core Layer (核心层)  
> **头文件路径**: `a2a/include/a2a/core/jsonrpc_response.hpp` (85行)  
> **实现文件路径**: `a2a/src/core/jsonrpc_response.cpp` (110行)

---

## 第一部分：模块概述

### 1.1 模块定位和作用

`jsonrpc_response` 模块定义了**JSON-RPC 2.0响应**的完整数据结构，包括成功响应和错误响应两种形态。

**核心职责:**

- 封装JSON-RPC 2.0响应的所有字段（result 或 error）
- 使用`std::optional`实现互斥的双态设计
- 提供响应的序列化和反序列化
- 提供工厂方法便捷创建成功/错误响应
- 整合`ErrorCode`枚举到错误响应

**解决的问题:**

- 统一成功和错误两种响应格式
- 类型安全地表示"有结果"或"有错误"的互斥状态
- 避免手动拼接JSON，减少错误
- 简化响应的创建和检查

**架构位置:**

```
┌─────────────────────────────────────────┐
│      Client/Server (业务逻辑)           │
│      ↓                                  │
│  A2AClient, TaskManager                 │
├─────────────────────────────────────────┤
│         Core (核心协议)                  │
│  jsonrpc_request.hpp (已讲)             │
│          ↓                              │
│  ┌──────────────────┐  ← 你在这里        │
│  │jsonrpc_response  │                   │
│  │  .hpp + .cpp     │                   │
│  └──────────────────┘                  │
└─────────────────────────────────────────┘
```

**重要性级别:** ⭐⭐⭐⭐⭐ (核心)  
所有RPC通信的响应数据结构，与request成对出现。

---

### 1.2 前置知识要求

**必须掌握:**

- JSON-RPC 2.0协议（请求与响应格式）
- `std::optional`的使用和意义
- C++构造函数和工厂方法模式

**推荐了解:**

- 互斥状态的设计（要么A，要么B）
- `ErrorCode`枚举（已在error_code.hpp中讲解）

**无需了解:**

- 高级模板元编程
- 异常中立性的复杂设computation

---

### 1.3 模块依赖关系

**依赖关系:**

```
标准库 (string, optional)
    ↓
error_code.hpp (ErrorCode枚举)
    ↓
jsonrpc_response.hpp (本模块头文件)
    ↓
nlohmann/json (实现文件中)
    ↓
jsonrpc_response.cpp (实现)
```

**下游使用:**

```
jsonrpc_response
    ↓
├─ a2a_client.cpp (解析服务端响应)
├─ task_manager.cpp (构造响应返回客户端)
└─ http_server.cpp (HTTP响应体)
```

---

## 第二部分：核心概念和术语

### 2.1 JSON-RPC 2.0响应格式

**成功响应示例:**

```json
{
  "jsonrpc": "2.0",
  "id": "req-123",
  "result": {
    "task_id": "task-456",
    "status": "submitted"
  }
}
```

**错误响应示例:**

```json
{
  "jsonrpc": "2.0",
  "id": "req-123",
  "error": {
    "code": -32001,
    "message": "Task not found",
    "data": "Task ID 'task-456' does not exist"
  }
}
```

**字段说明:**

| 字段    | 类型               | 必需性    | 说明                  |
| ------- | ------------------ | --------- | --------------------- |
| jsonrpc | string             | ✅ 必需   | 协议版本，必须是"2.0" |
| id      | string/number/null | ✅ 必需   | 对应请求的ID          |
| result  | any                | ⚠️ 二选一 | 成功时的结果          |
| error   | object             | ⚠️ 二选一 | 错误时的错误对象      |

**关键规则:**

- `result` 和 `error` **互斥**：只能有一个存在
- 成功响应必须包含`result`
- 错误响应必须包含`error`

---

### 2.2 错误对象结构

**JsonRpcError字段:**

| 字段    | 类型    | 必需性  | 说明           |
| ------- | ------- | ------- | -------------- |
| code    | int32_t | ✅ 必需 | 错误码（负数） |
| message | string  | ✅ 必需 | 错误描述       |
| data    | string  | ⚠️ 可选 | 附加错误信息   |

**示例:**

```cpp
JsonRpcError error{
    .code = -32001,
    .message = "Task not found",
    .data = "Task ID: task-123"
};
```

---

### 2.3 关键术语表

| 术语     | 英文              | 定义               | 使用场景              |
| -------- | ----------------- | ------------------ | --------------------- |
| 响应     | Response          | RPC调用的返回结果  | 成功或失败            |
| 结果     | Result            | 成功响应的数据     | 返回业务数据          |
| 错误对象 | Error Object      | 失败响应的结构     | 包含code+message+data |
| 双态设计 | Dual-state Design | 要么成功，要么失败 | 用optional实现        |
| 工厂方法 | Factory Method    | 创建对象的静态函数 | create_error/success  |

---

## 第三部分：数据结构详解

### 3.1 结构体: JsonRpcError

**完整定义:**

```cpp
struct JsonRpcError {
    int32_t code;
    std::string message;
    std::string data;  // 可选附加数据

    // 构造函数
    JsonRpcError();
    JsonRpcError(int32_t c, const std::string& msg);
    JsonRpcError(ErrorCode ec, const std::string& msg);
};
```

---

#### 成员变量详解

**成员1: code**

- **类型**: `int32_t`
- **作用**: 错误码（遵循JSON-RPC 2.0规范）
- **取值**: 负整数（如-32001）

**成员2: message**

- **类型**: `std::string`
- **作用**: 人类可读的错误描述
- **示例**: "Task not found"

**成员3: data**

- **类型**: `std::string`
- **作用**: 可选的附加错误信息（可以是字符串或JSON）
- **使用**: 提供更详细的上下文

---

#### 构造函数详解

**构造1: 默认构造**

```cpp
JsonRpcError() : code(0) {}
```

- 创建code=0的空错误对象
- message和data为空字符串

**构造2: code + message**

```cpp
JsonRpcError(int32_t c, const std::string& msg)
    : code(c), message(msg) {}
```

- 直接指定错误码和消息

**构造3: ErrorCode + message**

```cpp
JsonRpcError(ErrorCode ec, const std::string& msg)
    : code(static_cast<int32_t>(ec)), message(msg) {}
```

- **便利构造**: 接受`ErrorCode`枚举，自动转换为int32_t
- **示例**:

```cpp
JsonRpcError error(ErrorCode::TaskNotFound, "Task not found");
// error.code = -32001
```

---

### 3.2 类: JsonRpcResponse

**完整定义:**

```cpp
class JsonRpcResponse {
public:
    // 构造函数
    JsonRpcResponse() = default;
    JsonRpcResponse(const std::string& id, const std::string& result_json);  // 成功
    JsonRpcResponse(const std::string& id, const JsonRpcError& error);       // 错误

    // Getters
    const std::string& jsonrpc() const;
    const std::string& id() const;
    const std::optional<std::string>& result_json() const;
    const std::optional<JsonRpcError>& error() const;

    // 状态检查
    bool is_error() const;
    bool is_success() const;

    // 序列化
    std::string to_json() const;
    static JsonRpcResponse from_json(const std::string& json);

    // 工厂方法
    static JsonRpcResponse create_error(const std::string& id,
                                       ErrorCode code,
                                       const std::string& message);
    static JsonRpcResponse create_success(const std::string& id,
                                         const std::string& result_json);

private:
    std::string jsonrpc_ = "2.0";
    std::string id_;
    std::optional<std::string> result_json_;  // 成功时有值
    std::optional<JsonRpcError> error_;       // 失败时有值
};
```

---

### 3.3 成员变量详解

#### 成员1: jsonrpc\_

- **类型**: `std::string`
- **默认值**: `"2.0"`
- **作用**: 协议版本，固定不变

#### 成员2: id\_

- **类型**: `std::string`
- **作用**: 对应请求的ID
- **注意**: 必须与请求的ID匹配

#### 成员3: result*json*

- **类型**: `std::optional<std::string>`
- **作用**: 成功响应的结果（JSON字符串）
- **has_value()**: 成功时为true

**为什么用optional?**

```cpp
// 成功响应: result_json_ 有值，error_ 无值
result_json_ = R"({"task_id": "task-123"})";
error_ = std::nullopt;

// 错误响应: error_ 有值，result_json_ 无值
result_json_ = std::nullopt;
error_ = JsonRpcError(...);
```

#### 成员4: error\_

- **类型**: `std::optional<JsonRpcError>`
- **作用**: 错误响应的错误对象
- **has_value()**: 失败时为true

---

### 3.4 构造函数详解

#### 构造1: 默认构造

```cpp
JsonRpcResponse() = default;
```

- 创建空响应
- `jsonrpc_ = "2.0"`, 其他为空
- 用于延迟初始化场景

#### 构造2: 成功响应构造

```cpp
JsonRpcResponse(const std::string& id, const std::string& result_json)
    : jsonrpc_("2.0")
    , id_(id)
    , result_json_(result_json)
    , error_() {}  // error_为空
```

**使用示例:**

```cpp
JsonRpcResponse response("req-001", R"({"status": "ok"})");
assert(response.is_success());
```

#### 构造3: 错误响应构造

```cpp
JsonRpcResponse(const std::string& id, const JsonRpcError& error)
    : jsonrpc_("2.0")
    , id_(id)
    , result_json_()  // result_json_为空
    , error_(error) {}
```

**使用示例:**

```cpp
JsonRpcError error(ErrorCode::TaskNotFound, "Task not found");
JsonRpcResponse response("req-001", error);
assert(response.is_error());
```

---

### 3.5 成员函数详解

#### 状态检查函数

**is_error()**

```cpp
bool is_error() const { return error_.has_value(); }
```

- **返回**: 是否为错误响应
- **用法**: 判断RPC调用是否失败

**is_success()**

```cpp
bool is_success() const { return result_json_.has_value(); }
```

- **返回**: 是否为成功响应
- **用法**: 判断RPC调用是否成功

**注意**: 正常情况下，`is_error()` 和 `is_success()` 互斥

---

#### 工厂方法

**create_error()**

```cpp
static JsonRpcResponse create_error(const std::string& id,
                                   ErrorCode code,
                                   const std::string& message) {
    return JsonRpcResponse(id, JsonRpcError(code, message));
}
```

**作用**: 便捷创建错误响应

**实现分析**:

1. 使用`ErrorCode`枚举创建`JsonRpcError`
2. 使用错误构造函数创建响应
3. 返回响应对象

**使用示例:**

```cpp
auto response = JsonRpcResponse::create_error(
    "req-001",
    ErrorCode::TaskNotFound,
    "Task not found"
);
```

---

**create_success()**

```cpp
static JsonRpcResponse create_success(const std::string& id,
                                     const std::string& result_json) {
    return JsonRpcResponse(id, result_json);
}
```

**作用**: 便捷创建成功响应

**使用示例:**

```cpp
json result;
result["task_id"] = "task-123";
result["status"] = "completed";

auto response = JsonRpcResponse::create_success(
    "req-001",
    result.dump()
);
```

---

## 第四部分：API接口详解

### 4.1 响应创建的三种方式

**方式1: 直接构造（成功）**

```cpp
JsonRpcResponse response("req-001", R"({"data": "success"})");
```

**方式2: 直接构造（错误）**

```cpp
JsonRpcError error(ErrorCode::InvalidParams, "Invalid parameters");
JsonRpcResponse response("req-001", error);
```

**方式3: 工厂方法（推荐）**

```cpp
// 成功
auto response = JsonRpcResponse::create_success("req-001", result.dump());

// 错误
auto response = JsonRpcResponse::create_error("req-001",
                                              ErrorCode::TaskNotFound,
                                              "Task not found");
```

---

### 4.2 响应检查和处理流程

```
1. 接收JSON字符串
   ↓
2. 反序列化: from_json()
   ↓
3. 检查类型: is_success() / is_error()
   ↓ 成功分支              ↓ 错误分支
4a. 提取结果             4b. 提取错误信息
   result_json()            error()
   ↓                        ↓
5a. 解析业务数据         5b. 记录日志/抛异常
```

---

## 第五部分：实现细节

### 5.1 序列化实现: to_json()

**源代码:**

```cpp
std::string JsonRpcResponse::to_json() const {
    try {
        json j;
        j["jsonrpc"] = jsonrpc_;
        j["id"] = id_;

        if (result_json_.has_value()) {
            // 成功响应: 解析result_json_并添加
            j["result"] = json::parse(*result_json_);
        } else if (error_.has_value()) {
            // 错误响应: 构造error对象
            json error_obj;
            error_obj["code"] = error_->code;
            error_obj["message"] = error_->message;

            if (!error_->data.empty()) {
                error_obj["data"] = error_->data;
            }

            j["error"] = error_obj;
        }

        return j.dump();
    } catch (const json::exception& e) {
        throw A2AException(
            std::string("JSON serialization error: ") + e.what(),
            ErrorCode::InternalError
        );
    }
}
```

**实现要点:**

1. **互斥处理**: 先检查`result_json_`，再检查`error_`
2. **result解析**: `json::parse(*result_json_)` 将字符串解析为JSON对象
3. **error构造**: 手动构造包含code/message/data的JSON对象
4. **data可选**: 只有data非空时才添加

**输出示例（成功）:**

```json
{
  "jsonrpc": "2.0",
  "id": "req-001",
  "result": { "status": "ok" }
}
```

**输出示例（错误）:**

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

### 5.2 反序列化实现: from_json()

**源代码:**

```cpp
JsonRpcResponse JsonRpcResponse::from_json(const std::string& json_str) {
    try {
        json j = json::parse(json_str);

        JsonRpcResponse response;

        // 提取jsonrpc版本
        if (j.contains("jsonrpc")) {
            response.jsonrpc_ = j["jsonrpc"].get<std::string>();
        }

        // 提取id（支持string、number、null）
        if (j.contains("id")) {
            if (j["id"].is_string()) {
                response.id_ = j["id"].get<std::string>();
            } else if (j["id"].is_number()) {
                response.id_ = std::to_string(j["id"].get<int>());
            } else if (j["id"].is_null()) {
                response.id_ = "";
            }
        }

        // 提取result
        if (j.contains("result")) {
            response.result_json_ = j["result"].dump();
        }

        // 提取error
        if (j.contains("error") && j["error"].is_object()) {
            JsonRpcError error;

            if (j["error"].contains("code")) {
                error.code = j["error"]["code"].get<int>();
            }

            if (j["error"].contains("message")) {
                error.message = j["error"]["message"].get<std::string>();
            }

            if (j["error"].contains("data")) {
                if (j["error"]["data"].is_string()) {
                    error.data = j["error"]["data"].get<std::string>();
                } else {
                    error.data = j["error"]["data"].dump();
                }
            }

            response.error_ = error;
        }

        return response;
    } catch (const json::exception& e) {
        throw A2AException(
            std::string("JSON parsing error: ") + e.what(),
            ErrorCode::ParseError
        );
    }
}
```

**实现要点:**

1. **ID类型兼容**: 支持字符串、数字、null三种类型
2. **result存储**: 将整个result对象dump为字符串
3. **error字段解析**: 逐个提取code、message、data
4. **data类型处理**: data可能是字符串或JSON对象
5. **异常处理**: 解析失败抛出`ParseError`

---

### 5.3 为什么result和error用optional?

**设计理由:**

```cpp
std::optional<std::string> result_json_;
std::optional<JsonRpcError> error_;
```

**优点:**

1. **互斥语义**: 明确表达"要么有result，要么有error"
2. **类型安全**: 编译时检查是否访问空optional
3. **无需默认值**: 不需要用空字符串或特殊值表示"无"
4. **明确状态**: `has_value()`比检查空字符串更清晰

**对比方案（不推荐）:**

```cpp
// 方案1: 都用字符串
std::string result_json_;  // 空字符串表示无result
std::string error_json_;   // 空字符串表示无error
// 问题: 歧义，无法区分"空result"和"无result"

// 方案2: 用指针
std::unique_ptr<JsonRpcError> error_;
// 问题: 过度复杂，JsonRpcError很轻量
```

---

## 第六部分：设计模式和最佳实践

### 6.1 使用的设计模式

#### 模式1: 工厂方法模式

**实现:**

```cpp
static JsonRpcResponse create_error(...);
static JsonRpcResponse create_success(...);
```

**优点:**

- 命名清晰，表达创建意图
- 隐藏构造细节
- 便于扩展

---

#### 模式2: 双态对象模式（Dual-State）

**实现:**

```cpp
std::optional<std::string> result_json_;
std::optional<JsonRpcError> error_;
```

**特点:**

- 要么成功，要么失败
- 使用optional表达互斥状态

---

### 6.2 编码最佳实践

#### 实践1: 先检查状态再访问

```cpp
// ✓ 正确
if (response.is_success()) {
    std::string result = *response.result_json();
    process_result(result);
} else {
    JsonRpcError error = *response.error();
    handle_error(error);
}

// ❌ 危险: 不检查就访问
std::string result = *response.result_json();  // 可能崩溃
```

---

#### 实践2: 使用工厂方法

```cpp
// ✓ 推荐: 清晰表达意图
auto response = JsonRpcResponse::create_error(id, code, msg);

// ⚠️ 可以但不如工厂方法清晰
JsonRpcError error(code, msg);
JsonRpcResponse response(id, error);
```

---

## 第七部分：使用示例

### 7.1 服务端创建响应

#### 示例1: 成功响应

```cpp
// 处理tasks/get请求
JsonRpcResponse handle_task_get(const JsonRpcRequest& req) {
    auto params = parse_params(req.params_json());
    std::string task_id = params["id"];

    AgentTask task = task_manager.get_task(task_id);

    // 创建成功响应
    return JsonRpcResponse::create_success(
        req.id(),
        task.to_json()
    );
}
```

#### 示例2: 错误响应

```cpp
JsonRpcResponse handle_task_cancel(const JsonRpcRequest& req) {
    try {
        auto params = parse_params(req.params_json());
        std::string task_id = params["id"];

        task_manager.cancel_task(task_id);

        return JsonRpcResponse::create_success(req.id(), "{}");

    } catch (const A2AException& e) {
        // 捕获异常，转为错误响应
        return JsonRpcResponse::create_error(
            req.id(),
            e.error_code(),
            e.what()
        );
    }
}
```

---

### 7.2 客户端处理响应

#### 示例1: 基本处理

```cpp
void process_response(const std::string& response_json) {
    JsonRpcResponse response = JsonRpcResponse::from_json(response_json);

    if (response.is_success()) {
        std::string result = *response.result_json();
        std::cout << "Success: " << result << std::endl;
    } else if (response.is_error()) {
        JsonRpcError error = *response.error();
        std::cerr << "Error [" << error.code << "]: "
                  << error.message << std::endl;
        if (!error.data.empty()) {
            std::cerr << "  Data: " << error.data << std::endl;
        }
    }
}
```

#### 示例2: 错误码分类处理

```cpp
void handle_response(const JsonRpcResponse& response) {
    if (response.is_success()) {
        // 成功处理
        auto task = AgentTask::from_json(*response.result_json());
        display_task(task);
        return;
    }

    // 错误处理
    const JsonRpcError& error = *response.error();

    if (error.code == static_cast<int>(ErrorCode::TaskNotFound)) {
        std::cout << "任务不存在，请检查任务ID" << std::endl;
    } else if (error.code == static_cast<int>(ErrorCode::InvalidParams)) {
        std::cout << "参数错误: " << error.message << std::endl;
    } else if (error.code == static_cast<int>(ErrorCode::InternalError)) {
        std::cout << "服务器内部错误，请稍后重试" << std::endl;
        log_error(error.message + " | " + error.data);
    } else {
        std::cout << "未知错误: " << error.message << std::endl;
    }
}
```

---

### 7.3 高级场景

#### 场景1: 批量请求处理

```cpp
std::vector<JsonRpcResponse> handle_batch_requests(
    const std::vector<JsonRpcRequest>& requests) {

    std::vector<JsonRpcResponse> responses;

    for (const auto& req : requests) {
        try {
            auto response = route_and_handle(req);
            responses.push_back(response);
        } catch (const std::exception& e) {
            // 单个请求失败，创建错误响应
            responses.push_back(
                JsonRpcResponse::create_error(
                    req.id(),
                    ErrorCode::InternalError,
                    e.what()
                )
            );
        }
    }

    return responses;
}
```

---

## 第八部分：常见问题和陷阱

### 8.1 常见错误

#### 错误1: 访问空optional

```cpp
// ❌ 错误: 不检查就访问
JsonRpcResponse response = ...;
std::string result = *response.result_json();  // 如果是error响应，崩溃！

// ✓ 正确: 先检查
if (response.is_success()) {
    std::string result = *response.result_json();
}
```

---

#### 错误2: result和error都为空

```cpp
// ❌ 错误: 创建了既无result也无error的响应
JsonRpcResponse response;  // 默认构造
response.to_json();  // 输出: {"jsonrpc": "2.0", "id": ""}
// 不符合JSON-RPC规范！

// ✓ 正确: 使用工厂方法或构造函数
auto response = JsonRpcResponse::create_success("req-001", "{}");
```

---

#### 错误3: 错误码使用正数

```cpp
// ❌ 错误: JSON-RPC错误码必须是负数
JsonRpcError error{100, "Custom error"};

// ✓ 正确: 使用负数，最好使用ErrorCode枚举
JsonRpcError error(ErrorCode::TaskNotFound, "Task not found");
```

---

### 8.2 常见问题解答

**Q1: result和error能同时存在吗？**

A: 按照JSON-RPC 2.0规范，**不能**。但当前实现没有强制检查，建议：

- 使用工厂方法创建响应
- 或自行确保互斥

**改进建议（未来）:**

```cpp
// 在to_json()中检查
if (result_json_.has_value() && error_.has_value()) {
    throw std::logic_error("Response cannot have both result and error");
}
```

---

**Q2: error.data字段应该存储什么？**

A: `data`字段是可选的，可以存储：

- 详细的错误上下文（字符串）
- 结构化的错误信息（JSON字符串）
- 堆栈追踪
- 调试信息

**示例:**

```cpp
JsonRpcError error(ErrorCode::InvalidParams, "Invalid parameter");
error.data = R"({"field": "history_length", "value": -1, "expected": ">= 0"})";
```

---

**Q3: 如何处理null ID的响应？**

A: JSON-RPC 2.0允许id为null（notification的响应），当前实现将null转为空字符串：

```cpp
if (j["id"].is_null()) {
    response.id_ = "";
}
```

---

## 第九部分：与其他模块的关系

### 9.1 上游依赖

```
jsonrpc_response
    ↑
error_code.hpp (ErrorCode枚举)
    ↑
std::optional, std::string (标准库)
    ↑
nlohmann/json (实现文件)
```

---

### 9.2 下游使用方

```
jsonrpc_response
    ↓
├─ a2a_client.cpp (解析服务端响应)
├─ task_manager.cpp (创建响应)
├─ http_client.cpp (HTTP响应解析)
└─ jsonrpc_request.hpp (配对使用)
```

---

### 9.3 协作场景

#### 场景: 完整RPC流程

```
客户端发送请求
   ↓
服务端接收JsonRpcRequest
   ↓
处理业务逻辑
   ↓ 成功           ↓ 失败
create_success   create_error
   ↓                 ↓
JsonRpcResponse
   ↓
to_json() 序列化
   ↓
HTTP响应
   ↓
客户端接收
   ↓
from_json() 反序列化
   ↓
is_success() / is_error()
   ↓
提取result或error
```

---

## 第十部分：测试和调试

### 10.1 单元测试

```cpp
#include <gtest/gtest.h>
#include "a2a/core/jsonrpc_response.hpp"

// 测试1: 成功响应创建
TEST(JsonRpcResponseTest, CreateSuccess) {
    auto response = JsonRpcResponse::create_success("req-001", R"({"data":"ok"})");

    EXPECT_TRUE(response.is_success());
    EXPECT_FALSE(response.is_error());
    EXPECT_EQ(response.id(), "req-001");
    EXPECT_TRUE(response.result_json().has_value());
}

// 测试2: 错误响应创建
TEST(JsonRpcResponseTest, CreateError) {
    auto response = JsonRpcResponse::create_error(
        "req-002",
        ErrorCode::TaskNotFound,
        "Task not found"
    );

    EXPECT_FALSE(response.is_success());
    EXPECT_TRUE(response.is_error());

    const auto& error = *response.error();
    EXPECT_EQ(error.code, -32001);
    EXPECT_EQ(error.message, "Task not found");
}

// 测试3: 成功响应序列化
TEST(JsonRpcResponseTest, SuccessToJson) {
    auto response = JsonRpcResponse::create_success("req-003", R"({"status":"ok"})");
    std::string json = response.to_json();

    auto j = json::parse(json);
    EXPECT_EQ(j["jsonrpc"], "2.0");
    EXPECT_EQ(j["id"], "req-003");
    EXPECT_TRUE(j.contains("result"));
    EXPECT_FALSE(j.contains("error"));
}

// 测试4: 错误响应序列化
TEST(JsonRpcResponseTest, ErrorToJson) {
    auto response = JsonRpcResponse::create_error(
        "req-004",
        ErrorCode::InvalidParams,
        "Invalid parameters"
    );
    std::string json = response.to_json();

    auto j = json::parse(json);
    EXPECT_TRUE(j.contains("error"));
    EXPECT_FALSE(j.contains("result"));
    EXPECT_EQ(j["error"]["code"], -32602);
    EXPECT_EQ(j["error"]["message"], "Invalid parameters");
}

// 测试5: 往返测试
TEST(JsonRpcResponseTest, RoundTrip) {
    auto original = JsonRpcResponse::create_success("req-005", R"({"value":42})");

    std::string json = original.to_json();
    JsonRpcResponse restored = JsonRpcResponse::from_json(json);

    EXPECT_EQ(original.id(), restored.id());
    EXPECT_EQ(original.is_success(), restored.is_success());
}
```

---

### 10.2 调试技巧

#### 技巧1: 打印响应详情

```cpp
void debug_response(const JsonRpcResponse& response) {
    std::cout << "=== JsonRpcResponse Debug ===" << std::endl;
    std::cout << "ID: " << response.id() << std::endl;

    if (response.is_success()) {
        std::cout << "Type: SUCCESS" << std::endl;
        std::cout << "Result: " << *response.result_json() << std::endl;
    } else if (response.is_error()) {
        std::cout << "Type: ERROR" << std::endl;
        const auto& error = *response.error();
        std::cout << "Code: " << error.code << std::endl;
        std::cout << "Message: " << error.message << std::endl;
        if (!error.data.empty()) {
            std::cout << "Data: " << error.data << std::endl;
        }
    } else {
        std::cout << "Type: INVALID (no result or error)" << std::endl;
    }

    std::cout << "Full JSON:\n" << response.to_json() << std::endl;
}
```

---

## 第十一部分：扩展和演进

### 11.1 可扩展点

#### 扩展1: 添加验证

```cpp
class JsonRpcResponse {
public:
    bool is_valid() const {
        // 检查: result和error不能同时存在
        bool has_result = result_json_.has_value();
        bool has_error = error_.has_value();

        return (has_result && !has_error) || (!has_result && has_error);
    }
};
```

---

### 11.2 未来改进方向

#### 改进1: 强制互斥

```cpp
// 使用std::variant代替两个optional
std::variant<std::string, JsonRpcError> result_or_error_;

bool is_success() const {
    return std::holds_alternative<std::string>(result_or_error_);
}
```

---

## 第十二部分：面试八股文

### 12.1 基础概念题

**Q1: JsonRpcResponse如何表示成功和失败两种状态？**

A: 使用两个`std::optional`成员：

- `std::optional<std::string> result_json_` - 成功时有值
- `std::optional<JsonRpcError> error_` - 失败时有值

这两个字段互斥，体现"要么成功，要么失败"的语义。

---

### 12.2 设计决策题

**Q1: 为什么使用optional而不是指针或空字符串？**

A:

- **optional优点**: 类型安全、语义清晰、无需默认值
- **指针缺点**: 过度复杂、需要内存管理
- **空字符串缺点**: 歧义，无法区分"空result"和"无result"

---

### 12.3 协议规范题

**Q1: JSON-RPC 2.0对响应有什么要求？**

A:

- 必需字段: jsonrpc="2.0", id
- 必须包含result或error，二选一
- error对象必须包含code(整数)和message(字符串)
- result可以是任意JSON类型

---

## 第十三部分：参考资料

### 13.1 相关标准和规范

- [JSON-RPC 2.0 Specification](https://www.jsonrpc.org/specification)
- [A2A Protocol Documentation](../../a2a-protocol.md)

### 13.2 相关代码

- **头文件:** `a2a/include/a2a/core/jsonrpc_response.hpp`
- **实现文件:** `a2a/src/core/jsonrpc_response.cpp`
- **配对模块:** `jsonrpc_request.hpp`
- **使用示例:** `a2a/src/client/a2a_client.cpp`

### 13.3 进一步阅读

- std::optional使用指南
- 双态对象设计模式
- 工厂方法模式

---

**文档版本:** v1.0  
**最后更新:** 2026-02-05  
**作者:** AI Assistant  
**适用A2A版本:** v0.3.0
