# RpcServer RPC服务端详解 Part 1: 模块定位与类架构

> 本文档是RpcServer模块的第一部分，涵盖**模块定位**、**类架构**和**核心概念**

---

## 第1部分：模块定位

### 1.1 问题背景

**为什么需要RPC服务端？**

在分布式Agent通信系统中，服务端是消息中转站：

```
Agent A ──SendMessage──→ RpcServer ──转发──→ Agent B
                            ↓
                    [消息队列存储]
                    [代理注册表]
                    [健康检查]
```

**核心职责**：

1. **接收消息**：处理客户端的各种RPC请求
2. **路由转发**：根据目标代理转发消息
3. **代理管理**：注册/注销代理，维护在线列表
4. **消息队列**：为每个代理维护独立消息队列
5. **健康检查**：提供服务健康状态

---

### 1.2 模块职责

> RpcServer提供完整的gRPC服务端实现，支持点对点、广播、流式通信等多种消息模式。

**✅ RpcServer负责**：

- 实现10个gRPC服务方法
- 管理代理生命周期（注册/注销/心跳）
- 维护每个代理的消息队列
- 自动清理离线代理
- 健康检查服务

**❌ RpcServer不负责**：

- 客户端调用：由RpcClient负责
- 服务发现：由ServiceRegistry负责
- 负载均衡：由LoadBalancer负责

---

### 1.3 依赖关系

#### 依赖关系图

```mermaid
graph TD
    RpcServer[RpcServer模块] --> Logger[Logger模块]
    RpcServer --> Metrics[Metrics模块]
    RpcServer --> RpcFramework[RpcFramework<br/>数据结构]
    RpcServer --> gRPC[gRPC库]
    RpcServer --> Protobuf[Protobuf<br/>agent_service.proto]

    AgentCommunicationServiceImpl[AgentCommunicationServiceImpl] --> MessageQueue[MessageQueue&lt;T&gt;]
    AgentCommunicationServiceImpl --> ServiceEndpoint

    RpcClient[RpcClient] -.调用.-> RpcServer

    style RpcServer fill:#FF9800,stroke:#E65100,color:#fff
    style Logger fill:#4CAF50,stroke:#2E7D32,color:#fff
    style Metrics fill:#4CAF50,stroke:#2E7D32,color:#fff
```

#### 上游依赖

| 模块            | 用途                         | 位置         |
| --------------- | ---------------------------- | ------------ |
| Logger          | 记录所有RPC请求日志          | 已讲解       |
| Metrics         | 记录请求次数、响应时间、错误 | 已讲解       |
| MessageQueue<T> | 为每个代理维护消息队列       | RpcFramework |
| ServiceEndpoint | 代理端点信息                 | RpcFramework |
| gRPC            | 底层RPC框架                  | 外部库       |
| Protobuf        | 消息序列化                   | 外部库       |

---

## 第2部分：类架构

### 2.1 3个核心类

**类层次结构**：

```cpp
// 1. gRPC服务实现
AgentCommunicationServiceImpl : public AgentCommunicationService::Service
    ├─ 10个gRPC方法实现
    ├─ 代理注册表管理
    └─ 消息队列管理

// 2. 健康检查服务
HealthServiceImpl : public HealthService::Service
    ├─ Check (单次检查)
    └─ Watch (流式监控)

// 3. 服务器管理类
RpcServer
    ├─ initialize() / start() / stop()
    ├─ 持有 AgentCommunicationServiceImpl
    └─ 持有 HealthServiceImpl
```

---

### 2.2 AgentCommunicationServiceImpl 类

**类定义** ([rpc_server.h:9-99](file:///Users/panyihang/Downloads/Projects/-agent-communication/include/agent_rpc/rpc_server.h#L9-L99)):

```cpp
9:  class AgentCommunicationServiceImpl final
10:     : public agent_communication::AgentCommunicationService::Service {
```

**10个gRPC方法**：

| 方法                      | 类型                        | 作用             |
| ------------------------- | --------------------------- | ---------------- |
| SendMessage               | Unary                       | 发送单条消息     |
| ReceiveMessage            | Unary                       | 接收消息（拉取） |
| BroadcastMessage          | Unary                       | 广播消息         |
| GetAgents                 | Unary                       | 获取代理列表     |
| RegisterAgent             | Unary                       | 注册代理         |
| UnregisterAgent           | Unary                       | 注销代理         |
| Heartbeat                 | Unary                       | 心跳             |
| **ListenMessages**        | **Server Streaming**        | **监听消息流**   |
| **BatchSendMessages**     | **Client Streaming**        | **批量发送**     |
| **RealTimeCommunication** | **Bidirectional Streaming** | **实时双向通信** |

---

### 2.3 成员变量详解

**成员变量清单** ([rpc_server.h:88-98](file:///Users/panyihang/Downloads/Projects/-agent-communication/include/agent_rpc/rpc_server.h#L88-L98)):

| 变量名                | 类型                               | 作用                               |
| --------------------- | ---------------------------------- | ---------------------------------- |
| agents*mutex*         | mutex                              | 保护agents*和agent_message_queues* |
| agents\_              | map<string, ServiceEndpoint>       | 代理注册表                         |
| agent*message_queues* | map<string, MessageQueue<Message>> | 每个代理的消息队列                 |
| message*handler*      | MessageHandler                     | 消息处理回调                       |
| error*handler*        | ErrorHandler                       | 错误处理回调                       |
| health*check_handler* | HealthCheckHandler                 | 健康检查回调                       |
| message*id_counter*   | atomic<int>                        | 消息ID计数器                       |
| cleanup*thread*       | thread                             | 清理线程                           |
| cleanup*running*      | atomic<bool>                       | 清理线程运行标志                   |

---

**agents\_注册表示例**：

```cpp
{
    "agent_001": {
        host: "192.168.1.100",
        port: 8080,
        service_name: "AgentA",
        last_heartbeat: 2024-02-09 12:00:00
    },
    "agent_002": {
        host: "192.168.1.101",
        port: 8081,
        service_name: "AgentB",
        last_heartbeat: 2024-02-09 12:00:05
    }
}
```

**agent*message_queues*示例**：

```cpp
{
    "agent_001": MessageQueue<Message>([msg1, msg2, msg3]),
    "agent_002": MessageQueue<Message>([msg4])
}
```

---

### 2.4 构造函数与清理线程

**构造函数** ([rpc_server.cpp:14-24](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/rpc_server.cpp#L14-L24)):

```cpp
14: AgentCommunicationServiceImpl::AgentCommunicationServiceImpl()
15:     : cleanup_running_(false) {

    // ==== [启动清理线程] ====

17:     cleanup_running_ = true;
18:     cleanup_thread_ = std::thread([this]() {
19:         while (cleanup_running_) {
20:             std::this_thread::sleep_for(std::chrono::seconds(30));
21:             cleanupOfflineAgents();
                // [清理] 每30秒检查一次离线代理
22:         }
23:     });
24: }
```

**清理离线代理** ([rpc_server.cpp:113-128](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/rpc_server.cpp#L113-L128)):

```cpp
113: void AgentCommunicationServiceImpl::cleanupOfflineAgents() {
114:     std::lock_guard<std::mutex> lock(agents_mutex_);
115:     auto now = std::chrono::steady_clock::now();
116:     auto timeout = std::chrono::seconds(60);
         // [超时] 60秒未心跳视为离线

118:     auto it = agents_.begin();
119:     while (it != agents_.end()) {
120:         if (now - it->second.last_heartbeat > timeout) {
121:             LOG_WARN("Agent offline, removing: " + it->first);
122:             agent_message_queues_.erase(it->first);
                // [删除] 消息队列
123:             it = agents_.erase(it);
                // [删除] 注册表
124:         } else {
125:             ++it;
126:         }
127:     }\n128: }
```

**清理机制**：

```
时间轴:
  T0: Agent注册，last_heartbeat = T0
  T30: 清理线程检查，T30 - T0 = 30s < 60s，保留
  T60: 清理线程检查，T60 - T0 = 60s = 60s，保留
  T90: 清理线程检查，T90 - T0 = 90s > 60s，删除！
```

---

## 第3部分：Unary RPC方法详解

### 3.2.1 SendMessage - 点对点发送

**方法签名** ([rpc_server.h:40-42](file:///Users/panyihang/Downloads/Projects/-agent-communication/include/agent_rpc/rpc_server.h#L40-L42)):

```cpp
40: grpc::Status SendMessage(grpc::ServerContext* context,
41:                        const agent_communication::SendMessageRequest* request,
42:                        agent_communication::SendMessageResponse* response) override;
```

**实现分析** ([rpc_server.cpp:131-189](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/rpc_server.cpp#L131-L189)):

```cpp
131: grpc::Status AgentCommunicationServiceImpl::SendMessage(...) {
134:     auto start_time = std::chrono::steady_clock::now();

136:     try {
        // ==== [步骤1] 记录指标 ====

138:         auto metrics = Metrics::getInstance();
139:         metrics->recordRpcRequest("AgentCommunicationService", "SendMessage", 0);

        // ==== [步骤2] 生成消息ID ====

142:         std::string message_id = generateMessageId();
                // [生成] "1", "2", "3" ... (atomic递增)

        // ==== [步骤3] 构造消息 ====

145:         agent_communication::Message message = request->message();
146:         message.set_id(message_id);
147:         message.set_timestamp(std::chrono::duration_cast<std::chrono::milliseconds>(
148:             std::chrono::system_clock::now().time_since_epoch()).count());
                // [时间戳] 服务器时间

        // ==== [步骤4] 发送到目标代理队列 ====

151:         bool success = sendMessageToAgent(request->target_agent(), message);

153:         if (success) {
154:             response->mutable_status()->set_code(0);
155:             response->mutable_status()->set_message("Success");
156:             response->set_message_id(message_id);

            // ==== [步骤5] 调用回调 ====

161:             if (message_handler_) {
162:                 message_handler_(message);
163:             }

165:             LOG_INFO("Message sent successfully: " + message_id);
166:         } else {
167:             response->mutable_status()->set_code(1);
168:             response->mutable_status()->set_message("Target agent not found");
169:         }

        // ==== [步骤6] 记录响应时间 ====

173:         auto end_time = std::chrono::steady_clock::now();
174:         auto duration = std::chrono::duration_cast<std::chrono::milliseconds>(end_time - start_time);
175:         metrics->recordRpcRequest("AgentCommunicationService", "SendMessage", duration.count());

177:         return grpc::Status::OK;

179:     } catch (const std::exception& e) {
180:         LOG_ERROR("Error in SendMessage: " + std::string(e.what()));
185:         metrics->recordRpcError("AgentCommunicationService", "SendMessage", "InternalError");
187:         return grpc::Status::OK;
188:     }
189: }
```

**sendMessageToAgent实现** ([rpc_server.cpp:61-69](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/rpc_server.cpp#L61-L69)):

```cpp
61: bool AgentCommunicationServiceImpl::sendMessageToAgent(
62:     const std::string& agent_id, const agent_communication::Message& message) {

63:     std::lock_guard<std::mutex> lock(agents_mutex_);
64:     auto it = agent_message_queues_.find(agent_id);
65:     if (it != agent_message_queues_.end()) {
66:         it->second.push(message);
            // [入队] 消息进入目标代理的队列
67:         return true;
68:     }
69:     return false;
}
```

**流程图**：

```mermaid
sequenceDiagram
    participant ClientA as Agent A (Client)
    participant Server as RpcServer
    participant QueueB as Agent B 消息队列
    participant ClientB as Agent B (Client)

    ClientA->>Server: SendMessage(target="agent_B", msg)
    Server->>Server: generateMessageId() → "123"
    Server->>Server: set timestamp
    Server->>QueueB: push(message)
    Server-->>ClientA: {status: 0, message_id: "123"}

    Note over ClientB,QueueB: 稍后Agent B拉取
    ClientB->>Server: ReceiveMessage(agent_id="agent_B")
    Server->>QueueB: pop(message)
    Server-->>ClientB: [message]
```

---

### 3.2.2 BroadcastMessage - 广播

**实现** ([rpc_server.cpp:235-278](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/rpc_server.cpp#L235-L278)):

```cpp
235: grpc::Status AgentCommunicationServiceImpl::BroadcastMessage(...) {

        // ==== [构造消息] ====

242:         agent_communication::Message message = request->message();
243:         message.set_id(generateMessageId());
244:         message.set_timestamp(...);

        // ==== [目标代理] ====

247:         std::vector<std::string> target_agents;
248:         if (request->exclude_sender()) {
                // [排除] 发送者自己
250:             for (const auto& agent_id : request->target_agents()) {
251:                 target_agents.push_back(agent_id);
252:             }
253:         } else {
254:             target_agents = {request->target_agents().begin(), request->target_agents().end()};
255:         }

        // ==== [广播] ====

257:         int success_count = broadcastMessage(message, target_agents);
262:         response->set_success_count(success_count);
263:         response->set_failure_count(target_agents.size() - success_count);

277:     }
}
```

**broadcastMessage实现** ([rpc_server.cpp:71-94](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/rpc_server.cpp#L71-L94)):

```cpp
71: int AgentCommunicationServiceImpl::broadcastMessage(
72:     const agent_communication::Message& message,
73:     const std::vector<std::string>& target_agents) {

74:     std::lock_guard<std::mutex> lock(agents_mutex_);
75:     int success_count = 0;

76:     if (target_agents.empty()) {
        // ==== [场景1] 广播给所有代理 ====

78:         for (const auto& pair : agent_message_queues_) {
79:             pair.second.push(message);
80:             success_count++;
81:         }
82:     } else {
        // ==== [场景2] 广播给指定代理 ====

84:         for (const auto& agent_id : target_agents) {
85:             auto it = agent_message_queues_.find(agent_id);
86:             if (it != agent_message_queues_.end()) {
87:                 it->second.push(message);
88:                 success_count++;
89:             }
90:         }
91:     }

93:     return success_count;
94: }
```

**广播示例**：

```cpp
// 场景1: 广播给所有代理
broadcastMessage(msg, {});
// → agent_001, agent_002, agent_003 都收到

// 场景2: 广播给指定代理
broadcastMessage(msg, {"agent_001", "agent_003"});
// → 只有agent_001和agent_003收到
```

---

## 第4部分：代理生命周期管理

### 4.1 RegisterAgent - 注册代理

**实现** ([rpc_server.cpp:328-373](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/rpc_server.cpp#L328-L373)):

```cpp
328: grpc::Status AgentCommunicationServiceImpl::RegisterAgent(...) {

        // ==== [生成agent_id] ====

336:         std::string agent_id = generateMessageId();
                // [简单实现] 用消息ID生成器
                // [改进] 应该用UUID

        // ==== [构造ServiceEndpoint] ====

339:         ServiceEndpoint endpoint;
340:         endpoint.host = request->agent_info().host();
341:         endpoint.port = request->agent_info().port();
342:         endpoint.service_name = request->agent_info().service_name();
343:         endpoint.version = request->agent_info().version();
344:         endpoint.last_heartbeat = std::chrono::steady_clock::now();

        // ==== [复制元数据] ====

347:         for (const auto& pair : request->agent_info().metadata()) {
348:             endpoint.metadata[pair.first] = pair.second;
349:         }

        // ==== [注册] ====

352:         registerAgent(agent_id, endpoint);

356:         response->set_agent_id(agent_id);
372:     }
}
```

**registerAgent实现** ([rpc_server.cpp:38-43](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/rpc_server.cpp#L38-L43)):

```cpp
38: void AgentCommunicationServiceImpl::registerAgent(
39:     const std::string& agent_id, const ServiceEndpoint& endpoint) {

40:     std::lock_guard<std::mutex> lock(agents_mutex_);
41:     agents_[agent_id] = endpoint;
42:     agent_message_queues_[agent_id] = MessageQueue<agent_communication::Message>();
        // [创建] 为新代理创建消息队列

43:     LOG_INFO("Agent registered: " + agent_id + " at " + endpoint.host + ":" + std::to_string(endpoint.port));
}
```

---

### 4.2 Heartbeat - 心跳

**实现** ([rpc_server.cpp:404-430](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/rpc_server.cpp#L404-L430)):

```cpp
404: grpc::Status AgentCommunicationServiceImpl::Heartbeat(...) {

411:         updateAgentHeartbeat(request->agent_id());

415:         response->set_server_time(...);
                // [返回] 服务器时间（可用于时钟同步）

430:     }
}
```

**updateAgentHeartbeat** ([rpc_server.cpp:105-111](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/rpc_server.cpp#L105-L111)):

```cpp
105: void AgentCommunicationServiceImpl::updateAgentHeartbeat(const std::string& agent_id) {
106:     std::lock_guard<std::mutex> lock(agents_mutex_);
107:     auto it = agents_.find(agent_id);
108:     if (it != agents_.end()) {
109:         it->second.last_heartbeat = std::chrono::steady_clock::now();
            // [更新] 记录当前时间
110:     }
111: }
```

**心跳机制**：

```
客户端: 每30秒发送一次Heartbeat
服务端: 更新last_heartbeat
清理线程: 每30秒检查，超过60秒未心跳→删除代理
```

---

## 下一部分

继续阅读：[Part 2: 流式RPC详解（服务端流、客户端流、双向流）](./07_RpcServer_Part2_Streaming.md)

本部分详细分析了RpcServer模块的定位、类架构、Unary RPC方法和代理生命周期管理。下一部分将深入讲解3种流式RPC的实现。
