# agent_task.hpp + .cpp 模块详解

> **模块位置**: Data Models Layer (数据模型层)  
> **头文件路径**: `a2a/include/a2a/models/agent_task.hpp` (122行)  
> **实现文件路径**: `a2a/src/models/agent_task.cpp` (172行)

---

## 第一部分：模块概述

### 1.1 模块定位和作用

`agent_task` 模块定义了**Agent任务对象**，是A2A协议中任务管理的核心数据结构，整合了任务状态、Artifacts、消息历史等信息。

**核心职责:**

- 封装完整的任务信息（ID、上下文ID、状态）
- 管理任务产出（Artifacts）
- 维护消息历史（AgentMessage[]）
- 存储任务元数据（metadata）
- 提供任务生命周期管理

**解决的问题:**

- 统一任务表示
- 任务状态追踪
- 产出物管理
- 历史记录保存
- 任务上下文关联

**架构位置:**

```
┌─────────────────────────────────────────┐
│  A2AClient 发送消息                      │
│      ↓                                  │
│  Agent 接收并创建 AgentTask              │
│      ↓                                  │
│  AgentTask ← 你在这里                    │
│  ├─ id, context_id                     │
│  ├─ status (AgentTaskStatus)           │
│  ├─ artifacts[] (Artifact)             │
│  ├─ history[] (AgentMessage)           │
│  └─ metadata (key-value)               │
│      ↓                                  │
│  TaskManager 管理任务生命周期            │
└─────────────────────────────────────────┘
```

**重要性级别:** ⭐⭐⭐⭐⭐ (核心)  
任务管理的中心数据结构。

---

### 1.2 前置知识要求

**必须掌握:**

- C++类和容器（vector, map）
- 前面讲过的模块：
  - `task_status` (任务状态)
  - `artifact` (产出物)
  - `agent_message` (消息)

**推荐了解:**

- 任务生命周期模式
- 聚合根模式（Aggregate Root）

---

### 1.3 模块依赖关系

**依赖关系:**

```
task_status.hpp (AgentTaskStatus)
    ↓
artifact.hpp (Artifact)
    ↓
agent_message.hpp (AgentMessage)
    ↓
agent_task.hpp (本模块)
    ↓
agent_task.cpp (实现)
```

**下游使用:**

```
agent_task
    ↓
a2a_response.cpp (响应包含任务)
    ↓
task_manager.cpp (任务管理器)
    ↓
a2a_client.cpp (查询任务)
```

---

## 第二部分：核心概念和术语

### 2.1 任务生命周期

```
创建任务
    ↓
状态: Submitted
    ↓
状态: InProgress
    ↓
执行过程:
  - 添加消息到history
  - 生成Artifacts
  - 更新metadata
    ↓
状态: Completed/Failed/Canceled
    ↓
任务结束（is_terminal() == true）
```

---

### 2.2 组成部分

**AgentTask聚合了:**

1. **标识信息**: id, context_id
2. **状态信息**: AgentTaskStatus
3. **产出物**: Artifact[]
4. **消息历史**: AgentMessage[]
5. **元数据**: map<string, string>

---

### 2.3 关键术语表

| 术语   | 英文     | 定义                | 使用场景   |
| ------ | -------- | ------------------- | ---------- |
| 任务   | Task     | Agent处理的工作单元 | 异步处理   |
| 上下文 | Context  | 多轮对话上下文      | 关联消息   |
| 产出物 | Artifact | 任务生成的文件/数据 | 结果返回   |
| 历史   | History  | 消息记录            | 上下文保持 |
| 元数据 | Metadata | 自定义键值对        | 扩展信息   |

---

## 第三部分：数据结构详解

### 3.1 类定义

```cpp
class AgentTask {
public:
    AgentTask() = default;
    AgentTask(const std::string& id, const std::string& context_id);

    // Getters
    const std::string& id() const;
    const std::string& context_id() const;
    const AgentTaskStatus& status() const;
    const std::vector<Artifact>& artifacts() const;
    const std::vector<AgentMessage>& history() const;
    const std::map<std::string, std::string>& metadata() const;

    // Setters
    void set_id(const std::string& id);
    void set_context_id(const std::string& context_id);
    void set_status(const AgentTaskStatus& status);
    void set_status(TaskState state);

    // 添加方法
    void add_artifact(const Artifact& artifact);
    void add_history_message(const AgentMessage& message);
    void add_metadata(const std::string& key, const std::string& value);

    // 状态判断
    bool is_terminal() const;

    // 序列化
    std::string to_json() const;
    static AgentTask from_json(const std::string& json);

    // Fluent API
    static AgentTask create();
    AgentTask& with_id(const std::string& id);
    AgentTask& with_context_id(const std::string& context_id);
    AgentTask& with_status(TaskState state);
    AgentTask& with_artifact(const Artifact& artifact);
    AgentTask& with_history_message(const AgentMessage& message);

private:
    std::string id_;
    std::string context_id_;
    AgentTaskStatus status_;
    std::vector<Artifact> artifacts_;
    std::vector<AgentMessage> history_;
    std::map<std::string, std::string> metadata_;
};
```

---

### 3.2 成员变量详解

**id\_**

- **类型**: `std::string`
- **作用**: 任务唯一标识符
- **示例**: "task-123456"

**context*id***

- **类型**: `std::string`
- **作用**: 对话上下文ID
- **用途**: 关联多轮对话的消息

**status\_**

- **类型**: `AgentTaskStatus`
- **作用**: 任务当前状态
- **包含**: state, timestamp, message

**artifacts\_**

- **类型**: `std::vector<Artifact>`
- **作用**: 任务生成的产出物列表
- **示例**: 生成的图片、文件、报告等

**history\_**

- **类型**: `std::vector<AgentMessage>`
- **作用**: 任务相关的消息历史
- **用途**: 多轮对话上下文

**metadata\_**

- **类型**: `std::map<std::string, std::string>`
- **作用**: 自定义元数据键值对
- **示例**: `{"priority": "high", "source": "api"}`

---

### 3.3 构造函数

```cpp
AgentTask(const std::string& id, const std::string& context_id)
    : id_(id)
    , context_id_(context_id)
    , status_(TaskState::Submitted) {}
```

**初始化:**

- 设置id和context_id
- 状态默认为`Submitted`

---

### 3.4 关键方法: is_terminal()

```cpp
bool is_terminal() const {
    return status_.is_terminal();
}
```

**作用:** 判断任务是否已结束

**委托给:** `AgentTaskStatus::is_terminal()`

**使用场景:**

```cpp
while (!task.is_terminal()) {
    // 等待任务完成
    std::this_thread::sleep_for(std::chrono::seconds(1));
    task = client.get_task(task.id());
}
```

---

## 第四部分：序列化实现

### 4.1 to_json() 实现

```cpp
std::string AgentTask::to_json() const {
    std::ostringstream oss;
    oss << "{";

    // 1. 必需字段
    oss << "\"id\":\"" << id_ << "\",";
    oss << "\"contextId\":\"" << context_id_ << "\",";
    oss << "\"status\":" << status_.to_json();

    // 2. Artifacts数组（如果非空）
    if (!artifacts_.empty()) {
        oss << ",\"artifacts\":[";
        for (size_t i = 0; i < artifacts_.size(); ++i) {
            if (i > 0) oss << ",";
            oss << artifacts_[i].to_json();
        }
        oss << "]";
    }

    // 3. History数组（如果非空）
    if (!history_.empty()) {
        oss << ",\"history\":[";
        for (size_t i = 0; i < history_.size(); ++i) {
            if (i > 0) oss << ",";
            oss << history_[i].to_json();
        }
        oss << "]";
    }

    // 4. Metadata对象（如果非空）
    if (!metadata_.empty()) {
        oss << ",\"metadata\":{";
        bool first = true;
        for (const auto& [key, value] : metadata_) {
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

---

**输出示例:**

```json
{
  "id": "task-123",
  "contextId": "ctx-456",
  "status": {
    "state": "InProgress",
    "timestamp": "2026-02-05T21:00:00.000Z"
  },
  "artifacts": [
    {
      "id": "artifact-1",
      "name": "report.pdf",
      "mimeType": "application/pdf",
      "url": "https://..."
    }
  ],
  "history": [
    {
      "messageId": "msg-1",
      "role": "User",
      "parts": [{ "kind": "text", "text": "Generate a report" }]
    }
  ],
  "metadata": {
    "priority": "high",
    "source": "api"
  }
}
```

---

### 4.2 from_json() 实现关键点

**提取嵌套数组（artifacts）:**

```cpp
// 1. 找到 "artifacts":[
size_t artifacts_pos = json.find("\"artifacts\":[");
if (artifacts_pos != std::string::npos) {
    size_t array_start = artifacts_pos + 13;

    // 2. 用括号计数找到数组结束
    int bracket_count = 1;
    size_t array_end = array_start;
    for (size_t i = array_start; i < json.length() && bracket_count > 0; ++i) {
        if (json[i] == '[') bracket_count++;
        else if (json[i] == ']') {
            bracket_count--;
            if (bracket_count == 0) {
                array_end = i;
                break;
            }
        }
    }

    // 3. 提取数组内容
    std::string artifacts_json = json.substr(array_start, array_end - array_start);

    // 4. 解析每个artifact（用大括号计数）
    int brace_count = 0;
    size_t item_start = 0;
    for (size_t i = 0; i < artifacts_json.length(); ++i) {
        if (artifacts_json[i] == '{') {
            if (brace_count == 0) item_start = i;
            brace_count++;
        } else if (artifacts_json[i] == '}') {
            brace_count--;
            if (brace_count == 0) {
                std::string item_json = artifacts_json.substr(item_start, i - item_start + 1);
                task.artifacts_.push_back(Artifact::from_json(item_json));
            }
        }
    }
}
```

**同样的逻辑用于解析history数组。**

---

## 第五部分：使用示例

### 5.1 创建新任务

```cpp
auto task = AgentTask::create()
    .with_id("task-001")
    .with_context_id("ctx-123")
    .with_status(TaskState::Submitted);

// 或使用构造函数
AgentTask task("task-001", "ctx-123");
```

---

### 5.2 任务处理流程

```cpp
// Agent接收消息
AgentMessage user_msg = ...;

// 创建任务
AgentTask task("task-" + generate_id(), user_msg.context_id().value());
task.add_history_message(user_msg);
task.set_status(TaskState::InProgress);

// 执行处理
std::string response_text = process_request(user_msg.get_text());

// 添加响应消息
AgentMessage agent_msg = AgentMessage::create()
    .with_role(MessageRole::Assistant)
    .with_text(response_text);
task.add_history_message(agent_msg);

// 生成Artifact
Artifact report = Artifact::create("report-1", "report.pdf")
    .with_mime_type("application/pdf")
    .with_url("https://storage.example.com/report.pdf");
task.add_artifact(report);

// 完成任务
task.set_status(TaskState::Completed);
```

---

### 5.3 查询任务状态

```cpp
// 客户端轮询任务
std::string task_id = "task-001";

while (true) {
    AgentTask task = client.get_task(task_id);

    std::cout << "Task status: " << to_string(task.status().state()) << std::endl;

    if (task.is_terminal()) {
        // 任务完成，获取结果
        for (const auto& artifact : task.artifacts()) {
            std::cout << "Artifact: " << artifact.name() << std::endl;
        }
        break;
    }

    std::this_thread::sleep_for(std::chrono::seconds(2));
}
```

---

### 5.4 多轮对话

```cpp
// 第一轮
AgentTask task = ...;
task.add_history_message(msg1_user);
task.add_history_message(msg1_agent);

// 第二轮（继续同一个任务）
task.add_history_message(msg2_user);
task.add_history_message(msg2_agent);

// 查看完整历史
for (const auto& msg : task.history()) {
    std::cout << to_string(msg.role()) << ": "
              << msg.get_text() << std::endl;
}
```

---

### 5.5 使用元数据

```cpp
task.add_metadata("priority", "high");
task.add_metadata("source", "web");
task.add_metadata("user_id", "user-123");

// 查询元数据
auto metadata = task.metadata();
if (metadata.count("priority")) {
    std::cout << "Priority: " << metadata.at("priority") << std::endl;
}
```

---

## 第六部分：常见问题和陷阱

### 6.1 常见错误

#### 错误1: 状态转换不合理

```cpp
// ❌ 错误：直接从Submitted跳到Completed
task.set_status(TaskState::Submitted);
task.set_status(TaskState::Completed);  // 跳过InProgress

// ✓ 正确：遵循状态转换
task.set_status(TaskState::Submitted);
task.set_status(TaskState::InProgress);
// ... 处理任务
task.set_status(TaskState::Completed);
```

---

#### 错误2: 忘记添加消息到历史

```cpp
// ❌ 错误：处理消息但不记录
AgentMessage user_msg = ...;
std::string response = process(user_msg);
// 没有调用 task.add_history_message()

// ✓ 正确：记录所有消息
task.add_history_message(user_msg);
AgentMessage agent_msg = ...;
task.add_history_message(agent_msg);
```

---

## 第七部分：设计模式

### 7.1 聚合根模式（Aggregate Root）

**定义:** AgentTask是聚合根，管理相关的实体和值对象。

```
AgentTask (聚合根)
├─ AgentTaskStatus (值对象)
├─ Artifact[] (实体)
├─ AgentMessage[] (实体)
└─ metadata (值对象)
```

**好处:**

- 统一访问入口
- 保证数据一致性
- 简化外部接口

---

## 第八部分：测试

### 8.1 单元测试

```cpp
#include <gtest/gtest.h>
#include "a2a/models/agent_task.hpp"

// 测试1: 创建任务
TEST(AgentTaskTest, Creation) {
    AgentTask task("task-1", "ctx-1");

    EXPECT_EQ(task.id(), "task-1");
    EXPECT_EQ(task.context_id(), "ctx-1");
    EXPECT_EQ(task.status().state(), TaskState::Submitted);
    EXPECT_TRUE(task.artifacts().empty());
    EXPECT_TRUE(task.history().empty());
}

// 测试2: 添加Artifact
TEST(AgentTaskTest, AddArtifact) {
    AgentTask task;
    Artifact artifact = Artifact::create("art-1", "file.txt");

    task.add_artifact(artifact);

    EXPECT_EQ(task.artifacts().size(), 1);
    EXPECT_EQ(task.artifacts()[0].id(), "art-1");
}

// 测试3: 终止状态
TEST(AgentTaskTest, TerminalState) {
    AgentTask task;

    task.set_status(TaskState::InProgress);
    EXPECT_FALSE(task.is_terminal());

    task.set_status(TaskState::Completed);
    EXPECT_TRUE(task.is_terminal());
}

// 测试4: 序列化
TEST(AgentTaskTest, Serialization) {
    auto task = AgentTask::create()
        .with_id("task-1")
        .with_context_id("ctx-1")
        .with_status(TaskState::InProgress);

    std::string json = task.to_json();

    EXPECT_NE(json.find("\"id\":\"task-1\""), std::string::npos);
    EXPECT_NE(json.find("\"contextId\":\"ctx-1\""), std::string::npos);
}
```

---

## 第九部分：面试八股文

### 9.1 基础概念题

**Q1: AgentTask包含哪些主要组成部分？**

A:

1. 标识（id, context_id）
2. 状态（AgentTaskStatus）
3. 产出物（Artifact[]）
4. 历史（AgentMessage[]）
5. 元数据（metadata）

---

### 9.2 设计题

**Q1: 为什么AgentTask是聚合根？**

A:

- **统一入口**: 外部只通过AgentTask访问相关数据
- **数据一致性**: AgentTask保证status、artifacts、history的一致性
- **生命周期管理**: AgentTask管理所有子对象

---

## 第十部分：参考资料

### 10.1 相关代码

- **头文件:** `a2a/include/a2a/models/agent_task.hpp`
- **实现文件:** `a2a/src/models/agent_task.cpp`
- **使用示例:** `a2a/src/server/task_manager.cpp`

### 10.2 进一步阅读

- 聚合根模式（DDD）
- 任务生命周期管理
- 状态机模式

---

**文档版本:** v1.0  
**最后更新:** 2026-02-05  
**作者:** AI Assistant  
**适用A2A版本:** v0.3.0
