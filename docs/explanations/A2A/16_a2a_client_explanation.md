# a2a_client.hpp + .cpp 模块详解

> **模块位置**: Client Layer (客户端层)  
> **头文件路径**: `a2a/include/a2a/client/a2a_client.hpp` (87行)  
> **实现文件路径**: `a2a/src/client/a2a_client.cpp` (183行)

---

## 第一部分：模块概述

### 1.1 模块定位和作用

`a2a_client` 模块是**A2A协议的客户端实现**，封装了与Agent通信的所有RPC方法，是应用程序与Agent交互的核心接口。

**核心职责:**

- 封装JSON-RPC调用（send_message, get_task等）
- HTTP通信（同步请求、SSE流式）
- 错误处理和异常转换
- 响应解析（Task/Message）

**解决的问题:**

- 简化Agent调用（隐藏RPC细节）
- 统一错误处理
- 支持流式和非流式通信
- 类型安全的API

**架构位置:**

```
┌─────────────────────────────────────────┐
│  应用程序                                │
│      ↓                                  │
│  A2AClient ← 你在这里                    │
│  ├─ send_message()                      │
│  ├─ send_message_streaming()            │
│  ├─ get_task()                          │
│  ├─ cancel_task()                       │
│  └─ subscribe_to_task()                 │
│      ↓                                  │
│  HttpClient (HTTP/SSE)                  │
│      ↓                                  │
│  Agent服务                               │
└─────────────────────────────────────────┘
```

**重要性级别:** ⭐⭐⭐⭐⭐ (核心)  
应用程序与Agent通信的唯一入口。

---

### 1.2 前置知识要求

**必须掌握:**

- C++ PIMPL模式
- std::function (回调)
- 前面讲过的所有模块

**推荐了解:**

- JSON-RPC 2.0协议
- SSE (Server-Sent Events)
- HTTP客户端编程

---

### 1.3 模块依赖关系

**依赖关系:**

```
http_client.hpp (HTTP通信)
    ↓
jsonrpc_request/response (RPC封装)
    ↓
agent_task/message/params (数据模型)
    ↓
a2a_client.hpp (本模块)
    ↓
a2a_client.cpp (实现)
```

**下游使用:**

```
a2a_client
    ↓
应用程序（直接调用）
```

---

## 第二部分：核心概念和术语

### 2.1 支持的RPC方法

| 方法           | 功能               | 参数              | 返回        |
| -------------- | ------------------ | ----------------- | ----------- |
| message.send   | 发送消息（非流式） | MessageSendParams | A2AResponse |
| message.stream | 发送消息（流式）   | MessageSendParams | SSE流       |
| task.get       | 查询任务           | TaskIdParams      | AgentTask   |
| task.cancel    | 取消任务           | TaskIdParams      | AgentTask   |
| task.subscribe | 订阅任务更新       | TaskIdParams      | SSE流       |

---

### 2.2 PIMPL模式

**定义:** Pointer to Implementation（指向实现的指针）

**A2AClient结构:**

```cpp
class A2AClient {
public:
    // 公共接口

private:
    class Impl;  // 前向声明
    std::unique_ptr<Impl> impl_;  // 指向实现
};
```

**好处:**

- 隐藏实现细节
- 减少头文件依赖
- 提高编译速度
- ABI稳定性

---

### 2.3 关键术语表

| 术语   | 英文      | 定义            | 使用场景   |
| ------ | --------- | --------------- | ---------- |
| 客户端 | Client    | 调用Agent的应用 | RPC调用    |
| 流式   | Streaming | SSE实时推送     | 长文本生成 |
| 回调   | Callback  | 事件处理函数    | 流式响应   |

---

## 第三部分：类接口详解

### 3.1 构造和析构

```cpp
explicit A2AClient(const std::string& base_url);
~A2AClient();

// 禁止拷贝，允许移动
A2AClient(const A2AClient&) = delete;
A2AClient& operator=(const A2AClient&) = delete;
A2AClient(A2AClient&&) noexcept;
A2AClient& operator=(A2AClient&&) noexcept;
```

**构造函数:**

- 参数：Agent服务的基础URL
- 示例：`A2AClient client("https://agent.example.com")`

**为什么禁止拷贝？**

- HttpClient内部有libcurl资源
- 避免资源重复释放

**为什么允许移动？**

- 支持存储在容器中
- unique_ptr自动支持移动

---

### 3.2 send_message() - 非流式发送

```cpp
A2AResponse send_message(const MessageSendParams& params);
```

**功能:** 发送消息并等待完整响应

**参数:**

- `params`: 消息发送参数（message, context_id等）

**返回:**

- `A2AResponse`: Task或Message

**异常:**

- `A2AException`: HTTP错误或RPC错误

**使用场景:**

- 短文本问答
- 不需要实时反馈的场景

---

### 3.3 send_message_streaming() - 流式发送

```cpp
void send_message_streaming(
    const MessageSendParams& params,
    std::function<void(const std::string&)> callback
);
```

**功能:** 发送消息并接收流式响应

**参数:**

- `params`: 消息发送参数
- `callback`: 每个SSE事件的回调函数

**回调格式:**

```cpp
callback(event_json);
// event_json示例: {"event":"content","text":"Hello"}
```

**使用场景:**

- 长文本生成（逐字显示）
- 实时反馈

---

### 3.4 get_task() - 查询任务

```cpp
AgentTask get_task(const std::string& task_id);
```

**功能:** 根据ID查询任务详情

**返回:** `AgentTask`对象

**异常:** 任务不存在时抛出异常

**使用场景:**

- 轮询任务状态
- 获取任务结果

---

### 3.5 cancel_task() - 取消任务

```cpp
AgentTask cancel_task(const std::string& task_id);
```

**功能:** 取消正在执行的任务

**返回:** 更新后的`AgentTask`（状态为Canceled）

**使用场景:**

- 用户手动取消
- 超时取消

---

### 3.6 subscribe_to_task() - 订阅任务更新

```cpp
void subscribe_to_task(
    const std::string& task_id,
    std::function<void(const std::string&)> callback
);
```

**功能:** 订阅任务状态变更的SSE流

**使用场景:**

- 实时监控任务进度
- 任务完成通知

---

### 3.7 set_timeout() - 设置超时

```cpp
void set_timeout(long seconds);
```

**功能:** 设置HTTP请求超时时间

---

## 第四部分：实现细节

### 4.1 PIMPL实现类

```cpp
class A2AClient::Impl {
public:
    explicit Impl(const std::string& base_url)
        : base_url_(base_url)
        , http_client_() {

        // 去除末尾的'/'
        if (base_url_.back() == '/') {
            base_url_.pop_back();
        }
    }

    std::string base_url_;
    HttpClient http_client_;

    // 辅助方法
    JsonRpcResponse send_rpc_request(const std::string& method,
                                    const std::string& params_json);
};
```

**成员变量:**

- `base_url_`: Agent服务URL
- `http_client_`: HTTP客户端实例

---

### 4.2 send_rpc_request() - 核心辅助方法

```cpp
JsonRpcResponse Impl::send_rpc_request(
    const std::string& method,
    const std::string& params_json
) {
    // 1. 创建JSON-RPC请求
    JsonRpcRequest request(generate_uuid(), method, params_json);
    std::string request_json = request.to_json();

    // 2. 发送HTTP POST
    auto http_response = http_client_.post(
        base_url_,
        request_json,
        "application/json"
    );

    // 3. 检查HTTP状态
    if (!http_response.is_success()) {
        throw A2AException(
            "HTTP request failed: " + std::to_string(http_response.status_code),
            ErrorCode::InternalError
        );
    }

    // 4. 解析JSON-RPC响应
    JsonRpcResponse rpc_response = JsonRpcResponse::from_json(http_response.body);

    // 5. 检查RPC错误
    if (rpc_response.is_error()) {
        const auto& error = *rpc_response.error();
        throw A2AException(
            error.message,
            static_cast<ErrorCode>(error.code)
        );
    }

    return rpc_response;
}
```

**流程:**

```
创建JsonRpcRequest
    ↓
序列化为JSON
    ↓
发送HTTP POST
    ↓
检查HTTP状态码
    ↓
解析JsonRpcResponse
    ↓
检查RPC错误
    ↓
返回成功响应
```

---

### 4.3 send_message() 实现

```cpp
A2AResponse A2AClient::send_message(const MessageSendParams& params) {
    // 1. 序列化参数
    std::string params_json = params.to_json();

    // 2. 发送RPC请求
    auto response = impl_->send_rpc_request(A2AMethods::MESSAGE_SEND, params_json);

    // 3. 获取结果JSON
    if (!response.result_json().has_value()) {
        throw A2AException("No result in response", ErrorCode::InternalError);
    }
    const std::string& result_json = *response.result_json();

    // 4. 判断结果类型（Task还是Message）
    if (result_json.find("\"status\":") != std::string::npos) {
        // 包含status字段 → 是Task
        AgentTask task = AgentTask::from_json(result_json);
        return A2AResponse(task);
    } else {
        // 否则是Message
        AgentMessage message = AgentMessage::from_json(result_json);
        return A2AResponse(message);
    }
}
```

**类型判断逻辑:**

- 有`"status"`字段 → AgentTask
- 无`"status"`字段 → AgentMessage

---

### 4.4 send_message_streaming() 实现

```cpp
void A2AClient::send_message_streaming(
    const MessageSendParams& params,
    std::function<void(const std::string&)> callback
) {
    // 1. 序列化参数
    std::string params_json = params.to_json();

    // 2. 创建JSON-RPC请求
    JsonRpcRequest request(generate_uuid(), A2AMethods::MESSAGE_STREAM, params_json);
    std::string request_json = request.to_json();

    // 3. 发送SSE流式请求
    impl_->http_client_.post_stream(
        impl_->base_url_,
        request_json,
        "application/json",
        callback  // 每个SSE事件调用callback
    );
}
```

**SSE事件示例:**

```
data: {"event":"start","taskId":"task-123"}
data: {"event":"content","text":"Hello"}
data: {"event":"content","text":" world"}
data: {"event":"done"}
```

---

### 4.5 UUID生成

```cpp
static std::string generate_uuid() {
    static int counter = 0;
    std::ostringstream oss;
    oss << "req-" << ++counter << "-" << std::time(nullptr);
    return oss.str();
}
```

**示例:** `req-1-1738800000`

**注意:** 这是简化实现，生产环境应使用真正的UUID。

---

## 第五部分：使用示例

### 5.1 基本初始化

```cpp
#include <a2a/client/a2a_client.hpp>

// 创建客户端
A2AClient client("https://agent.example.com");

// 设置超时
client.set_timeout(30);  // 30秒
```

---

### 5.2 发送非流式消息

```cpp
// 创建消息
auto message = AgentMessage::create()
    .with_role(MessageRole::User)
    .with_text("What is 2+2?");

// 创建参数
auto params = MessageSendParams::create()
    .with_message(message)
    .with_context_id("ctx-123");

// 发送
try {
    A2AResponse response = client.send_message(params);

    if (response.is_task()) {
        const AgentTask& task = response.as_task();
        std::cout << "Task created: " << task.id() << std::endl;
    } else {
        const AgentMessage& reply = response.as_message();
        std::cout << "Reply: " << reply.get_text() << std::endl;
    }
} catch (const A2AException& e) {
    std::cerr << "Error: " << e.what() << std::endl;
}
```

---

### 5.3 发送流式消息

```cpp
auto params = MessageSendParams::create()
    .with_message(message);

client.send_message_streaming(params, [](const std::string& event_json) {
    // 解析事件
    json event = json::parse(event_json);
    std::string event_type = event["event"];

    if (event_type == "start") {
        std::cout << "Task started: " << event["taskId"] << std::endl;
    }
    else if (event_type == "content") {
        std::cout << event["text"].get<std::string>() << std::flush;
    }
    else if (event_type == "done") {
        std::cout << "\n[Done]" << std::endl;
    }
});
```

---

### 5.4 轮询任务状态

```cpp
std::string task_id = "task-123";

while (true) {
    try {
        AgentTask task = client.get_task(task_id);

        std::cout << "Status: " << to_string(task.status().state()) << std::endl;

        if (task.is_terminal()) {
            // 任务完成
            for (const auto& artifact : task.artifacts()) {
                std::cout << "Artifact: " << artifact.name() << std::endl;
            }
            break;
        }

        std::this_thread::sleep_for(std::chrono::seconds(2));
    } catch (const A2AException& e) {
        std::cerr << "Error: " << e.what() << std::endl;
        break;
    }
}
```

---

### 5.5 订阅任务更新（SSE）

```cpp
client.subscribe_to_task("task-123", [](const std::string& event_json) {
    json event = json::parse(event_json);

    if (event.contains("status")) {
        std::cout << "Status changed: " << event["status"]["state"] << std::endl;
    }

    if (event.contains("artifact")) {
        std::cout << "New artifact: " << event["artifact"]["name"] << std::endl;
    }
});
```

---

### 5.6 取消任务

```cpp
try {
    AgentTask task = client.cancel_task("task-123");
    std::cout << "Task canceled. New status: "
              << to_string(task.status().state()) << std::endl;
} catch (const A2AException& e) {
    std::cerr << "Cannot cancel: " << e.what() << std::endl;
}
```

---

## 第六部分：错误处理

### 6.1 异常层次

```
std::exception
    ↓
A2AException
    ├─ code (ErrorCode)
    └─ message (std::string)
```

---

### 6.2 常见错误

| ErrorCode      | 含义       | 处理方式    |
| -------------- | ---------- | ----------- |
| InvalidParams  | 参数错误   | 检查参数    |
| MethodNotFound | 方法不存在 | 检查方法名  |
| InternalError  | 内部错误   | 重试或报告  |
| TaskNotFound   | 任务不存在 | 检查task_id |

---

### 6.3 错误处理示例

```cpp
try {
    A2AResponse response = client.send_message(params);
    // ...
} catch (const A2AException& e) {
    switch (e.code()) {
        case ErrorCode::InvalidParams:
            std::cerr << "Invalid parameters: " << e.what() << std::endl;
            break;
        case ErrorCode::TaskNotFound:
            std::cerr << "Task not found" << std::endl;
            break;
        default:
            std::cerr << "Error: " << e.what() << std::endl;
    }
}
```

---

## 第七部分：常见问题

### 7.1 常见错误

#### 错误1: 忘记检查响应类型

```cpp
// ❌ 错误：未检查类型
A2AResponse response = client.send_message(params);
const AgentTask& task = response.as_task();  // 可能是Message！

// ✓ 正确
if (response.is_task()) {
    const AgentTask& task = response.as_task();
}
```

---

#### 错误2: 流式回调阻塞

```cpp
// ❌ 错误：回调中做耗时操作
client.send_message_streaming(params, [](const std::string& event) {
    process_heavy_work();  // 阻塞SSE流！
});

// ✓ 正确：异步处理
client.send_message_streaming(params, [&queue](const std::string& event) {
    queue.push(event);  // 快速入队
});
// 另一个线程处理队列
```

---

## 第八部分：测试

### 8.1 单元测试

```cpp
#include <gtest/gtest.h>
#include "a2a/client/a2a_client.hpp"

// Mock Agent服务用于测试
class MockAgentServer {
    // ...
};

TEST(A2AClientTest, SendMessage) {
    MockAgentServer server;
    server.start(8080);

    A2AClient client("http://localhost:8080");

    auto message = AgentMessage::create().with_text("Test");
    auto params = MessageSendParams::create().with_message(message);

    A2AResponse response = client.send_message(params);

    EXPECT_TRUE(response.is_task());
}
```

---

## 第九部分：面试八股文

### 9.1 设计模式题

**Q1: A2AClient使用了什么设计模式？**

A: **PIMPL模式** (Pointer to Implementation)

- 隐藏实现细节
- 减少编译依赖
- ABI稳定

---

### 9.2 C++特性题

**Q1: 为什么禁止拷贝但允许移动？**

A:

- **禁止拷贝**: HttpClient内部有libcurl资源，拷贝会导致资源管理问题
- **允许移动**: unique_ptr支持移动，可以安全转移所有权

---

## 第十部分：参考资料

### 10.1 相关代码

- **头文件:** `a2a/include/a2a/client/a2a_client.hpp`
- **实现文件:** `a2a/src/client/a2a_client.cpp`

### 10.2 进一步阅读

- JSON-RPC 2.0规范
- SSE (Server-Sent Events)
- PIMPL模式详解

---

**文档版本:** v1.0  
**最后更新:** 2026-02-05  
**作者:** AI Assistant  
**适用A2A版本:** v0.3.0
