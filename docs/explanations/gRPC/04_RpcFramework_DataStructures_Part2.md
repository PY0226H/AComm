# RpcFramework 框架数据结构详解 Part 2: ServiceEndpoint与MessageQueue

> 本文档详细讲解ServiceEndpoint和MessageQueue<T>的实现

---

## 📦 ServiceEndpoint 结构体

### 2.1 职责和定位

**职责**：描述一个服务实例的完整信息

**为什么需要ServiceEndpoint？**

- **服务发现**：注册中心存储的基本单元
- **负载均衡**：选择目标实例的依据
- **健康检查**：标记实例是否可用
- **元数据扩展**：携带版本、权重等信息

**ServiceEndpoint vs 简单地址**：

| 方案            | 信息量                  | 功能                       |
| --------------- | ----------------------- | -------------------------- |
| 简单地址        | `host:port`             | 只能连接                   |
| ServiceEndpoint | host+port+健康+metadata | 服务发现+负载均衡+灰度发布 |

---

### 2.2 字段详解

**结构体定义** ([rpc_framework.h:50-58](file:///Users/panyihang/Downloads/Projects/-agent-communication/include/agent_rpc/rpc_framework.h#L50-L58)):

```cpp
50: struct ServiceEndpoint {
51:     std::string host;
52:     int port;
53:     std::string service_name;
54:     std::string version;
55:     std::map<std::string, std::string> metadata;
56:     bool is_healthy = true;
57:     std::chrono::steady_clock::time_point last_heartbeat;
58: };
```

---

#### 字段1-2: host, port

**声明** ([rpc_framework.h:51-52](file:///Users/panyihang/Downloads/Projects/-agent-communication/include/agent_rpc/rpc_framework.h#L51-L52)):

```cpp
std::string host;
int port;
```

**用途**：服务实例的网络地址

**host的格式**：

- IP地址：`192.168.1.100`
- 域名：`api.example.com`
- 主机名：`server01`

**组合使用**：

```cpp
ServiceEndpoint endpoint;
endpoint.host = "192.168.1.100";
endpoint.port = 8080;

// 构造连接地址
std::string address = endpoint.host + ":" + std::to_string(endpoint.port);
// "192.168.1.100:8080"
```

---

#### 字段3: service_name

**声明** ([rpc_framework.h:53](file:///Users/panyihang/Downloads/Projects/-agent-communication/include/agent_rpc/rpc_framework.h#L53)):

```cpp
std::string service_name;
```

**用途**：服务的名称标识

**命名建议**：

```cpp
// ✅ 好的命名
"UserService"
"OrderService"
"payment-service"

// ❌ 不好的命名
"service1"  // 不清晰
"192.168.1.100:8080"  // 不应该包含地址
```

**服务发现作用**：

```cpp
// 查询所有"UserService"的实例
auto endpoints = registry->listEndpoints("UserService");
// 返回：[
//   {host: "192.168.1.100", port: 8080, service_name: "UserService"},
//   {host: "192.168.1.101", port: 8080, service_name: "UserService"},
// ]
```

---

#### 字段4: version

**声明** ([rpc_framework.h:54](file:///Users/panyihang/Downloads/Projects/-agent-communication/include/agent_rpc/rpc_framework.h#L54)):

```cpp
std::string version;
```

**用途**：服务的版本号

**版本号格式**：

- 语义化版本：`"1.2.3"`
- Git提交：`"v2.0.0-rc1"`
- 自定义：`"2024-02-09"`

**使用场景**：

##### 1. 灰度发布（金丝雀部署）

```cpp
// 90%流量到旧版本
auto endpoints_v1 = getEndpoints("UserService", "1.0.0");

// 10%流量到新版本
auto endpoints_v2 = getEndpoints("UserService", "2.0.0");

if (rand() % 100 < 10) {
    return selectFrom(endpoints_v2);
} else {
    return selectFrom(endpoints_v1);
}
```

##### 2. 版本兼容性检查

```cpp
bool isCompatible(const ServiceEndpoint& ep) {
    // 客户端要求 >= 2.0
    return ep.version >= "2.0.0";
}
```

---

#### 字段5: metadata

**声明** ([rpc_framework.h:55](file:///Users/panyihang/Downloads/Projects/-agent-communication/include/agent_rpc/rpc_framework.h#L55)):

```cpp
std::map<std::string, std::string> metadata;
```

**用途**：存储额外的元数据（键值对）

**常见元数据**：

| 键         | 值示例         | 用途         |
| ---------- | -------------- | ------------ |
| weight     | "100"          | 负载均衡权重 |
| zone       | "us-west-1a"   | 可用区       |
| region     | "us-west"      | 地理区域     |
| datacenter | "dc1"          | 数据中心     |
| env        | "prod"         | 环境标识     |
| owner      | "team-backend" | 负责团队     |

**使用示例**：

```cpp
ServiceEndpoint endpoint;
endpoint.metadata["weight"] = "200";  // 双倍权重
endpoint.metadata["zone"] = "us-west-1a";
endpoint.metadata["feature_flags"] = "new_algorithm=true";

// 负载均衡时使用
int weight = std::stoi(endpoint.metadata["weight"]);

// 同可用区优先
if (endpoint.metadata["zone"] == myZone) {
    priority = HIGH;
}
```

**元数据扩展的好处**：

- ✅ 灵活性：无需修改结构体
- ✅ 向后兼容：新字段不影响旧代码
- ✅ 自定义：业务特定信息

---

#### 字段6: is_healthy

**声明** ([rpc_framework.h:56](file:///Users/panyihang/Downloads/Projects/-agent-communication/include/agent_rpc/rpc_framework.h#L56)):

```cpp
bool is_healthy = true;
```

**用途**：标记实例是否健康

**健康检查机制**：

```cpp
// 定期检查
void healthCheck(ServiceEndpoint& ep) {
    try {
        auto response = stub->HealthCheck();
        if (response.status == "OK") {
            ep.is_healthy = true;
        } else {
            ep.is_healthy = false;
        }
    } catch (...) {
        ep.is_healthy = false;
    }
}
```

**负载均衡使用**：

```cpp
ServiceEndpoint selectEndpoint(const std::vector<ServiceEndpoint>& endpoints) {
    // 过滤不健康的实例
    std::vector<ServiceEndpoint> healthy;
    for (const auto& ep : endpoints) {
        if (ep.is_healthy) {
            healthy.push_back(ep);
        }
    }

    // 从健康实例中选择
    return roundRobin(healthy);
}
```

**默认值**：`true`（乐观假设新实例健康）

---

#### 字段7: last_heartbeat

**声明** ([rpc_framework.h:57](file:///Users/panyihang/Downloads/Projects/-agent-communication/include/agent_rpc/rpc_framework.h#L57)):

```cpp
std::chrono::steady_clock::time_point last_heartbeat;
```

**用途**：记录最后一次心跳的时间

**心跳超时检测**：

```cpp
void checkHeartbeatTimeout(ServiceEndpoint& ep) {
    auto now = std::chrono::steady_clock::now();
    auto elapsed = std::chrono::duration_cast<std::chrono::seconds>(
        now - ep.last_heartbeat).count();

    if (elapsed > 60) {  // 60秒未心跳
        ep.is_healthy = false;
        LOG_WARN("Endpoint " + ep.host + " heartbeat timeout");
    }
}
```

**更新心跳**：

```cpp
void onHeartbeat(ServiceEndpoint& ep) {
    ep.last_heartbeat = std::chrono::steady_clock::now();
    ep.is_healthy = true;
}
```

**为什么用steady_clock？**

- 单调递增，不受系统时间调整影响
- 适合测量时间间隔

---

### 2.3 使用示例

#### 示例1：注册服务实例

```cpp
#include "agent_rpc/rpc_framework.h"

void registerMyService() {
    ServiceEndpoint endpoint;

    // 基本信息
    endpoint.host = "192.168.1.100";
    endpoint.port = 8080;
    endpoint.service_name = "UserService";
    endpoint.version = "2.1.0";

    // 元数据
    endpoint.metadata["weight"] = "100";
    endpoint.metadata["zone"] = "us-west-1a";
    endpoint.metadata["env"] = "production";

    // 健康状态
    endpoint.is_healthy = true;
    endpoint.last_heartbeat = std::chrono::steady_clock::now();

    // 注册到注册中心
    auto registry = RpcFramework::getInstance().getRegistry();
    registry->registerService(endpoint);
}
```

#### 示例2：服务发现与健康过滤

```cpp
std::vector<ServiceEndpoint> getHealthyEndpoints(const std::string& service_name) {
    auto registry = RpcFramework::getInstance().getRegistry();
    auto all_endpoints = registry->listEndpoints(service_name);

    std::vector<ServiceEndpoint> healthy;
    auto now = std::chrono::steady_clock::now();

    for (const auto& ep : all_endpoints) {
        // 检查健康标志
        if (!ep.is_healthy) continue;

        // 检查心跳超时（60秒）
        auto elapsed = std::chrono::duration_cast<std::chrono::seconds>(
            now - ep.last_heartbeat).count();
        if (elapsed > 60) continue;

        healthy.push_back(ep);
    }

    return healthy;
}
```

#### 示例3：版本选择

```cpp
ServiceEndpoint selectByVersion(
    const std::vector<ServiceEndpoint>& endpoints,
    const std::string& required_version) {

    for (const auto& ep : endpoints) {
        if (ep.version == required_version && ep.is_healthy) {
            return ep;
        }
    }

    throw std::runtime_error("No endpoint with version " + required_version);
}
```

---

## 📦 MessageQueue<T> 模板类

### 2.1 职责和定位

**职责**：线程安全的消息队列，用于生产者-消费者模式

**为什么需要MessageQueue？**

- **异步通信**：解耦消息的生产和消费
- **缓冲**：平滑流量波动
- **线程安全**：多线程并发访问

**使用场景**：

- RpcServer：存储待处理的消息
- 批量发送：累积消息批量处理
- 异步日志：日志消息队列（Logger已有实现）

---

### 2.2 成员变量详解

**类定义** ([rpc_framework.h:61-94](file:///Users/panyihang/Downloads/Projects/-agent-communication/include/agent_rpc/rpc_framework.h#L61-L94)):

```cpp
61: template<typename T>
62: class MessageQueue {
...
90: private:
91:     mutable std::mutex mutex_;
92:     std::queue<T> queue_;
93:     std::condition_variable condition_;
94: };
```

**成员变量**：

| 变量名      | 类型                    | 作用        |
| ----------- | ----------------------- | ----------- |
| mutex\_     | mutable std::mutex      | 保护queue\_ |
| queue\_     | std::queue<T>           | 存储消息    |
| condition\_ | std::condition_variable | 通知消费者  |

---

### 2.3 公共方法详解

#### 方法1: push()

**实现分析** ([rpc_framework.h:64-68](file:///Users/panyihang/Downloads/Projects/-agent-communication/include/agent_rpc/rpc_framework.h#L64-L68)):

```cpp
64: void push(const T& item) {
65:     std::lock_guard<std::mutex> lock(mutex_);
        // [加锁] 保护queue_的push操作

66:     queue_.push(item);
        // [入队] 添加到队尾

67:     condition_.notify_one();
        // [通知] 唤醒一个等待的消费者
68: }
```

**通知机制**：

```cpp
// 生产者线程
queue.push(msg);  // notify_one()

// 消费者线程（正在wait）
condition_.wait(...);  // 被唤醒
```

---

#### 方法2: try_pop()

**实现逐行分析** ([rpc_framework.h:70-78](file:///Users/panyihang/Downloads/Projects/-agent-communication/include/agent_rpc/rpc_framework.h#L70-L78)):

```cpp
70: bool try_pop(T& item, std::chrono::milliseconds timeout = std::chrono::milliseconds(0)) {
    // [参数] item: 输出参数，存储弹出的元素
    // [参数] timeout: 等待超时时间，默认0（立即返回）

71:     std::unique_lock<std::mutex> lock(mutex_);
        // [加锁] unique_lock支持条件变量

72:     if (condition_.wait_for(lock, timeout, [this] { return !queue_.empty(); })) {
            // [等待] 最多等待timeout时间
            // [条件] 等到queue_非空
            // [返回] true表示条件满足，false表示超时

73:         item = queue_.front();
             // [取出] 获取队首元素

74:         queue_.pop();
             // [删除] 移除队首

75:         return true;
             // [成功] 返回true
76:     }

77:     return false;
        // [超时] 未取到，返回false
78: }
```

**wait_for的三种情况**：

| 情况 | queue状态 | timeout | 返回值                         | 行为                |
| ---- | --------- | ------- | ------------------------------ | ------------------- |
| 1    | 非空      | -       | true                           | 立即返回元素        |
| 2    | 空        | 0       | false                          | 立即返回，无等待    |
| 3    | 空        | >0      | false（超时）/true（收到通知） | 等待timeout或notify |

**使用示例**：

```cpp
MessageQueue<int> queue;

// 阻塞等待（最多1秒）
int msg;
if (queue.try_pop(msg, std::chrono::milliseconds(1000))) {
    std::cout << "Got message: " << msg << std::endl;
} else {
    std::cout << "Timeout" << std::endl;
}

// 非阻塞尝试
if (queue.try_pop(msg, std::chrono::milliseconds(0))) {
    // 立即取到
} else {
    // 队列为空
}
```

---

#### 方法3-4: size(), empty()

**实现** ([rpc_framework.h:80-88](file:///Users/panyihang/Downloads/Projects/-agent-communication/include/agent_rpc/rpc_framework.h#L80-L88)):

```cpp
80: size_t size() const {
81:     std::lock_guard<std::mutex> lock(mutex_);
82:     return queue_.size();
83: }

85: bool empty() const {
86:     std::lock_guard<std::mutex> lock(mutex_);
87:     return queue_.empty();
88: }
```

**为什么需要锁？**

- queue*.size()和queue*.empty()不是线程安全的
- 必须加锁保护

**注意事项**：

```cpp
// ❌ 错误用法：TOCTOU（检查到使用的竞态）
if (!queue.empty()) {
    // 其他线程可能在这里pop
    queue.try_pop(item);  // 可能失败
}

// ✅ 正确用法
if (queue.try_pop(item, 0ms)) {
    // 原子操作，检查和弹出一起完成
}
```

---

### 2.4 使用示例

#### 示例1：生产者-消费者

```cpp
#include "agent_rpc/rpc_framework.h"
#include <thread>

MessageQueue<int> taskQueue;

// 生产者
void producer() {
    for (int i = 0; i < 100; ++i) {
        taskQueue.push(i);
        std::cout << "Produced: " << i << std::endl;
        std::this_thread::sleep_for(std::chrono::milliseconds(10));
    }
}

// 消费者
void consumer() {
    while (true) {
        int task;
        if (taskQueue.try_pop(task, std::chrono::seconds(1))) {
            std::cout << "Consumed: " << task << std::endl;
            // 处理任务
            processTask(task);
        } else {
            std::cout << "No task, waiting..." << std::endl;
        }
    }
}

int main() {
    std::thread prod(producer);
    std::thread cons(consumer);

    prod.join();
    cons.join();
}
```

#### 示例2：RpcServer的消息队列

```cpp
class RpcServer {
private:
    MessageQueue<agent_communication::Message> message_queue_;

public:
    // RPC方法：接收消息
    grpc::Status ReceiveMessage(const Message& msg) {
        message_queue_.push(msg);  // 异步处理
        return grpc::Status::OK;
    }

    // 消息处理线程
    void messageLoop() {
        while (running_) {
            Message msg;
            if (message_queue_.try_pop(msg, std::chrono::seconds(1))) {
                // 处理消息
                handleMessage(msg);
            }
        }
    }
};
```

---

## 第6部分：回调函数类型定义

**定义** ([rpc_framework.h:96-99](file:///Users/panyihang/Downloads/Projects/-agent-communication/include/agent_rpc/rpc_framework.h#L96-L99)):

```cpp
96: using MessageHandler = std::function<void(const agent_communication::Message&)>;
97: using ErrorHandler = std::function<void(const std::string&, int)>;
98: using HealthCheckHandler = std::function<bool()>;
```

**用途**：定义标准回调接口

### MessageHandler

**用途**：消息处理回调

**使用示例**：

```cpp
MessageHandler myHandler = [](const Message& msg) {
    std::cout << "Received: " << msg.content() << std::endl;
};

server->setMessageHandler(myHandler);
```

### ErrorHandler

**用途**：错误处理回调

**参数**：

- `const std::string&`: 错误消息
- `int`: 错误码

**使用示例**：

```cpp
ErrorHandler errorHandler = [](const std::string& error, int code) {
    LOG_ERROR("Error " + std::to_string(code) + ": " + error);
    // 发送告警
    sendAlert(error, code);
};

client->setErrorHandler(errorHandler);
```

### HealthCheckHandler

**用途**：自定义健康检查

**返回值**：`true`表示健康，`false`表示不健康

**使用示例**：

```cpp
HealthCheckHandler healthCheck = []() {
    // 检查数据库连接
    if (!db.ping()) return false;

    // 检查内存使用
    if (getMemoryUsage() > 0.9) return false;

    return true;
};

server->setHealthCheckHandler(healthCheck);
```

---

## 第10部分：总结

### 10.1 核心数据结构回顾

1. **RpcConfig**：配置模型
   - 11个字段覆盖所有配置
   - 默认值开箱即用
   - 包括网络、SSL、日志、服务发现

2. **ServiceEndpoint**：服务端点
   - 描述服务实例的完整信息
   - 支持健康检查和心跳
   - 元数据扩展灵活

3. **MessageQueue<T>**：线程安全队列
   - 生产者-消费者模式
   - 条件变量实现等待/通知
   - 支持超时的try_pop

4. **回调函数类型**：标准接口
   - MessageHandler、ErrorHandler、HealthCheckHandler
   - 使用std::function灵活绑定

---

### 10.2 设计亮点

1. **默认值设计**：所有配置都有合理默认值
2. **结构扩展性**：metadata支持动态元数据
3. **类型安全**：模板MessageQueue<T>支持任意类型
4. **线程安全**：MessageQueue全方法线程安全

---

## 文档导航

本RpcFramework数据结构讲解共2个部分：

1. **[Part 1: RpcConfig配置结构](./04_RpcFramework_DataStructures_Part1_Config.md)**
   - 11个配置字段详解
   - 每个字段的用途、默认值、使用建议
   - 配置示例

2. **[Part 2: ServiceEndpoint与MessageQueue](./04_RpcFramework_DataStructures_Part2.md)** (本文档)
   - ServiceEndpoint的7个字段
   - MessageQueue的实现（生产者-消费者）
   - 回调函数类型定义
   - 使用示例

---

**文档完成时间**：2026-02-09  
**对应代码**：Agent-Communication RpcFramework数据结构  
**相关文件**：

- [rpc_framework.h](file:///Users/panyihang/Downloads/Projects/-agent-communication/include/agent_rpc/rpc_framework.h)

**下一模块**：按照推荐阅读顺序，接下来应该学习**LoadBalancer（负载均衡器）**模块。
