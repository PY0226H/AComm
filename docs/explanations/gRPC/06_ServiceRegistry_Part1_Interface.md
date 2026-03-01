# ServiceRegistry 服务注册中心详解 Part 1: 模块定位与接口设计

> 本文档是ServiceRegistry模块的第一部分，涵盖**模块定位**、**服务发现核心概念**和**接口设计**

---

## 第1部分：模块定位

### 1.1 问题背景

**为什么需要服务注册中心？**

在分布式RPC系统中，服务实例会动态变化：

```
场景1: 服务扩容
  时刻T0: UserService有2个实例
  时刻T1: 扩容到5个实例
  问题: 客户端如何知道新增的3个实例？

场景2: 实例故障
  实例A: 192.168.1.100:8080 (突然宕机)
  问题: 客户端如何知道实例A不可用？

场景3: 服务部署
  新版本: v2.0 (灰度发布)
  问题: 如何让10%流量访问新版本？
```

**没有服务注册中心的方案❌**：

```cpp
// 硬编码实例列表
std::vector<std::string> endpoints = {
    "192.168.1.100:8080",
    "192.168.1.101:8080"
};

// 问题:
// 1. 新增实例需要修改代码、重新部署
// 2. 实例下线无法感知
// 3. 无法动态调整
```

---

### 1.2 服务发现模式

#### 模式1: 客户端发现（Client-Side Discovery）

**流程**：

```
1. 服务启动 → 注册到Registry
2. 客户端   → 查询Registry获取实例列表
3. 客户端   → 使用LoadBalancer选择实例
4. 客户端   → 直接调用实例
```

**架构图**：

```mermaid
graph LR
    Client[RpcClient] --> Registry[ServiceRegistry<br/>注册中心]
    Service1[Service Instance 1] -.注册.-> Registry
    Service2[Service Instance 2] -.注册.-> Registry
    Service3[Service Instance 3] -.注册.-> Registry

    Client --> LoadBalancer[LoadBalancer]
    LoadBalancer --> Service1
    LoadBalancer --> Service2
    LoadBalancer --> Service3

    style Registry fill:#FF9800,stroke:#E65100,color:#fff
```

**优点**：

- ✅ 客户端直接访问服务，无代理，低延迟
- ✅ 客户端可以灵活选择负载均衡策略

**缺点**：

- ❌ 客户端耦合服务发现逻辑
- ❌ 每种语言都需要实现客户端库

**Agent-Communication使用此模式** ✅

---

#### 模式2: 服务端发现（Server-Side Discovery）

**流程**：

```
1. 服务启动 → 注册到Registry
2. 客户端   → 请求发送到LoadBalancer（代理）
3. LoadBalancer → 查询Registry
4. LoadBalancer → 选择并转发到实例
```

**代表**：AWS ELB、Kubernetes Service、Nginx

**优点**：

- ✅ 客户端简单，无需服务发现逻辑

**缺点**：

- ❌ 多一跳，延迟增加
- ❌ LoadBalancer成为单点

---

### 1.3 模块职责

**ServiceRegistry模块的核心职责**：

> 提供服务注册、发现、健康检查、变更监听的统一接口，支持多种注册中心实现。

**✅ ServiceRegistry负责**：

- 服务注册/注销
- 服务发现（根据服务名查询实例）
- 健康检查
- 心跳更新
- 监听服务变化（watcher）

**❌ ServiceRegistry不负责**：

- 负载均衡：选择哪个实例（LoadBalancer负责）
- 熔断保护：故障隔离（CircuitBreaker负责）
- RPC调用：实际请求发送（RpcClient负责）

---

### 1.4 依赖关系

#### 依赖关系图

```mermaid
graph TD
    ServiceRegistry[ServiceRegistry模块] --> Logger[Logger模块]
    ServiceRegistry --> ServiceEndpoint[ServiceEndpoint结构]

    ConsulRegistry[ConsulServiceRegistry] --> libcurl[libcurl库]
    ConsulRegistry --> jsoncpp[jsoncpp库]

    RpcClient[RpcClient] --> ServiceRegistry
    RpcClient --> LoadBalancer[LoadBalancer]
    LoadBalancer --> ServiceEndpoint

    style ServiceRegistry fill:#FF9800,stroke:#E65100,color:#fff
    style Logger fill:#4CAF50,stroke:#2E7D32,color:#fff
    style RpcClient fill:#2196F3,stroke:#0D47A1,color:#fff
```

#### 上游依赖

**项目内依赖**：

| 模块            | 用途                    | 必需? |
| --------------- | ----------------------- | ----- |
| Logger          | 记录注册/发现日志       | 是    |
| ServiceEndpoint | 服务实例信息            | 是    |
| rpc_framework.h | 包含ServiceEndpoint定义 | 是    |

**外部库依赖**：

| 库      | 用途                   | 实现                  |
| ------- | ---------------------- | --------------------- |
| libcurl | HTTP请求（Consul API） | ConsulServiceRegistry |
| jsoncpp | JSON序列化/反序列化    | ConsulServiceRegistry |

---

## 第2部分：ServiceRegistry接口

### 2.1 接口设计

**接口定义** ([service_registry.h:9-31](file:///Users/panyihang/Downloads/Projects/-agent-communication/include/agent_rpc/service_registry.h#L9-L31)):

```cpp
9:  class ServiceRegistry {
10: public:
11:     virtual ~ServiceRegistry() = default;

    // ==== 核心方法 ====

14:     virtual bool registerService(const ServiceEndpoint& endpoint) = 0;
17:     virtual bool unregisterService(const std::string& service_id) = 0;
20:     virtual std::vector<ServiceEndpoint> discoverServices(const std::string& service_name) = 0;
23:     virtual bool isServiceHealthy(const std::string& service_id) = 0;
26:     virtual bool updateHeartbeat(const std::string& service_id) = 0;
29:     virtual void watchServices(const std::string& service_name,
30:                               std::function<void(const std::vector<ServiceEndpoint>&)> callback) = 0;
31: };
```

**6个纯虚函数**：

| 方法              | 作用             | 返回值                   |
| ----------------- | ---------------- | ------------------------ |
| registerService   | 注册服务实例     | bool（成功/失败）        |
| unregisterService | 注销服务实例     | bool                     |
| discoverServices  | 发现服务实例列表 | vector<ServiceEndpoint>  |
| isServiceHealthy  | 检查服务健康     | bool                     |
| updateHeartbeat   | 更新心跳         | bool                     |
| watchServices     | 监听服务变化     | void（通过callback通知） |

---

### 2.2 方法详解

#### 方法1: registerService()

**用途**：服务启动时注册到注册中心

**参数**：

```cpp
const ServiceEndpoint& endpoint
```

**ServiceEndpoint结构**：

```cpp
struct ServiceEndpoint {
    std::string host;              // "192.168.1.100"
    int port;                      // 8080
    std::string service_name;      // "UserService"
    std::string version;           // "v2.0.0"
    std::map<...> metadata;        // {"weight": "100"}
    bool is_healthy;               // true
    ...
};
```

**使用示例**：

```cpp
ServiceEndpoint ep;
ep.host = "192.168.1.100";
ep.port = 8080;
ep.service_name = "UserService";
ep.version = "2.0.0";
ep.metadata["zone"] = "us-west-1a";

auto registry = std::make_shared<ConsulServiceRegistry>();
registry->registerService(ep);
```

---

#### 方法2: unregisterService()

**用途**：服务关闭时从注册中心注销

**参数**：

```cpp
const std::string& service_id
```

**service_id格式**：

- Consul: `"UserService-192.168.1.100-8080"`
- Memory: `"192.168.1.100:8080"`

**使用示例**：

```cpp
// 服务关闭前
registry->unregisterService("UserService-192.168.1.100-8080");
```

**为什么需要注销？**

- 避免客户端访问已下线的实例
- 及时清理注册中心的记录

---

#### 方法3: discoverServices()

**用途**：客户端查询某个服务的所有实例

**参数**：

```cpp
const std::string& service_name  // "UserService"
```

**返回**：

```cpp
std::vector<ServiceEndpoint>  // 所有实例列表
```

**使用示例**：

```cpp
auto endpoints = registry->discoverServices("UserService");
// 返回:
// [
//   {host: "192.168.1.100", port: 8080, is_healthy: true},
//   {host: "192.168.1.101", port: 8080, is_healthy: true},
//   {host: "192.168.1.102", port: 8080, is_healthy: false}
// ]

// 配合LoadBalancer使用
auto lb = LoadBalancerFactory::createLoadBalancer(...);
auto selected = lb->selectEndpoint(endpoints);  // 只选健康的
```

---

#### 方法4: isServiceHealthy()

**用途**：检查特定服务实例是否健康

**参数**：

```cpp
const std::string& service_id
```

**使用示例**：

```cpp
bool healthy = registry->isServiceHealthy("UserService-192.168.1.100-8080");

if (!healthy) {
    LOG_WARN("Service instance is unhealthy");
    // 标记实例不可用
    lb->markEndpointStatus(service_id, false);
}
```

---

#### 方法5: updateHeartbeat()

**用途**：更新服务实例的心跳，证明存活

**心跳机制**：

```
服务实例 ──每30秒──→ updateHeartbeat() ──→ 注册中心
                                          ↓
                              更新last_heartbeat时间
                                          ↓
                              超过60秒未心跳 → 标记不健康
```

**使用示例**：

```cpp
// 定时心跳
void heartbeatLoop() {
    while (running_) {
        registry->updateHeartbeat(service_id);
        std::this_thread::sleep_for(std::chrono::seconds(30));
    }
}

std::thread heartbeat_thread(heartbeatLoop);
```

---

#### 方法6: watchServices()

**用途**：监听服务列表变化，自动触发回调

**参数**：

```cpp
const std::string& service_name                          // 监听的服务
std::function<void(const std::vector<ServiceEndpoint>&)> callback  // 变化时调用
```

**使用场景**：

```
场景1: 服务扩容
  时刻T0: UserService有2个实例
  时刻T1: 新增1个实例
  触发: callback([3个实例])

场景2: 实例故障
  时刻T0: 3个实例都健康
  时刻T1: 实例A故障
  触发: callback([2个健康实例])
```

**使用示例**：

```cpp
registry->watchServices("UserService", [](const auto& endpoints) {
    LOG_INFO("Service list changed, count: " + std::to_string(endpoints.size()));

    // 更新负载均衡器的实例列表
    lb->updateEndpoints(endpoints);

    // 或触发其他业务逻辑
    notifyServiceChange(endpoints);
});
```

---

## 第3部分：三种实现对比

### 3.1 实现清单

| 实现                      | 成熟度   | 使用场景       | 依赖             |
| ------------------------- | -------- | -------------- | ---------------- |
| **ConsulServiceRegistry** | 完整实现 | 生产环境       | libcurl, jsoncpp |
| **EtcdServiceRegistry**   | 简化实现 | 待完善         | -                |
| **MemoryServiceRegistry** | 完整实现 | 测试、单体应用 | 无               |

---

### 3.2 ConsulServiceRegistry

**Consul简介**：

- HashiCorp开发的服务注册与配置中心
- HTTP API接口
- 内置健康检查
- 分布式一致性（Raft协议）

**实现状态**：✅ 完整实现

**关键特性**：

- HTTP API通信（通过libcurl）
- JSON格式数据（通过jsoncpp）
- 自动健康检查线程
- 支持元数据（metadata）

**API示例**：

```bash
# 注册服务
curl -X PUT http://localhost:8500/v1/agent/service/register \
  -d '{
    "ID": "UserService-192.168.1.100-8080",
    "Name": "UserService",
    "Address": "192.168.1.100",
    "Port": 8080
  }'

# 发现服务
curl http://localhost:8500/v1/health/service/UserService

# 心跳
curl -X PUT http://localhost:8500/v1/agent/check/pass/service:UserService-...
```

---

### 3.3 EtcdServiceRegistry

**Etcd简介**：

- CoreOS开发的分布式键值存储
- 基于Raft协议
- 常用于Kubernetes

**实现状态**：⚠️ 简化实现（待完善）

**当前限制**：

- `makeEtcdRequest`返回固定"OK"
- `parseEtcdResponse`返回空列表
- 健康检查、心跳未实现

**改进方向**：

- 集成etcd C++客户端库
- 实现watch机制
- 使用租约（lease）实现心跳

---

### 3.4 MemoryServiceRegistry

**用途**：

- 单元测试
- 本地开发
- 单体应用（无需外部依赖）

**实现状态**：✅ 完整实现

**特点**：

- 数据存储在内存中
- 进程重启数据丢失
- 无分布式一致性

**适用场景**：

```cpp
// 单元测试
TEST(RpcClientTest, ServiceDiscovery) {
    auto registry = std::make_shared<MemoryServiceRegistry>();

    // 注册测试服务
    ServiceEndpoint ep{...};
    registry->registerService(ep);

    // 测试发现
    auto endpoints = registry->discoverServices("TestService");
    ASSERT_EQ(endpoints.size(), 1);
}
```

---

## 设计模式分析

### 模式1: 适配器模式 (Adapter Pattern)

**结构**：

```cpp
ServiceRegistry (接口)
    ↑
    ├── ConsulServiceRegistry (适配Consul HTTP API)
    ├── EtcdServiceRegistry (适配Etcd API)
    └── MemoryServiceRegistry (适配内存Map)
```

**好处**：

- ✅ 统一接口：客户端代码无需关心使用哪种注册中心
- ✅ 易于切换：修改配置即可切换实现
- ✅ 易于扩展：添加新注册中心（Zookeeper、Nacos等）

**切换示例**：

```cpp
// RpcFramework.cpp中的切换逻辑
if (config.registry_address.find("consul") != std::string::npos) {
    registry_ = std::make_shared<ConsulServiceRegistry>();
} else if (config.registry_address.find("etcd") != std::string::npos) {
    registry_ = std::make_shared<EtcdServiceRegistry>();
} else {
    registry_ = std::make_shared<MemoryServiceRegistry>();
}
```

---

### 模式2: 观察者模式 (Observer Pattern)

**watchServices实现**：

```cpp
// 注册观察者
registry->watchServices("UserService", [](const auto& endpoints) {
    // 服务列表变化时自动调用
});

// 内部：存储callback
std::map<std::string, std::function<...>> watchers_;

// 触发通知（服务列表变化时）
for (auto& [service, callback] : watchers_) {
    callback(new_endpoints);
}
```

---

## 下一部分

继续阅读：[Part 2: ConsulServiceRegistry详解](./06_ServiceRegistry_Part2_Consul.md)

本部分详细分析了ServiceRegistry模块的定位、接口设计和三种实现对比。下一部分将深入讲解ConsulServiceRegistry的完整实现。
