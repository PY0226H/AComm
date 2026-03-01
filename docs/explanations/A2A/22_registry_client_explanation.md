# registry_client.hpp 模块详解

> **模块位置**: Examples & Extensions Layer (示例与扩展层)  
> **头文件路径**: `a2a/include/a2a/examples/registry_client.hpp` (206行)  
> **实现方式**: Header-only

---

## 第一部分：模块概述

### 1.1 模块定位和作用

`registry_client` 模块是**注册中心的客户端实现**，与AgentRegistry配套使用，提供自动注册、心跳、查询和负载均衡功能。

**核心职责:**

- Agent注册和注销
- 自动心跳（后台线程）
- 按标签查询Agent
- 轮询负载均衡

**解决的问题:**

- 简化Agent注册流程
- 自动心跳管理
- 负载均衡选择

**架构位置:**

```
┌─────────────────────────────────────────┐
│  应用程序                                │
│      ↓                                  │
│  RegistryClient ← 你在这里               │
│  ├─ register_agent() (自动启动心跳)      │
│  ├─ find_agents_by_tag()                │
│  ├─ select_agent_by_tag() (负载均衡)     │
│  └─ 心跳线程(后台自动发送)                │
│      ↓                                  │
│  HTTP POST/GET                          │
│      ↓                                  │
│  AgentRegistry服务                      │
└─────────────────────────────────────────┘
```

**重要性级别:** ⭐⭐⭐⭐ (重要)  
使用注册中心的必要组件。

---

### 1.2 前置知识要求

**必须掌握:**

- C++ std::thread后台线程
- std::atomic原子操作
- libcurl HTTP客户端
- nlohmann/json

**推荐了解:**

- RAII资源管理
- 负载均衡算法

---

## 第二部分：核心概念和术语

### 2.1 自动心跳机制

```
注册Agent
    ↓
启动心跳线程（后台）
    ↓
每10秒发送一次心跳
    ↓
注销Agent → 停止心跳线程
```

---

### 2.2 轮询负载均衡（Round-Robin）

```
请求1 → Agent-A
请求2 → Agent-B
请求3 → Agent-C
请求4 → Agent-A (循环)
```

**实现:** 使用static计数器记录每个tag的当前索引

---

## 第三部分：RegistryClient类详解

### 3.1 类定义

```cpp
class RegistryClient {
public:
    explicit RegistryClient(const std::string& registry_url = "http://localhost:8500");
    ~RegistryClient();

    // 注册和注销
    bool register_agent(const AgentRegistration& registration);
    bool deregister_agent(const std::string& agent_id);

    // 查询
    std::vector<AgentRegistration> find_agents_by_tag(const std::string& tag);
    std::vector<AgentRegistration> get_all_agents();

    // 负载均衡
    std::string select_agent_by_tag(const std::string& tag);

private:
    json post(const std::string& path, const std::string& body);
    json get(const std::string& path);
    void start_heartbeat();
    void stop_heartbeat();

    std::string registry_url_;
    AgentRegistration current_registration_;
    std::atomic<bool> heartbeat_running_;
    std::thread heartbeat_thread_;
};
```

---

### 3.2 构造和析构

```cpp
explicit RegistryClient(const std::string& registry_url = "http://localhost:8500")
    : registry_url_(registry_url)
    , heartbeat_running_(false) {}

~RegistryClient() {
    stop_heartbeat();  // RAII: 自动停止心跳
}
```

**RAII原则:** 析构时自动停止心跳线程

---

### 3.3 register_agent() - 注册Agent

```cpp
bool register_agent(const AgentRegistration& registration) {
    // 1. 序列化注册信息
    json request = registration.to_json();

    // 2. 发送POST请求
    auto response = post("/v1/agent/register", request.dump());

    // 3. 检查响应
    if (response.contains("success") && response["success"].get<bool>()) {
        // 4. 保存注册信息
        current_registration_ = registration;

        // 5. 启动心跳线程
        start_heartbeat();

        return true;
    }

    return false;
}
```

**关键点:** 注册成功后自动启动心跳

---

### 3.4 start_heartbeat() - 启动心跳线程

```cpp
void start_heartbeat() {
    if (heartbeat_running_) {
        return;  // 避免重复启动
    }

    heartbeat_running_ = true;

    heartbeat_thread_ = std::thread([this]() {
        while (heartbeat_running_) {
            try {
                json request = {{"id", current_registration_.id}};
                post("/v1/agent/heartbeat", request.dump());
            } catch (const std::exception& e) {
                // 忽略心跳错误（不影响主线程）
            }

            std::this_thread::sleep_for(std::chrono::seconds(10));
        }
    });
}
```

**设计:**

- Lambda捕获`this`指针
- 每10秒发送一次心跳
- 异常不影响主线程

---

### 3.5 stop_heartbeat() - 停止心跳线程

```cpp
void stop_heartbeat() {
    if (!heartbeat_running_) {
        return;
    }

    heartbeat_running_ = false;  // 设置标志

    if (heartbeat_thread_.joinable()) {
        heartbeat_thread_.join();  // 等待线程结束
    }
}
```

**流程:**

```
设置退出标志 → 等待线程join → 清理资源
```

---

### 3.6 select_agent_by_tag() - 负载均衡选择

```cpp
std::string select_agent_by_tag(const std::string& tag) {
    // 1. 查询所有符合条件的Agent
    auto agents = find_agents_by_tag(tag);

    if (agents.empty()) {
        throw std::runtime_error("No agent found with tag: " + tag);
    }

    // 2. 轮询选择
    static std::map<std::string, size_t> round_robin_index;
    size_t& index = round_robin_index[tag];

    std::string address = agents[index % agents.size()].address;
    index++;  // 下次选择下一个

    return address;
}
```

**轮询逻辑:**

```
index = 0: agents[0 % 3] = agents[0]
index = 1: agents[1 % 3] = agents[1]
index = 2: agents[2 % 3] = agents[2]
index = 3: agents[3 % 3] = agents[0] (循环)
```

---

### 3.7 HTTP请求实现

**POST请求:**

```cpp
json post(const std::string& path, const std::string& body) {
    CURL* curl = curl_easy_init();
    if (!curl) {
        throw std::runtime_error("Failed to initialize CURL");
    }

    std::string url = registry_url_ + path;
    std::string response_body;

    // 设置选项
    curl_easy_setopt(curl, CURLOPT_URL, url.c_str());
    curl_easy_setopt(curl, CURLOPT_POST, 1L);
    curl_easy_setopt(curl, CURLOPT_POSTFIELDS, body.c_str());

    // 设置Header
    struct curl_slist* headers = nullptr;
    headers = curl_slist_append(headers, "Content-Type: application/json");
    curl_easy_setopt(curl, CURLOPT_HTTPHEADER, headers);

    // 设置回调
    curl_easy_setopt(curl, CURLOPT_WRITEFUNCTION, WriteCallback);
    curl_easy_setopt(curl, CURLOPT_WRITEDATA, &response_body);
    curl_easy_setopt(curl, CURLOPT_TIMEOUT, 5L);

    // 执行请求
    CURLcode res = curl_easy_perform(curl);

    // 清理资源
    curl_slist_free_all(headers);
    curl_easy_cleanup(curl);

    if (res != CURLE_OK) {
        throw std::runtime_error("CURL error: " + std::string(curl_easy_strerror(res)));
    }

    return json::parse(response_body);
}
```

---

## 第四部分：使用示例

### 4.1 基本使用

```cpp
#include <a2a/examples/registry_client.hpp>

// 创建客户端
RegistryClient client("http://registry.example.com:8500");

// 注册Agent
AgentRegistration reg;
reg.id = "agent-001";
reg.name = "Math Agent";
reg.address = "http://localhost:8001";
reg.tags = {"math", "calculator"};

if (client.register_agent(reg)) {
    std::cout << "Agent registered, heartbeat started" << std::endl;
}

// 查询Agent
auto math_agents = client.find_agents_by_tag("math");
for (const auto& agent : math_agents) {
    std::cout << "Found: " << agent.name << std::endl;
}

// 负载均衡选择
std::string selected = client.select_agent_by_tag("math");
std::cout << "Selected: " << selected << std::endl;
```

---

### 4.2 RAII自动管理

```cpp
{
    RegistryClient client;

    AgentRegistration reg;
    reg.id = "agent-001";
    client.register_agent(reg);  // 启动心跳

    // 做一些工作...

}  // 析构函数自动注销和停止心跳
```

---

### 4.3 完整Agent应用

```cpp
class MyAgent {
private:
    RegistryClient registry_client_;
    std::string agent_id_;

public:
    MyAgent(const std::string& registry_url, const std::string& id)
        : registry_client_(registry_url)
        , agent_id_(id) {

        // 启动时注册
        AgentRegistration reg;
        reg.id = agent_id_;
        reg.name = "MyAgent";
        reg.address = "http://localhost:8080";
        reg.tags = {"general"};

        if (!registry_client_.register_agent(reg)) {
            throw std::runtime_error("Failed to register agent");
        }
    }

    ~MyAgent() {
        // 停止时注销（也可以不显式调用，析构函数会自动处理）
        registry_client_.deregister_agent(agent_id_);
    }

    void process_request(const std::string& request) {
        // 处理业务逻辑
        // 心跳在后台自动发送
    }
};
```

---

### 4.4 负载均衡调用

```cpp
// 客户端使用负载均衡选择Agent
RegistryClient client;

for (int i = 0; i < 10; ++i) {
    try {
        std::string agent_address = client.select_agent_by_tag("math");

        // 调用选中的Agent
        auto result = call_agent(agent_address, "2+2");

        std::cout << "Request " << i << " → " << agent_address
                  << " → " << result << std::endl;
    } catch (const std::exception& e) {
        std::cerr << "Error: " << e.what() << std::endl;
    }
}
```

**输出示例:**

```
Request 0 → http://agent1:8001 → 4
Request 1 → http://agent2:8002 → 4
Request 2 → http://agent3:8003 → 4
Request 3 → http://agent1:8001 → 4  (轮询回到第一个)
```

---

## 第五部分：线程安全分析

### 5.1 std::atomic的使用

```cpp
std::atomic<bool> heartbeat_running_;
```

**为什么用atomic？**

- 主线程设置：`heartbeat_running_ = false`
- 心跳线程读取：`while (heartbeat_running_)`
- 避免数据竞争

---

### 5.2 static变量的线程安全

```cpp
static std::map<std::string, size_t> round_robin_index;
```

**问题:** static变量多线程访问不安全

**改进方案:**

```cpp
// 加锁保护
static std::mutex index_mutex;
static std::map<std::string, size_t> round_robin_index;

std::lock_guard<std::mutex> lock(index_mutex);
size_t& index = round_robin_index[tag];
```

---

## 第六部分：常见问题

### 6.1 常见错误

#### 错误1: 忘记注销

```cpp
// ❌ 错误：进程退出但未注销
RegistryClient client;
client.register_agent(reg);
// 进程crash，Registry中仍有记录

// ✓ 正确：RAII自动处理
{
    RegistryClient client;
    client.register_agent(reg);
}  // 析构自动注销
```

---

## 第七部分：测试

### 7.1 单元测试

```cpp
TEST(RegistryClientTest, RegisterAndHeartbeat) {
    // 需要Mock HTTP服务器
    MockRegistryServer server;
    server.start(8500);

    RegistryClient client("http://localhost:8500");

    AgentRegistration reg;
    reg.id = "test-agent";
    reg.tags = {"test"};

    EXPECT_TRUE(client.register_agent(reg));

    // 等待心跳
    std::this_thread::sleep_for(std::chrono::seconds(11));

    EXPECT_GE(server.heartbeat_count("test-agent"), 1);
}
```

---

## 第八部分：面试八股文

**Q1: 为什么使用std::atomic<bool>？**

A:

- 多线程访问共享变量
- 避免数据竞争
- 保证原子性

---

**Q2: 轮询负载均衡的优缺点？**

A:

- **优点**: 简单、均匀分配
- **缺点**: 不考虑负载、不考虑性能

---

## 第九部分：参考资料

### 9.1 相关代码

- **头文件:** `a2a/include/a2a/examples/registry_client.hpp`

### 9.2 进一步阅读

- std::thread线程管理
- 负载均衡算法
- RAII模式

---

**文档版本:** v1.0  
**最后更新:** 2026-02-06  
**作者:** AI Assistant  
**适用A2A版本:** v0.3.0
