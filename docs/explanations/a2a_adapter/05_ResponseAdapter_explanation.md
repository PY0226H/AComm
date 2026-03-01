# ResponseAdapter 响应适配器详解

## 第一部分：模块概览

### 1.1 模块定位

**一句话总结**：ResponseAdapter 是协议转换层的出口，负责将 A2A 协议的响应（Task 或 Message）转换为 gRPC 的 `AIQueryResponse`，实现 A2A → RPC 的单向转换。

**核心职责**：

- 将 A2A `A2AResponse` 转换为 gRPC `AIQueryResponse`
- 支持两种响应类型：Task（任务）和 Message（消息）
- 从消息内容中提取文本（智能 Part 处理）
- 转换任务状态为字符串表示
- 构建流式事件（SSE）
- 处理任务附件（Artifacts）

**在系统中的位置**：

```
A2AClient → A2AResponse → ResponseAdapter → AIQueryResponse → gRPC Client
```

### 1.2 快速参考卡片

| 属性     | 值                                                                                                                                                                                                                                                                                |
| -------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 文件位置 | [response_adapter.h](file:///Users/panyihang/Downloads/Projects/-agent-communication/a2a_adapter/include/agent_rpc/a2a_adapter/response_adapter.h) + [response_adapter.cpp](file:///Users/panyihang/Downloads/Projects/-agent-communication/a2a_adapter/src/response_adapter.cpp) |
| 依赖项   | `a2a::A2AResponse`, `a2a::AgentTask`, `a2a::AgentMessage`, `a2a::MessagePart`, `AIQueryResponse` (protobuf)                                                                                                                                                                       |
| 被依赖者 | `A2AAdapter`                                                                                                                                                                                                                                                                      |
| 设计模式 | Adapter Pattern, Visitor Pattern (隐式)                                                                                                                                                                                                                                           |
| 复杂度   | ⭐⭐⭐ (中等)                                                                                                                                                                                                                                                                     |
| 代码行数 | 79 行(.h) + 132 行(.cpp) = 211 行                                                                                                                                                                                                                                                 |
| 需求映射 | 8.2, 8.3                                                                                                                                                                                                                                                                          |

---

## 第二部分：设计动机

### 2.1 要解决的问题

**问题域描述**：
A2A 协议的响应有两种形式，比 gRPC 的响应更复杂：

**A2A 响应类型**：

1. **Task 响应**：包含完整的任务信息（状态、历史消息、附件）
2. **Message 响应**：简单的消息对象（用于同步查询）

**gRPC 响应格式**：

- 统一的 `AIQueryResponse`，包含答案、任务ID、上下文ID、状态等字段

**转换挑战**：

- **类型判断**：判断响应是 Task 还是 Message
- **内容提取**：从多个 Parts 中提取文本（Part 是智能指针）
- **历史查找**：反向遍历历史找到 Agent 角色的回复
- **状态映射**：A2A 任务状态 → 字符串表示
- **流式转换**：SSE 事件 → gRPC 流式事件

**没有这个模块会怎样**：

```cpp
// ❌ 转换逻辑散落在调用处
if (a2a_response.is_task()) {
    auto task = a2a_response.as_task();
    response->set_task_id(task.id());
    // 手工提取最后一条消息的文本...
    // Part 处理复杂、易出错
}
```

**设计目标**：

- **统一转换**：封装所有转换逻辑
- **支持两种响应**：Task 和 Message 统一处理
- **智能文本提取**：正确处理 Part 智能指针和类型判断
- **流式支持**：构建流式事件对象

### 2.2 设计约束与权衡

**选择的权衡**：

- ✅ **优先保证**：转换正确性、支持所有响应类型
- ⚖️ **适度权衡**：性能（字符串拼接）
- ❌ **不追求**：响应缓存（每次都重新转换）

**为什么这样权衡**：

- 响应转换是低频操作（每个请求一次）
- 正确性优先于性能
- 无状态设计便于测试

---

## 第三部分：核心概念

### 3.1 关键数据结构

#### 输入：`A2AResponse` (A2A)

```cpp
class A2AResponse {
public:
    bool is_task() const;
    bool is_message() const;

    AgentTask as_task() const;
    AgentMessage as_message() const;
};
```

**两种响应形式**：

**形式 1：Task 响应**

```json
{
  "task": {
    "id": "task-123",
    "context_id": "ctx-456",
    "status": {
      "state": "completed",
      "message": "Task finished"
    },
    "history": [
      {"role": "user", "parts": [...]},
      {"role": "agent", "parts": [...]}
    ],
    "artifacts": [...]
  }
}
```

**形式 2：Message 响应**

```json
{
  "message": {
    "message_id": "msg-789",
    "context_id": "ctx-456",
    "task_id": "task-123",
    "role": "agent",
    "parts": [{ "text": "Direct answer" }]
  }
}
```

---

#### 输出：`AIQueryResponse` (gRPC Protobuf)

```protobuf
message AIQueryResponse {
    string request_id = 1;
    string task_id = 2;
    string context_id = 3;
    string answer = 4;
    ResponseStatus status = 5;
    repeated Artifact artifacts = 6;
}

message Artifact {
    string name = 1;
    string mime_type = 2;
}
```

---

### 3.2 核心概念模型

**转换流程图**：

```mermaid
flowchart TD
    A[A2AResponse] --> B{响应类型?}
    B -->|Task| C[提取Task]
    B -->|Message| D[提取Message]

    C --> E[反向遍历历史]
    E --> F[找到Agent角色消息]
    C --> G[处理Artifacts]

    D --> H[直接提取消息]

    F --> I[extractTextContent]
    H --> I

    I --> J[Part类型判断]
    J --> K[dynamic_cast提取文本]

    K --> L[组装AIQueryResponse]
    G --> L
```

**Part 类型处理**：

| Part类型  | 判断方式                          | 提取方式                  | 处理     |
| --------- | --------------------------------- | ------------------------- | -------- |
| TextPart  | `part->kind() == PartKind::Text`  | `dynamic_cast<TextPart*>` | 提取文本 |
| ImagePart | `part->kind() == PartKind::Image` | —                         | 忽略     |
| FilePart  | `part->kind() == PartKind::File`  | —                         | 忽略     |

---

## 第四部分：API 接口详解

### 4.1 公共接口概览

`ResponseAdapter` 类提供的主要方法：

**核心操作**：

- `convertFromA2A()` - 核心转换方法
- `extractTextContent()` - 提取文本内容
- `convertTaskState()` - 状态转换
- `buildStreamEvent()` - 构建流式事件

**私有辅助**：

- `generateEventId()` - 生成事件ID

### 4.2 方法详细说明

#### 方法 1：`convertFromA2A()`

**签名**：

```cpp
void convertFromA2A(
    const a2a::A2AResponse& a2a_response,
    const std::string& request_id,
    agent_communication::AIQueryResponse* rpc_response);
```

**功能**：
将 A2A 响应转换为 gRPC 响应，填充到提供的 `rpc_response` 对象。

**参数**：

- `a2a_response`: A2A 响应对象（Task 或 Message）
- `request_id`: 原始请求的 ID
- `rpc_response`: 输出参数，转换结果写入此对象

**返回值**：无（通过指针参数返回）

**实现逻辑**（核心代码）：

```cpp
void ResponseAdapter::convertFromA2A(
    const a2a::A2AResponse& a2a_response,
    const std::string& request_id,
    AIQueryResponse* rpc_response) {

    if (!rpc_response) return;

    // 设置请求ID
    rpc_response->set_request_id(request_id);

    // 设置成功状态
    auto* status = rpc_response->mutable_status();
    status->set_code(0);  // 0 = Success
    status->set_message("Success");

    if (a2a_response.is_task()) {
        // 处理 Task 响应
        const auto& task = a2a_response.as_task();

        rpc_response->set_task_id(task.id());
        rpc_response->set_context_id(task.context_id());

        // 🔍 关键：反向遍历找Agent消息
        const auto& history = task.history();
        for (auto it = history.rbegin(); it != history.rend(); ++it) {
            if (it->role() == a2a::MessageRole::Agent) {
                rpc_response->set_answer(extractTextContent(*it));
                break;
            }
        }

        // 处理附件
        for (const auto& artifact : task.artifacts()) {
            auto* proto_artifact = rpc_response->add_artifacts();
            proto_artifact->set_name(artifact.name());
            if (artifact.mime_type().has_value()) {
                proto_artifact->set_mime_type(artifact.mime_type().value());
            }
        }
    } else if (a2a_response.is_message()) {
        // 处理 Message 响应
        const auto& message = a2a_response.as_message();

        if (message.context_id().has_value()) {
            rpc_response->set_context_id(message.context_id().value());
        }

        if (message.task_id().has_value()) {
            rpc_response->set_task_id(message.task_id().value());
        }

        rpc_response->set_answer(extractTextContent(message));
    }
}
```

**使用示例**：

```cpp
// A2AClient 返回的响应
a2a::A2AResponse a2a_resp = a2a_client->send_message(params);

// 准备 gRPC 响应对象
AIQueryResponse grpc_resp;

// 转换
ResponseAdapter adapter;
adapter.convertFromA2A(a2a_resp, "req-123", &grpc_resp);

// grpc_resp 现在包含转换后的数据
std::cout << "Answer: " << grpc_resp.answer() << "\n";
std::cout << "Task ID: " << grpc_resp.task_id() << "\n";
```

**设计亮点**：

- ✅ **类型安全**：通过 `is_task()` 和 `is_message()` 判断类型
- ✅ **空指针保护**：检查 `rpc_response` 是否为空
- ✅ **智能查找**：反向遍历找Agent角色（最新回复）
- ✅ **Optional处理**：正确处理 `std::optional` 字段

---

#### 方法 2：`extractTextContent()`

**签名**：

```cpp
std::string extractTextContent(const a2a::AgentMessage& message);
```

**功能**：
从 `AgentMessage` 的多个 Parts 中提取所有文本内容。

**实现逻辑**：

```cpp
std::string ResponseAdapter::extractTextContent(
    const a2a::AgentMessage& message) {

    std::string content;

    for (const auto& part : message.parts()) {
        // Part 是 unique_ptr，需要判断类型
        if (part->kind() == a2a::PartKind::Text) {
            auto* text_part = dynamic_cast<const a2a::TextPart*>(part.get());
            if (text_part) {
                if (!content.empty()) {
                    content += "\n";  // 多个Part之间换行
                }
                content += text_part->text();
            }
        }
        // 忽略图片、文件等非文本Part
    }

    return content;
}
```

**处理示例**：

**输入**（Message 有 3 个 Parts）：

```json
{
  "parts": [
    { "text": "Hello" },
    { "text": "World" },
    { "image_url": "http://..." }
  ]
}
```

**输出**：

```
Hello
World
```

（图片 Part 被忽略）

**关键实现细节**：

1. **智能指针处理**：`part` 是 `std::unique_ptr<MessagePart>`，使用 `.get()` 获取原始指针
2. **类型判断**：先用 `kind()` 判断，再用 `dynamic_cast` 转换
3. **类型安全**：检查 `dynamic_cast` 结果避免空指针
4. **换行分隔**：多个文本 Part 用换行连接

---

#### 方法 3：`convertTaskState()`

**签名**：

```cpp
std::string convertTaskState(a2a::TaskState state);
```

**功能**：
将 A2A 任务状态枚举转换为字符串表示。

**实现逻辑**：

```cpp
std::string ResponseAdapter::convertTaskState(a2a::TaskState state) {
    return a2a::to_string(state);
}
```

**简单封装**：直接调用 A2A 库的 `to_string()` 辅助函数。

**示例映射**：

| 输入                   | 输出          |
| ---------------------- | ------------- |
| `TaskState::Submitted` | `"submitted"` |
| `TaskState::Running`   | `"running"`   |
| `TaskState::Completed` | `"completed"` |
| `TaskState::Failed`    | `"failed"`    |

---

#### 方法 4：`buildStreamEvent()`

**签名**：

```cpp
void buildStreamEvent(
    const std::string& event_data,
    const std::string& context_id,
    const std::string& event_type,
    agent_communication::AIStreamEvent* event);
```

**功能**：
构建流式事件对象（用于 SSE 流处理）。

**参数**：

- `event_data`: 事件数据内容
- `context_id`: 上下文ID
- `event_type`: 事件类型（如 "chunk", "stream_start"）
- `event`: 输出参数，构建结果写入此对象

**返回值**：无（通过指针参数返回）

**实现逻辑**：

```cpp
void ResponseAdapter::buildStreamEvent(
    const std::string& event_data,
    const std::string& context_id,
    const std::string& event_type,
    AIStreamEvent* event) {

    if (!event) return;

    event->set_event_id(generateEventId());
    event->set_event_type(event_type);
    event->set_content(event_data);
    event->set_context_id(context_id);

    auto now = std::chrono::system_clock::now();
    auto timestamp = std::chrono::duration_cast<std::chrono::milliseconds>(
        now.time_since_epoch()).count();
    event->set_timestamp(timestamp);
}
```

**使用示例**：

```cpp
// SSE 流解析
void handleSSE(const std::string& sse_data, const std::string& ctx_id) {
    auto json = nlohmann::json::parse(sse_data);

    if (json["event"] == "chunk") {
        AIStreamEvent event;
        adapter.buildStreamEvent(
            json["content"],
            ctx_id,
            "chunk",
            &event
        );
        callback(event);  // 发送给客户端
    }
}
```

---

#### 方法 5：`generateEventId()` (私有)

**签名**：

```cpp
std::string generateEventId();
```

**功能**：
生成唯一的事件ID（十六进制格式）。

**实现逻辑**：

```cpp
std::string ResponseAdapter::generateEventId() {
    auto now = std::chrono::system_clock::now();
    auto timestamp = std::chrono::duration_cast<std::chrono::milliseconds>(
        now.time_since_epoch()).count();

    std::ostringstream oss;
    oss << "evt-" << std::hex << timestamp << "-" << (++event_counter_);
    return oss.str();
}
```

**ID 格式**：

```
evt-<hex_timestamp>-<counter>
例如：evt-18d4f2a3c80-1
      ↑   ↑            ↑
    前缀 时间戳(16进制)  计数器
```

**线程安全性**：

- ⚠️ `event_counter_` 是普通 `uint64_t`（非原子）
- 建议：每线程独立实例

---

## 第五部分：实现原理

### 5.1 整体实现架构

**分层设计**：

```
公共接口层：convertFromA2A()
     ↓
类型分发层：Task 处理 / Message 处理
     ↓
辅助功能层：extractTextContent(), convertTaskState()
     ↓
Part处理层：kind() 判断 + dynamic_cast 转换
```

### 5.2 关键实现细节

#### 5.2.1 反向遍历历史找Agent消息

**代码片段**：

```cpp
const auto& history = task.history();
for (auto it = history.rbegin(); it != history.rend(); ++it) {
    if (it->role() == a2a::MessageRole::Agent) {
        rpc_response->set_answer(extractTextContent(*it));
        break;
    }
}
```

**为什么反向遍历**：

```
典型的历史记录：
[0] User: "What is AI?"
[1] Agent: "AI is..." (第一轮回复)
[2] User: "Tell me more"
[3] Agent: "Furthermore..." ← 最后一条（最新回复）
```

- **正向遍历**：会找到第一个 Agent 消息（旧回复）
- **反向遍历**：快速找到最新的 Agent 回复

**边界情况**：

```cpp
// 情况1：历史为空
if (history.empty()) {
    // answer 不设置（空字符串）
}

// 情况2：只有用户消息
// history = [User: "Question"]
// 循环结束，answer 为空
```

---

#### 5.2.2 Part 智能指针处理

**代码片段**：

```cpp
for (const auto& part : message.parts()) {
    if (part->kind() == a2a::PartKind::Text) {
        auto* text_part = dynamic_cast<const a2a::TextPart*>(part.get());
        if (text_part) {
            // 使用 text_part
        }
    }
}
```

**为什么这样处理**：

1. **Part 是智能指针**：`std::unique_ptr<MessagePart>`
2. **多态类型**：`MessagePart` 是基类，实际类型可能是 `TextPart`、`ImagePart` 等
3. **两步判断**：
   - 先用 `kind()` 快速判断类型（避免无效转换）
   - 再用 `dynamic_cast` 安全转换（检查空指针）

**类型判断流程**：

```mermaid
flowchart LR
    A[Part指针] --> B{kind() == Text?}
    B -->|否| C[忽略]
    B -->|是| D[dynamic_cast]
    D --> E{转换成功?}
    E -->|否| C
    E -->|是| F[提取文本]
```

---

#### 5.2.3 Artifact 转换

**代码片段**：

```cpp
for (const auto& artifact : task.artifacts()) {
    auto* proto_artifact = rpc_response->add_artifacts();
    proto_artifact->set_name(artifact.name());
    if (artifact.mime_type().has_value()) {
        proto_artifact->set_mime_type(artifact.mime_type().value());
    }
    // 注意：实际代码中未处理 data 字段
}
```

**字段映射**：

| A2A Artifact             | gRPC Artifact | 处理方式           |
| ------------------------ | ------------- | ------------------ |
| `name()`                 | `name`        | 直接复制           |
| `mime_type()` (Optional) | `mime_type`   | 检查 `has_value()` |
| `data`                   | —             | **未处理**         |

**注释说明**：代码注释 `// Note: artifact data would need proper handling` 表明数据字段需要进一步处理。

---

## 第六部分：使用指南

### 6.1 基础使用场景

#### 场景 1：转换 Task 响应

**需求**：处理包含完整任务信息的响应。

**完整代码示例**：

```cpp
#include "agent_rpc/a2a_adapter/response_adapter.h"

// A2A 返回 Task
a2a::A2AResponse a2a_resp = a2a_client->send_message(params);

if (a2a_resp.is_task()) {
    AIQueryResponse grpc_resp;

    ResponseAdapter adapter;
    adapter.convertFromA2A(a2a_resp, "req-123", &grpc_resp);

    // 访问转换结果
    std::cout << "Task ID: " << grpc_resp.task_id() << "\n";
    std::cout << "Answer: " << grpc_resp.answer() << "\n";
    std::cout << "Context: " << grpc_resp.context_id() << "\n";

    // 处理附件
    for (const auto& artifact : grpc_resp.artifacts()) {
        std::cout << "Artifact: " << artifact.name()
                  << " (" << artifact.mime_type() << ")\n";
    }
}
```

---

#### 场景 2：转换 Message 响应

**需求**：处理简单的消息响应（同步查询）。

**完整代码示例**：

```cpp
a2a::A2AResponse a2a_resp = a2a_client->send_message_sync(params);

if (a2a_resp.is_message()) {
    AIQueryResponse grpc_resp;

    ResponseAdapter adapter;
    adapter.convertFromA2A(a2a_resp, "req-456", &grpc_resp);

    std::cout << "Answer: " << grpc_resp.answer() << "\n";
    std::cout << "Context: " << grpc_resp.context_id() << "\n";

    // Message 响应通常没有 artifacts
}
```

---

### 6.2 高级使用场景

#### 场景 3：流式事件处理

**需求**：解析 SSE 流并构建流式事件。

**完整代码示例**：

```cpp
#include <nlohmann/json.hpp>

void handleSSEStream(
    const std::string& sse_line,
    const std::string& context_id,
    std::function<void(const AIStreamEvent&)> callback) {

    // 解析 SSE 格式：data: {...}
    if (sse_line.starts_with("data: ")) {
        std::string json_str = sse_line.substr(6);
        auto json = nlohmann::json::parse(json_str);

        ResponseAdapter adapter;
        AIStreamEvent event;

        adapter.buildStreamEvent(
            json["content"].get<std::string>(),
            context_id,
            json["event_type"].get<std::string>(),
            &event
        );

        callback(event);
    }
}
```

---

### 6.3 反模式（❌ 错误用法）

#### 反模式 1：未检查响应类型

**错误示例**：

```cpp
// ❌ 错误：直接假设是 Task
auto task = a2a_resp.as_task();  // 可能崩溃
```

**正确做法**：

```cpp
// ✅ 正确：先检查类型
if (a2a_resp.is_task()) {
    auto task = a2a_resp.as_task();
    // 处理 Task
} else if (a2a_resp.is_message()) {
    auto message = a2a_resp.as_message();
    // 处理 Message
}
```

---

#### 反模式 2：手动处理 Part

**错误示例**：

```cpp
// ❌ 错误：不检查 Part 类型
for (const auto& part : message.parts()) {
    auto* text = static_cast<TextPart*>(part.get());  // 危险！
    content += text->text();
}
```

**正确做法**：

```cpp
// ✅ 正确：使用 extractTextContent()
std::string content = adapter.extractTextContent(message);
```

---

## 第七部分：设计模式与最佳实践

### 7.1 使用的设计模式

#### 模式 1：适配器模式（Adapter Pattern）

**应用位置**：整个 `ResponseAdapter` 类

**为什么使用**：

- A2A 和 gRPC 是两种不兼容的协议
- 需要将 A2A 的接口转换为 gRPC 的接口
- 适配器模式提供协议转换抽象

**模式实现**：

```cpp
class ResponseAdapter {
public:
  //适配器方法
    void convertFromA2A(
        const a2a::A2AResponse& a2a_response,  // Source
        const std::string& request_id,
        AIQueryResponse* rpc_response          // Target
    );
};
```

**带来的好处**：

- 封装转换逻辑
- 协议变更影响范围小
- 便于单元测试

---

#### 模式 2：访问者模式（隐式）

**应用位置**：`convertFromA2A()` 中的类型分发

**为什么使用**：

- A2AResponse 有两种具体类型（Task/Message）
- 需要对不同类型执行不同操作
- 使用 `is_task()` / `is_message()` 实现类型分发

**模式实现**：

```cpp
if (a2a_response.is_task()) {
    // Task 处理逻辑
} else if (a2a_response.is_message()) {
    // Message 处理逻辑
}
```

---

### 7.2 编码最佳实践

#### 实践 1：空指针保护

**体现位置**：所有指针参数方法的开头

```cpp
void convertFromA2A(..., AIQueryResponse* rpc_response) {
    if (!rpc_response) return;  // 提前返回
    // ...
}
```

**原理**：防御性编程，避免空指针解引用

**效果**：提高代码健壮性

---

#### 实践 2：智能指针安全转换

**体现位置**：`extractTextContent()`

```cpp
if (part->kind() == PartKind::Text) {
    auto* text_part = dynamic_cast<const TextPart*>(part.get());
    if (text_part) {  // 检查转换结果
        // 使用 text_part
    }
}
```

**原理**：

- 先判断类型再转换（性能优化）
- 检查 `dynamic_cast` 结果（安全）

**效果**：既安全又高效

---

## 第八部分：总结与学习检查

### 8.1 核心要点回顾

**必须记住的 5 个要点**：

1. **双类型支持**：ResponseAdapter 支持 Task 和 Message 两种响应类型
2. **反向遍历**：从历史记录反向查找 Agent 消息获取最新回复
3. **智能指针处理**：Part 是 `unique_ptr`，需先 `kind()` 判断再 `dynamic_cast` 转换
4. **void 返回签名**：`buildStreamEvent()` 通过指针参数返回结果
5. **Optional 字段**：Message 的 `context_id` 和 `task_id` 是 Optional，需检查 `has_value()`

### 8.2 学习检查清单

完成本模块学习后，您应该能够：

- [ ] 解释 ResponseAdapter 如何处理 Task 和 Message 两种响应
- [ ] 说出为什么使用反向迭代器遍历历史
- [ ] 理解 Part 智能指针的类型判断和转换流程
- [ ] 编写正确使用 `convertFromA2A()` 的代码
- [ ] 识别手动处理 Part 的常见错误

### 8.3 下一步学习建议

**推荐继续学习**：

- `TaskManagerWrapper`：了解任务管理的完整流程
- `RequestAdapter`：学习请求转换的对称实现
- `A2AMetrics`：理解如何监控转换性能

**实践建议**：

- 练习1：编写测试用例覆盖 Task 和 Message 两种响应
- 练习2：实现自定义的 Part 类型处理（如 ImagePart）
