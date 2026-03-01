# task_store.hpp 模块详解

> **模块位置**: Server Layer (服务端层)  
> **头文件路径**: `a2a/include/a2a/server/task_store.hpp` (81行)  
> **实现文件路径**: 无（纯接口）

---

## 第一部分：模块概述

### 1.1 模块定位和作用

`task_store` 模块定义了**任务存储的抽象接口**，是Agent服务端持久化任务的标准契约。

**核心职责:**

- 定义任务存储的标准接口
- 抽象存储实现细节（内存、Redis、数据库等）
- 提供任务CRUD操作
- 管理消息历史

**解决的问题:**

- 统一任务存储接口
- 支持多种存储实现
- 解耦业务逻辑与存储层

**架构位置:**

```
┌─────────────────────────────────────────┐
│  TaskManager (业务逻辑)                  │
│      ↓                                  │
│  ITaskStore (抽象接口) ← 你在这里        │
│      ↓                                  │
│  具体实现:                               │
│  ├─ MemoryTaskStore (内存)              │
│  ├─ RedisTaskStore (Redis)              │
│  └─ DatabaseTaskStore (数据库)          │
└─────────────────────────────────────────┘
```

**重要性级别:** ⭐⭐⭐⭐⭐ (核心)  
服务端持久化层的抽象接口。

---

### 1.2 前置知识要求

**必须掌握:**

- C++接口（纯虚函数）
- std::optional
- 前面讲过的：
  - `agent_task` (AgentTask)
  - `artifact` (Artifact)
  - `agent_message` (AgentMessage)

**推荐了解:**

- 依赖倒置原则（DIP）
- 接口隔离原则（ISP）

---

### 1.3 模块依赖关系

**依赖关系:**

```
agent_task.hpp (AgentTask)
    ↓
task_store.hpp (本模块 - 接口)
    ↓
具体实现（memory_task_store, redis_task_store等）
```

**下游使用:**

```
task_store (接口)
    ↓
task_manager.cpp (使用接口)
```

---

## 第二部分：核心概念和术语

### 2.1 接口设计原则

**依赖倒置原则（DIP）:**

- 高层模块（TaskManager）不依赖低层模块（具体存储）
- 两者都依赖抽象（ITaskStore接口）

**好处:**

- 易于测试（Mock实现）
- 易于替换存储
- 解耦业务逻辑

---

### 2.2 存储操作分类

**CRUD操作:**

- **Create/Update**: `set_task()`
- **Read**: `get_task()`, `get_history()`
- **Delete**: `delete_task()`

**增量更新:**

- `update_status()`: 更新任务状态
- `add_artifact()`: 添加产出物
- `add_history_message()`: 添加历史消息

**查询:**

- `task_exists()`: 检查任务是否存在
- `get_history()`: 获取历史消息

---

### 2.3 关键术语表

| 术语     | 英文            | 定义           | 使用场景 |
| -------- | --------------- | -------------- | -------- |
| 存储接口 | Store Interface | 抽象存储操作   | 解耦     |
| 纯虚函数 | Pure Virtual    | 必须实现的方法 | 接口定义 |
| 历史     | History         | 上下文消息记录 | 多轮对话 |

---

## 第三部分：接口详解

### 3.1 完整定义

```cpp
class ITaskStore {
public:
    virtual ~ITaskStore() = default;

    // 基本CRUD
    virtual std::optional<AgentTask> get_task(const std::string& task_id) = 0;
    virtual void set_task(const AgentTask& task) = 0;
    virtual bool delete_task(const std::string& task_id) = 0;
    virtual bool task_exists(const std::string& task_id) = 0;

    // 增量更新
    virtual void update_status(const std::string& task_id,
                              TaskState status,
                              const std::string& message = "") = 0;
    virtual void add_artifact(const std::string& task_id,
                             const Artifact& artifact) = 0;
    virtual void add_history_message(const std::string& task_id,
                                    const AgentMessage& message) = 0;

    // 历史查询
    virtual std::vector<AgentMessage> get_history(const std::string& context_id,
                                                  int max_length = 0) = 0;
};
```

---

### 3.2 get_task() - 获取任务

```cpp
virtual std::optional<AgentTask> get_task(const std::string& task_id) = 0;
```

**功能:** 根据ID获取任务

**返回:**

- `std::optional<AgentTask>`: 找到返回任务，否则返回`std::nullopt`

**使用场景:**

- 客户端查询任务状态
- 继续执行任务

**示例:**

```cpp
auto task_opt = store->get_task("task-123");
if (task_opt.has_value()) {
    const AgentTask& task = *task_opt;
    // 使用task
}
```

---

### 3.3 set_task() - 存储任务

```cpp
virtual void set_task(const AgentTask& task) = 0;
```

**功能:** 存储或更新完整任务

**行为:**

- 任务不存在 → 创建新任务
- 任务已存在 → 完全覆盖

**使用场景:**

- 创建新任务
- 完整更新任务

---

### 3.4 update_status() - 更新状态

```cpp
virtual void update_status(const std::string& task_id,
                          TaskState status,
                          const std::string& message = "") = 0;
```

**功能:** 更新任务状态

**参数:**

- `task_id`: 任务ID
- `status`: 新状态
- `message`: 可选状态消息

**使用场景:**

- 任务开始执行
- 任务完成/失败

**示例:**

```cpp
store->update_status("task-123", TaskState::InProgress);
// 或带消息
store->update_status("task-123", TaskState::Failed, "Out of memory");
```

---

### 3.5 add_artifact() - 添加产出物

```cpp
virtual void add_artifact(const std::string& task_id,
                         const Artifact& artifact) = 0;
```

**功能:** 向任务添加Artifact

**使用场景:**

- Agent生成图片
- Agent生成报告

**示例:**

```cpp
Artifact report = Artifact::create("report-1", "analysis.pdf")
    .with_url("https://storage.example.com/analysis.pdf");

store->add_artifact("task-123", report);
```

---

### 3.6 add_history_message() - 添加历史消息

```cpp
virtual void add_history_message(const std::string& task_id,
                                const AgentMessage& message) = 0;
```

**功能:** 向任务历史添加消息

**使用场景:**

- 记录用户输入
- 记录Agent响应

**示例:**

```cpp
auto user_msg = AgentMessage::create()
    .with_role(MessageRole::User)
    .with_text("Hello");

store->add_history_message("task-123", user_msg);
```

---

### 3.7 get_history() - 获取历史

```cpp
virtual std::vector<AgentMessage> get_history(const std::string& context_id,
                                              int max_length = 0) = 0;
```

**功能:** 获取上下文的历史消息

**参数:**

- `context_id`: 上下文ID（或task_id）
- `max_length`: 最大消息数（0=全部）

**返回:** 消息列表（按时间顺序）

**使用场景:**

- 多轮对话上下文
- 返回历史给客户端

**示例:**

```cpp
// 获取最近10条消息
auto history = store->get_history("ctx-123", 10);

for (const auto& msg : history) {
    std::cout << to_string(msg.role()) << ": "
              << msg.get_text() << std::endl;
}
```

---

### 3.8 delete_task() - 删除任务

```cpp
virtual bool delete_task(const std::string& task_id) = 0;
```

**功能:** 删除任务

**返回:**

- `true`: 删除成功
- `false`: 任务不存在

**使用场景:**

- 清理完成的任务
- 实现任务保留策略

---

### 3.9 task_exists() - 检查存在

```cpp
virtual bool task_exists(const std::string& task_id) = 0;
```

**功能:** 检查任务是否存在

**使用场景:**

- 快速检查（比get_task()更高效）
- 验证task_id

---

## 第四部分：实现示例

### 4.1 简单内存实现

```cpp
class SimpleMemoryTaskStore : public ITaskStore {
private:
    std::map<std::string, AgentTask> tasks_;

public:
    std::optional<AgentTask> get_task(const std::string& task_id) override {
        auto it = tasks_.find(task_id);
        if (it != tasks_.end()) {
            return it->second;
        }
        return std::nullopt;
    }

    void set_task(const AgentTask& task) override {
        tasks_[task.id()] = task;
    }

    bool delete_task(const std::string& task_id) override {
        return tasks_.erase(task_id) > 0;
    }

    bool task_exists(const std::string& task_id) override {
        return tasks_.count(task_id) > 0;
    }

    void update_status(const std::string& task_id,
                      TaskState status,
                      const std::string& message) override {
        auto it = tasks_.find(task_id);
        if (it != tasks_.end()) {
            AgentTaskStatus new_status(status);
            new_status.set_message(message);
            it->second.set_status(new_status);
        }
    }

    void add_artifact(const std::string& task_id,
                     const Artifact& artifact) override {
        auto it = tasks_.find(task_id);
        if (it != tasks_.end()) {
            it->second.add_artifact(artifact);
        }
    }

    void add_history_message(const std::string& task_id,
                            const AgentMessage& message) override {
        auto it = tasks_.find(task_id);
        if (it != tasks_.end()) {
            it->second.add_history_message(message);
        }
    }

    std::vector<AgentMessage> get_history(const std::string& context_id,
                                         int max_length) override {
        // 简化：假设context_id就是task_id
        auto task_opt = get_task(context_id);
        if (!task_opt.has_value()) {
            return {};
        }

        auto history = task_opt->history();

        if (max_length > 0 && history.size() > max_length) {
            return std::vector<AgentMessage>(
                history.end() - max_length,
                history.end()
            );
        }

        return history;
    }
};
```

---

## 第五部分：使用示例

### 5.1 在TaskManager中使用

```cpp
class TaskManager {
private:
    std::unique_ptr<ITaskStore> store_;  // 依赖抽象接口

public:
    explicit TaskManager(std::unique_ptr<ITaskStore> store)
        : store_(std::move(store)) {}

    AgentTask create_task(const std::string& context_id) {
        AgentTask task(generate_task_id(), context_id);
        task.set_status(TaskState::Submitted);

        store_->set_task(task);  // 存储

        return task;
    }

    void process_task(const std::string& task_id) {
        // 更新状态为InProgress
        store_->update_status(task_id, TaskState::InProgress);

        // 执行任务...

        // 添加产出物
        Artifact result = ...;
        store_->add_artifact(task_id, result);

        // 完成
        store_->update_status(task_id, TaskState::Completed);
    }
};
```

---

### 5.2 依赖注入

```cpp
// 生产环境：使用Redis
auto redis_store = std::make_unique<RedisTaskStore>("redis://localhost:6379");
TaskManager manager(std::move(redis_store));

// 测试环境：使用内存
auto memory_store = std::make_unique<MemoryTaskStore>();
TaskManager test_manager(std::move(memory_store));
```

---

### 5.3 Mock实现（测试）

```cpp
class MockTaskStore : public ITaskStore {
public:
    MOCK_METHOD(std::optional<AgentTask>, get_task, (const std::string&), (override));
    MOCK_METHOD(void, set_task, (const AgentTask&), (override));
    MOCK_METHOD(void, update_status, (const std::string&, TaskState, const std::string&), (override));
    // ...
};

TEST(TaskManagerTest, CreateTask) {
    auto mock_store = std::make_unique<MockTaskStore>();

    EXPECT_CALL(*mock_store, set_task(_))
        .Times(1);

    TaskManager manager(std::move(mock_store));
    manager.create_task("ctx-123");
}
```

---

## 第六部分：设计模式

### 6.1 接口隔离原则（ISP）

**问题:** 单一大接口包含所有方法

**解决:** 可拆分为多个小接口

```cpp
class ITaskReader {
    virtual std::optional<AgentTask> get_task(...) = 0;
};

class ITaskWriter {
    virtual void set_task(...) = 0;
};

class ITaskStore : public ITaskReader, public ITaskWriter {
    // 组合接口
};
```

---

### 6.2 依赖倒置原则（DIP）

```
高层模块（TaskManager）
    ↓ 依赖
抽象接口（ITaskStore）
    ↑ 实现
低层模块（MemoryTaskStore, RedisTaskStore）
```

**好处:**

- TaskManager不关心存储细节
- 可随时替换存储实现

---

## 第七部分：测试

### 7.1 接口测试基类

```cpp
class TaskStoreTestBase : public ::testing::Test {
protected:
    virtual std::unique_ptr<ITaskStore> create_store() = 0;

    void TestBasicCRUD() {
        auto store = create_store();

        AgentTask task("task-1", "ctx-1");
        store->set_task(task);

        auto retrieved = store->get_task("task-1");
        ASSERT_TRUE(retrieved.has_value());
        EXPECT_EQ(retrieved->id(), "task-1");
    }
};

class MemoryStoreTest : public TaskStoreTestBase {
protected:
    std::unique_ptr<ITaskStore> create_store() override {
        return std::make_unique<MemoryTaskStore>();
    }
};

TEST_F(MemoryStoreTest, BasicCRUD) {
    TestBasicCRUD();
}
```

---

## 第八部分：面试八股文

### 8.1 设计模式题

**Q1: ITaskStore使用了什么设计原则？**

A:

- **依赖倒置原则（DIP）**: 高层依赖抽象
- **接口隔离原则（ISP）**: 定义纯接口
- **开闭原则（OCP）**: 对扩展开放

---

### 8.2 C++特性题

**Q1: 为什么返回std::optional而不是指针？**

A:

- **类型安全**: 编译时检查
- **明确语义**: 可能没有值
- **避免空指针**: 不会野指针

---

## 第九部分：参考资料

### 9.1 相关代码

- **接口定义:** `a2a/include/a2a/server/task_store.hpp`
- **内存实现:** `a2a/include/a2a/server/memory_task_store.hpp`

### 9.2 进一步阅读

- 依赖倒置原则（DIP）
- 接口隔离原则（ISP）
- SOLID原则

---

**文档版本:** v1.0  
**最后更新:** 2026-02-05  
**作者:** AI Assistant  
**适用A2A版本:** v0.3.0
