# RpcClient RPC客户端详解 Part 2: Unary RPC方法封装

> 本文档详细讲解RpcClient的7个Unary RPC方法封装，包括超时、错误处理、指标记录

---

## 📦 Unary RPC方法概览

**7个Unary方法**：

| 方法             | 作用             | 超时              |
| ---------------- | ---------------- | ----------------- |
| sendMessage      | 发送单条消息     | 可配置（默认30s） |
| receiveMessages  | 接收消息（拉取） | 可配置（默认30s） |
| broadcastMessage | 广播消息         | 30s               |
| getAgents        | 获取代理列表     | 30s               |
| registerAgent    | 注册代理         | 30s               |
| unregisterAgent  | 注销代理         | 30s               |
| sendHeartbeat    | 发送心跳         | 10s               |

---

## 第1部分：sendMessage - 发送消息

### 方法签名

**定义** ([rpc_client.h:24-26](file:///Users/panyihang/Downloads/Projects/-agent-communication/include/agent_rpc/rpc_client.h#L24-L26)):

```cpp
24: bool sendMessage(const agent_communication::Message& message,
25:                 const std::string& target_agent,
26:                 int timeout_seconds = 30);
```

---

### 实现逐行分析

**完整实现** ([rpc_client.cpp:63-115](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/rpc_client.cpp#L63-L115)):

```cpp
63: bool RpcClient::sendMessage(const agent_communication::Message& message,
64:                            const std::string& target_agent,
65:                            int timeout_seconds) {

    // ==== [检查连接] ====

66:     if (!connected_) {
67:         LOG_ERROR("Client not connected to server");
68:         return false;
69:     }

71:     try {
        // ==== [准备指标] ====

72:         auto metrics = Metrics::getInstance();
73:         auto start_time = std::chrono::steady_clock::now();

        // ==== [构造请求] ====

75:         agent_communication::SendMessageRequest request;
76:         request.mutable_message()->CopyFrom(message);
77:         request.set_target_agent(target_agent);
78:         request.set_timeout_seconds(timeout_seconds);

80:         agent_communication::SendMessageResponse response;
81:         grpc::ClientContext context;

        // ==== [设置超时] ====

84:         auto deadline = std::chrono::system_clock::now() +
85:                        std::chrono::seconds(timeout_seconds);
86:         context.set_deadline(deadline);

        // ==== [调用RPC] ====

87:         grpc::Status status = stub_->SendMessage(&context, request, &response);

        // ==== [处理响应] ====

89:         if (status.ok()) {

            // [记录指标]

90:             auto end_time = std::chrono::steady_clock::now();
91:             auto duration = std::chrono::duration_cast<std::chrono::milliseconds>(
92:                             end_time - start_time);

93:             metrics->recordRpcRequest("AgentCommunicationService", "SendMessage", duration.count());
94:             metrics->recordRpcResponse("AgentCommunicationService", "SendMessage", response.status().code());

            // [检查业务状态]

96:             if (response.status().code() == 0) {
97:                 LOG_INFO("Message sent successfully: " + response.message_id());
98:                 return true;
99:             } else {
100:                 LOG_WARN("Failed to send message: " + response.status().message());
101:                 return false;
102:             }
103:         } else {

            // [gRPC错误]

104:             LOG_ERROR("gRPC error: " + status.error_message());
105:             metrics->recordRpcError("AgentCommunicationService", "SendMessage", "GrpcError");
106:             return false;
107:         }

109:     } catch (const std::exception& e) {

        // [异常处理]

110:         LOG_ERROR("Error sending message: " + std::string(e.what()));
111:         auto metrics = Metrics::getInstance();
112:         metrics->recordRpcError("AgentCommunicationService", "SendMessage", "Exception");
113:         return false;
114:     }
115: }
```

---

### 标准模式总结

**所有Unary RPC方法遵循相同模式**：

```cpp
bool RpcClient::xxxMethod(...) {
    // 1. 检查连接
    if (!connected_) return false;

    try {
        // 2. 记录开始时间
        auto start_time = now();

        // 3. 构造请求
        Request request;
        // ... 填充字段

        // 4. 设置超时
        context.set_deadline(now() + timeout);

        // 5. 调用RPC
        grpc::Status status = stub_->Method(&context, request, &response);

        // 6. 处理响应
        if (status.ok()) {
            // a. 记录指标
            metrics->recordRpcRequest(..., duration);
            metrics->recordRpcResponse(..., response.code());

            // b. 检查业务状态
            if (response.status().code() == 0) {
                return true;
            } else {
                LOG_WARN(...);
                return false;
            }
        } else {
            // c. gRPC错误
            metrics->recordRpcError(..., "GrpcError");
            return false;
        }

    } catch (...) {
        // 7. 异常处理
        metrics->recordRpcError(..., "Exception");
        return false;
    }
}
```

---

## 第2部分：receiveMessages - 接收消息

**实现** ([rpc_client.cpp:117-172](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/rpc_client.cpp#L117-L172)):

```cpp
117: std::vector<agent_communication::Message> RpcClient::receiveMessages(
118:     const std::string& agent_id,
119:     int max_messages,
120:     int timeout_seconds) {

121:     std::vector<agent_communication::Message> messages;

        // [遵循标准模式]

131:         agent_communication::ReceiveMessageRequest request;
132:         request.set_agent_id(agent_id);
133:         request.set_max_messages(max_messages);
134:         request.set_timeout_seconds(timeout_seconds);

143:         grpc::Status status = stub_->ReceiveMessage(&context, request, &response);

145:         if (status.ok()) {
152:             if (response.status().code() == 0) {

                // [提取消息]

153:                 for (const auto& msg : response.messages()) {
154:                     messages.push_back(msg);
155:                 }

156:                 LOG_INFO("Received " + std::to_string(messages.size()) +
157:                          " messages for agent: " + agent_id);
158:             }
159:         }

171:     return messages;
172: }
```

**使用示例**：

```cpp
// 拉取消息
auto messages = client.receiveMessages("agent_001", 10, 30);
for (const auto& msg : messages) {
    std::cout << "Received: " << msg.content() << std::endl;
}
```

---

## 第3部分：broadcastMessage - 广播消息

**实现** ([rpc_client.cpp:174-229](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/rpc_client.cpp#L174-L229)):

```cpp
174: int RpcClient::broadcastMessage(const agent_communication::Message& message,
175:                                const std::vector<std::string>& target_agents,
176:                                bool exclude_sender) {

186:         agent_communication::BroadcastMessageRequest request;
187:         request.mutable_message()->CopyFrom(message);
188:         request.set_exclude_sender(exclude_sender);

        // [指定目标]

190:         for (const auto& agent : target_agents) {
191:             request.add_target_agents(agent);
192:         }

201:         grpc::Status status = stub_->BroadcastMessage(&context, request, &response);

203:         if (status.ok()) {
210:             if (response.status().code() == 0) {
211:                 LOG_INFO("Broadcast message to " +
212:                          std::to_string(response.success_count()) + " agents");
213:                 return response.success_count();
                    // [返回] 成功数量
214:             } else {
215:                 return 0;
216:             }
217:         }

228:     }
229: }
```

**使用示例**：

```cpp
agent_communication::Message msg;
msg.set_content("Broadcast test");

// 广播给指定代理
std::vector<std::string> targets = {"agent_001", "agent_002", "agent_003"};
int count = client.broadcastMessage(msg, targets, false);
std::cout << "Sent to " << count << " agents" << std::endl;

// 广播给所有代理
int count = client.broadcastMessage(msg, {}, false);
```

---

## 第4部分：getAgents - 获取代理列表

**实现** ([rpc_client.cpp:231-296](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/rpc_client.cpp#L231-L296)):

```cpp
231: std::vector<ServiceEndpoint> RpcClient::getAgents(const std::string& filter,
232:                                                  int limit,
233:                                                  int offset) {

234:     std::vector<ServiceEndpoint> agents;

245:         agent_communication::GetAgentsRequest request;
246:         request.set_filter(filter);
247:         request.set_limit(limit);
248:         request.set_offset(offset);

257:         grpc::Status status = stub_->GetAgents(&context, request, &response);

259:         if (status.ok()) {
266:             if (response.status().code() == 0) {

                // [转换protobuf → ServiceEndpoint]

267:                 for (const auto& agent_info : response.agents()) {
268:                     ServiceEndpoint endpoint;
269:                     endpoint.host = agent_info.host();
270:                     endpoint.port = agent_info.port();
271:                     endpoint.service_name = agent_info.service_name();
272:                     endpoint.version = agent_info.version();

274:                     for (const auto& pair : agent_info.metadata()) {
275:                         endpoint.metadata[pair.first] = pair.second;
276:                     }

278:                     agents.push_back(endpoint);
279:                 }

280:                 LOG_INFO("Retrieved " + std::to_string(agents.size()) + " agents");
281:             }
282:         }

295:     return agents;
296: }
```

**使用示例**：

```cpp
// 获取所有代理
auto agents = client.getAgents();

// 分页获取
auto agents = client.getAgents("", 20, 0);  // 前20个
auto agents = client.getAgents("", 20, 20); // 21-40个
```

---

## 第5部分：unregisterAgent - 注销代理

**实现** ([rpc_client.cpp:365-418](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/rpc_client.cpp#L365-L418)):

```cpp
365: bool RpcClient::unregisterAgent(const std::string& agent_id,
366:                                const std::string& reason) {

372:     try {
        // ==== [停止心跳] ====

374:         stopHeartbeat();
            // [重要] 先停止心跳

        // [标准RPC调用]

379:         agent_communication::UnregisterAgentRequest request;
380:         request.set_agent_id(agent_id);
381:         request.set_reason(reason);

390:         grpc::Status status = stub_->UnregisterAgent(&context, request, &response);

399:             if (response.status().code() == 0) {
400:                 LOG_INFO("Agent unregistered successfully: " + agent_id);
401:                 return true;
402:             }

417:     }
418: }
```

**注意**：注销前自动停止心跳线程

---

## 第6部分：错误处理层次

### 3层错误处理

**层次1：连接检查**

```cpp
if (!connected_) {
    LOG_ERROR("Client not connected to server");
    return false;
}
```

**层次2：gRPC状态**

```cpp
grpc::Status status = stub_->Method(...);
if (!status.ok()) {
    LOG_ERROR("gRPC error: " + status.error_message());
    metrics->recordRpcError(..., "GrpcError");
    return false;
}
```

**层次3：业务状态**

```cpp
if (response.status().code() == 0) {
    // 成功
    return true;
} else {
    LOG_WARN("Business error: " + response.status().message());
    return false;
}
```

---

### 错误码示例

```
gRPC Status Code:
- OK (0)               → 网络通信成功
- DEADLINE_EXCEEDED    → 超时
- UNAVAILABLE          → 服务不可用
- UNAUTHENTICATED      → 认证失败

Business Status Code:
- 0    → 成功
- 1    → 目标代理不存在
- 2    → 内部错误
```

---

## 第7部分：超时管理

### 超时设置

**每个方法都设置超时**：

```cpp
auto deadline = std::chrono::system_clock::now() +
                std::chrono::seconds(timeout_seconds);
context.set_deadline(deadline);
```

**推荐超时时间**：

| 方法             | 超时   | 原因             |
| ---------------- | ------ | ---------------- |
| registerAgent    | 30s    | 可能需要分配资源 |
| sendMessage      | 可配置 | 根据消息大小     |
| receiveMessages  | 可配置 | 可能阻塞等待     |
| sendHeartbeat    | 10s    | 快速失败         |
| broadcastMessage | 30s    | 多目标           |

---

### 超时异常处理

```cpp
try {
    context.set_deadline(now() + 30s);
    status = stub_->Method(&context, request, &response);

    if (status.error_code() == grpc::StatusCode::DEADLINE_EXCEEDED) {
        LOG_ERROR("Request timeout");
    }
} catch (...) {
    // ...
}
```

---

## 设计亮点

### 亮点1：统一的错误处理模式

**所有方法遵循相同模式**：

- 检查连接
- try-catch包裹
- gRPC状态检查
- 业务状态检查
- 指标记录

**好处**：

- 一致性
- 可维护性

---

### 亮点2：完整的指标记录

**3种指标**：

```cpp
// 1. 请求次数 + 响应时间
metrics->recordRpcRequest("Service", "Method", duration_ms);

// 2. 响应状态码
metrics->recordRpcResponse("Service", "Method", status_code);

// 3. 错误类型
metrics->recordRpcError("Service", "Method", "ErrorType");
```

**好处**：

- 监控RPC性能
- 追踪错误率

---

### 亮点3：灵活的超时配置

**部分方法支持自定义超时**：

```cpp
bool sendMessage(..., int timeout_seconds = 30);
vector<Message> receiveMessages(..., int timeout_seconds = 30);
```

**好处**：

- 适应不同场景
- 快速失败 vs 长等待

---

## 下一部分

继续阅读：[Part 3: 流式RPC与完整总结](./08_RpcClient_Part3_Streaming.md)

本部分详细分析了7个Unary RPC方法的封装。下一部分将讲解3种流式RPC的客户端实现和模块总结。
