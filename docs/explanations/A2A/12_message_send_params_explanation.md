# message_send_params.hpp + .cpp 模块详解

> **模块位置**: Data Models Layer (数据模型层)  
> **头文件路径**: `a2a/include/a2a/models/message_send_params.hpp` (100行)  
> **实现文件路径**: `a2a/src/models/message_send_params.cpp` (153行)

---

## 第一部分：模块概述

### 1.1 模块定位和作用

`message_send_params` 模块定义了**A2A RPC方法的参数结构**，是客户端与Agent通信时传递的参数封装。

**核心职责:**

- 封装`message.send`方法的参数（MessageSendParams）
- 封装`task.get`方法的参数（TaskQueryParams）
- 封装任务ID操作的参数（TaskIdParams）
- 提供参数的序列化/反序列化
- 支持可选参数（history_length, context_id等）

**解决的问题:**

- 统一RPC参数格式
- 类型安全的参数传递
- 避免手动构造JSON参数
- 支持历史消息长度控制

**架构位置:**

```
┌─────────────────────────────────────────┐
│  A2AClient (客户端)                      │
│      ↓                                  │
│  调用RPC方法                             │
│  ├─ send_message(MessageSendParams)     │
│  ├─ get_task(TaskQueryParams)           │
│  └─ cancel_task(TaskIdParams)           │
│      ↓                                  │
│  MessageSendParams ← 你在这里            │
│  ├─ message (AgentMessage)              │
│  ├─ history_length (可选)                │
│  ├─ context_id (可选)                   │
│  └─ task_id (可选)                      │
└─────────────────────────────────────────┘
```

**重要性级别:** ⭐⭐⭐⭐ (重要)  
RPC调用的参数封装。

---

### 1.2 前置知识要求

**必须掌握:**

- C++基础（类、结构体）
- `std::optional`
- `std::map`

**推荐了解:**

- JSON-RPC参数传递
- A2A协议的RPC方法

**无需了解:**

- 复杂的设计模式

---

### 1.3 模块依赖关系

**依赖关系:**

```
agent_message.hpp
    ↓
message_send_params.hpp (本模块)
    ↓
message_send_params.cpp (实现)
```

**下游使用:**

```
message_send_params
    ↓
a2a_client.cpp (构造RPC请求)
    ↓
JsonRpcRequest (序列化为JSON-RPC)
```

---

## 第二部分：核心概念和术语

### 2.1 三种参数结构

**MessageSendParams** - 发送消息参数

```cpp
class MessageSendParams {
    AgentMessage message_;              // 必需
    std::optional<int> history_length_; // 可选
    std::optional<std::string> context_id_;
    std::optional<std::string> task_id_;
};
```

**TaskQueryParams** - 查询任务参数

```cpp
struct TaskQueryParams {
    std::string id;                     // 必需
    std::optional<int> history_length;  // 可选
    std::map<std::string, std::string> metadata;
};
```

**TaskIdParams** - 任务ID参数（最简单）

```cpp
struct TaskIdParams {
    std::string id;  // 只有ID
};
```

---

### 2.2 history_length参数

**定义:** 控制返回的历史消息数量

**使用场景:**

- 多轮对话需要上下文
- 限制返回消息数量节省带宽

**示例:**

```cpp
params.set_history_length(10);  // 返回最近10条消息
```

---

### 2.3 关键术语表

| 术语     | 英文           | 定义             | 使用场景   |
| -------- | -------------- | ---------------- | ---------- |
| 参数     | Parameters     | RPC方法的输入    | 调用Agent  |
| 历史长度 | History Length | 返回的历史消息数 | 上下文控制 |
| 元数据   | Metadata       | 自定义键值对     | 扩展信息   |

---

## 第三部分：MessageSendParams详解

### 3.1 类定义

```cpp
class MessageSendParams {
public:
    MessageSendParams() = default;
    explicit MessageSendParams(const AgentMessage& message);

    // Getters
    const AgentMessage& message() const;
    const std::optional<int>& history_length() const;
    const std::optional<std::string>& context_id() const;
   const std::optional<std::string>& task_id() const;

    // Setters
    void set_message(const AgentMessage& message);
    void set_history_length(int length);
    void set_context_id(const std::string& id);
    void set_task_id(const std::string& id);

    // 序列化
    std::string to_json() const;
    static MessageSendParams from_json(const std::string& json);

    // Fluent API
    static MessageSendParams create();
    MessageSendParams& with_message(const AgentMessage& message);
    MessageSendParams& with_history_length(int length);
    MessageSendParams& with_context_id(const std::string& id);
    MessageSendParams& with_task_id(const std::string& id);

private:
    AgentMessage message_;
    std::optional<int> history_length_;
    std::optional<std::string> context_id_;
    std::optional<std::string> task_id_;
};
```

---

### 3.2 成员变量

**message\_** (必需)

- **类型**: `AgentMessage`
- **作用**: 要发送的消息
- **包含**: 消息ID、角色、Parts等

**history*length*** (可选)

- **类型**: `std::optional<int>`
- **作用**: 请求返回的历史消息数量
- **示例**: `10` = 返回最近10条

**context*id*** (可选)

- **类型**: `std::optional<std::string>`
- **作用**: 指定对话上下文
- **注意**: 通常从message中获取，这里可覆盖

**task*id*** (可选)

- **类型**: `std::optional<std::string>`
- **作用**: 关联特定任务
- **使用场景**: 继续已有任务

---

### 3.3 to_json() 实现

```cpp
std::string MessageSendParams::to_json() const {
    std::ostringstream oss;
    oss << "{";

    // 1. 必需字段：message
    oss << "\"message\":" << message_.to_json();

    // 2. 可选字段
    if (history_length_.has_value()) {
        oss << ",\"historyLength\":" << *history_length_;
    }

    if (context_id_.has_value()) {
        oss << ",\"contextId\":\"" << *context_id_ << "\"";
    }

    if (task_id_.has_value()) {
        oss << ",\"taskId\":\"" << *task_id_ << "\"";
    }

    oss << "}";
    return oss.str();
}
```

**输出示例:**

```json
{
  "message": {
    "messageId": "msg-001",
    "role": "User",
    "parts": [{ "kind": "text", "text": "Hello" }]
  },
  "historyLength": 10,
  "contextId": "ctx-123"
}
```

---

### 3.4 from_json() 实现

```cpp
MessageSendParams MessageSendParams::from_json(const std::string& json) {
    MessageSendParams params;

    // 1. 提取message（嵌套JSON对象）
    size_t msg_pos = json.find("\"message\":");
    if (msg_pos != std::string::npos) {
        size_t start = msg_pos + 10;
        size_t brace_count = 0;
        size_t end = start;

        // 使用大括号计数找到message对象的结束
        for (size_t i = start; i < json.length(); ++i) {
            if (json[i] == '{') brace_count++;
            else if (json[i] == '}') {
                brace_count--;
                if (brace_count == 0) {
                    end = i + 1;
                    break;
                }
            }
        }

        std::string msg_json = json.substr(start, end - start);
        params.message_ = AgentMessage::from_json(msg_json);
    }

    // 2. 提取historyLength（数字）
    size_t hist_pos = json.find("\"historyLength\":");
    if (hist_pos != std::string::npos) {
        size_t start = hist_pos + 16;
        size_t end = json.find_first_of(",}", start);
        params.history_length_ = std::stoi(json.substr(start, end - start));
    }

    // 3. 提取contextId（字符串）
    size_t ctx_pos = json.find("\"contextId\":");
    if (ctx_pos != std::string::npos) {
        size_t start = json.find("\"", ctx_pos + 12) + 1;
        size_t end = json.find("\"", start);
        params.context_id_ = json.substr(start, end - start);
    }

    // 4. 提取taskId（字符串）
    size_t task_pos = json.find("\"taskId\":");
    if (task_pos != std::string::npos) {
        size_t start = json.find("\"", task_pos + 9) + 1;
        size_t end = json.find("\"", start);
        params.task_id_ = json.substr(start, end - start);
    }

    return params;
}
```

**关键算法：提取嵌套JSON对象**

```
定位 "message":
    ↓
从":"后开始扫描
    ↓
遇到'{'：brace_count++
遇到'}'：brace_count--
    ↓
当brace_count == 0时，找到对象结束
    ↓
提取完整message JSON
    ↓
调用AgentMessage::from_json()
```

---

## 第四部分：TaskQueryParams详解

### 4.1 结构定义

```cpp
struct TaskQueryParams {
    std::string id;                              // 任务ID (必需)
    std::optional<int> history_length;           // 历史长度 (可选)
    std::map<std::string, std::string> metadata; // 元数据 (可选)

    std::string to_json() const;
    static TaskQueryParams from_json(const std::string& json);
};
```

**使用场景:** 调用`task.get`查询任务详情

---

### 4.2 to_json() 实现

```cpp
std::string TaskQueryParams::to_json() const {
    std::ostringstream oss;
    oss << "{";

    // 必需字段
    oss << "\"id\":\"" << id << "\"";

    // 可选字段：historyLength
    if (history_length.has_value()) {
        oss << ",\"historyLength\":" << *history_length;
    }

    // 可选字段：metadata
    if (!metadata.empty()) {
        oss << ",\"metadata\":{";
        bool first = true;
        for (const auto& [key, value] : metadata) {
            if (!first) oss << ",";
            oss << "\"" << key << "\":\"" << value << "\"";
            first = false;
        }
        oss << "}";
    }

    oss << "}";
    return oss.str();
}
```

**输出示例:**

```json
{
  "id": "task-123",
  "historyLength": 5,
  "metadata": {
    "source": "web",
    "priority": "high"
  }
}
```

---

## 第五部分：TaskIdParams详解

### 5.1 结构定义

```cpp
struct TaskIdParams {
    std::string id;  // 只有一个字段

    std::string to_json() const;
    static TaskIdParams from_json(const std::string& json);
};
```

**使用场景:**

- `task.cancel` - 取消任务
- `task.subscribe` - 订阅任务状态

---

### 5.2 to_json() 实现（最简单）

```cpp
std::string TaskIdParams::to_json() const {
    std::ostringstream oss;
    oss << "{\"id\":\"" << id << "\"}";
    return oss.str();
}
```

**输出示例:**

```json
{ "id": "task-456" }
```

---

## 第六部分：使用示例

### 6.1 发送简单文本消息

```cpp
// 1. 创建消息
auto message = AgentMessage::create()
    .with_role(MessageRole::User)
    .with_text("What is the weather today?");

// 2. 创建参数
auto params = MessageSendParams::create()
    .with_message(message)
    .with_context_id("ctx-123");

// 3. 序列化并发送
std::string params_json = params.to_json();
JsonRpcRequest request("req-001", A2AMethods::MESSAGE_SEND, params_json);
client.send(request);
```

---

### 6.2 发送带历史的消息

```cpp
// 请求返回最近10条历史消息
auto params = MessageSendParams::create()
    .with_message(message)
    .with_context_id("ctx-456")
    .with_history_length(10);  // 返回历史

std::string params_json = params.to_json();
// params_json包含 "historyLength":10
```

---

### 6.3 查询任务

```cpp
TaskQueryParams query_params;
query_params.id = "task-123";
query_params.history_length = 5;  // 返回5条消息
query_params.metadata["source"] = "web";

std::string params_json = query_params.to_json();
JsonRpcRequest request("req-002", A2AMethods::TASK_GET, params_json);
```

---

### 6.4 取消任务

```cpp
TaskIdParams cancel_params;
cancel_params.id = "task-456";

std::string params_json = cancel_params.to_json();
// {"id":"task-456"}

JsonRpcRequest request("req-003", A2AMethods::TASK_CANCEL, params_json);
```

---

### 6.5 在A2AClient中的实际使用

```cpp
// a2a_client.cpp中的实现
HttpResponse A2AClient::send_message(
    const AgentMessage& message,
    const std::string& context_id,
    int history_length
) {
    // 1. 构造参数
    MessageSendParams params;
    params.set_message(message);
    params.set_context_id(context_id);
    params.set_history_length(history_length);

    // 2. 构造JSON-RPC请求
    JsonRpcRequest rpc_request(
        generate_request_id(),
        A2AMethods::MESSAGE_SEND,
        params.to_json()  // 参数序列化
    );

    // 3. 发送HTTP请求
    return http_client_.post(agent_url_, rpc_request.to_json());
}
```

---

## 第七部分：常见问题和陷阱

### 7.1 常见错误

#### 错误1: 忘记设置必需字段

```cpp
// ❌ 错误：message_未初始化
MessageSendParams params;
std::string json = params.to_json();  // message_是空的！

// ✓ 正确：先设置message
MessageSendParams params;
params.set_message(message);
std::string json = params.to_json();
```

---

#### 错误2: history_length设置为负数

```cpp
// ❌ 错误：负数没有意义
params.set_history_length(-5);

// ✓ 正确：正整数
params.set_history_length(10);
```

---

### 7.2 设计思考

**Q: 为什么context_id在MessageSendParams和AgentMessage中都有？**

A:

- **AgentMessage.context_id**: 消息自身的上下文
- **MessageSendParams.context_id**: RPC调用级别的上下文覆盖

优先级：`MessageSendParams.context_id` > `AgentMessage.context_id`

---

## 第八部分：测试和调试

### 8.1 单元测试

```cpp
#include <gtest/gtest.h>
#include "a2a/models/message_send_params.hpp"

// 测试1: MessageSendParams序列化
TEST(MessageSendParamsTest, Serialization) {
    auto message = AgentMessage::create().with_text("Test");

    auto params = MessageSendParams::create()
        .with_message(message)
        .with_history_length(10)
        .with_context_id("ctx-123");

    std::string json = params.to_json();

    EXPECT_NE(json.find("\"message\":"), std::string::npos);
    EXPECT_NE(json.find("\"historyLength\":10"), std::string::npos);
    EXPECT_NE(json.find("\"contextId\":\"ctx-123\""), std::string::npos);
}

// 测试2: TaskQueryParams
TEST(TaskQueryParamsTest, Serialization) {
    TaskQueryParams params;
    params.id = "task-123";
    params.history_length = 5;
    params.metadata["key"] = "value";

    std::string json = params.to_json();

    EXPECT_NE(json.find("\"id\":\"task-123\""), std::string::npos);
    EXPECT_NE(json.find("\"historyLength\":5"), std::string::npos);
    EXPECT_NE(json.find("\"metadata\":"), std::string::npos);
}

// 测试3: TaskIdParams
TEST(TaskIdParamsTest, Serialization) {
    TaskIdParams params;
    params.id = "task-456";

    std::string json = params.to_json();
    EXPECT_EQ(json, "{\"id\":\"task-456\"}");
}
```

---

## 第九部分：面试八股文

### 9.1 基础概念题

**Q1: MessageSendParams包含哪些字段？哪些是必需的？**

A:

- **必需**: `message`
- **可选**: `history_length`, `context_id`, `task_id`

---

### 9.2 设计题

**Q1: 为什么使用class和struct的区别？**

A:

- **MessageSendParams**: class（复杂，有Fluent API）
- **TaskQueryParams/TaskIdParams**: struct（简单，只有数据）

---

### 9.3 实战题

**Q1: 如何在RPC调用中传递参数？**

A:

```cpp
// 1. 创建参数对象
MessageSendParams params = ...;

// 2. 序列化为JSON
std::string params_json = params.to_json();

// 3. 作为JSON-RPC的params字段
JsonRpcRequest request(req_id, method, params_json);

// 4. 发送
client.send(request.to_json());
```

---

## 第十部分：参考资料

### 10.1 相关代码

- **头文件:** `a2a/include/a2a/models/message_send_params.hpp`
- **实现文件:** `a2a/src/models/message_send_params.cpp`
- **使用示例:** `a2a/src/client/a2a_client.cpp`

### 10.2 进一步阅读

- JSON-RPC 2.0规范
- A2A协议RPC方法
- 参数对象模式(Parameter Object Pattern)

---

**文档版本:** v1.0  
**最后更新:** 2026-02-05  
**作者:** AI Assistant  
**适用A2A版本:** v0.3.0
