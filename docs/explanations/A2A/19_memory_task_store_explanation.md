# memory_task_store.hpp + .cpp 模块详解

> **模块位置**: Server Layer (服务端层)  
> **头文件路径**: `a2a/include/a2a/server/memory_task_store.hpp` (56行)  
> **实现文件路径**: `a2a/src/server/memory_task_store.cpp` (109行)

---

## 第一部分：模块概述

### 1.1 模块定位和作用

`memory_task_store` 模块是**ITaskStore接口的内存实现**，使用`std::map`存储任务，适用于开发、测试和小规模部署。

**核心职责:**

- 实现ITaskStore的所有方法
- 线程安全的内存存储
- 快速读写（O(log n)）

**解决的问题:**

- 提供简单易用的存储实现
- 无需外部依赖（Redis、数据库等）
- 测试友好

**架构位置:**

```
┌─────────────────────────────────────────┐
│  TaskManager                             │
│      ↓                                  │
│  ITaskStore (接口)                       │
│      ↓                                  │
│  MemoryTaskStore ← 你在这里              │
│  ├─ std::map<string, AgentTask>         │
│  └─ std::mutex (线程安全)                │
└─────────────────────────────────────────┘
```

**重要性级别:** ⭐⭐⭐⭐ (重要)  
默认的存储实现。

---

### 1.2 前置知识要求

**必须掌握:**

- C++ std::map
- std::mutex & std::lock_guard
- 前面讲过的：
  - `task_store` (ITaskStore接口)
  - `agent_task` (AgentTask)

**推荐了解:**

- 线程安全容器
- RAII锁管理

---

### 1.3 模块依赖关系

**依赖关系:**

```
task_store.hpp (ITaskStore接口)
    ↓
memory_task_store.hpp (本模块)
    ↓
memory_task_store.cpp (实现)
```

**下游使用:**

```
memory_task_store
    ↓
task_manager.cpp (使用实现)
```

---

## 第二部分：核心概念和术语

### 2.1 线程安全策略

**问题:** 多线程环境下并发读写map会崩溃

**解决:** 使用`std::mutex`互斥锁

**模式:**

```cpp
std::lock_guard<std::mutex> lock(mutex_);
// 临界区：访问tasks_
```

---

### 2.2 数据结构

```
MemoryTaskStore
├─ tasks_ : std::map<string, AgentTask>
│   └─ key: task_id
│   └─ value: AgentTask对象
└─ mutex_ : std::mutex (保护tasks_)
```

**时间复杂度:**

- `get_task()`: O(log n)
- `set_task()`: O(log n)
- `delete_task()`: O(log n)

---

### 2.3 关键术语表

| 术语   | 英文             | 定义         | 使用场景   |
| ------ | ---------------- | ------------ | ---------- |
| 互斥锁 | Mutex            | 保证线程安全 | 并发访问   |
| RAII   | RAII             | 自动管理锁   | lock_guard |
| 临界区 | Critical Section | 互斥访问区域 | 修改map    |

---

## 第三部分：类定义详解

### 3.1 完整定义

```cpp
class MemoryTaskStore : public ITaskStore {
public:
    MemoryTaskStore() = default;
    ~MemoryTaskStore() override = default;

    // ITaskStore实现
    std::optional<AgentTask> get_task(const std::string& task_id) override;
    void set_task(const AgentTask& task) override;
    void update_status(const std::string& task_id,
                      TaskState status,
                      const std::string& message = "") override;
    void add_artifact(const std::string& task_id,
                     const Artifact& artifact) override;
    void add_history_message(const std::string& task_id,
                            const AgentMessage& message) override;
    std::vector<AgentMessage> get_history(const std::string& context_id,
                                          int max_length = 0) override;
    bool delete_task(const std::string& task_id) override;
    bool task_exists(const std::string& task_id) override;

    // 额外方法
    size_t size() const;
    void clear();

private:
    mutable std::mutex mutex_;  // mutable允许const方法也能加锁
    std::map<std::string, AgentTask> tasks_;
};
```

---

### 3.2 成员变量

**mutex\_**

- 类型：`mutable std::mutex`
- 作用：保护`tasks_`的并发访问
- `mutable`：允许const方法（如`size()`）也能加锁

**tasks\_**

- 类型：`std::map<std::string, AgentTask>`
- 键：task_id
- 值：AgentTask对象

---

## 第四部分：方法实现详解

### 4.1 get_task() - 获取任务

```cpp
std::optional<AgentTask> MemoryTaskStore::get_task(const std::string& task_id) {
    std::lock_guard<std::mutex> lock(mutex_);  // 1. 加锁

    auto it = tasks_.find(task_id);            // 2. 查找
    if (it != tasks_.end()) {
        return it->second;                     // 3. 返回副本
    }

    return std::nullopt;                       // 4. 未找到
}  // 5. 锁自动释放
```

**关键点:**

- **lock_guard**: RAII自动管理锁
- **返回副本**: 而非引用（避免悬空引用）

---

### 4.2 set_task() - 存储任务

```cpp
void MemoryTaskStore::set_task(const AgentTask& task) {
    std::lock_guard<std::mutex> lock(mutex_);
    tasks_[task.id()] = task;  // 插入或覆盖
}
```

**行为:**

- 任务不存在 → 插入
- 任务已存在 → 覆盖

---

### 4.3 update_status() - 更新状态

```cpp
void MemoryTaskStore::update_status(const std::string& task_id,
                                    TaskState status,
                                    const std::string& message) {
    std::lock_guard<std::mutex> lock(mutex_);

    auto it = tasks_.find(task_id);
    if (it != tasks_.end()) {
        // 创建新状态
        AgentTaskStatus new_status(status);
        if (!message.empty()) {
            new_status.set_message(message);
        }

        // 更新任务状态
        it->second.set_status(new_status);
    }
}
```

**流程:**

```
查找任务
    ↓
创建新AgentTaskStatus
    ↓
设置message（如果有）
    ↓
更新任务的status
```

---

### 4.4 add_artifact() - 添加产出物

```cpp
void MemoryTaskStore::add_artifact(const std::string& task_id,
                                   const Artifact& artifact) {
    std::lock_guard<std::mutex> lock(mutex_);

    auto it = tasks_.find(task_id);
    if (it != tasks_.end()) {
        it->second.add_artifact(artifact);  // 调用AgentTask的方法
    }
}
```

**特点:** 直接调用AgentTask的方法，不需要手动管理vector

---

### 4.5 add_history_message() - 添加历史消息

```cpp
void MemoryTaskStore::add_history_message(const std::string& task_id,
                                          const AgentMessage& message) {
    std::lock_guard<std::mutex> lock(mutex_);

    auto it = tasks_.find(task_id);
    if (it != tasks_.end()) {
        it->second.add_history_message(message);
    }
}
```

---

### 4.6 get_history() - 获取历史

```cpp
std::vector<AgentMessage> MemoryTaskStore::get_history(const std::string& context_id,
                                                       int max_length) {
    std::lock_guard<std::mutex> lock(mutex_);

    // 1. 查找任务
    auto it = tasks_.find(context_id);
    if (it == tasks_.end()) {
        return {};  // 任务不存在，返回空
    }

    // 2. 获取完整历史
    const auto& history = it->second.history();

    // 3. 判断是否需要截断
    if (max_length <= 0 || static_cast<size_t>(max_length) >= history.size()) {
        return history;  // 返回全部
    }

    // 4. 返回最近的max_length条
    return std::vector<AgentMessage>(
        history.end() - max_length,
        history.end()
    );
}
```

**逻辑:**

```
任务不存在 → 返回空
max_length <= 0 → 返回全部
max_length >= 历史长度 → 返回全部
否则 → 返回最后max_length条
```

**示例:**

```cpp
// 历史: [msg1, msg2, msg3, msg4, msg5]
get_history("task-1", 3);  // 返回 [msg3, msg4, msg5]
get_history("task-1", 0);  // 返回全部 [msg1, msg2, msg3, msg4, msg5]
```

---

### 4.7 delete_task() - 删除任务

```cpp
bool MemoryTaskStore::delete_task(const std::string& task_id) {
    std::lock_guard<std::mutex> lock(mutex_);

    auto it = tasks_.find(task_id);
    if (it != tasks_.end()) {
        tasks_.erase(it);
        return true;   // 删除成功
    }

    return false;      // 任务不存在
}
```

---

### 4.8 task_exists() - 检查存在

```cpp
bool MemoryTaskStore::task_exists(const std::string& task_id) {
    std::lock_guard<std::mutex> lock(mutex_);
    return tasks_.find(task_id) != tasks_.end();
}
```

**性能:** 比`get_task()`更高效（不需要拷贝AgentTask）

---

### 4.9 size() - 获取任务数

```cpp
size_t MemoryTaskStore::size() const {
    std::lock_guard<std::mutex> lock(mutex_);  // const方法也需要加锁
    return tasks_.size();
}
```

**注意:** `mutex_`必须是`mutable`

---

### 4.10 clear() - 清空所有任务

```cpp
void MemoryTaskStore::clear() {
    std::lock_guard<std::mutex> lock(mutex_);
    tasks_.clear();
}
```

**使用场景:**

- 测试清理
- 重置服务

---

## 第五部分：线程安全分析

### 5.1 为什么需要mutex？

**问题场景:**

```cpp
// 线程1
store.set_task(task1);

// 线程2（同时）
store.get_task("task-123");
```

**如果没有mutex:**

- 可能崩溃（map并发写会破坏内部结构）
- 可能读到不一致的数据

---

### 5.2 lock_guard vs 手动加锁

**手动加锁（不推荐）:**

```cpp
void set_task(const AgentTask& task) {
    mutex_.lock();
    tasks_[task.id()] = task;
    mutex_.unlock();  // 如果中间抛异常，永远不会unlock！
}
```

**lock_guard（推荐）:**

```cpp
void set_task(const AgentTask& task) {
    std::lock_guard<std::mutex> lock(mutex_);
    tasks_[task.id()] = task;
}  // 自动unlock，即使抛异常
```

**RAII原理:**

- 构造时加锁
- 析构时解锁
- 异常安全

---

### 5.3 mutable关键字

```cpp
size_t size() const {
    std::lock_guard<std::mutex> lock(mutex_);  // const方法要加锁
    return tasks_.size();
}
```

**问题:** `const`方法不能修改成员变量，但加锁需要修改mutex

**解决:** `mutable std::mutex mutex_`

**语义:** 逻辑上const（不改变任务数据），物理上non-const（修改锁状态）

---

## 第六部分：使用示例

### 6.1 基本用法

```cpp
#include <a2a/server/memory_task_store.hpp>

// 创建存储
MemoryTaskStore store;

// 存储任务
AgentTask task("task-1", "ctx-1");
store.set_task(task);

// 获取任务
auto task_opt = store.get_task("task-1");
if (task_opt.has_value()) {
    std::cout << "Found: " << task_opt->id() << std::endl;
}

// 更新状态
store.update_status("task-1", TaskState::InProgress);

// 添加Artifact
Artifact artifact = ...;
store.add_artifact("task-1", artifact);

// 检查存在
if (store.task_exists("task-1")) {
    std::cout << "Task exists" << std::endl;
}

// 获取任务数
std::cout << "Total tasks: " << store.size() << std::endl;
```

---

### 6.2 多线程使用

```cpp
MemoryTaskStore store;

// 线程1：写入
std::thread t1([&store]() {
    for (int i = 0; i < 100; ++i) {
        AgentTask task("task-" + std::to_string(i), "ctx");
        store.set_task(task);
    }
});

// 线程2：读取
std::thread t2([&store]() {
    for (int i = 0; i < 100; ++i) {
        auto task = store.get_task("task-" + std::to_string(i));
    }
});

t1.join();
t2.join();  // 线程安全，不会崩溃
```

---

### 6.3 依赖注入

```cpp
class TaskManager {
private:
    std::unique_ptr<ITaskStore> store_;

public:
    TaskManager(std::unique_ptr<ITaskStore> store)
        : store_(std::move(store)) {}
};

// 使用MemoryTaskStore
auto store = std::make_unique<MemoryTaskStore>();
TaskManager manager(std::move(store));
```

---

## 第七部分：优缺点分析

### 7.1 优点

✅ **简单:** 无需外部依赖  
✅ **快速:** 内存访问，O(log n)  
✅ **线程安全:** 内置mutex保护  
✅ **测试友好:** 易于清理和重置

---

### 7.2 缺点

❌ **不持久化:** 进程重启数据丢失  
❌ **单机:** 不支持分布式  
❌ **内存限制:** 任务太多会OOM  
❌ **粗粒度锁:** 整个map一把锁，并发性能有限

---

### 7.3 适用场景

**适合:**

- 开发和测试环境
- 小规模部署（<10000任务）
- 短期任务（无需持久化）

**不适合:**

- 生产环境（需要持久化）
- 大规模部署
- 分布式系统

---

## 第八部分：性能优化

### 8.1 细粒度锁（分片）

```cpp
class ShardedMemoryTaskStore : public ITaskStore {
private:
    static constexpr size_t NUM_SHARDS = 16;

    struct Shard {
        std::mutex mutex;
        std::map<std::string, AgentTask> tasks;
    };

    std::array<Shard, NUM_SHARDS> shards_;

    // 根据task_id计算分片
    size_t get_shard_index(const std::string& task_id) const {
        return std::hash<std::string>{}(task_id) % NUM_SHARDS;
    }

public:
    std::optional<AgentTask> get_task(const std::string& task_id) override {
        size_t idx = get_shard_index(task_id);
        std::lock_guard<std::mutex> lock(shards_[idx].mutex);

        auto it = shards_[idx].tasks.find(task_id);
        if (it != shards_[idx].tasks.end()) {
            return it->second;
        }
        return std::nullopt;
    }
};
```

**好处:** 多线程可以并发访问不同分片

---

## 第九部分：测试

### 9.1 单元测试

```cpp
#include <gtest/gtest.h>
#include "a2a/server/memory_task_store.hpp"

TEST(MemoryTaskStoreTest, BasicCRUD) {
    MemoryTaskStore store;

    // Create
    AgentTask task("task-1", "ctx-1");
    store.set_task(task);

    // Read
    auto retrieved = store.get_task("task-1");
    ASSERT_TRUE(retrieved.has_value());
    EXPECT_EQ(retrieved->id(), "task-1");

    // Update
    store.update_status("task-1", TaskState::InProgress);
    retrieved = store.get_task("task-1");
    EXPECT_EQ(retrieved->status().state(), TaskState::InProgress);

    // Delete
    EXPECT_TRUE(store.delete_task("task-1"));
    EXPECT_FALSE(store.task_exists("task-1"));
}

TEST(MemoryTaskStoreTest, History) {
    MemoryTaskStore store;

    AgentTask task("task-1", "ctx-1");
    store.set_task(task);

    // 添加消息
    auto msg1 = AgentMessage::create().with_text("msg1");
    auto msg2 = AgentMessage::create().with_text("msg2");
    store.add_history_message("task-1", msg1);
    store.add_history_message("task-1", msg2);

    // 获取历史
    auto history = store.get_history("task-1");
    EXPECT_EQ(history.size(), 2);

    // 限制数量
    auto limited = store.get_history("task-1", 1);
    EXPECT_EQ(limited.size(), 1);
    EXPECT_EQ(limited[0].get_text(), "msg2");  // 最后一条
}
```

---

## 第十部分：面试八股文

### 10.1 线程安全题

**Q1: MemoryTaskStore如何保证线程安全？**

A: 使用`std::mutex`和`std::lock_guard`

- 每个方法都用lock_guard加锁
- RAII保证异常安全
- mutable允许const方法加锁

---

### 10.2 性能题

**Q2: 为什么get_task返回副本而非引用？**

A:

- 返回引用 → 锁释放后引用可能失效
- 返回副本 → 线程安全，但有拷贝开销

---

## 第十一部分：参考资料

### 11.1 相关代码

- **头文件:** `a2a/include/a2a/server/memory_task_store.hpp`
- **实现文件:** `a2a/src/server/memory_task_store.cpp`

### 11.2 进一步阅读

- C++线程安全容器
- RAII模式
- 细粒度锁优化

---

**文档版本:** v1.0  
**最后更新:** 2026-02-05  
**作者:** AI Assistant  
**适用A2A版本:** v0.3.0
