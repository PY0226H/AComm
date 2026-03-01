# task_manager.hpp + .cpp 模块详解

> **模块位置**: Server Layer (服务端层)  
> **头文件路径**: `a2a/include/a2a/server/task_manager.hpp` (158行)  
> **实现文件路径**: `a2a/src/server/task_manager.cpp` (227行)

---

## 第一部分：模块概述

### 1.1 模块定位和作用

`task_manager` 模块是**Agent服务端的核心业务逻辑层**，负责任务生命周期管理、消息处理、回调协调。

**核心职责:**

- 任务生命周期管理（创建、更新、取消）
- 消息处理（send_message）
- 回调机制（on_message_received等）
- 与TaskStore交互

**解决的问题:**

- 统一任务管理逻辑
- 解耦Agent业务逻辑
- 提供可扩展的回调机制

**架构位置:**

```
┌─────────────────────────────────────────┐
│  HTTP Server / RPC Handler               │
│      ↓                                  │
│  TaskManager ← 你在这里                  │
│  ├─ 任务创建/查询/取消                    │
│  ├─ 消息处理                             │
│  ├─ 回调触发                             │
│  └─ ITaskStore (存储)                    │
│      ↓                                  │
│  Agent业务逻辑（通过回调）                │
└─────────────────────────────────────────┘
```

**重要性级别:** ⭐⭐⭐⭐⭐ (核心)  
服务端的中枢控制器。

---

### 1.2 前置知识要求

**必须掌握:**

- C++ std::function (回调)
- std::shared_ptr
- 前面讲过的所有模块

**推荐了解:**

- 观察者模式
- 中介者模式

---

### 1.3 模块依赖关系

**依赖关系:**

```
task_store.hpp (ITaskStore)
    ↓
所有Data Models (AgentTask, AgentMessage等)
    ↓
task_manager.hpp (本模块)
    ↓
task_manager.cpp (实现)
```

**下游使用:**

```
task_manager
    ↓
RPC Handler (HTTP服务器)
```

---

## 第二部分：核心概念和术语

### 2.1 回调机制

**5种回调:**

1. **MessageCallback**: 消息接收（主要业务逻辑）
2. **TaskCallback**: 任务创建/取消/更新
3. **AgentCardCallback**: AgentCard查询

**模式:** 观察者模式

---

### 2.2 任务生命周期

```
创建任务
    ↓
on_task_created回调
    ↓
处理消息（on_message_received）
    ↓
更新状态/添加Artifact
    ↓
on_task_updated回调
    ↓
取消/完成
    ↓
on_task_cancelled回调
```

---

### 2.3 关键术语表

| 术语     | 英文      | 定义             | 使用场景 |
| -------- | --------- | ---------------- | -------- |
| 回调     | Callback  | 事件处理函数     | 业务逻辑 |
| 生命周期 | Lifecycle | 任务从创建到结束 | 状态管理 |

---

## 第三部分：类定义详解

### 3.1 回调类型定义

```cpp
// 消息回调：处理用户消息，返回Task或Message
using MessageCallback = std::function<A2AResponse(const MessageSendParams&)>;

// 任务回调：任务生命周期事件
using TaskCallback = std::function<void(const AgentTask&)>;

// AgentCard回调：查询Agent元数据
using AgentCardCallback = std::function<AgentCard(const std::string& agent_url)>;
```

---

### 3.2 完整接口

```cpp
class TaskManager {
public:
    explicit TaskManager(std::shared_ptr<ITaskStore> task_store = nullptr);
    ~TaskManager();

    // === 设置回调 ===
    void set_on_message_received(MessageCallback callback);
    void set_on_task_created(TaskCallback callback);
    void set_on_task_cancelled(TaskCallback callback);
    void set_on_task_updated(TaskCallback callback);
    void set_on_agent_card_query(AgentCardCallback callback);

    // === 任务操作 ===
    AgentTask create_task(const std::string& context_id = "",
                         const std::string& task_id = "");
    AgentTask get_task(const std::string& task_id);
    AgentTask cancel_task(const std::string& task_id);
    void update_status(const std::string& task_id,
                      TaskState status,
                      const AgentMessage* message = nullptr);
    void return_artifact(const std::string& task_id,
                        const Artifact& artifact);

    // === 消息处理 ===
    A2AResponse send_message(const MessageSendParams& params);
    void send_message_streaming(const MessageSendParams& params,
                               std::function<void(const std::string&)> callback);

    // === 其他 ===
    AgentCard get_agent_card(const std::string& agent_url);
    std::shared_ptr<ITaskStore> get_task_store() const;

private:
    class Impl;
    std::unique_ptr<Impl> impl_;
};
```

---

## 第四部分：核心方法详解

### 4.1 构造函数

```cpp
explicit TaskManager(std::shared_ptr<ITaskStore> task_store = nullptr);
```

**参数:**

- `task_store`: 可选的存储实现
- 如果为`nullptr`，自动创建`MemoryTaskStore`

**PIMPL实现:**

```cpp
class TaskManager::Impl {
public:
    explicit Impl(std::shared_ptr<ITaskStore> task_store)
        : task_store_(task_store ? task_store : std::make_shared<MemoryTaskStore>())
        , on_message_received_()
        , on_task_created_()
        , on_task_cancelled_()
        , on_task_updated_()
        , on_agent_card_query_() {}

    std::shared_ptr<ITaskStore> task_store_;
    MessageCallback on_message_received_;
    TaskCallback on_task_created_;
    TaskCallback on_task_cancelled_;
    TaskCallback on_task_updated_;
    AgentCardCallback on_agent_card_query_;
};
```

---

### 4.2 create_task() - 创建任务

```cpp
AgentTask TaskManager::create_task(const std::string& context_id,
                                   const std::string& task_id) {
    // 1. 生成ID（如果未提供）
    std::string actual_context_id = context_id.empty() ? generate_context_id() : context_id;
    std::string actual_task_id = task_id.empty() ? generate_task_id() : task_id;

    // 2. 创建Task对象
    AgentTask task(actual_task_id, actual_context_id);
    task.set_status(TaskState::Submitted);

    // 3. 存储
    impl_->task_store_->set_task(task);

    // 4. 触发回调
    if (impl_->on_task_created_) {
        impl_->on_task_created_(task);
    }

    return task;
}
```

**流程:**

```
生成ID → 创建Task → 存储 → 触发回调 → 返回
```

---

### 4.3 cancel_task() - 取消任务

```cpp
AgentTask TaskManager::cancel_task(const std::string& task_id) {
    // 1. 获取任务
    auto task_opt = impl_->task_store_->get_task(task_id);
    if (!task_opt.has_value()) {
        throw A2AException("Task not found: " + task_id, ErrorCode::TaskNotFound);
    }

    AgentTask task = *task_opt;

    // 2. 检查是否可取消
    if (task.is_terminal()) {
        throw A2AException(
            "Task is in terminal state and cannot be cancelled",
            ErrorCode::TaskNotCancelable
        );
    }

    // 3. 更新状态为Canceled
    impl_->task_store_->update_status(task_id, TaskState::Canceled);

    // 4. 获取更新后的任务
    task = *impl_->task_store_->get_task(task_id);

    // 5. 触发回调
    if (impl_->on_task_cancelled_) {
        impl_->on_task_cancelled_(task);
    }

    return task;
}
```

**关键检查:**

- 任务是否存在
- 任务是否已结束（不能取消已完成的任务）

---

### 4.4 send_message() - 处理消息

```cpp
A2AResponse TaskManager::send_message(const MessageSendParams& params) {
    // 1. 检查回调是否设置
    if (!impl_->on_message_received_) {
        throw A2AException(
            "OnMessageReceived callback not set",
            ErrorCode::InternalError
        );
    }

    // 2. 如果消息关联任务，添加到历史
    if (params.message().task_id().has_value()) {
        const std::string& task_id = *params.message().task_id();

        auto task_opt = impl_->task_store_->get_task(task_id);
        if (!task_opt.has_value()) {
            throw A2AException("Task not found: " + task_id, ErrorCode::TaskNotFound);
        }

        impl_->task_store_->add_history_message(task_id, params.message());
    }

    // 3. 调用用户回调（核心业务逻辑）
    return impl_->on_message_received_(params);
}
```

**关键点:**

- **必须设置回调**才能处理消息
- 自动将消息添加到任务历史

---

### 4.5 update_status() - 更新状态

```cpp
void TaskManager::update_status(const std::string& task_id,
                               TaskState status,
                               const AgentMessage* message) {
    // 1. 如果有消息，添加到历史
    if (message) {
        impl_->task_store_->add_history_message(task_id, *message);
    }

    // 2. 更新状态
    impl_->task_store_->update_status(task_id, status, "");

    // 3. 触发回调
    auto task_opt = impl_->task_store_->get_task(task_id);
    if (task_opt.has_value() && impl_->on_task_updated_) {
        impl_->on_task_updated_(*task_opt);
    }
}
```

---

### 4.6 return_artifact() - 返回产出物

```cpp
void TaskManager::return_artifact(const std::string& task_id,
                                 const Artifact& artifact) {
    // 1. 添加Artifact
    impl_->task_store_->add_artifact(task_id, artifact);

    // 2. 触发回调
    auto task_opt = impl_->task_store_->get_task(task_id);
    if (task_opt.has_value() && impl_->on_task_updated_) {
        impl_->on_task_updated_(*task_opt);
    }
}
```

---

## 第五部分：使用示例

### 5.1 基本设置

```cpp
#include <a2a/server/task_manager.hpp>

// 创建TaskManager
auto task_manager = std::make_shared<TaskManager>();

// 设置消息回调（核心业务逻辑）
task_manager->set_on_message_received([&](const MessageSendParams& params) {
    // 创建任务
    auto task = task_manager->create_task(params.context_id().value_or(""));

    // 更新为进行中
    task_manager->update_status(task.id(), TaskState::InProgress);

    // 处理消息
    std::string user_text = params.message().get_text();
    std::string response_text = "Echo: " + user_text;

    // 创建响应
    auto response_msg = AgentMessage::create()
        .with_role(MessageRole::Assistant)
        .with_text(response_text);

    // 添加到历史
    task_manager->update_status(task.id(), TaskState::Completed, &response_msg);

    // 返回Task
    return A2AResponse(task_manager->get_task(task.id()));
});
```

---

### 5.2 生命周期回调

```cpp
// 任务创建回调
task_manager->set_on_task_created([](const AgentTask& task) {
    std::cout << "Task created: " << task.id() << std::endl;
});

// 任务更新回调
task_manager->set_on_task_updated([](const AgentTask& task) {
    std::cout << "Task updated: " << task.id()
              << " Status: " << to_string(task.status().state()) << std::endl;
});

// 任务取消回调
task_manager->set_on_task_cancelled([](const AgentTask& task) {
    std::cout << "Task cancelled: " << task.id() << std::endl;
});
```

---

### 5.3 完整Agent实现

```cpp
class MyAgent {
private:
    std::shared_ptr<TaskManager> task_manager_;

public:
    MyAgent() : task_manager_(std::make_shared<TaskManager>()) {
        setup_callbacks();
    }

    void setup_callbacks() {
        // 核心业务逻辑
        task_manager_->set_on_message_received(
            [this](const MessageSendParams& params) {
                return process_message(params);
            }
        );

        // 生命周期日志
        task_manager_->set_on_task_created([](const AgentTask& task) {
            logger.info("Task created: {}", task.id());
        });
    }

    A2AResponse process_message(const MessageSendParams& params) {
        // 1. 创建任务
        auto task = task_manager_->create_task();

        // 2. 执行业务逻辑
        std::string result = my_ai_model(params.message().get_text());

        // 3. 生成Artifact
        Artifact report = Artifact::create("report-1", "result.txt")
            .with_content(result);
        task_manager_->return_artifact(task.id(), report);

        // 4. 完成任务
        task_manager_->update_status(task.id(), TaskState::Completed);

        return A2AResponse(task_manager_->get_task(task.id()));
    }

    std::shared_ptr<TaskManager> get_task_manager() {
        return task_manager_;
    }
};
```

---

### 5.4 RPC Handler集成

```cpp
class A2AServer {
private:
    std::shared_ptr<TaskManager> task_manager_;

public:
    void handle_message_send(const JsonRpcRequest& request) {
        // 1. 解析参数
        MessageSendParams params = MessageSendParams::from_json(request.params());

        // 2. 调用TaskManager
        A2AResponse response = task_manager_->send_message(params);

        // 3. 返回结果
        if (response.is_task()) {
            send_response(response.as_task().to_json());
        } else {
            send_response(response.as_message().to_json());
        }
    }

    void handle_task_cancel(const JsonRpcRequest& request) {
        TaskIdParams params = TaskIdParams::from_json(request.params());

        try {
            AgentTask task = task_manager_->cancel_task(params.id);
            send_response(task.to_json());
        } catch (const A2AException& e) {
            send_error(e.code(), e.what());
        }
    }
};
```

---

## 第六部分：设计模式

### 6.1 观察者模式

```
TaskManager (Subject)
    ↓
Callbacks (Observers)
    ├─ on_task_created
    ├─ on_task_updated
    └─ on_task_cancelled
```

**好处:**

- 解耦业务逻辑
- 灵活的事件处理

---

### 6.2 中介者模式

```
RPC Handler ←→ TaskManager ←→ TaskStore
              ↕
         Agent Logic (callbacks)
```

**TaskManager作为中介:**

- 协调各组件交互
- 统一接口

---

## 第七部分：常见问题

### 7.1 常见错误

#### 错误1: 忘记设置回调

```cpp
TaskManager manager;
// ❌ 错误：未设置on_message_received
manager.send_message(params);  // 抛异常！

// ✓ 正确
manager.set_on_message_received([](const MessageSendParams& params) {
    // 处理逻辑
});
```

---

#### 错误2: 取消已完成的任务

```cpp
// ❌ 错误
manager.update_status("task-1", TaskState::Completed);
manager.cancel_task("task-1");  // 抛异常：已结束！
```

---

## 第八部分：测试

### 8.1 单元测试

```cpp
TEST(TaskManagerTest, CreateTask) {
    TaskManager manager;

    bool callback_called = false;
    manager.set_on_task_created([&](const AgentTask& task) {
        callback_called = true;
    });

    auto task = manager.create_task();

    EXPECT_TRUE(callback_called);
    EXPECT_EQ(task.status().state(), TaskState::Submitted);
}

TEST(TaskManagerTest, SendMessage) {
    TaskManager manager;

    manager.set_on_message_received([&](const MessageSendParams& params) {
        auto task = manager.create_task();
        return A2AResponse(task);
    });

    auto msg = AgentMessage::create().with_text("Test");
    auto params = MessageSendParams::create().with_message(msg);

    A2AResponse response = manager.send_message(params);
    EXPECT_TRUE(response.is_task());
}
```

---

## 第九部分：面试八股文

### 9.1 设计模式题

**Q1: TaskManager使用了什么设计模式？**

A:

- **观察者模式**: 回调机制
- **中介者模式**: 协调组件交互
- **PIMPL模式**: 隐藏实现

---

### 9.2 架构题

**Q1: TaskManager的职责是什么？**

A:

- 任务生命周期管理
- 消息处理分发
- 回调协调
- 存储交互

---

## 第十部分：参考资料

### 10.1 相关代码

- **头文件:** `a2a/include/a2a/server/task_manager.hpp`
- **实现文件:** `a2a/src/server/task_manager.cpp`

### 10.2 进一步阅读

- 观察者模式
- 中介者模式
- 回调机制

---

**文档版本:** v1.0  
**最后更新:** 2026-02-05  
**作者:** AI Assistant  
**适用A2A版本:** v0.3.0

---

## Server Layer 完成标记 ✅

**恭喜！Server Layer（18-20）全部完成:** 18. task_store - 抽象接口 ✅ 19. memory_task_store - 内存实现 ✅ 20. **task_manager ✅** (本模块)

**所有层级完成：**

- ✅ Core Layer (1-7)
- ✅ Data Models Layer (8-15)
- ✅ Client Layer (16-17)
- ✅ Server Layer (18-20)

**总计：20个模块全部完成！** 🎉
