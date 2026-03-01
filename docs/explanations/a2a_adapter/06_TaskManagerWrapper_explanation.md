# TaskManagerWrapper 任务管理器包装器详解

## 第一部分：模块概览

### 1.1 模块定位

**一句话总结**：TaskManagerWrapper 是 A2A TaskManager 的 RPC 友好包装器，提供任务ID唯一性保证、状态机验证、上下文历史查询和线程安全操作。

**核心职责**：

- 包装 A2A TaskManager 提供 RPC 友好接口
- 保证任务 ID 全局唯一性（Property 2）
- 验证任务状态转换的合法性（Property 3）
- 支持基于 Context ID 的历史查询（Property 6）
- 维护 Context 与 Task 的映射关系
- 提供线程安全的操作接口
- 统计任务创建和活跃数量

**在系统中的位置**：

```
A2AAdapter → TaskManagerWrapper → A2A TaskManager → TaskStore
                     ↓
          TaskStateValidator (辅助类)
```

### 1.2 快速参考卡片

| 属性     | 值                                                                                                                                                                                                                                                                                                |
| -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 文件位置 | [task_manager_wrapper.h](file:///Users/panyihang/Downloads/Projects/-agent-communication/a2a_adapter/include/agent_rpc/a2a_adapter/task_manager_wrapper.h) + [task_manager_wrapper.cpp](file:///Users/panyihang/Downloads/Projects/-agent-communication/a2a_adapter/src/task_manager_wrapper.cpp) |
| 依赖项   | `a2a::TaskManager`, `a2a::MemoryTaskStore`, `a2a::AgentTask`, `a2a::AgentMessage`                                                                                                                                                                                                                 |
| 被依赖者 | `A2AAdapter`                                                                                                                                                                                                                                                                                      |
| 设计模式 | Wrapper Pattern, State Pattern, Observer Pattern (callbacks)                                                                                                                                                                                                                                      |
| 复杂度   | ⭐⭐⭐⭐ (较复杂)                                                                                                                                                                                                                                                                                 |
| 代码行数 | 275 行(.h) + 405 行(.cpp) = 680 行                                                                                                                                                                                                                                                                |
| 需求映射 | 6.1, 9.4                                                                                                                                                                                                                                                                                          |

---

## 第二部分：设计动机

### 2.1 要解决的问题

**问题域描述**：
A2A 的 TaskManager 是通用的任务管理器，但在 RPC 环境中使用时需要额外的保证：

**RPC 环境的特殊需求**：

1. **ID 唯一性**：多个并发请求可能生成重复的任务ID
2. **状态一致性**：需要验证状态转换的合法性（不能从 Completed 回到 Running）
3. **上下文关联**：需要通过 Context ID 查询所有相关任务的历史
4. **线程安全**：多个 gRPC 线程同时操作任务
5. **回调通知**：状态变更时需要通知上层

**没有这个包装器会怎样**：

```cpp
// ❌ 直接使用 TaskManager 的问题
auto task_id = generateId();  // 可能重复
task_manager->create_task(ctx, task_id);  // 没有唯一性检查

task_manager->update_status(id, TaskState::Running, nullptr);
task_manager->update_status(id, TaskState::Submitted, nullptr);  // 非法！
// 无状态验证，破坏状态机完整性

// 查询历史需手动管理 context-task 映射
```

**设计目标**：

- **唯一性保证**：任务 ID 绝对不重复
- **状态一致性**：强制执行状态机规则
- **上下文查询**：快速获取 Context 相关的所有历史
- **线程安全**：所有操作都是线程安全的
- **可观测性**：提供统计和回调机制

### 2.2 设计约束与权衡

**选择的权衡**：

- ✅ **优先保证**：正确性（ID唯一性、状态机一致性）
- ⚖️ **适度权衡**：性能（ID 冲突时重试、状态验证开销）
- ❌ **不追求**：分布式一致性（当前仅内存存储）

**为什么这样权衡**：

- ID 唯一性和状态一致性是系统正确性的基础
- ID 冲突极其罕见（时间戳+随机数），重试开销可接受
- 内存存储足够满足当前需求，Redis 支持预留扩展点

---

## 第三部分：核心概念

### 3.1 关键数据结构

#### 配置结构：`TaskManagerConfig`

```cpp
struct TaskManagerConfig {
    bool enable_redis_store = false;
    std::string redis_url = "localhost:6379";
    int max_history_length = 100;
    int task_timeout_seconds = 3600;  // 1 hour
};
```

| 字段                   | 类型     | 作用                | 默认值             |
| ---------------------- | -------- | ------------------- | ------------------ |
| `enable_redis_store`   | `bool`   | 是否启用 Redis 存储 | `false`            |
| `redis_url`            | `string` | Redis 连接地址      | `"localhost:6379"` |
| `max_history_length`   | `int`    | 最大历史长度        | `100`              |
| `task_timeout_seconds` | `int`    | 任务超时时间（秒）  | `3600`             |

---

#### 辅助类：`TaskStateValidator`

```cpp
class TaskStateValidator {
public:
    static bool isValidTransition(TaskState from, TaskState to);
    static bool isTerminalState(TaskState state);
    static std::vector<TaskState> getValidNextStates(TaskState current);
};
```

**状态机规则**：

```mermaid
stateDiagram-v2
    [*] --> Submitted
    Submitted --> Running
    Submitted --> Canceled
    Submitted --> Rejected
    Running --> Completed
    Running --> Failed
    Running --> Canceled
    Completed --> [*]
    Failed --> [*]
    Canceled --> [*]
    Rejected --> [*]
```

**终态判断**：

- 终态：`Completed`, `Failed`, `Canceled`, `Rejected`
- 终态之后不能再转换

---

#### 主类：`TaskManagerWrapper`

**私有成员变量**：

```cpp
private:
    // 核心依赖
    std::unique_ptr<a2a::TaskManager> task_manager_;
    TaskManagerConfig config_;

    // ID 唯一性追踪
    mutable std::mutex task_ids_mutex_;
    std::unordered_set<std::string> created_task_ids_;

    // Context-Task 映射
    mutable std::mutex context_mutex_;
    std::unordered_map<std::string, std::vector<std::string>> context_to_tasks_;

    // 回调
    TaskStateCallback state_change_callback_;
    MessageCallback message_handler_;

    // 统计
    std::atomic<size_t> total_tasks_created_{0};
    bool initialized_ = false;
```

**数据结构说明**：

| 成员                   | 类型                                    | 作用                    | 线程安全    |
| ---------------------- | --------------------------------------- | ----------------------- | ----------- |
| `created_task_ids_`    | `unordered_set<string>`                 | 记录所有创建的任务ID    | ✅ (mutex)  |
| `context_to_tasks_`    | `unordered_map<string, vector<string>>` | Context → Task IDs 映射 | ✅ (mutex)  |
| `total_tasks_created_` | `atomic<size_t>`                        | 总任务数                | ✅ (atomic) |

---

### 3.2 核心概念模型

**ID 生成与唯一性保证**：

```mermaid
flowchart TD
    A[请求创建任务] --> B[生成 task-MILLIS-RAND]
    B --> C{ID 已存在?}
    C -->|是| D[重新生成]
    D --> C
    C -->|否| E[插入 created_task_ids_]
    E --> F[调用 TaskManager.create_task]
    F --> G[trackContextTask记录映射]
    G --> H[total_tasks_created_++]
```

**状态转换验证**：

```mermaid
flowchart LR
    A[updateTaskState请求] --> B[获取当前状态]
    B --> C{isValidTransition?}
    C -->|否| D[抛出异常]
    C -->|是| E[调用 TaskManager]
    E --> F[触发回调]
```

**Context 历史查询**：

```mermaid
flowchart TD
    A[getHistory context_id] --> B[查询 context_to_tasks_]
    B --> C[遍历所有 task_ids]
    C --> D[调用 store.get_history]
    D --> E[合并所有消息]
    E --> F{max_length > 0?}
    F -->|是| G[取最后 N 条]
    F -->|否| H[返回全部]
```

---

## 第四部分：API 接口详解

### 4.1 公共接口概览

**初始化/销毁**：

- `initialize(config)` - 初始化包装器
- `shutdown()` - 清理资源

**任务操作**：

- `createTask(context_id)` - 创建任务（保证ID唯一）
- `getTask(task_id)` - 获取任务
- `taskExists(task_id)` - 检查任务是否存在
- `cancelTask(task_id)` - 取消任务

**状态管理**：

- `updateTaskState(task_id, state, message)` - 更新状态（验证合法性）
- `getTaskState(task_id)` - 获取状态
- `setStateChangeCallback(callback)` - 设置状态变更回调

**消息与历史**：

- `addMessage(task_id, message)` - 添加消息
- `getHistory(context_id, max_length)` - 获取历史（按Context）
- `getTasksByContext(context_id)` - 获取Context的所有Task

**消息处理**：

- `setMessageHandler(callback)` - 设置消息处理器
- `processMessage(params)` - 处理消息

**Artifact 管理**：

- `addArtifact(task_id, artifact)` - 添加附件

**统计**：

- `getTotalTasksCreated()` - 总任务数
- `getActiveTaskCount()` - 活跃任务数
- `getTaskStore()` - 获取底层存储（测试用）

---

### 4.2 方法详细说明

#### 方法 1：`initialize()`

**签名**：

```cpp
bool initialize(const TaskManagerConfig& config = TaskManagerConfig());
```

**功能**：
初始化包装器，创建 TaskManager 和 TaskStore，设置内部回调。

**实现逻辑**：

```cpp
bool TaskManagerWrapper::initialize(const TaskManagerConfig& config) {
    if (initialized_) {
        return true;  // 幂等性
    }

    config_ = config;

    // 创建 TaskStore（当前仅支持 MemoryTaskStore）
    std::shared_ptr<ITaskStore> task_store;
    if (config.enable_redis_store) {
        // TODO: Redis support
        task_store = std::make_shared<MemoryTaskStore>();
    } else {
        task_store = std::make_shared<MemoryTaskStore>();
    }

    // 创建 TaskManager
    task_manager_ = std::make_unique<TaskManager>(task_store);

    // 🔍 关键：设置 TaskManager 的内部回调
    task_manager_->set_on_task_created([this](const AgentTask& task) {
        trackContextTask(task.context_id(), task.id());
    });

    task_manager_->set_on_task_updated([this](const AgentTask& task) {
        // 状态变更在 updateTaskState 中处理
    });

    initialized_ = true;
    return true;
}
```

**设计要点**：

- ✅ **幂等性**：重复调用安全
- ✅ **回调设置**：自动追踪 Context-Task 关系
- ⚠️ **Redis 未实现**：预留扩展点

---

#### 方法 2：`createTask()`

**签名**：

```cpp
AgentTask createTask(const std::string& context_id = "");
```

**功能**：
创建任务，保证 ID 唯一性（Property 2）。

**实现逻辑**：

```cpp
AgentTask TaskManagerWrapper::createTask(const std::string& context_id) {
    if (!initialized_) {
        throw std::runtime_error("TaskManagerWrapper not initialized");
    }

    // 生成唯一 task ID
    std::string task_id;
    {
        std::lock_guard<std::mutex> lock(task_ids_mutex_);

        int attempts = 0;
        const int max_attempts = 100;

        do {
            task_id = generateUniqueTaskId();  // task-MILLIS-RAND
            attempts++;

            if (attempts >= max_attempts) {
                throw std::runtime_error("Failed to generate unique task ID");
            }
        } while (created_task_ids_.find(task_id) != created_task_ids_.end());

        // 记录 ID
        created_task_ids_.insert(task_id);
    }

    // 创建任务（会触发 on_task_created 回调）
    auto task = task_manager_->create_task(context_id, task_id);

    // 更新统计
    total_tasks_created_++;

    return task;
}
```

**ID 生成策略**：

```cpp
std::string generateUniqueTaskId() {
    auto now = std::chrono::system_clock::now();
    auto millis = std::chrono::duration_cast<std::chrono::milliseconds>(
        now.time_since_epoch()).count();

    static std::random_device rd;
    static std::mt19937 gen(rd());
    static std::uniform_int_distribution<> dis(1000, 9999);

    std::ostringstream oss;
    oss << "task-" << millis << "-" << dis(gen);
    return oss.str();  // 格式: task-1707280800000-1234
}
```

**唯一性保证**：

- **时间戳**：毫秒级，同一毫秒内可能重复
- **随机数**：1000-9999，提供额外区分
- **冲突检测**：与 `created_task_ids_` 比对，冲突时重试
- **最大重试**：100次，防止死循环

**使用示例**：

```cpp
TaskManagerWrapper wrapper;
wrapper.initialize();

auto task = wrapper.createTask("ctx-123");
std::cout << "Created: " << task.id() << "\n";
// 输出: Created: task-1707280800000-5678
```

---

#### 方法 3：`updateTaskState()`

**签名**：

```cpp
bool updateTaskState(
    const std::string& task_id,
    TaskState new_state,
    const std::string& message = "");
```

**功能**：
更新任务状态，验证状态转换合法性（Property 3）。

**实现逻辑**：

```cpp
bool TaskManagerWrapper::updateTaskState(
    const std::string& task_id,
    TaskState new_state,
    const std::string& message) {

    if (!initialized_) {
        throw std::runtime_error("TaskManagerWrapper not initialized");
    }

    // 获取当前任务
    auto task = task_manager_->get_task(task_id);
    auto old_state = task.status().state();

    // 🔍 关键：验证状态转换
    if (!TaskStateValidator::isValidTransition(old_state, new_state)) {
        std::ostringstream oss;
        oss << "Invalid state transition from " << to_string(old_state)
            << " to " << to_string(new_state);
        throw std::invalid_argument(oss.str());
    }

    // 更新状态
    task_manager_->update_status(task_id, new_state, nullptr);

    // 触发回调
    if (state_change_callback_) {
        state_change_callback_(task_id, old_state, new_state);
    }

    return true;
}
```

**状态验证逻辑**：

```cpp
bool TaskStateValidator::isValidTransition(TaskState from, TaskState to) {
    // 终态不能转换
    if (isTerminalState(from)) {
        return false;
    }

    switch (from) {
        case TaskState::Submitted:
            return to == TaskState::Running ||
                   to == TaskState::Canceled ||
                   to == TaskState::Rejected;

        case TaskState::Running:
            return to == TaskState::Completed ||
                   to == TaskState::Failed ||
                   to == TaskState::Canceled;

        default:
            return false;
    }
}
```

**使用示例**：

```cpp
// ✅ 合法转换
wrapper.updateTaskState(task_id, TaskState::Running);
wrapper.updateTaskState(task_id, TaskState::Completed);

// ❌ 非法转换（会抛异常）
try {
    wrapper.updateTaskState(task_id, TaskState::Submitted);  // Completed → Submitted
} catch (const std::invalid_argument& e) {
    std::cout << "Error: " << e.what() << "\n";
    // Error: Invalid state transition from completed to submitted
}
```

---

#### 方法 4：`getHistory()`

**签名**：

```cpp
std::vector<AgentMessage> getHistory(
    const std::string& context_id,
    int max_length = 0);
```

**功能**：
获取 Context 相关的所有消息历史（Property 6）。

**实现逻辑**：

```cpp
std::vector<AgentMessage> TaskManagerWrapper::getHistory(
    const std::string& context_id,
    int max_length) {

    if (!initialized_) {
        return {};
    }

    auto store = task_manager_->get_task_store();

    // 获取该 Context 的所有 Task IDs
    std::vector<std::string> task_ids;
    {
        std::lock_guard<std::mutex> lock(context_mutex_);
        auto it = context_to_tasks_.find(context_id);
        if (it != context_to_tasks_.end()) {
            task_ids = it->second;
        }
    }

    // 收集所有任务的历史消息
    std::vector<AgentMessage> all_messages;
    for (const auto& task_id : task_ids) {
        auto history = store->get_history(task_id, 0);  // 全部
        all_messages.insert(all_messages.end(),
                          history.begin(), history.end());
    }

    // 兼容性：也尝试直接用 context_id 查询
    auto direct_history = store->get_history(context_id, 0);
    all_messages.insert(all_messages.end(),
                       direct_history.begin(), direct_history.end());

    // 应用长度限制
    if (max_length > 0 && all_messages.size() > static_cast<size_t>(max_length)) {
        return std::vector<AgentMessage>(
            all_messages.end() - max_length,
            all_messages.end()
        );
    }

    return all_messages;
}
```

**工作流程**：

1. **查询映射**：从 `context_to_tasks_` 获取所有 Task IDs
2. **遍历任务**：对每个 Task 调用 `store->get_history()`
3. **合并消息**：将所有历史消息合并
4. **兼容处理**：也直接查询 context_id (向后兼容)
5. **长度限制**：返回最后 N 条消息

**使用示例**：

```cpp
// Context "ctx-123" 创建了 3 个任务
wrapper.createTask("ctx-123");  // task-A
wrapper.createTask("ctx-123");  // task-B
wrapper.createTask("ctx-123");  // task-C

// 添加消息到各任务...

// 获取 Context 的完整历史
auto history = wrapper.getHistory("ctx-123");
// 返回：task-A 的消息 + task-B 的消息 + task-C 的消息

// 只要最近 10 条
auto recent = wrapper.getHistory("ctx-123", 10);
```

---

#### 方法 5：`getActiveTaskCount()`

**签名**：

```cpp
size_t getActiveTaskCount() const;
```

**功能**：
统计当前活跃的（非终态）任务数量。

**实现逻辑**：

```cpp
size_t TaskManagerWrapper::getActiveTaskCount() const {
    if (!initialized_) {
        return 0;
    }

    std::lock_guard<std::mutex> lock(task_ids_mutex_);

    size_t active_count = 0;
    auto store = task_manager_->get_task_store();

    for (const auto& task_id : created_task_ids_) {
        auto task_opt = store->get_task(task_id);
        if (task_opt.has_value() && !task_opt->is_terminal()) {
            active_count++;
        }
    }

    return active_count;
}
```

**活跃定义**：

- 任务存在（`has_value()`）
- 且不是终态（`!is_terminal()`）

---

## 第五部分：实现原理

### 5.1 整体实现架构

**分层设计**：

```
公共接口层: createTask, updateTaskState, getHistory
     ↓
验证层: TaskStateValidator (状态机验证)
     ↓
同步层: mutex 保护 (task_ids_, context_to_tasks_)
     ↓
委托层: task_manager_ (实际任务管理)
     ↓
存储层: ITaskStore (MemoryTaskStore)
```

### 5.2 关键实现细节

#### 5.2.1 ID 唯一性的多重保证

**代码片段**：

```cpp
// 1. 锁保护
std::lock_guard<std::mutex> lock(task_ids_mutex_);

// 2. 冲突检测
while (created_task_ids_.find(task_id) != created_task_ids_.end()) {
    task_id = generateUniqueTaskId();
}

// 3. 记录ID
created_task_ids_.insert(task_id);
```

**三层保证**：

1. **互斥锁**：防止并发检查-插入的竞态
2. **冲突检测**：与已有ID比对
3. **立即记录**：插入 `unordered_set` 防止后续冲突

---

#### 5.2.2 Context-Task 映射的维护

**自动追踪机制**：

```cpp
// 初始化时设置回调
task_manager_->set_on_task_created([this](const AgentTask& task) {
    trackContextTask(task.context_id(), task.id());
});

// 回调实现
void TaskManagerWrapper::trackContextTask(
    const std::string& context_id,
    const std::string& task_id) {

    std::lock_guard<std::mutex> lock(context_mutex_);
    context_to_tasks_[context_id].push_back(task_id);
}
```

**优势**：

- 自动维护，无需手动调用
- 线程安全（mutex 保护）
- 支持一个 Context 对应多个 Task

---

#### 5.2.3 状态转换验证

**状态机实现**：

```cpp
switch (from) {
    case TaskState::Submitted:
        return to == TaskState::Running ||
               to == TaskState::Canceled ||
               to == TaskState::Rejected;

    case TaskState::Running:
        return to == TaskState::Completed ||
               to == TaskState::Failed ||
               to == TaskState::Canceled;
}
```

**阻止非法转换**：

```
❌ Completed → Running (终态不能转换)
❌ Submitted → Completed (必须先 Running)
❌ Running → Submitted (不能回退)
```

---

## 第六部分：使用指南

### 6.1 基础使用场景

#### 场景 1：初始化并创建任务

**需求**：启动任务管理器并创建第一个任务

**完整代码示例**：

```cpp
#include "agent_rpc/a2a_adapter/task_manager_wrapper.h"

int main() {
    TaskManagerWrapper wrapper;

    // 初始化
    TaskManagerConfig config;
    config.max_history_length = 50;
    wrapper.initialize(config);

    // 创建任务
    auto task = wrapper.createTask("ctx-user-session-123");

    std::cout << "Task ID: " << task.id() << "\n";
    std::cout << "Context: " << task.context_id() << "\n";
    std::cout << "State: " << to_string(task.status().state()) << "\n";

    // 输出:
    // Task ID: task-1707280800000-5678
    // Context: ctx-user-session-123
    // State: submitted
}
```

---

#### 场景 2：状态转换与验证

**需求**：更新任务状态并处理非法转换

**完整代码示例**：

```cpp
// 创建任务
auto task = wrapper.createTask("ctx-123");
std::string task_id = task.id();

// ✅ 合法转换序列
try {
    wrapper.updateTaskState(task_id, TaskState::Running);
    std::cout << "State updated to Running\n";

    wrapper.updateTaskState(task_id, TaskState::Completed);
    std::cout << "State updated to Completed\n";

} catch (const std::exception& e) {
    std::cerr << "Error: " << e.what() << "\n";
}

// ❌ 非法转换（已经是终态）
try {
    wrapper.updateTaskState(task_id, TaskState::Running);
} catch (const std::invalid_argument& e) {
    std::cout << "Expected error: " << e.what() << "\n";
    // Expected error: Invalid state transition from completed to running
}
```

---

### 6.2 高级使用场景

#### 场景 3：状态变更回调

**需求**：监听任务状态变化

**完整代码示例**：

```cpp
// 设置回调
wrapper.setStateChangeCallback(
    [](const std::string& task_id, TaskState old_state, TaskState new_state) {
        std::cout << "Task " << task_id
                  << " changed from " << to_string(old_state)
                  << " to " << to_string(new_state) << "\n";
    }
);

// 创建并更新任务
auto task = wrapper.createTask("ctx-123");
wrapper.updateTaskState(task.id(), TaskState::Running);
wrapper.updateTaskState(task.id(), TaskState::Completed);

// 输出:
// Task task-... changed from submitted to running
// Task task-... changed from running to completed
```

---

#### 场景 4：Context 历史查询

**需求**：获取用户会话的完整对话历史

**完整代码示例**：

```cpp
std::string context_id = "ctx-user-session-456";

// 创建多个任务（模拟多轮对话）
auto task1 = wrapper.createTask(context_id);
wrapper.addMessage(task1.id(), createUserMessage("Hello"));
wrapper.addMessage(task1.id(), createAgentMessage("Hi there!"));

auto task2 = wrapper.createTask(context_id);
wrapper.addMessage(task2.id(), createUserMessage("How are you?"));
wrapper.addMessage(task2.id(), createAgentMessage("I'm good!"));

// 获取完整历史
auto history = wrapper.getHistory(context_id);
std::cout << "Total messages: " << history.size() << "\n";  // 4

// 只要最近 2 条
auto recent = wrapper.getHistory(context_id, 2);
for (const auto& msg : recent) {
    std::cout << to_string(msg.role()) << ": "
              << /* extract text */ << "\n";
}
// 输出:
// user: How are you?
// agent: I'm good!
```

---

### 6.3 反模式（❌ 错误用法）

#### 反模式 1：绕过状态验证

**错误示例**：

```cpp
// ❌ 错误：直接操作 TaskManager 绕过验证
auto store = wrapper.getTaskStore();
store->update_status(task_id, TaskState::Submitted, ...);  // 危险！
```

**为什么错误**：

- 绕过了状态机验证
- 不会触发回调
- 破坏状态一致性

**正确做法**：

```cpp
// ✅ 正确：通过 Wrapper 更新
wrapper.updateTaskState(task_id, TaskState::Running);
```

---

#### 反模式 2：未初始化就使用

**错误示例**：

```cpp
// ❌ 错误：忘记初始化
TaskManagerWrapper wrapper;
auto task = wrapper.createTask("ctx");  // 抛异常！
```

**正确做法**：

```cpp
// ✅ 正确：先初始化
TaskManagerWrapper wrapper;
wrapper.initialize();
auto task = wrapper.createTask("ctx");
```

---

## 第七部分：设计模式与最佳实践

### 7.1 使用的设计模式

#### 模式 1：包装器模式（Wrapper Pattern）

**应用位置**：整个 `TaskManagerWrapper` 类

**为什么使用**：

- A2A TaskManager 是通用组件
- 需要添加 RPC 特定的功能（ID唯一性、状态验证）
- 包装器模式在不修改原类的前提下扩展功能

**模式实现**：

```cpp
class TaskManagerWrapper {
private:
    std::unique_ptr<a2a::TaskManager> task_manager_;  // 被包装对象

public:
    // 扩展方法：ID 唯一性
    AgentTask createTask(const std::string& context_id);

    // 扩展方法：状态验证
    bool updateTaskState(task_id, new_state, message);

    // 直接委托
    AgentTask getTask(const std::string& task_id) {
        return task_manager_->get_task(task_id);
    }
};
```

---

#### 模式 2：状态模式（State Pattern）

**应用位置**：`TaskStateValidator` 类

**为什么使用**：

- 任务有明确的状态机
- 不同状态允许的转换不同
- 集中管理状态转换规则

**模式实现**：

```cpp
class TaskStateValidator {
public:
    static bool isValidTransition(TaskState from, TaskState to) {
        if (isTerminalState(from)) return false;

        switch (from) {
            case Submitted: return /* 允许的转换 */;
            case Running: return /* 允许的转换 */;
        }
    }
};
```

---

#### 模式 3：观察者模式（Observer Pattern）

**应用位置**：状态变更回调

**为什么使用**：

- 状态变化时需要通知上层
- 解耦状态管理和通知逻辑

**模式实现**：

```cpp
class TaskManagerWrapper {
    TaskStateCallback state_change_callback_;

public:
    void setStateChangeCallback(TaskStateCallback callback) {
        state_change_callback_ = std::move(callback);
    }

    bool updateTaskState(...) {
        // 更新状态后通知观察者
        if (state_change_callback_) {
            state_change_callback_(task_id, old_state, new_state);
        }
    }
};
```

---

### 7.2 编码最佳实践

#### 实践 1：RAII 资源管理

**体现位置**：析构函数

```cpp
~TaskManagerWrapper() {
    shutdown();  // 自动清理
}
```

**原理**：利用 C++ 的 RAII，对象销毁时自动清理资源

---

#### 实践 2：互斥锁的粒度控制

**体现位置**：ID 生成和插入

```cpp
std::string task_id;
{
    std::lock_guard<std::mutex> lock(task_ids_mutex_);
    // 只在必要的范围内持有锁
    do {
        task_id = generateUniqueTaskId();
    } while (...);
    created_task_ids_.insert(task_id);
}  // 锁自动释放

// 在锁外调用 TaskManager（减少锁竞争）
auto task = task_manager_->create_task(context_id, task_id);
```

**原理**：最小化锁持有时间，提高并发性能

---

## 第八部分：总结与学习检查

### 8.1 核心要点回顾

**必须记住的 5 个要点**：

1. **ID 唯一性保证**：通过 `unordered_set` + mutex + 冲突重试实现
2. **状态机验证**：`TaskStateValidator` 强制执行合法转换规则
3. **Context 映射**：`context_to_tasks_` 自动维护，支持历史查询
4. **线程安全**：所有共享数据都有 mutex 或 atomic 保护
5. **回调机制**：观察者模式实现状态变更通知

### 8.2 学习检查清单

完成本模块学习后，您应该能够：

- [ ] 解释如何保证任务 ID 的唯一性
- [ ] 说出哪些状态转换是合法的
- [ ] 理解 Context-Task 映射如何维护
- [ ] 编写正确使用 `createTask()` 和 `updateTaskState()` 的代码
- [ ] 识别绕过状态验证的错误用法

### 8.3 下一步学习建议

**推荐继续学习**：

- `A2AMetrics`：了解如何监控任务管理的性能
- `A2AAdapter`：查看 TaskManagerWrapper 如何集成到完整流程
- `ResponseAdapter`：理解任务如何转换为响应

**实践建议**：

- 练习1：实现自定义的状态变更回调记录日志
- 练习2：扩展支持 Redis TaskStore
- 练习3：为 `getActiveTaskCount()` 添加缓存优化
