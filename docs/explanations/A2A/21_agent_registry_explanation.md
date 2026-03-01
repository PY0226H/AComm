# agent_registry.hpp 模块详解

> **模块位置**: Examples & Extensions Layer (示例与扩展层)  
> **头文件路径**: `a2a/include/a2a/examples/agent_registry.hpp` (178行)  
> **实现方式**: Header-only

---

## 第一部分：模块概述

### 1.1 模块定位和作用

`agent_registry` 模块实现了**Agent注册中心**，提供服务发现、健康检查和标签查询功能，是分布式Agent系统的核心组件。

**核心职责:**

- Agent注册和注销
- 心跳机制（健康检查）
- 标签查询（倒排索引）
- 超时Agent自动清理

**解决的问题:**

- Agent服务发现
- 负载均衡前置
- 故障检测

**架构位置:**

```
┌─────────────────────────────────────────┐
│  客户端                                  │
│      ↓                                  │
│  AgentRegistry ← 你在这里                │
│  ├─ register_agent() (注册)             │
│  ├─ heartbeat() (心跳)                  │
│  ├─ find_agents_by_tag() (查询)         │
│  └─ check_health() (清理)               │
│      ↓                                  │
│  Agent实例1, 2, 3...                    │
└─────────────────────────────────────────┘
```

**重要性级别:** ⭐⭐⭐⭐ (重要)  
分布式部署的必要组件。

---

### 1.2 前置知识要求

**必须掌握:**

- C++ STL容器（map, set）
- std::mutex线程安全
- std::chrono时间处理

**推荐了解:**

- 服务注册与发现模式
- 倒排索引
- 心跳机制

---

## 第二部分：核心概念和术语

### 2.1 AgentRegistration结构

```cpp
struct AgentRegistration {
    std::string id;              // Agent唯一ID
    std::string name;            // Agent名称
    std::string address;         // 地址 (http://host:port)
    std::vector<std::string> tags;  // 标签 (如"math", "translation")
    std::chrono::system_clock::time_point last_heartbeat;  // 最后心跳时间
    json agent_card;             // Agent Card (A2A协议标准)
};
```

---

### 2.2 倒排索引（Inverted Index）

**问题:** 如何快速查找"具有某个标签的所有Agent"？

**传统方法（O(n)）:**

```cpp
// 遍历所有Agent
for (agent : all_agents) {
    if (agent.tags.contains(tag)) {
        result.add(agent);
    }
}
```

**倒排索引（O(1)）:**

```cpp
tags_index_ = {
    "math": {"agent-1", "agent-2"},
    "translation": {"agent-2", "agent-3"}
}

// 直接查询
agent_ids = tags_index_["math"];  // {"agent-1", "agent-2"}
```

---

### 2.3 心跳机制

```
Agent定期发送心跳
    ↓
注册中心更新last_heartbeat
    ↓
定期检查超时Agent
    ↓
自动注销超时Agent
```

---

## 第三部分：AgentRegistry类详解

### 3.1 数据结构

```cpp
class AgentRegistry {
private:
    std::mutex mutex_;  // 线程安全
    std::map<std::string, AgentRegistration> agents_;  // agent_id → registration
    std::map<std::string, std::set<std::string>> tags_index_;  // tag → agent_ids
    int heartbeat_timeout_;  // 心跳超时（秒）
    int cleanup_interval_;   // 清理间隔（秒）
};
```

---

### 3.2 构造函数

```cpp
explicit AgentRegistry(int heartbeat_timeout_sec = 30, int cleanup_interval_sec = 60)
    : heartbeat_timeout_(heartbeat_timeout_sec)
    , cleanup_interval_(cleanup_interval_sec) {}
```

**参数:**

- `heartbeat_timeout_sec`: 心跳超时时间（默认30秒）
- `cleanup_interval_sec`: 清理间隔（默认60秒）

---

### 3.3 register_agent() - 注册Agent

```cpp
bool register_agent(const AgentRegistration& registration) {
    std::lock_guard<std::mutex> lock(mutex_);

    // 1. 存储Agent
    auto& reg = agents_[registration.id];
    reg = registration;
    reg.last_heartbeat = std::chrono::system_clock::now();

    // 2. 建立倒排索引
    for (const auto& tag : registration.tags) {
        tags_index_[tag].insert(registration.id);
    }

    return true;
}
```

**流程:**

```
存储Agent信息 → 更新最后心跳时间 → 建立标签索引
```

---

### 3.4 deregister_agent() - 注销Agent

```cpp
bool deregister_agent(const std::string& agent_id) {
    std::lock_guard<std::mutex> lock(mutex_);

    auto it = agents_.find(agent_id);
    if (it == agents_.end()) {
        return false;
    }

    // 从标签索引中移除
    for (const auto& tag : it->second.tags) {
        tags_index_[tag].erase(agent_id);
    }

    agents_.erase(it);
    return true;
}
```

**关键:** 同时清理agents*和tags_index*

---

### 3.5 heartbeat() - 心跳

```cpp
bool heartbeat(const std::string& agent_id) {
    std::lock_guard<std::mutex> lock(mutex_);

    auto it = agents_.find(agent_id);
    if (it == agents_.end()) {
        return false;
    }

    it->second.last_heartbeat = std::chrono::system_clock::now();
    return true;
}
```

**作用:** 更新Agent的最后心跳时间

---

### 3.6 find_agents_by_tag() - 按标签查询

```cpp
std::vector<AgentRegistration> find_agents_by_tag(const std::string& tag) {
    std::lock_guard<std::mutex> lock(mutex_);

    std::vector<AgentRegistration> result;

    // 1. 从倒排索引获取agent_ids
    auto tag_it = tags_index_.find(tag);
    if (tag_it == tags_index_.end()) {
        return result;
    }

    // 2. 根据agent_id获取详细信息
    for (const auto& agent_id : tag_it->second) {
        auto agent_it = agents_.find(agent_id);
        if (agent_it != agents_.end()) {
            result.push_back(agent_it->second);
        }
    }

    return result;
}
```

**时间复杂度:** O(k)，k为符合条件的Agent数量

---

### 3.7 check_health() - 健康检查

```cpp
void check_health() {
    std::lock_guard<std::mutex> lock(mutex_);

    auto now = std::chrono::system_clock::now();
    std::vector<std::string> to_remove;

    // 1. 找出超时的Agent
    for (const auto& pair : agents_) {
        auto elapsed = std::chrono::duration_cast<std::chrono::seconds>(
            now - pair.second.last_heartbeat).count();

        if (elapsed > heartbeat_timeout_) {
            to_remove.push_back(pair.first);
        }
    }

    // 2. 移除超时Agent
    for (const auto& agent_id : to_remove) {
        auto it = agents_.find(agent_id);
        if (it != agents_.end()) {
            // 清理标签索引
            for (const auto& tag : it->second.tags) {
                tags_index_[tag].erase(agent_id);
            }
            agents_.erase(it);
        }
    }
}
```

**建议:** 定期调用（如每60秒）

---

## 第四部分：使用示例

### 4.1 基本使用

```cpp
#include <a2a/examples/agent_registry.hpp>

// 创建注册中心（30秒心跳超时）
AgentRegistry registry(30, 60);

// 注册Agent
AgentRegistration reg;
reg.id = "agent-001";
reg.name = "Math Agent";
reg.address = "http://localhost:8001";
reg.tags = {"math", "calculator"};
registry.register_agent(reg);

// 心跳
registry.heartbeat("agent-001");

// 按标签查询
auto math_agents = registry.find_agents_by_tag("math");
for (const auto& agent : math_agents) {
    std::cout << "Found: " << agent.name << " at " << agent.address << std::endl;
}

// 健康检查
registry.check_health();  // 移除超时Agent
```

---

### 4.2 Agent端自动注册和心跳

```cpp
class MyAgent {
private:
    std::string agent_id_;
    AgentRegistry& registry_;
    std::thread heartbeat_thread_;
    bool running_;

public:
    MyAgent(const std::string& id, AgentRegistry& registry)
        : agent_id_(id), registry_(registry), running_(true) {

        // 注册
        AgentRegistration reg;
        reg.id = agent_id_;
        reg.name = "My Agent";
        reg.address = "http://localhost:8080";
        reg.tags = {"general"};
        registry_.register_agent(reg);

        // 启动心跳线程
        heartbeat_thread_ = std::thread([this]() {
            while (running_) {
                registry_.heartbeat(agent_id_);
                std::this_thread::sleep_for(std::chrono::seconds(10));
            }
        });
    }

    ~MyAgent() {
        running_ = false;
        if (heartbeat_thread_.joinable()) {
            heartbeat_thread_.join();
        }
        registry_.deregister_agent(agent_id_);
    }
};
```

---

### 4.3 定期健康检查

```cpp
// 在主线程或单独线程中定期调用
std::thread health_check_thread([&registry]() {
    while (true) {
        std::this_thread::sleep_for(std::chrono::seconds(60));
        registry.check_health();
        std::cout << "Health check completed. Active agents: "
                  << registry.get_all_agents().size() << std::endl;
    }
});
```

---

### 4.4 负载均衡选择

```cpp
// 轮询选择
class RoundRobinSelector {
private:
    AgentRegistry& registry_;
    size_t current_index_ = 0;

public:
    std::optional<AgentRegistration> select(const std::string& tag) {
        auto agents = registry_.find_agents_by_tag(tag);
        if (agents.empty()) {
            return std::nullopt;
        }

        size_t index = current_index_++ % agents.size();
        return agents[index];
    }
};
```

---

## 第五部分：设计模式

### 5.1 倒排索引模式

**优点:**

- 快速查询
- 节省内存

**缺点:**

- 更新需要维护索引
- 内存占用（标签很多时）

---

## 第六部分：测试

### 6.1 单元测试

```cpp
TEST(AgentRegistryTest, RegisterAndFind) {
    AgentRegistry registry;

    AgentRegistration reg;
    reg.id = "agent-1";
    reg.tags = {"math"};

    registry.register_agent(reg);

    auto agents = registry.find_agents_by_tag("math");
    EXPECT_EQ(agents.size(), 1);
    EXPECT_EQ(agents[0].id, "agent-1");
}

TEST(AgentRegistryTest, HealthCheck) {
    AgentRegistry registry(1);  // 1秒超时

    AgentRegistration reg;
    reg.id = "agent-1";
    registry.register_agent(reg);

    std::this_thread::sleep_for(std::chrono::seconds(2));
    registry.check_health();

    EXPECT_TRUE(registry.get_all_agents().empty());
}
```

---

## 第七部分：面试八股文

**Q1: 什么是倒排索引？为什么使用它？**

A:

- **倒排索引**: tag → agent_ids的映射
- **优势**: O(1)查询复杂度
- **用途**: 快速按标签查找Agent

---

## 第八部分：参考资料

### 8.1 相关代码

- **头文件:** `a2a/include/a2a/examples/agent_registry.hpp`

### 8.2 进一步阅读

- 服务注册与发现
- 倒排索引
- 心跳机制

---

**文档版本:** v1.0  
**最后更新:** 2026-02-06  
**作者:** AI Assistant  
**适用A2A版本:** v0.3.0
