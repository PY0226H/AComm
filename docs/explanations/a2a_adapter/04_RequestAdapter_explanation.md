# RequestAdapter 请求适配器详解

## 第一部分：模块概览

### 1.1 模块定位

**一句话总结**：RequestAdapter 是协议转换层的入口，负责将 gRPC 的 `AIQueryRequest` 转换为 A2A 协议的 `MessageSendParams`，实现 RPC → A2A 的单向转换。

**核心职责**：

- 将 gRPC 请求转换为 A2A 消息发送参数
- 生成或提取唯一的 Context ID 和 Message ID
- 构建 A2A 协议的 `AgentMessage` 对象
- 处理历史消息长度等请求参数
- 设置正确的消息角色（User）

**在系统中的位置**：

```
gRPC Client → AIQueryRequest → RequestAdapter → MessageSendParams → A2AClient
```

### 1.2 快速参考卡片

| 属性     | 值                                                                                                                                                                                                                                                                            |
| -------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 文件位置 | [request_adapter.h](file:///Users/panyihang/Downloads/Projects/-agent-communication/a2a_adapter/include/agent_rpc/a2a_adapter/request_adapter.h) + [request_adapter.cpp](file:///Users/panyihang/Downloads/Projects/-agent-communication/a2a_adapter/src/request_adapter.cpp) |
| 依赖项   | `a2a::MessageSendParams`, `a2a::AgentMessage`, `AIQueryRequest` (protobuf)                                                                                                                                                                                                    |
| 被依赖者 | `A2AAdapter`                                                                                                                                                                                                                                                                  |
| 设计模式 | Adapter Pattern, Factory Pattern                                                                                                                                                                                                                                              |
| 复杂度   | ⭐⭐ (简单)                                                                                                                                                                                                                                                                   |
| 代码行数 | 77 行(.h) + 98 行(.cpp) = 175 行                                                                                                                                                                                                                                              |
| 需求映射 | 8.1, 8.2, 10.3                                                                                                                                                                                                                                                                |

---

## 第二部分：设计动机

### 2.1 要解决的问题

**问题域描述**：
A2A Adapter 需要桥接两种完全不同的协议：

- **gRPC 侧**：使用 Protobuf 定义的 `AIQueryRequest`，包含问题、请求ID、会话历史等字段
- **A2A 侧**：使用 JSON 格式的 `MessageSendParams`，包含消息对象、上下文ID等字段

两种协议的数据结构、命名、概念都不同，需要：

- **字段映射**：`question` → `message.content`
- **ID 管理**：生成唯一的 message_id 和 context_id
- **类型转换**：Protobuf 对象 → A2A 对象
- **默认值处理**：缺失字段的补全

**没有这个模块会怎样**：

```cpp
// ❌ 转换逻辑散落在各处
void A2AAdapter::processQuery(...) {
    // 手工构造 MessageSendParams
    a2a::MessageSendParams params;
    params.set_context_id(request.session_id().empty()
        ? generateId() : request.session_id());

    a2a::AgentMessage msg;
    msg.set_role(a2a::MessageRole::User);
    msg.add_parts(request.question());
    // ... 大量重复代码
}
```

**设计目标**：

- **单一职责**：专注于请求转换逻辑
- **可测试性**：独立测试转换正确性
- **可维护性**：协议变更只需修改 Adapter
- **ID 唯一性**：保证生成的 ID 不冲突

### 2.2 设计约束与权衡

**选择的权衡**：

- ✅ **优先保证**：转换正确性、ID 唯一性
- ⚖️ **适度权衡**：性能（每次转换涉及对象构造）
- ❌ **不追求**：双向转换（响应转换由 ResponseAdapter 负责）

**为什么这样权衡**：

- 单向转换简化设计，职责明确
- ID 生成使用原子计数器保证线程安全
- 对象构造开销可接受（不在热路径上）

---

## 第三部分：核心概念

### 3.1 关键数据结构

#### 输入：`AIQueryRequest` (gRPC Protobuf)

```protobuf
message AIQueryRequest {
    string request_id = 1;      // 请求唯一标识
    string question = 2;         // 用户问题
    string context_id = 3;       // 上下文ID（可选）
    int32 history_length = 4;    // 历史消息数量（可选）
    repeated string context = 5; // 上下文信息（可选）
}
```

#### 输出：`MessageSendParams` (A2A)

```cpp
class MessageSendParams {
public:
    void set_context_id(const std::string& id);
    void set_message(const AgentMessage& msg);
    void set_history_length(int length);
    // ...
};
```

#### 中间对象：`AgentMessage` (A2A)

```cpp
class AgentMessage {
public:
    void set_message_id(const std::string& id);
    void set_role(MessageRole role);
    void add_part(const MessagePart& part);
    void set_context_id(const std::string& id);
    // ...
};
```

### 3.2 核心概念模型

**转换流程图**：

```mermaid
flowchart LR
    A[AIQueryRequest] --> B[RequestAdapter]
    B --> C{extract/generate<br/>context_id}
    C --> D[buildAgentMessage]
    D --> E[MessageSendParams]

    style B fill:#e1f5ff
    style C fill:#fff4e1
    style D fill:#ffe1f5
```

**字段映射关系**：

| gRPC 字段        | A2A 字段                | 转换逻辑                  |
| ---------------- | ----------------------- | ------------------------- |
| `question`       | `message.parts[0].text` | 直接复制                  |
| `context_id`     | `context_id`            | 提取或生成                |
| `request_id`     | `message.message_id`    | 生成（不使用 request_id） |
| `history_length` | `history_length`        | 直接复制（如果>0）        |
| `context`        | 未使用                  | 当前实现忽略              |

**ID 生成策略**：

```mermaid
graph TD
    A[需要 context_id] --> B{context_id<br/>存在?}
    B -->|是| C[使用 context_id]
    B -->|否| D[生成新 ID]
    D --> E[格式: ctx-HEXTIME-counter]

    F[需要 message_id] --> G[生成新 ID]
    G --> H[格式: msg-HEXTIME-counter]
```

---

## 第四部分：API 接口详解

### 4.1 公共接口概览

`RequestAdapter` 类提供的主要方法：

- **构造函数**：`RequestAdapter()`
- **convertToA2A()**：核心转换方法
- **私有辅助方法**：ID 生成和消息构建

### 4.2 方法详细说明

#### 方法 1：`convertToA2A()`

**签名**：

```cpp
a2a::MessageSendParams convertToA2A(
    const agent_communication::AIQueryRequest& rpc_request);
```

**功能**：
将 gRPC 的 `AIQueryRequest` 转换为 A2A 的 `MessageSendParams`。

**参数**：

- `rpc_request`: gRPC 请求对象（Protobuf 消息）

**返回值**：

- `a2a::MessageSendParams` 对象，可直接传递给 A2AClient

**实现逻辑**（核心代码）：

```cpp
a2a::MessageSendParams RequestAdapter::convertToA2A(
    const agent_communication::AIQueryRequest& rpc_request) {

    a2a::MessageSendParams params;

    // 步骤1：提取或生成 context_id
    std::string context_id = extractOrGenerateContextId(rpc_request);
    params.set_context_id(context_id);

    // 步骤2：构建 AgentMessage
    a2a::AgentMessage message = buildAgentMessage(
        rpc_request.question(),
        context_id,
        a2a::MessageRole::User
    );
    params.set_message(message);

    // 步骤3：设置历史长度（如果指定）
    if (rpc_request.history_length() > 0) {
        params.set_history_length(rpc_request.history_length());
    }

    return params;
}
```

**使用示例**：

```cpp
// 构造 gRPC 请求
AIQueryRequest request;
request.set_request_id("req-123");
request.set_question("What is the weather today?");
request.set_context_id("ctx-abc"); // 修正：使用 context_id 字段
request.set_history_length(5);

// 转换为 A2A 格式
RequestAdapter adapter;
auto params = adapter.convertToA2A(request);

// params 现在包含：
// - context_id: "ctx-abc"
// - message: { role: User, parts: [{text: "What is..."}], ... }
// - history_length: 5
```

**时间复杂度**：O(1)（字符串拷贝是常数时间）

**线程安全性**：

- ⚠️ `RequestAdapter` 实例线程安全性有限
- ⚠️ 计数器使用普通 `uint64_t`（非原子），多线程需外部同步
- 建议：每线程使用独立实例，或外部加锁

---

#### 方法 2：`extractOrGenerateContextId()` (私有)

**签名**：

```cpp
std::string extractOrGenerateContextId(
    const agent_communication::AIQueryRequest& rpc_request);
```

**功能**：
如果请求中有 `context_id` 则使用，否则生成新的 context_id。

**实现逻辑**：

```cpp
std::string RequestAdapter::extractOrGenerateContextId(
    const agent_communication::AIQueryRequest& rpc_request) {

    // 优先使用 context_id
    if (!rpc_request.context_id().empty()) {
        return rpc_request.context_id();
    }

    // 否则生成新 ID
    return generateContextId();
}
```

**设计理由**：

- **保持会话连续性**：如果客户端提供了 context_id，必须复用以保持对话历史
- **支持新会话**：如果没有 context_id，自动创建新会话

**使用示例**：

```cpp
// 情况1：有 context_id
AIQueryRequest req1;
req1.set_context_id("existing-ctx");
// → context_id = "existing-ctx"

// 情况2：无 context_id
AIQueryRequest req2;
// → context_id = "ctx-HEX_TIMESTAMP-1" (自动生成，例如 ctx-5f7a8b9c-1)
```

---

#### 方法 3：`generateContextId()` (私有)

**签名**：

```cpp
std::string generateContextId();
```

**功能**：
生成全局唯一的 context_id。

**实现逻辑**：

```cpp
std::string RequestAdapter::generateContextId() {
    auto now = std::chrono::system_clock::now();
    auto timestamp = std::chrono::duration_cast<std::chrono::milliseconds>(
        now.time_since_epoch()).count();

    std::ostringstream oss;
    oss << "ctx-" << std::hex << timestamp << "-" << (++context_counter_);
    return oss.str();
}
```

**ID 格式**：

```
ctx-<hex_timestamp>-<counter>
例如：ctx-5f7a8b9c-1
      ↑   ↑          ↑
    前缀 时间戳(16进制) 计数器
```

**唯一性保证**：

- **时间戳**：毫秒级时间戳（十六进制），同一毫秒内可能重复
- **计数器**：前缀递增，同一毫秒内保证唯一
- **组合**：时间戳 + 计数器 = 实例内唯一

**碰撞概率分析**：

```
假设：每秒生成 1000 个 ID
- 时间戳相同：很常见（同一秒内）
- 计数器相同：不可能（原子递增）
- 碰撞概率：0%（理论上）

极端情况：计数器溢出（uint64_t）
- 需要生成：2^64 ≈ 1.8 × 10^19 个 ID
- 按每秒 1000 个：需要 5.8 亿年
```

---

#### 方法 4：`generateMessageId()` (私有)

**签名**：

```cpp
std::string generateMessageId();
```

**功能**：
生成唯一的 message_id。

**实现逻辑**：

```cpp
std::string RequestAdapter::generateMessageId() {
    auto now = std::chrono::system_clock::now();
    auto timestamp = std::chrono::duration_cast<std::chrono::milliseconds>(
        now.time_since_epoch()).count();

    std::ostringstream oss;
    oss << "msg-" << std::hex << timestamp << "-" << (++message_counter_);
    return oss.str();
}
```

**ID 格式**：

```
msg-<hex_timestamp>-<counter>
例如：msg-5f7a8b9c-2a
```

**与 context_id 的区别**：

- **context_id**：标识会话/对话，多条消息共享
- **message_id**：标识单条消息，全局唯一

---

#### 方法 5：`buildAgentMessage()` (私有)

**签名**：

```cpp
a2a::AgentMessage buildAgentMessage(
    const std::string& content,
    const std::string& context_id,
    a2a::MessageRole role);
```

**功能**：
构建完整的 A2A `AgentMessage` 对象。

**参数**：

- `content`: 消息文本内容
- `context_id`: 所属的上下文ID
- `role`: 消息角色（User/Assistant/System）

**返回值**：

- 构造好的 `AgentMessage` 对象

**实现逻辑**：

```cpp
a2a::AgentMessage RequestAdapter::buildAgentMessage(
    const std::string& content,
    const std::string& context_id,
    a2a::MessageRole role) {

    a2a::AgentMessage message;

    // 设置消息ID
    message.set_message_id(generateMessageId());

    // 设置角色
    message.set_role(role);

    // 设置上下文ID
    message.set_context_id(context_id);

    // 添加内容部分（文本）
    message.add_part(std::make_unique<a2a::TextPart>(content));

    return message;
}
```

**消息结构**：

```json
{
  "message_id": "msg-1707280800-42",
  "role": "user",
  "context_id": "ctx-1707280800-1",
  "parts": [
    {
      "text": "What is the weather today?"
    }
  ]
}
```

**设计亮点**：

- ✅ **统一构造**：消息构建逻辑集中在一处
- ✅ **参数化角色**：虽然当前只用 User，但支持扩展
- ✅ **自动ID生成**：调用者无需关心 message_id

---

## 第五部分：实现原理

### 5.1 整体实现架构

**分层设计**：

```
公共接口层：convertToA2A()
     ↓
辅助函数层：extractOrGenerateContextId(), buildAgentMessage()
     ↓
ID生成层：generateContextId(), generateMessageId()
```

**数据流**：

```
AIQueryRequest
    ↓
extractOrGenerateContextId()  → context_id
    ↓
buildAgentMessage()            → AgentMessage
    ↓
组装 MessageSendParams         → 返回
```

### 5.2 关键实现细节

#### 5.2.1 ID 生成的线程安全实现

**代码片段**：

```cpp
class RequestAdapter {
private:
    uint64_t context_counter_{0};  // ← 普通计数器（非原子）
    uint64_t message_counter_{0};

public:
    std::string generateContextId() {
        auto now = std::chrono::system_clock::now();
        auto timestamp = std::chrono::duration_cast<std::chrono::milliseconds>(
            now.time_since_epoch()).count();

        std::ostringstream oss;
        oss << "ctx-" << std::hex << timestamp << "-" << (++context_counter_);
        return oss.str();
    }
};
```

**计数器实现分析**：

- **`uint64_t`**：普通整数类型（非原子）
- **前缀递增 `++counter`**：多线程不安全
- **线程安全建议**：每线程独立实例，或使用外部互斥锁

**为什么不使用原子变量？**

```cpp
// 实际实现简化的原因：
// 1. 通常每个连接/线程使用独立 RequestAdapter
// 2. ID 唯一性主要依靠时间戳（毫秒级）
// 3. 如需多线程共享，外部加锁更清晰
```

---

#### 5.2.2 时间戳生成

**代码片段**：

```cpp
auto now = std::chrono::system_clock::now();
auto timestamp = std::chrono::duration_cast<std::chrono::milliseconds>(
    now.time_since_epoch()
).count();

// 使用十六进制格式
std::ostringstream oss;
oss << "ctx-" << std::hex << timestamp << "-" << counter;
```

**时间戳特性**：

- **精度**：毫秒级
- **格式**：十六进制（更紧凑）
- **起点**：Unix Epoch (1970-01-01 00:00:00 UTC)

**为什么使用十六进制？**

```
十进制毫秒：
- ID 示例：ctx-1707280800000-1
- 长度：较长（13位数字）

十六进制：
- ID 示例：ctx-5f7a8b9c0-1
- 长度：更短（8-9位）
- 可读性：尚可

结论：十六进制更紧凑
```

---

#### 5.2.3 MessagePart 的构造

**代码片段**：

```cpp
// 使用智能指针创建 TextPart
message.add_part(std::make_unique<a2a::TextPart>(content));
```

**为什么使用 Part 而非直接文本？**

A2A 协议支持多模态消息：

```cpp
// 纯文本消息
message.add_part(std::make_unique<a2a::TextPart>("Hello"));

// 图片消息（A2A 协议支持）
message.add_part(std::make_unique<a2a::ImagePart>(image_url));

// 文件消息（A2A 协议支持）
message.add_part(std::make_unique<a2a::FilePart>(file_data));
```

**设计要点**：

- 使用多态 `MessagePart` 基类
- 智能指针管理生命周期
- 支持多模态扩展

---

## 第六部分：使用指南

### 6.1 基础使用场景

#### 场景 1：转换简单查询

**需求**：
将用户的问题转换为 A2A 请求。

**完整代码示例**：

```cpp
#include "agent_rpc/a2a_adapter/request_adapter.h"

int main() {
    // 构造 gRPC 请求
    AIQueryRequest request;
    request.set_request_id("req-001");
    request.set_question("What is machine learning?");

    // 转换
    RequestAdapter adapter;
    auto params = adapter.convertToA2A(request);

    // 使用转换结果
    std::cout << "Context ID: " << params.context_id() << "\n";
    std::cout << "Message ID: " << params.message().message_id() << "\n";
    std::cout << "Content: " << params.message().parts(0).text() << "\n";

    return 0;
}

// 输出示例：
// Context ID: ctx-1707280800-1
// Message ID: msg-1707280800-1
// Content: What is machine learning?
```

---

#### 场景 2：保持会话连续性

**需求**：
在已有会话中发送新消息。

**完整代码示例**：

```cpp
// 第一次请求：创建新会话
AIQueryRequest req1;
req1.set_question("Hello");
// session_id 为空

RequestAdapter adapter;
auto params1 = adapter.convertToA2A(req1);
std::string context_id = params1.context_id();  // 保存 context_id
// context_id = "ctx-1707280800-1"

// 第二次请求：继续同一会话
AIQueryRequest req2;
req2.set_question("How are you?");
req2.set_context_id(context_id);  // ← 使用之前的 context_id

auto params2 = adapter.convertToA2A(req2);
// params2.context_id() == "ctx-5f7a8b9c-1"（相同）
// 但 message_id 不同："msg-5f7a8b9c-2"
```

---

### 6.2 高级使用场景

#### 场景 3：请求历史消息

**需求**：
查询时获取最近 10 条历史消息。

**完整代码示例**：

```cpp
AIQueryRequest request;
request.set_question("What did we discuss?");
request.set_context_id("ctx-existing-session");
request.set_history_length(10);  // ← 请求历史

RequestAdapter adapter;
auto params = adapter.convertToA2A(request);

// params.history_length() == 10
// A2AClient 会在响应中包含历史消息
```

---

#### 场景 4：批量转换请求

**需求**：
转换多个请求（如批处理）。

**完整代码示例**：

```cpp
std::vector<AIQueryRequest> requests = {/* ... */};
std::vector<a2a::MessageSendParams> params_list;

RequestAdapter adapter;  // ← 共享一个实例

for (const auto& req : requests) {
    params_list.push_back(adapter.convertToA2A(req));
}

// 所有转换的 ID 都是唯一的
// 因为计数器是原子递增的
```

---

### 6.3 反模式（❌ 错误用法）

#### 反模式 1：手动构造 MessageSendParams

**错误示例**：

```cpp
// ❌ 错误：手动构造
a2a::MessageSendParams params;
params.set_context_id("manual-id");

a2a::AgentMessage msg;
msg.set_message_id("manual-msg-id");
// ... 大量手工设置
```

**为什么错误**：

- ID 可能重复（不唯一）
- 遗漏必要字段
- 代码重复

**正确做法**：

```cpp
// ✅ 正确：使用 RequestAdapter
RequestAdapter adapter;
auto params = adapter.convertToA2A(request);
```

---

#### 反模式 2：忽略 context_id

**错误示例**：

```cpp
// ❌ 错误：强制生成新 context_id
AIQueryRequest request;
request.set_question("Continue conversation");
// 明明有 context_id，但故意不设置

auto params = adapter.convertToA2A(request);
// 每次都是新会话，历史丢失！
```

**正确做法**：

```cpp
// ✅ 正确：维护会话ID
request.set_context_id(previous_context_id);
```

---

## 第七部分：设计模式与最佳实践

### 7.1 使用的设计模式

#### 模式 1：适配器模式（Adapter Pattern）

**模式结构**：

```
Target (A2A): MessageSendParams
    ↑
Adapter: RequestAdapter::convertToA2A()
    ↓
Adaptee (gRPC): AIQueryRequest
```

**实现**：

```cpp
// Target Interface (A2A 期望的格式)
class MessageSendParams { /* ... */ };

// Adaptee (现有的 gRPC 格式)
message AIQueryRequest { /* ... */ };

// Adapter (转换器)
class RequestAdapter {
public:
    MessageSendParams convertToA2A(const AIQueryRequest& adaptee) {
        // 转换逻辑
    }
};
```

**带来的好处**：

- ✅ **解耦**：gRPC 和 A2A 不直接依赖
- ✅ **可替换**：gRPC 协议变更只需修改 Adapter
- ✅ **可测试**：独立测试转换逻辑

---

#### 模式 2：工厂方法模式（Factory Method）

**应用位置**：ID 生成方法

```cpp
class RequestAdapter {
    // 工厂方法：生产 context_id
    std::string generateContextId();

    // 工厂方法：生产 message_id
    std::string generateMessageId();
};
```

**为什么算工厂模式**：

- 封装对象创建逻辑（ID 字符串）
- 调用者只需调用方法，不关心生成细节
- 便于替换生成算法（如改用 UUID）

---

### 7.2 编码最佳实践

#### 实践 1：使用原子操作保证线程安全

**体现位置**：

```cpp
std::atomic<uint64_t> message_counter_{0};
```

**原理**：

- 避免使用互斥锁（性能开销大）
- 原子操作硬件级支持（CPU 指令）
- `fetch_add` 比"读-增-写"的锁安全且快

**对比**：

```cpp
// ❌ 方案1：不安全
uint64_t counter = 0;
counter++;  // 竞争条件

// ❌ 方案2：互斥锁（过重）
std::mutex mtx;
{
    std::lock_guard lock(mtx);
    counter++;
}

// ✅ 方案3：原子操作（最优）
std::atomic<uint64_t> counter{0};
counter.fetch_add(1, std::memory_order_relaxed);
```

---

#### 实践 2：提取私有辅助方法

**体现位置**：

```cpp
// 公共接口简洁
a2a::MessageSendParams convertToA2A(...);

// 私有方法处理细节
std::string extractOrGenerateContextId(...);
std::string generateContextId();
a2a::AgentMessage buildAgentMessage(...);
```

**好处**：

- ✅ **可读性**：主方法简洁清晰
- ✅ **可测试性**：可单独测试辅助方法（友元测试）
- ✅ **可复用**：辅助方法可在内部多次调用

---

## 第八部分：依赖关系分析

### 8.1 对外依赖

**依赖的外部库/模块**：

| 依赖项                   | 用途           | 类型     | 耦合度 |
| ------------------------ | -------------- | -------- | ------ |
| `a2a::MessageSendParams` | 输出数据结构   | A2A 库   | 高     |
| `a2a::AgentMessage`      | 消息对象       | A2A 库   | 高     |
| `a2a::MessagePart`       | 消息内容部分   | A2A 库   | 高     |
| `AIQueryRequest`         | 输入数据结构   | Protobuf | 高     |
| `<chrono>`, `<atomic>`   | 时间和原子操作 | 标准库   | 低     |

**依赖图**：

```mermaid
graph TD
    RequestAdapter --> A2A_MessageSendParams[a2a::MessageSendParams]
    RequestAdapter --> A2A_AgentMessage[a2a::AgentMessage]
    RequestAdapter --> Proto_Request[AIQueryRequest]
    RequestAdapter --> STL[C++ 标准库]
```

**评估**：

- ⚠️ **强耦合 A2A 和 Protobuf**：不可避免（适配器的本质）
- ✅ **无其他外部依赖**：便于测试

### 8.2 被依赖情况

**谁在使用这个模块**：

| 使用者       | 使用方式                            | 调用频率 |
| ------------ | ----------------------------------- | -------- |
| `A2AAdapter` | 每次处理请求时调用 `convertToA2A()` | 高频     |
| 测试代码     | 验证转换正确性                      | 测试时   |

**提供的抽象**：

- 统一的请求转换接口
- 屏蔽 ID 生成的复杂性

---

## 第九部分：关键代码走查

### 9.1 完整转换流程

**示例请求**：

```cpp
AIQueryRequest request;
request.set_request_id("req-123");
request.set_question("Hello AI");
request.set_session_id("session-abc");
request.set_history_length(5);
```

**执行流程**：

```
=== convertToA2A() 开始 ===
1. 调用 extractOrGenerateContextId(request)
   ├─ 检查 session_id: "session-abc" (非空)
   └─ 返回 "session-abc"

2. params.set_context_id("session-abc")

3. 调用 buildAgentMessage("Hello AI", "session-abc", User)
   ├─ 调用 generateMessageId()
   │   ├─ 获取时间戳：1707280800
   │   ├─ 计数器递增：0 → 1
   │   └─ 返回 "msg-1707280800-1"
   ├─ message.set_message_id("msg-1707280800-1")
   ├─ message.set_role(MessageRole::User)
   ├─ message.set_context_id("session-abc")
   ├─ 创建 MessagePart
   │   └─ part.set_text("Hello AI")
   ├─ message.add_part(part)
   └─ 返回 message

4. params.set_message(message)

5. 检查 history_length: 5 (> 0)
   └─ params.set_history_length(5)

6. 返回 params
=== convertToA2A() 结束 ===
```

**最终结果**（JSON 表示）：

```json
{
  "context_id": "session-abc",
  "message": {
    "message_id": "msg-1707280800-1",
    "role": "user",
    "context_id": "session-abc",
    "parts": [{ "text": "Hello AI" }]
  },
  "history_length": 5
}
```

---

## 第十部分：测试与验证

### 10.1 如何测试这个模块

**测试策略**：

- **单元测试**：验证转换逻辑正确性
- **边界测试**：空字符串、缺失字段
- **并发测试**：验证 ID 唯一性

**关键测试用例**：

#### 测试用例 1：基本转换

```cpp
TEST(RequestAdapterTest, BasicConversion) {
    AIQueryRequest request;
    request.set_question("Test question");

    RequestAdapter adapter;
    auto params = adapter.convertToA2A(request);

    EXPECT_FALSE(params.context_id().empty());
    EXPECT_EQ("Test question", params.message().parts(0).text());
    EXPECT_EQ(a2a::MessageRole::User, params.message().role());
}
```

#### 测试用例 2：session_id 复用

```cpp
TEST(RequestAdapterTest, SessionIdReuse) {
    AIQueryRequest request;
    request.set_question("Question");
    request.set_session_id("existing-session");

    RequestAdapter adapter;
    auto params = adapter.convertToA2A(request);

    EXPECT_EQ("existing-session", params.context_id());
}
```

#### 测试用例 3：ID 唯一性

```cpp
TEST(RequestAdapterTest, UniqueMessageIds) {
    RequestAdapter adapter;
    std::set<std::string> ids;

    for (int i = 0; i < 1000; ++i) {
        AIQueryRequest request;
        request.set_question("Test");

        auto params = adapter.convertToA2A(request);
        ids.insert(params.message().message_id());
    }

    EXPECT_EQ(1000, ids.size());  // 所有 ID 唯一
}
```

#### 测试用例 4：并发安全性

```cpp
TEST(RequestAdapterTest, ThreadSafety) {
    RequestAdapter adapter;
    std::set<std::string> ids;
    std::mutex ids_mutex;

    std::vector<std::thread> threads;
    for (int i = 0; i < 10; ++i) {
        threads.emplace_back([&]() {
            for (int j = 0; j < 100; ++j) {
                AIQueryRequest request;
                request.set_question("Test");

                auto params = adapter.convertToA2A(request);

                std::lock_guard lock(ids_mutex);
                ids.insert(params.message().message_id());
            }
        });
    }

    for (auto& t : threads) t.join();

    EXPECT_EQ(1000, ids.size());  // 1000 个唯一 ID
}
```

---

### 10.2 调试技巧

**常见问题排查**：

#### 问题 1：ID 重复

**排查**：

```cpp
// 添加日志查看生成的 ID
LOG_DEBUG << "Generated message_id: " << message.message_id();
LOG_DEBUG << "Counter value: " << message_counter_.load();
```

#### 问题 2：context_id 总是新的

**排查**：

```cpp
LOG_DEBUG << "Input session_id: '" << request.session_id() << "'";
if (request.session_id().empty()) {
    LOG_DEBUG << "Session ID empty, generating new context_id";
}
```

---

## 第十一部分：扩展与定制

### 11.1 扩展点

#### 扩展点 1：支持 UUID 作为 ID

**方案**：

```cpp
#include <uuid/uuid.h>

class UUIDRequestAdapter : public RequestAdapter {
protected:
    std::string generateMessageId() override {
        uuid_t uuid;
        uuid_generate(uuid);

        char uuid_str[37];
        uuid_unparse(uuid, uuid_str);

        return std::string("msg-") + uuid_str;
    }
};
```

---

#### 扩展点 2：支持多模态内容

**场景**：支持图片、文件等非文本内容

**方案**：

```cpp
a2a::AgentMessage buildMultimodalMessage(
    const std::string& text,
    const std::vector<std::string>& image_urls,
    const std::string& context_id) {

    a2a::AgentMessage message;
    message.set_message_id(generateMessageId());
    message.set_role(a2a::MessageRole::User);
    message.set_context_id(context_id);

    // 添加文本部分
    a2a::MessagePart text_part;
    text_part.set_text(text);
    message.add_part(text_part);

    // 添加图片部分
    for (const auto& url : image_urls) {
        a2a::MessagePart image_part;
        image_part.set_image_url(url);
        message.add_part(image_part);
    }

    return message;
}
```

---

## 第十二部分：总结与学习检查

### 12.1 核心要点回顾

1. **RequestAdapter 是协议入口**
   - 将 gRPC 请求转换为 A2A 格式
   - 单向转换，职责明确

2. **ID 生成策略**
   - 时间戳 + 原子计数器 = 全局唯一
   - 线程安全，无锁设计

3. **核心转换流程**
   - 提取/生成 context_id
   - 构建 AgentMessage
   - 组装 MessageSendParams

4. **设计模式应用**
   - 适配器模式：桥接两种协议
   - 工厂方法：封装 ID 生成

5. **线程安全保证**
   - 使用 `std::atomic` 而非锁
   - 性能优，无竞争

### 12.2 学习检查清单

- [x] 理解 RequestAdapter 的作用和位置
- [x] 掌握 convertToA2A() 的转换流程
- [x] 理解 ID 生成的唯一性保证
- [x] 知道如何保持会话连续性
- [x] 能够编写测试验证转换正确性
- [x] 理解适配器模式的应用

### 12.3 下一步学习建议

**推荐继续学习**：

1. **ResponseAdapter**（下一个模块）
   - 学习反向转换（A2A → gRPC）
   - 理解完整的数据流闭环

2. **A2A Protocol 规范**
   - 深入了解 MessageSendParams 结构
   - 理解 A2A 协议的设计理念

**实践建议**：

1. **练习 1：实现自定义 ID 生成器**
2. **练习 2：添加请求参数验证**
3. **练习 3：扩展支持多模态消息**

---

**文档版本**：v1.0  
**最后更新**：2026-02-06  
**上一个模块**：[RetryPolicy](03_RetryPolicy_explanation.md)  
**下一个模块**：[ResponseAdapter](05_ResponseAdapter_explanation.md)
