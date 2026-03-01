# a2a_methods.hpp 模块详解

> **模块位置**: Core Layer (核心层)  
> **文件路径**: `a2a/include/a2a/core/a2a_methods.hpp`  
> **文件大小**: 49 行  
> **配对文件**: 无（仅头文件）

---

## 第一部分：模块概述

### 1.1 模块定位和作用

`a2a_methods.hpp` 是A2A协议的**RPC方法名定义模块**，定义了所有支持的JSON-RPC方法常量。

**核心职责:**

- 定义A2A协议支持的所有RPC方法名称常量
- 提供方法验证函数（is_valid_method）
- 提供流式方法判断函数（is_streaming_method）
- 避免硬编码字符串，提高代码可维护性

**解决的问题:**

- 统一方法名称，避免拼写错误
- 提供编译时检查的方法名常量
- 区分同步方法和流式方法
- 便于方法路由和验证

**架构位置:**

```
┌─────────────────────────────────────────┐
│         Examples (应用示例)              │
├─────────────────────────────────────────┤
│         Client/Server (业务逻辑)         │
│           ↓                             │
│      A2AClient, TaskManager             │
├─────────────────────────────────────────┤
│         Core (核心协议)                  │
│      types.hpp → error_code.hpp         │
│           ↓                             │
│      ┌──────────────┐  ← 你在这里        │
│      │a2a_methods.hpp│                  │
│      └──────────────┘                   │
└─────────────────────────────────────────┘
```

**重要性级别:** ⭐⭐⭐⭐ (重要)  
RPC通信的基础，客户端和服务端都依赖它。

---

### 1.2 前置知识要求

**必须掌握:**

- C++ `static constexpr` 关键字
- 字符串常量
- JSON-RPC方法调用概念

**推荐了解:**

- Server-Sent Events (SSE)
- 流式vs同步请求的区别

**无需了解:**

- 复杂的模板元编程
- 反射机制

---

### 1.3 模块依赖关系

**依赖关系:**

```
标准库 (string)
    ↓
a2a_methods.hpp (本模块)
    ↓
├─ a2a_client.cpp (调用方法)
├─ task_manager.cpp (处理方法)
└─ jsonrpc_request.hpp (方法验证)
```

**特点:**

- ✅ **零项目内部依赖** - 只依赖标准库
- ✅ **被客户端使用** - 构造RPC请求
- ✅ **被服务端使用** - 方法路由和验证

---

## 第二部分：核心概念和术语

### 2.1 领域概念

#### 概念1: JSON-RPC 方法 (Method)

**定义:** JSON-RPC 2.0中的method字段，标识要调用的远程过程

**格式:** `<资源>/<操作>` 或 `<资源>/<子资源>/<操作>`

**示例:**

```json
{
  "jsonrpc": "2.0",
  "method": "message/send",
  "params": {...},
  "id": "req-001"
}
```

---

#### 概念2: 同步方法 vs 流式方法

**同步方法:**

- **特点:** 一次请求，一次响应
- **示例:** `message/send`, `tasks/get`
- **响应:** JSON-RPC标准响应

**流式方法:**

- **特点:** 一次请求，多次响应（SSE）
- **示例:** `message/stream`, `tasks/resubscribe`
- **响应:** Server-Sent Events流

**对比表:**

| 特性     | 同步方法       | 流式方法             |
| -------- | -------------- | -------------------- |
| 请求次数 | 1次            | 1次                  |
| 响应次数 | 1次            | 多次（持续）         |
| 传输方式 | HTTP POST      | SSE (HTTP streaming) |
| 连接     | 短连接         | 长连接               |
| 适用场景 | 简单查询、操作 | 实时更新、长任务     |

---

#### 概念3: A2A协议定义的方法分类

**消息方法 (Message Methods):**

- `message/send` - 发送消息并等待响应
- `message/stream` - 发送消息并接收流式响应

**任务方法 (Task Methods):**

- `tasks/get` - 获取任务详情
- `tasks/cancel` - 取消任务
- `tasks/resubscribe` - 重新订阅任务更新（流式）

**推送通知方法 (Push Notification Methods):**

- `tasks/pushNotificationConfig/set` - 设置推送配置
- `tasks/pushNotificationConfig/get` - 获取推送配置

---

### 2.2 关键术语表

| 术语     | 英文               | 定义                 | 使用场景     |
| -------- | ------------------ | -------------------- | ------------ |
| RPC方法  | RPC Method         | 远程过程调用的方法名 | JSON-RPC请求 |
| 流式响应 | Streaming Response | 持续发送的响应流     | SSE          |
| 方法路由 | Method Routing     | 根据方法名分发请求   | 服务端处理   |
| 方法常量 | Method Constant    | 编译时确定的方法名   | 避免拼写错误 |

---

## 第三部分：数据结构详解

### 3.1 类: A2AMethods

**完整定义:**

```cpp
class A2AMethods {
public:
    // 消息方法
    static constexpr const char* MESSAGE_SEND = "message/send";
    static constexpr const char* MESSAGE_STREAM = "message/stream";

    // 任务方法
    static constexpr const char* TASK_GET = "tasks/get";
    static constexpr const char* TASK_CANCEL = "tasks/cancel";
    static constexpr const char* TASK_SUBSCRIBE = "tasks/resubscribe";

    // 推送通知方法
    static constexpr const char* TASK_PUSH_NOTIFICATION_CONFIG_SET =
        "tasks/pushNotificationConfig/set";
    static constexpr const char* TASK_PUSH_NOTIFICATION_CONFIG_GET =
        "tasks/pushNotificationConfig/get";

    // 辅助函数
    static bool is_streaming_method(const std::string& method);
    static bool is_valid_method(const std::string& method);
};
```

**设计特点:**

- 纯静态类，无实例化需求
- 所有成员都是static
- constexpr确保编译时常量
- 只提供命名空间和工具函数

---

### 3.2 方法常量详解

#### 常量1: MESSAGE_SEND

**定义:**

```cpp
static constexpr const char* MESSAGE_SEND = "message/send";
```

**含义:** 发送消息给Agent，等待响应

**请求参数:**

```json
{
  "method": "message/send",
  "params": {
    "message": {
      "role": "user",
      "parts": [{ "kind": "text", "text": "Hello" }]
    },
    "context_id": "ctx-001",
    "history_length": 10
  }
}
```

**响应类型:**

- 可能返回 `AgentTask` (如果Agent创建任务)
- 可能返回 `AgentMessage` (如果Agent直接响应)

**使用场景:**

- 发送用户消息
- 请求Agent处理
- 获取同步响应

---

#### 常量2: MESSAGE_STREAM

**定义:**

```cpp
static constexpr const char* MESSAGE_STREAM = "message/stream";
```

**含义:** 发送消息并接收流式响应（SSE）

**请求参数:** 与MESSAGE_SEND相同

**响应类型:** Server-Sent Events流

**SSE事件示例:**

```
event: thinking
data: {"message": "正在思考..."}

event: content
data: {"text": "答案是"}

event: content
data: {"text": " 42"}

event: done
data: {"task_id": "task-123"}
```

**使用场景:**

- 实时查看Agent思考过程
- 逐字显示生成内容
- 长时间运行的任务

---

#### 常量3: TASK_GET

**定义:**

```cpp
static constexpr const char* TASK_GET = "tasks/get";
```

**含义:** 查询任务的当前状态

**请求参数:**

```json
{
  "method": "tasks/get",
  "params": {
    "id": "task-123",
    "include_history": true,
    "history_length": 20
  }
}
```

**响应:** `AgentTask` 对象

**使用场景:**

- 轮询任务状态
- 获取任务结果
- 查看任务历史

---

#### 常量4: TASK_CANCEL

**定义:**

```cpp
static constexpr const char* TASK_CANCEL = "tasks/cancel";
```

**含义:** 取消正在运行的任务

**请求参数:**

```json
{
  "method": "tasks/cancel",
  "params": {
    "id": "task-123"
  }
}
```

**响应:** 更新后的 `AgentTask` (状态为Canceled)

**前置条件:**

- 任务必须存在
- 任务状态为Submitted或Running

**使用场景:**

- 用户主动取消
- 超时取消
- 资源清理

---

#### 常量5: TASK_SUBSCRIBE

**定义:**

```cpp
static constexpr const char* TASK_SUBSCRIBE = "tasks/resubscribe";
```

**含义:** 重新订阅任务的更新（流式）

**请求参数:**

```json
{
  "method": "tasks/resubscribe",
  "params": {
    "id": "task-123"
  }
}
```

**响应类型:** SSE流，任务状态更新时推送

**SSE事件示例:**

```
event: task_update
data: {"task": {"id": "task-123", "status": {"state": "running"}}}

event: task_update
data: {"task": {"id": "task-123", "status": {"state": "completed"}}}
```

**使用场景:**

- 实时监控任务进度
- 客户端重连后恢复订阅
- 多客户端同步

---

#### 常量6: TASK_PUSH_NOTIFICATION_CONFIG_SET

**定义:**

```cpp
static constexpr const char* TASK_PUSH_NOTIFICATION_CONFIG_SET =
    "tasks/pushNotificationConfig/set";
```

**含义:** 设置任务推送通知的配置

**请求参数:**

```json
{
  "method": "tasks/pushNotificationConfig/set",
  "params": {
    "url": "https://callback.example.com/webhook",
    "headers": {
      "Authorization": "Bearer token123"
    }
  }
}
```

**响应:** 配置确认

**使用场景:**

- 配置webhook回调
- 任务完成时主动推送
- 避免轮询

---

#### 常量7: TASK_PUSH_NOTIFICATION_CONFIG_GET

**定义:**

```cpp
static constexpr const char* TASK_PUSH_NOTIFICATION_CONFIG_GET =
    "tasks/pushNotificationConfig/get";
```

**含义:** 获取当前的推送通知配置

**请求参数:**

```json
{
  "method": "tasks/pushNotificationConfig/get",
  "params": {}
}
```

**响应:** 当前配置信息

---

### 3.3 辅助函数详解

#### 函数1: is_streaming_method

**签名:**

```cpp
static bool is_streaming_method(const std::string& method);
```

**功能:** 判断方法是否需要流式响应

**实现:**

```cpp
return method == MESSAGE_STREAM || method == TASK_SUBSCRIBE;
```

**流式方法列表:**

- `message/stream`
- `tasks/resubscribe`

**使用场景:**

```cpp
if (A2AMethods::is_streaming_method(method)) {
    // 使用SSE传输
    setup_sse_connection();
} else {
    // 普通HTTP POST
    send_json_request();
}
```

---

#### 函数2: is_valid_method

**签名:**

```cpp
static bool is_valid_method(const std::string& method);
```

**功能:** 验证方法名是否为A2A支持的方法

**实现:**

```cpp
return method == MESSAGE_SEND ||
       method == MESSAGE_STREAM ||
       method == TASK_GET ||
       method == TASK_CANCEL ||
       method == TASK_SUBSCRIBE ||
       method == TASK_PUSH_NOTIFICATION_CONFIG_SET ||
       method == TASK_PUSH_NOTIFICATION_CONFIG_GET;
```

**使用场景:**

```cpp
// 服务端验证
if (!A2AMethods::is_valid_method(request.method())) {
    throw A2AException("Method not found", ErrorCode::MethodNotFound);
}
```

---

## 第四部分：API接口详解

### 4.1 公共接口清单

**方法常量 (7个):**

```cpp
MESSAGE_SEND
MESSAGE_STREAM
TASK_GET
TASK_CANCEL
TASK_SUBSCRIBE
TASK_PUSH_NOTIFICATION_CONFIG_SET
TASK_PUSH_NOTIFICATION_CONFIG_GET
```

**工具函数 (2个):**

```cpp
bool is_streaming_method(const std::string& method);
bool is_valid_method(const std::string& method);
```

---

### 4.2 使用流程

**客户端使用:**

```
1. 选择方法常量（如A2AMethods::MESSAGE_SEND）
   ↓
2. 构造JsonRpcRequest，method字段使用常量
   ↓
3. 发送请求
   ↓
4. 接收响应
```

**服务端使用:**

```
1. 接收JSON-RPC请求
   ↓
2. 使用is_valid_method()验证方法
   ↓
3. 使用is_streaming_method()选择传输方式
   ↓
4. 路由到对应的处理函数
   ↓
5. 返回响应
```

---

## 第五部分：实现细节

### 5.1 static constexpr的作用

**为什么使用constexpr?**

```cpp
static constexpr const char* MESSAGE_SEND = "message/send";
```

**优点:**

1. **编译时常量:** 值在编译期确定
2. **无运行时开销:** 不需要初始化代码
3. **内联优化:** 编译器可直接替换为字符串字面量
4. **类型安全:** 不是宏，有类型检查

**对比宏定义:**

```cpp
// 宏（不推荐）
#define MESSAGE_SEND "message/send"
// 问题：无作用域、不安全、难调试

// constexpr（推荐）
static constexpr const char* MESSAGE_SEND = "message/send";
// 优点：有作用域、类型安全、可调试
```

---

### 5.2 为什么设计为静态类？

**设计选择:**

- 所有成员都是static
- 无构造函数（不可实例化）
- 纯工具类

**原因:**

1. **无状态:** 只提供常量和工具函数
2. **全局访问:** 任何地方都可以使用
3. **避免实例化开销:** 不需要创建对象

**使用方式:**

```cpp
// 直接使用类名访问
std::string method = A2AMethods::MESSAGE_SEND;

// 不能实例化
// A2AMethods obj;  // 编译错误（如果删除了构造函数）
```

---

### 5.3 字符串比较的性能

**is_valid_method的实现:**

```cpp
return method == MESSAGE_SEND ||  // 字符串比较
       method == MESSAGE_STREAM ||
       // ...
```

**性能分析:**

- 时间复杂度: O(n)，n为方法名长度
- 比较次数: 最多7次（方法数量）
- 短路求值: 匹配后立即返回

**优化方案（如果方法很多）:**

```cpp
// 使用哈希集合
static const std::unordered_set<std::string> valid_methods = {
    MESSAGE_SEND, MESSAGE_STREAM, ...
};

static bool is_valid_method(const std::string& method) {
    return valid_methods.count(method) > 0;  // O(1)平均
}
```

**当前实现合理性:**

- 方法数量少（7个）
- 字符串比较足够快
- 代码简洁易读

---

## 第六部分：设计模式和最佳实践

### 6.1 使用的设计模式

#### 模式1: 常量定义模式 (Constants Class)

**实现:**

```cpp
class A2AMethods {
    static constexpr const char* MESSAGE_SEND = "message/send";
    // ...
};
```

**优点:**

- 集中管理常量
- 避免魔法字符串
- 易于维护和修改

---

#### 模式2: 工具类模式 (Utility Class)

**特点:**

- 只有静态成员
- 不可实例化
- 提供工具函数

---

### 6.2 编码最佳实践

#### 实践1: 使用常量而非硬编码

```cpp
// ❌ 不推荐：硬编码
JsonRpcRequest req;
req.set_method("message/send");  // 拼写错误风险

// ✓ 推荐：使用常量
req.set_method(A2AMethods::MESSAGE_SEND);  // 编译时检查
```

---

#### 实践2: 方法名遵循REST风格

```
<资源>/<操作>
  ↓
message/send
tasks/get
tasks/cancel

<资源>/<子资源>/<操作>
  ↓
tasks/pushNotificationConfig/set
```

**优点:**

- 语义清晰
- 易于理解
- 符合RESTful风格

---

### 6.3 SOLID原则应用

#### S - 单一职责原则 ✓

- `A2AMethods` 只负责方法名定义
- 不涉及请求处理、路由逻辑

#### O - 开闭原则 ⚠️

- 新增方法需要修改类
- 但这是常量定义的固有限制

---

## 第七部分：使用示例

### 7.1 基本使用场景

#### 示例1: 客户端发送消息

```cpp
#include "a2a/core/a2a_methods.hpp"
#include "a2a/core/jsonrpc_request.hpp"

// 创建同步请求
JsonRpcRequest request;
request.set_method(A2AMethods::MESSAGE_SEND);  // 使用常量
request.set_params({
    {"message", message.to_json()},
    {"context_id", "ctx-001"}
});

// 发送请求
auto response = http_client.post(url, request.to_json());
```

---

#### 示例2: 客户端流式请求

```cpp
// 创建流式请求
JsonRpcRequest request;
request.set_method(A2AMethods::MESSAGE_STREAM);  // 流式方法
request.set_params({
    {"message", message.to_json()}
});

// 检查是否需要流式传输
if (A2AMethods::is_streaming_method(request.method())) {
    // 使用SSE
    http_client.post_stream(url, request.to_json(), [](const std::string& event) {
        std::cout << "Received: " << event << std::endl;
    });
} else {
    // 普通POST
    auto response = http_client.post(url, request.to_json());
}
```

---

#### 示例3: 服务端方法路由

```cpp
void TaskManager::handle_request(const JsonRpcRequest& request) {
    // 验证方法
    if (!A2AMethods::is_valid_method(request.method())) {
        throw A2AException("Method not found", ErrorCode::MethodNotFound);
    }

    // 路由到对应处理函数
    const std::string& method = request.method();

    if (method == A2AMethods::MESSAGE_SEND) {
        return handle_message_send(request);
    } else if (method == A2AMethods::MESSAGE_STREAM) {
        return handle_message_stream(request);
    } else if (method == A2AMethods::TASK_GET) {
        return handle_task_get(request);
    } else if (method == A2AMethods::TASK_CANCEL) {
        return handle_task_cancel(request);
    } else if (method == A2AMethods::TASK_SUBSCRIBE) {
        return handle_task_subscribe(request);
    }
    // ...
}
```

---

### 7.2 高级使用场景

#### 场景1: 方法权限控制

```cpp
class MethodAuthorizer {
    std::map<std::string, std::set<std::string>> method_permissions_;

public:
    bool can_access(const std::string& user_role, const std::string& method) {
        // 配置权限
        if (method == A2AMethods::MESSAGE_SEND ||
            method == A2AMethods::MESSAGE_STREAM) {
            return true;  // 所有人都可以发送消息
        }

        if (method == A2AMethods::TASK_CANCEL) {
            return user_role == "admin" || user_role == "owner";
        }

        return false;
    }
};
```

---

#### 场景2: 方法统计和监控

```cpp
class MethodStats {
    std::map<std::string, int> call_counts_;
    std::map<std::string, double> avg_latency_;

public:
    void record_call(const std::string& method, double latency_ms) {
        call_counts_[method]++;
        avg_latency_[method] =
            (avg_latency_[method] * (call_counts_[method] - 1) + latency_ms) /
            call_counts_[method];
    }

    void print_stats() {
        std::cout << "Method Statistics:" << std::endl;
        // 使用常量遍历
        for (const auto& method : {
            A2AMethods::MESSAGE_SEND,
            A2AMethods::MESSAGE_STREAM,
            A2AMethods::TASK_GET,
            A2AMethods::TASK_CANCEL
        }) {
            std::cout << method << ": "
                      << call_counts_[method] << " calls, "
                      << avg_latency_[method] << "ms avg" << std::endl;
        }
    }
};
```

---

### 7.3 与其他模块配合

#### 与A2AClient配合

```cpp
class A2AClient {
public:
    A2AResponse send_message(const MessageSendParams& params) {
        JsonRpcRequest request;
        request.set_method(A2AMethods::MESSAGE_SEND);
        request.set_params(params.to_json());

        return send_rpc_request(request);
    }

    void send_message_streaming(const MessageSendParams& params,
                                Callback callback) {
        JsonRpcRequest request;
        request.set_method(A2AMethods::MESSAGE_STREAM);
        request.set_params(params.to_json());

        send_streaming_request(request, callback);
    }

    AgentTask get_task(const std::string& task_id) {
        JsonRpcRequest request;
        request.set_method(A2AMethods::TASK_GET);
        request.set_params({{"id", task_id}});

        return send_rpc_request(request).as_task();
    }
};
```

---

## 第八部分：常见问题和陷阱

### 8.1 常见错误

#### 错误1: 硬编码方法名

```cpp
// ❌ 错误：硬编码
request.set_method("message/send");  // 拼写错误风险

// ✓ 正确：使用常量
request.set_method(A2AMethods::MESSAGE_SEND);
```

---

#### 错误2: 忘记检查方法有效性

```cpp
// ❌ 危险：直接使用未验证的方法
void handle_request(const JsonRpcRequest& req) {
    route_to_handler(req.method());  // 可能是无效方法
}

// ✓ 安全：先验证
void handle_request(const JsonRpcRequest& req) {
    if (!A2AMethods::is_valid_method(req.method())) {
        throw A2AException("Invalid method", ErrorCode::MethodNotFound);
    }
    route_to_handler(req.method());
}
```

---

#### 错误3: 混淆同步和流式方法

```cpp
// ❌ 错误：用普通POST发送流式请求
request.set_method(A2AMethods::MESSAGE_STREAM);
auto response = http_client.post(url, request.to_json());  // 不会收到流

// ✓ 正确：检查并使用正确的传输方式
if (A2AMethods::is_streaming_method(request.method())) {
    http_client.post_stream(url, request.to_json(), callback);
} else {
    http_client.post(url, request.to_json());
}
```

---

### 8.2 常见问题解答

**Q1: 为什么不使用enum代替字符串常量？**

A: 因为JSON-RPC协议要求method字段是字符串，使用字符串常量更直接：

```cpp
// 如果用enum
enum class Method { MessageSend, MessageStream };
// 还需要额外的转换函数
std::string to_string(Method m);

// 使用字符串常量更直接
static constexpr const char* MESSAGE_SEND = "message/send";
```

---

**Q2: 如何扩展新方法？**

A: 步骤：

1. 在A2AMethods中添加新常量
2. 更新is_valid_method()
3. 如果是流式方法，更新is_streaming_method()
4. 添加对应的处理函数

```cpp
class A2AMethods {
    // 新增方法常量
    static constexpr const char* TASK_LIST = "tasks/list";

    static bool is_valid_method(const std::string& method) {
        return method == MESSAGE_SEND ||
               // ... 其他方法
               method == TASK_LIST;  // 添加新方法
    }
};
```

---

**Q3: is_valid_method性能如何？有更快的方法吗？**

A:

- 当前实现：O(n)，n=方法名长度，最多比较7次
- 优化方案：使用std::unordered_set，O(1)平均
- 当前实现已足够（方法少、字符串短）

---

## 第九部分：与其他模块的关系

### 9.1 上游依赖

**直接依赖:**

```
a2a_methods.hpp
    ↑
std::string (标准库)
```

**特点:**

- ✅ 零项目内部依赖
- ✅ 只依赖标准库

---

### 9.2 下游使用方

**被以下模块使用:**

```
a2a_methods.hpp
    ↓
├─ a2a_client.cpp (构造请求)
├─ task_manager.cpp (方法路由)
├─ jsonrpc_request.hpp (方法验证)
└─ http_server.cpp (SSE判断)
```

---

### 9.3 协作场景

#### 场景: 完整的RPC调用流程

```
1. 客户端选择方法
   ↓
   A2AMethods::MESSAGE_SEND
   ↓
2. 构造JsonRpcRequest
   request.set_method(A2AMethods::MESSAGE_SEND)
   ↓
3. 发送请求
   ↓
4. 服务端验证
   A2AMethods::is_valid_method(request.method())
   ↓
5. 服务端路由
   if (method == A2AMethods::MESSAGE_SEND) ...
   ↓
6. 处理并返回响应
```

---

## 第十部分：测试和调试

### 10.1 单元测试

```cpp
#include <gtest/gtest.h>
#include "a2a/core/a2a_methods.hpp"

// 测试1: 方法常量值正确
TEST(A2AMethodsTest, MethodConstants) {
    EXPECT_STREQ(A2AMethods::MESSAGE_SEND, "message/send");
    EXPECT_STREQ(A2AMethods::MESSAGE_STREAM, "message/stream");
    EXPECT_STREQ(A2AMethods::TASK_GET, "tasks/get");
    EXPECT_STREQ(A2AMethods::TASK_CANCEL, "tasks/cancel");
}

// 测试2: is_streaming_method正确识别
TEST(A2AMethodsTest, StreamingMethods) {
    EXPECT_TRUE(A2AMethods::is_streaming_method("message/stream"));
    EXPECT_TRUE(A2AMethods::is_streaming_method("tasks/resubscribe"));

    EXPECT_FALSE(A2AMethods::is_streaming_method("message/send"));
    EXPECT_FALSE(A2AMethods::is_streaming_method("tasks/get"));
}

// 测试3: is_valid_method正确验证
TEST(A2AMethodsTest, ValidMethods) {
    // 有效方法
    EXPECT_TRUE(A2AMethods::is_valid_method(A2AMethods::MESSAGE_SEND));
    EXPECT_TRUE(A2AMethods::is_valid_method(A2AMethods::TASK_GET));

    // 无效方法
    EXPECT_FALSE(A2AMethods::is_valid_method("invalid/method"));
    EXPECT_FALSE(A2AMethods::is_valid_method(""));
}

// 测试4: 所有方法都能通过验证
TEST(A2AMethodsTest, AllConstantsAreValid) {
    EXPECT_TRUE(A2AMethods::is_valid_method(A2AMethods::MESSAGE_SEND));
    EXPECT_TRUE(A2AMethods::is_valid_method(A2AMethods::MESSAGE_STREAM));
    EXPECT_TRUE(A2AMethods::is_valid_method(A2AMethods::TASK_GET));
    EXPECT_TRUE(A2AMethods::is_valid_method(A2AMethods::TASK_CANCEL));
    EXPECT_TRUE(A2AMethods::is_valid_method(A2AMethods::TASK_SUBSCRIBE));
    EXPECT_TRUE(A2AMethods::is_valid_method(
        A2AMethods::TASK_PUSH_NOTIFICATION_CONFIG_SET));
    EXPECT_TRUE(A2AMethods::is_valid_method(
        A2AMethods::TASK_PUSH_NOTIFICATION_CONFIG_GET));
}
```

---

### 10.2 调试技巧

#### 技巧1: 记录方法调用

```cpp
void log_method_call(const std::string& method) {
    std::cout << "[RPC] Method: " << method;

    if (A2AMethods::is_streaming_method(method)) {
        std::cout << " (streaming)";
    }

    if (!A2AMethods::is_valid_method(method)) {
        std::cout << " [INVALID]";
    }

    std::cout << std::endl;
}
```

---

## 第十一部分：扩展和演进

### 11.1 可扩展点

#### 扩展1: 新增方法

```cpp
class A2AMethods {
    // 现有方法...

    // 新增方法
    static constexpr const char* TASK_LIST = "tasks/list";
    static constexpr const char* AGENT_STATUS = "agent/status";
};
```

---

### 11.2 未来改进方向

#### 改进1: 方法元数据

```cpp
struct MethodMetadata {
    const char* name;
    bool is_streaming;
    bool requires_auth;
    const char* description;
};

static constexpr MethodMetadata MESSAGE_SEND_META = {
    .name = "message/send",
    .is_streaming = false,
    .requires_auth = true,
    .description = "Send a message to the agent"
};
```

---

## 第十二部分：面试八股文

### 12.1 基础概念题

**Q1: A2A协议定义了哪些RPC方法？**

A: 共7个方法，分3类：

**消息方法:**

- message/send (同步)
- message/stream (流式)

**任务方法:**

- tasks/get
- tasks/cancel
- tasks/resubscribe (流式)

**推送通知方法:**

- tasks/pushNotificationConfig/set
- tasks/pushNotificationConfig/get

---

### 12.2 设计决策题

**Q1: 为什么使用static constexpr而不是宏或enum？**

A:

**对比宏:**

- 宏无作用域、不安全
- constexpr有类型检查、可调试

**对比enum:**

- enum需要额外转换函数
- 字符串常量直接用于JSON

**constexpr优点:**

- 编译时常量
- 类型安全
- 零运行时开销

---

### 12.3 协议设计题

**Q1: 如何区分同步方法和流式方法？**

A: 通过`is_streaming_method()`函数：

```cpp
bool is_streaming = is_streaming_method(method);
```

**流式方法特点:**

- 使用SSE传输
- 长连接
- 多次响应

**同步方法特点:**

- HTTP POST
- 短连接
- 一次响应

---

## 第十三部分：参考资料

### 13.1 相关标准和规范

- [JSON-RPC 2.0 Specification](https://www.jsonrpc.org/specification)
- [A2A Protocol Documentation](../../a2a-protocol.md) - API方法章节
- [Server-Sent Events](https://html.spec.whatwg.org/multipage/server-sent-events.html)

### 13.2 相关代码

- **本模块:** `a2a/include/a2a/core/a2a_methods.hpp`
- **客户端使用:** `a2a/src/client/a2a_client.cpp`
- **服务端使用:** `a2a/src/server/task_manager.cpp`

### 13.3 进一步阅读

- RESTful API设计最佳实践
- JSON-RPC vs REST对比
- Server-Sent Events vs WebSocket

---

**文档版本:** v1.0  
**最后更新:** 2026-02-04  
**作者:** AI Assistant  
**适用A2A版本:** v0.3.0
