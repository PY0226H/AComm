# jsonrpc_request.hpp 模块详解

> **模块位置**: Core Layer (核心层)  
> **文件路径**: `a2a/include/a2a/core/jsonrpc_request.hpp`  
> **文件大小**: 53 行  
> **配对文件**: 需查看 `.cpp` 实现文件

---

## 第一部分：模块概述

### 1.1 模块定位和作用

`jsonrpc_request.hpp` 定义了**JSON-RPC 2.0请求**的数据结构。

**核心职责:**

- 封装JSON-RPC 2.0请求的所有字段
- 提供请求的序列化（to_json）和反序列化（from_json）
- 支持请求的构造和字段访问
- 确保符合JSON-RPC 2.0规范

**解决的问题:**

- 避免手动拼接JSON字符串
- 提供类型安全的请求构造
- 统一请求格式，确保协议兼容性
- 简化客户端和服务端的请求处理

**架构位置:**

```
┌─────────────────────────────────────────┐
│      Client/Server (业务逻辑)           │
│      ↓                                  │
│  A2AClient, TaskManager                 │
├─────────────────────────────────────────┤
│         Core (核心协议)                  │
│  types.hpp → error_code.hpp → exception │
│          ↓                              │
│  a2a_methods.hpp                        │
│          ↓                              │
│  ┌──────────────────┐  ← 你在这里        │
│  │jsonrpc_request.hpp│                  │
│  └──────────────────┘                  │
└─────────────────────────────────────────┘
```

**重要性级别:** ⭐⭐⭐⭐⭐ (核心)  
所有RPC通信的请求数据结构。

---

### 1.2 前置知识要求

**必须掌握:**

- JSON-RPC 2.0协议基础
- C++ 类的构造和getter/setter
- JSON序列化/反序列化概念

**推荐了解:**

- nlohmann/json库的使用
- std::optional的作用

**无需了解:**

- 复杂的序列化框架
- 高级的模板技巧

---

### 1.3 模块依赖关系

**依赖关系:**

```
标准库 (string, optional, memory)
    ↓
jsonrpc_request.hpp (本模块)
    ↓
├─ a2a_client.cpp (构造请求)
├─ http_client.cpp (发送请求)
└─ task_manager.cpp (接收请求)
```

---

## 第二部分：核心概念和术语

### 2.1 JSON-RPC 2.0请求格式

**标准格式:**

```json
{
  "jsonrpc": "2.0",
  "id": "req-123",
  "method": "message/send",
  "params": {
    "message": {...},
    "context_id": "ctx-001"
  }
}
```

**字段说明:**

| 字段    | 类型          | 必需性  | 说明                     |
| ------- | ------------- | ------- | ------------------------ |
| jsonrpc | string        | ✅ 必需 | 协议版本，必须是"2.0"    |
| id      | string/number | ⚠️ 可选 | 请求标识符，用于关联响应 |
| method  | string        | ✅ 必需 | 要调用的方法名           |
| params  | object/array  | ⚠️ 可选 | 方法参数                 |

---

### 2.2 请求ID的作用

**Request ID (请求ID):**

- **作用:** 关联请求和响应
- **类型:** 字符串或数字（A2A使用字符串）
- **生成:** 客户端生成唯一ID
- **省略:** notification请求可省略（不需要响应）

**示例:**

```
客户端                    服务端
  ↓
发送 {"id": "req-1", ...}
  ↓                        ↓
                     处理请求
                           ↓
  ↓                  返回 {"id": "req-1", result: ...}
  ↓                        ↓
接收响应，匹配ID
```

---

### 2.3 关键术语表

| 术语     | 英文                       | 定义                       | 使用场景       |
| -------- | -------------------------- | -------------------------- | -------------- |
| JSON-RPC | JSON Remote Procedure Call | 基于JSON的远程过程调用协议 | A2A通信        |
| 请求ID   | Request ID                 | 标识单次请求的唯一值       | 关联请求响应   |
| 方法     | Method                     | RPC调用的目标函数名        | message/send等 |
| 参数     | Params                     | 方法的输入参数             | JSON对象或数组 |
| 通知     | Notification               | 无需响应的请求（无id）     | 单向消息       |

---

## 第三部分：数据结构详解

### 3.1 类: JsonRpcRequest

**完整定义:**

```cpp
class JsonRpcRequest {
public:
    // 构造函数
    JsonRpcRequest() = default;
    JsonRpcRequest(const std::string& id,
                   const std::string& method,
                   const std::string& params_json = "{}");

    // Getters
    const std::string& jsonrpc() const;
    const std::string& id() const;
    const std::string& method() const;
    const std::string& params_json() const;

    // Setters
    void set_id(const std::string& id);
    void set_method(const std::string& method);
    void set_params_json(const std::string& params);

    // 序列化/反序列化
    std::string to_json() const;
    static JsonRpcRequest from_json(const std::string& json);

private:
    std::string jsonrpc_ = "2.0";
    std::string id_;
    std::string method_;
    std::string params_json_ = "{}";
};
```

---

### 3.2 成员变量详解

#### 成员1: jsonrpc\_

**类型:** `std::string`

**默认值:** `"2.0"`

**作用:** 标识JSON-RPC协议版本

**特点:**

- 固定为"2.0"
- 符合JSON-RPC 2.0规范
- 只读（无setter，构造时确定）

---

#### 成员2: id\_

**类型:** `std::string`

**默认值:** 空字符串

**作用:** 请求的唯一标识符

**特点:**

- 可选字段（notification请求可为空）
- 客户端生成（通常使用UUID或递增数字）
- 用于关联请求和响应

**生成策略:**

```cpp
// 策略1: UUID
std::string id = generate_uuid();  // "550e8400-e29b-41d4-a716-446655440000"

// 策略2: 时间戳 + 随机数
std::string id = "req-" + std::to_string(timestamp()) + "-" + random();

// 策略3: 递增序列
static int counter = 0;
std::string id = "req-" + std::to_string(++counter);
```

---

#### 成员3: method\_

**类型:** `std::string`

**默认值:** 空字符串

**作用:** 要调用的RPC方法名

**特点:**

- 必需字段
- 应使用`A2AMethods`常量
- 区分大小写

**示例:**

```cpp
request.set_method(A2AMethods::MESSAGE_SEND);
// method_ = "message/send"
```

---

#### 成员4: params*json*

**类型:** `std::string`

**默认值:** `"{}"`

**作用:** 方法参数的JSON字符串表示

**特点:**

- 可选字段（默认为空对象）
- 存储为JSON字符串而非结构化数据
- 灵活支持各种参数结构

**为什么存储JSON字符串而非json对象:**

1. **解耦:** 不依赖特定JSON库
2. **灵活:** 支持任意参数结构
3. **延迟解析:** 只在需要时解析
4. **简化:** 避免模板复杂性

**示例:**

```cpp
// 简单参数
request.set_params_json(R"({"id": "task-123"})");

// 复杂参数
json params;
params["message"] = message.to_json();
params["context_id"] = "ctx-001";
request.set_params_json(params.dump());
```

---

### 3.3 构造函数详解

#### 构造函数1: 默认构造

**签名:**

```cpp
JsonRpcRequest() = default;
```

**作用:** 创建空的请求对象

**初始化后的状态:**

- `jsonrpc_ = "2.0"`
- `id_ = ""`
- `method_ = ""`
- `params_json_ = "{}"`

**使用场景:**

```cpp
JsonRpcRequest request;
request.set_id("req-001");
request.set_method(A2AMethods::TASK_GET);
request.set_params_json(R"({"id": "task-123"})");
```

---

#### 构造函数2: 带参数构造

**签名:**

```cpp
JsonRpcRequest(const std::string& id,
               const std::string& method,
               const std::string& params_json = "{}");
```

**参数:**

| 参数        | 类型               | 默认值 | 说明     |
| ----------- | ------------------ | ------ | -------- |
| id          | const std::string& | 无     | 请求ID   |
| method      | const std::string& | 无     | 方法名   |
| params_json | const std::string& | `"{}"` | 参数JSON |

**使用场景:**

```cpp
// 无参数方法
JsonRpcRequest request("req-001", A2AMethods::TASK_GET);

// 有参数方法
JsonRpcRequest request("req-002",
                       A2AMethods::MESSAGE_SEND,
                       params.dump());
```

---

### 3.4 成员函数详解

#### Getter函数

**签名:**

```cpp
const std::string& jsonrpc() const { return jsonrpc_; }
const std::string& id() const { return id_; }
const std::string& method() const { return method_; }
const std::string& params_json() const { return params_json_; }
```

**特点:**

- 返回const引用，避免拷贝
- const成员函数，不修改对象
- 简单的inline函数

---

#### Setter函数

**签名:**

```cpp
void set_id(const std::string& id) { id_ = id; }
void set_method(const std::string& method) { method_ = method; }
void set_params_json(const std::string& params) { params_json_ = params; }
```

**注意:** 没有`set_jsonrpc()`，版本固定为"2.0"

---

#### 序列化函数: to_json()

**签名:**

```cpp
std::string to_json() const;
```

**功能:** 将请求对象序列化为JSON字符串

**实现（推测）:**

```cpp
std::string JsonRpcRequest::to_json() const {
    json j;
    j["jsonrpc"] = jsonrpc_;
    j["id"] = id_;
    j["method"] = method_;
    j["params"] = json::parse(params_json_);  // 解析params字符串
    return j.dump();
}
```

**输出示例:**

```json
{
  "jsonrpc": "2.0",
  "id": "req-123",
  "method": "tasks/get",
  "params": { "id": "task-456" }
}
```

---

#### 反序列化函数: from_json()

**签名:**

```cpp
static JsonRpcRequest from_json(const std::string& json);
```

**功能:** 从JSON字符串反序列化为请求对象

**实现（推测）:**

```cpp
JsonRpcRequest JsonRpcRequest::from_json(const std::string& json_str) {
    json j = json::parse(json_str);

    JsonRpcRequest request;
    request.set_id(j.value("id", ""));
    request.set_method(j.value("method", ""));

    if (j.contains("params")) {
        request.set_params_json(j["params"].dump());
    }

    return request;
}
```

**错误处理:**

- JSON解析失败：抛出`json::parse_error`
- 缺少method字段：可能抛出异常或返回空

---

## 第四部分：API接口详解

### 4.1 构造请求的两种方式

**方式1: 默认构造 + Setter**

```cpp
JsonRpcRequest request;
request.set_id("req-001");
request.set_method(A2AMethods::MESSAGE_SEND);

json params;
params["message"] = message.to_json();
request.set_params_json(params.dump());
```

**方式2: 带参构造**

```cpp
json params;
params["message"] = message.to_json();

JsonRpcRequest request("req-001",
                       A2AMethods::MESSAGE_SEND,
                       params.dump());
```

---

### 4.2 典型使用流程

```
1. 创建JsonRpcRequest对象
   ↓
2. 设置id、method、params
   ↓
3. 序列化 to_json()
   ↓
4. 通过HTTP发送JSON字符串
   ↓
5. 接收响应JSON
   ↓
6. 解析为JsonRpcResponse
```

---

## 第五部分：实现细节

### 5.1 为什么params存储为字符串？

**对比方案:**

**方案1: 存储JSON字符串（当前方案）** ✅

```cpp
std::string params_json_;
```

- 优点：解耦、灵活、简单
- 缺点：需要序列化/反序列化开销

**方案2: 存储json对象**

```cpp
nlohmann::json params_;
```

- 优点：直接访问字段
- 缺点：强依赖nlohmann/json、头文件膨胀

**方案3: 模板化**

```cpp
template<typename ParamsT>
class JsonRpcRequest { ParamsT params_; };
```

- 优点：类型安全
- 缺点：过度工程化、复杂度高

**选择字符串的理由:**

- A2A协议参数结构不固定
- 避免模板复杂性
- 保持头文件简洁

---

### 5.2 为什么jsonrpc\_固定为"2.0"？

**设计决策:**

```cpp
std::string jsonrpc_ = "2.0";  // 硬编码
```

**理由:**

1. **规范要求:** JSON-RPC 2.0规定该字段必须是"2.0"
2. **避免错误:** 禁止修改，防止协议不兼容
3. **简化API:** 无需暴露setter

**如果需要支持其他版本:**

- 创建新类（如`JsonRpc1Request`）
- 或使用模板参数

---

### 5.3 序列化的异常安全

**to_json可能的异常:**

```cpp
std::string to_json() const {
    json j;
    j["params"] = json::parse(params_json_);  // 可能抛json::parse_error
    return j.dump();
}
```

**异常安全策略:**

- 调用方需要捕获异常
- 或在构造时验证params_json格式

---

## 第六部分：设计模式和最佳实践

### 6.1 使用的设计模式

#### 模式1: 数据传输对象 (DTO)

**定义:** 纯数据结构，用于进程间或网络传输

**特点:**

- 只包含数据字段
- 提供getter/setter
- 支持序列化

**A2A的应用:**

```cpp
JsonRpcRequest (DTO)
    ↓ 序列化
JSON字符串
    ↓ 网络传输
接收端
    ↓ 反序列化
JsonRpcRequest (DTO)
```

---

#### 模式2: 工厂方法（静态构造）

**实现:**

```cpp
static JsonRpcRequest from_json(const std::string& json);
```

**优点:**

- 命名构造函数
- 表达创建意图
- 可处理复杂逻辑

---

### 6.2 编码最佳实践

#### 实践1: 返回const引用

```cpp
const std::string& id() const { return id_; }
```

**优点:**

- 避免字符串拷贝
- 高效访问

**注意:**

- 不要返回临时对象的引用
- 确保对象生命周期

---

#### 实践2: 提供默认值

```cpp
JsonRpcRequest(... const std::string& params_json = "{}")
```

**优点:**

- 参数可选
- 简化调用

---

## 第七部分：使用示例

### 7.1 基本使用场景

#### 示例1: 查询任务

```cpp
#include "a2a/core/jsonrpc_request.hpp"
#include "a2a/core/a2a_methods.hpp"

// 构造请求
JsonRpcRequest request;
request.set_id("req-001");
request.set_method(A2AMethods::TASK_GET);
request.set_params_json(R"({"id": "task-123"})");

// 序列化
std::string json = request.to_json();
std::cout << json << std::endl;
```

**输出:**

```json
{
  "jsonrpc": "2.0",
  "id": "req-001",
  "method": "tasks/get",
  "params": { "id": "task-123" }
}
```

---

#### 示例2: 发送消息

```cpp
// 准备参数
json params;
params["message"] = message.to_json();
params["context_id"] = "ctx-math-001";
params["history_length"] = 10;

// 构造请求
JsonRpcRequest request("req-002",
                       A2AMethods::MESSAGE_SEND,
                       params.dump());

// 发送
std::string response_json = http_client.post(url, request.to_json());
```

---

#### 示例3: 解析接收到的请求（服务端）

```cpp
// 接收HTTP请求体
std::string request_body = http_request.body();

// 反序列化
JsonRpcRequest request = JsonRpcRequest::from_json(request_body);

// 验证方法
if (!A2AMethods::is_valid_method(request.method())) {
    throw A2AException("Method not found", ErrorCode::MethodNotFound);
}

// 路由处理
if (request.method() == A2AMethods::TASK_GET) {
    handle_task_get(request);
}
```

---

### 7.2 高级使用场景

#### 场景1: 批量请求

```cpp
std::vector<JsonRpcRequest> requests;

for (const auto& task_id : task_ids) {
    json params;
    params["id"] = task_id;

    requests.emplace_back(
        "req-" + task_id,
        A2AMethods::TASK_GET,
        params.dump()
    );
}

// 并发发送
for (auto& req : requests) {
    async_send(req.to_json());
}
```

---

#### 场景2: 请求日志

```cpp
void log_request(const JsonRpcRequest& request) {
    std::cout << "=== RPC Request ===" << std::endl;
    std::cout << "ID: " << request.id() << std::endl;
    std::cout << "Method: " << request.method() << std::endl;
    std::cout << "Params: " << request.params_json() << std::endl;
    std::cout << "Full JSON: " << request.to_json() << std::endl;
}
```

---

## 第八部分：常见问题和陷阱

### 8.1 常见错误

#### 错误1: params_json格式错误

```cpp
// ❌ 错误：不是合法JSON
request.set_params_json("invalid json");

// to_json()会抛异常
try {
    std::string json = request.to_json();
} catch (const json::parse_error& e) {
    std::cerr << "Invalid params JSON" << std::endl;
}

// ✓ 正确：确保是合法JSON
json params;
params["id"] = "task-123";
request.set_params_json(params.dump());
```

---

#### 错误2: 忘记设置method

```cpp
// ❌ 错误：method为空
JsonRpcRequest request;
request.set_id("req-001");
// 忘记设置method
std::string json = request.to_json();  // method = ""

// ✓ 正确：验证必需字段
if (request.method().empty()) {
    throw std::invalid_argument("Method is required");
}
```

---

#### 错误3: ID冲突

```cpp
// ❌ 危险：重复使用ID
JsonRpcRequest req1("req-001", ...);
JsonRpcRequest req2("req-001", ...);  // 相同ID
// 响应时无法区分

// ✓ 正确：使用唯一ID
class RequestIdGenerator {
    std::atomic<int> counter_{0};
public:
    std::string generate() {
        return "req-" + std::to_string(++counter_);
    }
};
```

---

### 8.2 常见问题解答

**Q1: 如何知道请求是否是notification？**

A: 检查ID是否为空：

```cpp
bool is_notification(const JsonRpcRequest& request) {
    return request.id().empty();
}
```

**注意:** JSON-RPC 2.0规定notification不应包含id字段

---

**Q2: params可以是数组吗？**

A: 可以，JSON-RPC支持params为数组或对象：

```cpp
// 对象参数（推荐）
request.set_params_json(R"({"id": "task-123"})");

// 数组参数（也支持）
request.set_params_json(R"(["task-123", true])");
```

**A2A协议建议:** 使用对象参数，语义更清晰

---

**Q3: 如何处理大参数？**

A:

- 小参数（<1KB）：直接内嵌
- 大参数（>1KB）：考虑压缩或引用传递

```cpp
// 大文件不应内嵌
// ❌ 不推荐
params["file_content"] = base64_encode(large_file);  // 几MB

// ✓ 推荐：使用URL引用
params["file_url"] = "https://storage.example.com/file123";
```

---

## 第九部分：与其他模块的关系

### 9.1 上游依赖

```
jsonrpc_request.hpp
    ↑
a2a_methods.hpp (方法常量)
    ↑
nlohmann/json (序列化，实现文件中)
```

---

### 9.2 下游使用方

```
jsonrpc_request.hpp
    ↓
├─ a2a_client.cpp (客户端构造请求)
├─ http_client.cpp (发送请求)
├─ task_manager.cpp (服务端接收请求)
└─ jsonrpc_response.hpp (配对使用)
```

---

### 9.3 协作场景

#### 场景: 完整的RPC流程

```
客户端:
1. 创建JsonRpcRequest
2. 设置method和params
3. to_json() 序列化
4. HTTP POST发送

服务端:
5. 接收HTTP body
6. from_json() 反序列化
7. 验证method
8. 提取params并处理
9. 构造JsonRpcResponse
10. 返回响应
```

---

## 第十部分：测试和调试

### 10.1 单元测试

```cpp
#include <gtest/gtest.h>
#include "a2a/core/jsonrpc_request.hpp"

// 测试1: 默认构造
TEST(JsonRpcRequestTest, DefaultConstruction) {
    JsonRpcRequest request;
    EXPECT_EQ(request.jsonrpc(), "2.0");
    EXPECT_TRUE(request.id().empty());
    EXPECT_TRUE(request.method().empty());
    EXPECT_EQ(request.params_json(), "{}");
}

// 测试2: 带参构造
TEST(JsonRpcRequestTest, ParameterizedConstruction) {
    JsonRpcRequest request("req-001", "tasks/get", R"({"id":"task-123"})");
    EXPECT_EQ(request.id(), "req-001");
    EXPECT_EQ(request.method(), "tasks/get");
    EXPECT_EQ(request.params_json(), R"({"id":"task-123"})");
}

// 测试3: 序列化
TEST(JsonRpcRequestTest, ToJson) {
    JsonRpcRequest request("req-001", "tasks/get");
    std::string json = request.to_json();

    auto j = json::parse(json);
    EXPECT_EQ(j["jsonrpc"], "2.0");
    EXPECT_EQ(j["id"], "req-001");
    EXPECT_EQ(j["method"], "tasks/get");
}

// 测试4: 反序列化
TEST(JsonRpcRequestTest, FromJson) {
    std::string json_str = R"({
        "jsonrpc": "2.0",
        "id": "req-002",
        "method": "message/send",
        "params": {"text": "hello"}
    })";

    JsonRpcRequest request = JsonRpcRequest::from_json(json_str);
    EXPECT_EQ(request.id(), "req-002");
    EXPECT_EQ(request.method(), "message/send");
}

// 测试5: 往返序列化
TEST(JsonRpcRequestTest, RoundTrip) {
    JsonRpcRequest original("req-003", "tasks/cancel", R"({"id":"task-456"})");

    std::string json = original.to_json();
    JsonRpcRequest restored = JsonRpcRequest::from_json(json);

    EXPECT_EQ(original.id(), restored.id());
    EXPECT_EQ(original.method(), restored.method());
}
```

---

### 10.2 调试技巧

#### 技巧1: 打印请求详情

```cpp
void debug_request(const JsonRpcRequest& request) {
    std::cout << "=== JsonRpcRequest Debug ===" << std::endl;
    std::cout << "Protocol: " << request.jsonrpc() << std::endl;
    std::cout << "ID: " << (request.id().empty() ? "<empty>" : request.id()) << std::endl;
    std::cout << "Method: " << request.method() << std::endl;
    std::cout << "Params: " << request.params_json() << std::endl;
    std::cout << "Full JSON:\n" << request.to_json() << std::endl;
}
```

---

## 第十一部分：扩展和演进

### 11.1 可扩展点

#### 扩展1: 支持批量请求

```cpp
class JsonRpcBatchRequest {
    std::vector<JsonRpcRequest> requests_;
public:
    void add(const JsonRpcRequest& req) {
        requests_.push_back(req);
    }

    std::string to_json() const {
        json j = json::array();
        for (const auto& req : requests_) {
            j.push_back(json::parse(req.to_json()));
        }
        return j.dump();
    }
};
```

---

### 11.2 未来改进方向

#### 改进1: 类型安全的参数

```cpp
template<typename ParamsT>
class TypedJsonRpcRequest {
    ParamsT params_;

public:
    std::string to_json() const {
        json j;
        j["params"] = params_.to_json();
        return j.dump();
    }
};

// 使用
TypedJsonRpcRequest<MessageSendParams> request;
```

---

## 第十二部分：面试八股文

### 12.1 基础概念题

**Q1: JsonRpcRequest包含哪些字段？各自的作用是什么？**

A: 4个字段：

1. **jsonrpc**: 协议版本，固定为"2.0"
2. **id**: 请求标识符，用于关联响应
3. **method**: 要调用的RPC方法名
4. **params**: 方法参数（JSON字符串）

---

### 12.2 设计决策题

**Q1: 为什么params存储为JSON字符串而不是json对象？**

A:

1. **解耦**: 不强依赖nlohmann/json
2. **灵活**: 支持任意参数结构
3. **简化**: 避免模板复杂性
4. **延迟解析**: 只在需要时解析

**权衡**: 需要序列化/反序列化开销

---

### 12.3 协议规范题

**Q1: JSON-RPC 2.0对请求有什么要求？**

A:

- **必需字段**: jsonrpc="2.0", method
- **可选字段**: id, params
- **Notification**: 无id字段的请求
- **params类型**: 对象或数组

---

## 第十三部分：参考资料

### 13.1 相关标准和规范

- [JSON-RPC 2.0 Specification](https://www.jsonrpc.org/specification)
- [A2A Protocol Documentation](../../a2a-protocol.md)

### 13.2 相关代码

- **本模块:** `a2a/include/a2a/core/jsonrpc_request.hpp`
- **实现文件:** (需查看 `.cpp` 文件)
- **配对模块:** `jsonrpc_response.hpp`
- **使用示例:** `a2a/src/client/a2a_client.cpp`

### 13.3 进一步阅读

- JSON-RPC 2.0 vs REST API对比
- RPC框架设计模式
- 序列化性能优化

---

**文档版本:** v1.0  
**最后更新:** 2026-02-05  
**作者:** AI Assistant  
**适用A2A版本:** v0.3.0
