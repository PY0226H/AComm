# redis_task_store.hpp + .cpp 模块详解

> **模块位置**: Examples & Extensions Layer (示例与扩展层)  
> **头文件路径**: `a2a/include/a2a/examples/redis_task_store.hpp` (83行)  
> **实现文件路径**: `a2a/src/examples/redis_task_store.cpp` (243行)

---

## 第一部分：模块概述

### 1.1 模块定位和作用

`redis_task_store` 模块是**ITaskStore接口的Redis实现**，提供持久化存储和分布式Agent支持，适用于生产环境部署。

**核心职责:**

- 使用Redis持久化任务数据
- 支持分布式多Agent共享存储
- 自动重连机制
- 历史消息限制（防止无限增长）

**解决的问题:**

- 进程重启数据不丢失
- 多Agent实例共享状态
- 内存存储容量限制

**架构位置:**

```
┌─────────────────────────────────────────┐
│  TaskManager                             │
│      ↓                                  │
│  ITaskStore (接口)                       │
│      ↓                                  │
│  RedisTaskStore ← 你在这里               │
│  ├─ hiredis客户端                        │
│  ├─ 自动重连                             │
│  └─ Key设计                              │
│      ↓                                  │
│  Redis服务器                             │
└─────────────────────────────────────────┘
```

**重要性级别:** ⭐⭐⭐⭐⭐ (核心)  
生产环境的必备组件。

---

### 1.2 前置知识要求

**必须掌握:**

- Redis基本命令（GET, SET, RPUSH, LRANGE等）
- hiredis C库
- 前面讲过的：
  - `task_store` (ITaskStore接口)
  - `agent_task` (AgentTask)

**推荐了解:**

- Redis数据结构（String, List, Hash）
- 连接池
- 重连策略

---

## 第二部分：核心概念和术语

### 2.1 Redis Key设计

**任务存储（String）:**

```
a2a:task:<task_id> → JSON字符串
```

**历史存储（List）:**

```
a2a:history:<context_id> → [msg1_json, msg2_json, ...]
```

**命名规范:**

- 使用冒号`:`分隔层级
- 前缀`a2a:`避免冲突

---

### 2.2 自动重连机制

```
检测连接是否有效
    ↓
如果断开 → 重新连接
    ↓
执行命令
```

---

## 第三部分：类定义详解

### 3.1 完整定义

```cpp
class RedisTaskStore : public ITaskStore {
public:
    explicit RedisTaskStore(const std::string& host = "127.0.0.1", int port = 6379);
    ~RedisTaskStore();

    // 禁用拷贝，允许移动
    RedisTaskStore(const RedisTaskStore&) = delete;
    RedisTaskStore& operator=(const RedisTaskStore&) = delete;
    RedisTaskStore(RedisTaskStore&&) noexcept = default;
    RedisTaskStore& operator=(RedisTaskStore&&) noexcept = default;

    // ITaskStore实现
    std::optional<AgentTask> get_task(const std::string& task_id) override;
    void set_task(const AgentTask& task) override;
    bool task_exists(const std::string& task_id) override;
    bool delete_task(const std::string& task_id) override;
    void update_status(...) override;
    void add_artifact(...) override;
    void add_history_message(...) override;
    std::vector<AgentMessage> get_history(...) override;

private:
    std::string task_key(const std::string& task_id) const;
    std::string history_key(const std::string& context_id) const;
    redisReply* execute_command(const char* format, ...);
    void ensure_connection();

    redisContext* context_;
    std::string host_;
    int port_;
    mutable std::mutex mutex_;
};
```

---

## 第四部分：核心方法详解

### 4.1 构造函数 - 连接Redis

```cpp
RedisTaskStore::RedisTaskStore(const std::string& host, int port)
    : context_(nullptr)
    , host_(host)
    , port_(port) {

    std::cout << "[RedisTaskStore] 连接到 Redis " << host << ":" << port << std::endl;

    context_ = redisConnect(host.c_str(), port);

    if (context_ == nullptr || context_->err) {
        if (context_) {
            std::string error = context_->errstr;
            redisFree(context_);
            throw std::runtime_error("Redis 连接失败: " + error);
        } else {
            throw std::runtime_error("Redis 连接失败: 无法分配 context");
        }
    }

    std::cout << "[RedisTaskStore] 连接成功" << std::endl;
}
```

**错误处理:**

- 检查`context_`是否为空
- 检查`context_->err`标志
- 抛出异常通知上层

---

### 4.2 ensure_connection() - 自动重连

```cpp
void RedisTaskStore::ensure_connection() {
    if (context_ && !context_->err) {
        return;  // 连接正常
    }

    std::cout << "[RedisTaskStore] 重新连接..." << std::endl;

    if (context_) {
        redisFree(context_);
    }

    context_ = redisConnect(host_.c_str(), port_);

    if (context_ == nullptr || context_->err) {
        throw std::runtime_error("Redis 重连失败");
    }
}
```

---

### 4.3 execute_command() - 执行Redis命令

```cpp
redisReply* RedisTaskStore::execute_command(const char* format, ...) {
    std::lock_guard<std::mutex> lock(mutex_);  // 1. 加锁

    ensure_connection();  // 2. 确保连接

    // 3. 执行命令（可变参数）
    va_list args;
    va_start(args, format);
    redisReply* reply = static_cast<redisReply*>(redisvCommand(context_, format, args));
    va_end(args);

    // 4. 错误检查
    if (reply == nullptr) {
        throw std::runtime_error("Redis 命令执行失败");
    }

    if (reply->type == REDIS_REPLY_ERROR) {
        std::string error = reply->str;
        freeReplyObject(reply);
        throw std::runtime_error("Redis 错误: " + error);
    }

    return reply;
}
```

**关键点:**

- 使用可变参数（`va_list`）
- 每次执行前检查连接
- 线程安全（mutex）

---

### 4.4 set_task() - 存储任务

```cpp
void RedisTaskStore::set_task(const AgentTask& task) {
    try {
        // 1. 序列化为JSON
        std::string json_str = task.to_json();

        // 2. 执行 SET 命令
        auto reply = execute_command("SET %s %s",
                                    task_key(task.id()).c_str(),
                                    json_str.c_str());
        freeReplyObject(reply);

        std::cout << "[RedisTaskStore] 保存任务: " << task.id() << std::endl;

    } catch (const std::exception& e) {
        std::cerr << "[RedisTaskStore] set_task 错误: " << e.what() << std::endl;
    }
}
```

**Redis命令:**

```
SET a2a:task:task-123 "{\"id\":\"task-123\",...}"
```

---

### 4.5 get_task() - 获取任务

```cpp
std::optional<AgentTask> RedisTaskStore::get_task(const std::string& task_id) {
    try {
        // 1. 执行 GET 命令
        auto reply = execute_command("GET %s", task_key(task_id).c_str());

        // 2. 检查是否存在
        if (reply->type == REDIS_REPLY_NIL) {
            freeReplyObject(reply);
            return std::nullopt;
        }

        // 3. 提取JSON字符串
        std::string json_str(reply->str, reply->len);
        freeReplyObject(reply);

        // 4. 反序列化
        return AgentTask::from_json(json_str);

    } catch (const std::exception& e) {
        std::cerr << "[RedisTaskStore] get_task 错误: " << e.what() << std::endl;
        return std::nullopt;
    }
}
```

---

### 4.6 add_history_message() - 添加历史消息

```cpp
void RedisTaskStore::add_history_message(const std::string& task_id,
                                        const AgentMessage& message) {
    try {
        std::string json_str = message.to_json();

        // 1. 使用 RPUSH 追加到List末尾
        auto reply = execute_command("RPUSH %s %s",
                                    history_key(task_id).c_str(),
                                    json_str.c_str());
        freeReplyObject(reply);

        std::cout << "[RedisTaskStore] 添加历史消息到: " << task_id
                  << " (角色: " << (message.role() == MessageRole::User ? "User" : "Agent") << ")"
                  << std::endl;

        // 2. 限制历史长度（保留最近 1000 条）
        reply = execute_command("LTRIM %s -1000 -1", history_key(task_id).c_str());
        freeReplyObject(reply);

    } catch (const std::exception& e) {
        std::cerr << "[RedisTaskStore] add_history_message 错误: " << e.what() << std::endl;
    }
}
```

**Redis命令:**

```
RPUSH a2a:history:task-123 "{\"role\":\"user\",...}"
LTRIM a2a:history:task-123 -1000 -1
```

**LTRIM说明:**

- `-1000 -1`: 保留最后1000个元素
- 防止历史无限增长

---

### 4.7 get_history() - 获取历史

```cpp
std::vector<AgentMessage> RedisTaskStore::get_history(const std::string& context_id,
                                                      int max_length) {
    std::vector<AgentMessage> history;

    try {
        redisReply* reply;

        if (max_length <= 0) {
            // 获取所有历史
            reply = execute_command("LRANGE %s 0 -1", history_key(context_id).c_str());
        } else {
            // 获取最近 N 条
            reply = execute_command("LRANGE %s -%d -1",
                                  history_key(context_id).c_str(),
                                  max_length);
        }

        if (reply->type == REDIS_REPLY_ARRAY) {
            std::cout << "[RedisTaskStore] 获取历史: " << context_id
                      << " (数量: " << reply->elements << ")" << std::endl;

            for (size_t i = 0; i < reply->elements; ++i) {
                if (reply->element[i]->type == REDIS_REPLY_STRING) {
                    std::string json_str(reply->element[i]->str, reply->element[i]->len);
                    try {
                        auto message = AgentMessage::from_json(json_str);
                        history.push_back(message);
                    } catch (const std::exception& e) {
                        std::cerr << "[RedisTaskStore] 反序列化消息失败: " << e.what() << std::endl;
                    }
                }
            }
        }

        freeReplyObject(reply);

    } catch (const std::exception& e) {
        std::cerr << "[RedisTaskStore] get_history 错误: " << e.what() << std::endl;
    }

    return history;
}
```

**LRANGE说明:**

```
LRANGE key 0 -1      # 全部
LRANGE key -10 -1    # 最后10个
```

---

## 第五部分：使用示例

### 5.1 基本使用

```cpp
#include <a2a/examples/redis_task_store.hpp>

// 创建RedisTaskStore
auto store = std::make_shared<RedisTaskStore>("localhost", 6379);

// 创建TaskManager
TaskManager manager(store);

// 正常使用
auto task = manager.create_task();
manager.update_status(task.id(), TaskState::InProgress);
```

---

### 5.2 分布式部署

```cpp
// Agent 1 (机器A)
auto store1 = std::make_shared<RedisTaskStore>("redis.example.com", 6379);
TaskManager manager1(store1);
auto task = manager1.create_task();  // 创建任务

// Agent 2 (机器B)
auto store2 = std::make_shared<RedisTaskStore>("redis.example.com", 6379);
TaskManager manager2(store2);
auto task2 = manager2.get_task(task.id());  // 获取同一个任务！
```

---

### 5.3 Redis集群配置

```cpp
// 使用Redis Sentinel
auto store = std::make_shared<RedisTaskStore>("sentinel-host", 26379);

// 或使用Redis Cluster（需要额外实现）
```

---

## 第六部分：Redis数据示例

### 6.1 任务数据

```bash
redis-cli> GET a2a:task:task-123
"{\"id\":\"task-123\",\"context_id\":\"ctx-1\",\"status\":{\"state\":\"running\",...},\"artifacts\":[...],\"history\":[...]}"
```

---

### 6.2 历史数据

```bash
redis-cli> LRANGE a2a:history:task-123 0 -1
1) "{\"role\":\"user\",\"parts\":[{\"kind\":\"text\",\"text\":\"Hello\"}]}"
2) "{\"role\":\"assistant\",\"parts\":[{\"kind\":\"text\",\"text\":\"Hi\"}]}"
```

---

## 第七部分：优缺点分析

### 7.1 优点

✅ **持久化:** 数据不丢失  
✅ **分布式:** 多Agent共享  
✅ **高性能:** Redis内存存储  
✅ **自动重连:** 网络闪断恢复

---

### 7.2 缺点

❌ **依赖Redis:** 需要额外维护  
❌ **序列化开销:** JSON序列化/反序列化  
❌ **网络延迟:** 比内存慢

---

## 第八部分：性能优化

### 8.1 使用Pipeline

```cpp
// 批量操作
redisReply* reply;
redisAppendCommand(context_, "SET key1 value1");
redisAppendCommand(context_, "SET key2 value2");
redisGetReply(context_, (void**)&reply);
freeReplyObject(reply);
redisGetReply(context_, (void**)&reply);
freeReplyObject(reply);
```

---

## 第九部分：测试

### 9.1 单元测试

```cpp
TEST(RedisTaskStoreTest, BasicCRUD) {
    // 需要启动Redis
    RedisTaskStore store("localhost", 6379);

    AgentTask task("task-1", "ctx-1");
    store.set_task(task);

    auto retrieved = store.get_task("task-1");
    ASSERT_TRUE(retrieved.has_value());
    EXPECT_EQ(retrieved->id(), "task-1");
}
```

---

## 第十部分：面试八股文

**Q1: 为什么用String存储任务，用List存储历史？**

A:

- **String**: 任务是完整对象，需要整体读写
- **List**: 历史是追加式，RPUSH高效

---

**Q2: 如何防止历史消息无限增长？**

A: 使用`LTRIM`命令限制List长度（如1000条）

---

## 第十一部分：参考资料

### 11.1 相关代码

- **头文件:** `a2a/include/a2a/examples/redis_task_store.hpp`
- **实现文件:** `a2a/src/examples/redis_task_store.cpp`

### 11.2 进一步阅读

- Redis数据结构
- hiredis文档
- 连接池设计

---

**文档版本:** v1.0  
**最后更新:** 2026-02-06  
**作者:** AI Assistant  
**适用A2A版本:** v0.3.0
