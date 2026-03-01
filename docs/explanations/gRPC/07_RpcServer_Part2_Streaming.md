# RpcServer RPC服务端详解 Part 2: 流式RPC详解

> 本文档详细讲解RpcServer的3种流式RPC实现：服务端流、客户端流、双向流

---

## 📦 流式RPC概述

### 流式RPC vs Unary RPC

**Unary RPC** (请求-响应):

```
Client ──Request──→ Server
Client ←─Response── Server
```

**流式RPC** (持续数据流):

```
Server Streaming:  Client ──Request──→ Server ←──Stream──
Client Streaming:  Client ──Stream──→ Server ←─Response──
Bidirectional:     Client ──Stream──↔ Server ──Stream──
```

---

## 第1部分：ListenMessages - 服务端流

### 方法签名

**定义** ([rpc_server.h:68-70](file:///Users/panyihang/Downloads/Projects/-agent-communication/include/agent_rpc/rpc_server.h#L68-L70)):

```cpp
68: grpc::Status ListenMessages(grpc::ServerContext* context,
69:                           const agent_communication::ReceiveMessageRequest* request,
70:                           grpc::ServerWriter<agent_communication::Message>* writer) override;
```

**关键参数**：

- `ServerWriter<Message>* writer`：服务端写入流

---

### 实现逐行分析

**完整实现** ([rpc_server.cpp:432-465](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/rpc_server.cpp#L432-L465)):

```cpp
432: grpc::Status AgentCommunicationServiceImpl::ListenMessages(
433:     grpc::ServerContext* context,
434:     const agent_communication::ReceiveMessageRequest* request,
435:     grpc::ServerWriter<agent_communication::Message>* writer) {

436:     try {
439:         std::lock_guard<std::mutex> lock(agents_mutex_);
440:         auto it = agent_message_queues_.find(request->agent_id());
441:         if (it == agent_message_queues_.end()) {
442:             return grpc::Status(grpc::StatusCode::NOT_FOUND, "Agent not found");
443:         }

        // ==== [持续监听] ====

446:         agent_communication::Message msg;
447:         while (context->IsCancelled() == false) {
                // [检查] 客户端是否取消

448:             if (it->second.try_pop(msg, std::chrono::milliseconds(1000))) {
                    // [阻塞] 最多等待1秒
                    // [弹出] 从队列取消息

449:                 if (!writer->Write(msg)) {
                        // [流式写入] 发送到客户端
                    450:                     break;
                            // [失败] 客户端断开，退出循环
                451:                 }
452:             }
453:         }

455:         LOG_INFO("ListenMessages stream ended for agent: " + request->agent_id());
456:         return grpc::Status::OK;

458:     } catch (const std::exception& e) {
463:         return grpc::Status(grpc::StatusCode::INTERNAL, "Internal server error");
464:     }
465: }
```

---

### 工作流程

```mermaid
sequenceDiagram
    participant Client as Agent Client
    participant Server as RpcServer
    participant Queue as MessageQueue

    Client->>Server: ListenMessages(agent_id="agent_001")
    activate Server

    loop 持续监听
        Server->>Queue: try_pop(msg, 1000ms)
        alt 有消息
            Queue-->>Server: msg
            Server->>Client: Stream Write(msg)
        else 超时
            Queue-->>Server: timeout
            Note over Server: 继续等待
        end

        alt 客户端取消
            Client->>Server: Cancel()
            Server-->>Client: Stream End
            deactivate Server
        end
    end
```

---

### 使用示例

**客户端代码**：

```cpp
// 创建请求
agent_communication::ReceiveMessageRequest request;
request.set_agent_id("agent_001");

// 创建流读取器
auto reader = stub->ListenMessages(&context, request);

// 持续读取消息
agent_communication::Message msg;
while (reader->Read(&msg)) {
    std::cout << "Received: " << msg.content() << std::endl;

    // 处理消息...
}

// 流结束
grpc::Status status = reader->Finish();
```

**好处**：

- ✅ 实时推送：服务端有消息立即推送
- ✅ 节省资源：无需轮询
- ✅ 长连接：保持连接直到客户端取消

---

## 第2部分：BatchSendMessages - 客户端流

### 方法签名

**定义** ([rpc_server.h:72-74](file:///Users/panyihang/Downloads/Projects/-agent-communication/include/agent_rpc/rpc_server.h#L72-L74)):

```cpp
72: grpc::Status BatchSendMessages(grpc::ServerContext* context,
73:                              grpc::ServerReader<agent_communication::SendMessageRequest>* reader,
74:                              agent_communication::SendMessageResponse* response) override;
```

**关键参数**：

- `ServerReader<SendMessageRequest>* reader`：服务端读取流

---

### 实现逐行分析

**完整实现** ([rpc_server.cpp:467-510](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/rpc_server.cpp#L467-L510)):

```cpp
467: grpc::Status AgentCommunicationServiceImpl::BatchSendMessages(
468:     grpc::ServerContext* context,
469:     grpc::ServerReader<agent_communication::SendMessageRequest>* reader,
470:     agent_communication::SendMessageResponse* response) {

471:     try {
474:         agent_communication::SendMessageRequest request;
475:         int success_count = 0;
476:         int total_count = 0;

        // ==== [持续读取] ====

478:         while (reader->Read(&request)) {
                // [流式读取] 客户端发送的每个请求

479:             total_count++;

            // ==== [处理每条消息] ====

481:             agent_communication::Message message = request.message();
482:             message.set_id(generateMessageId());
483:             message.set_timestamp(...);

486:             if (sendMessageToAgent(request.target_agent(), message)) {
487:                 success_count++;
488:             }
489:         }

        // ==== [返回统计] ====

491:         response->mutable_status()->set_code(0);
492:         response->mutable_status()->set_message("Success");
493:         response->set_message_id("batch_" + std::to_string(total_count));

497:         LOG_INFO("Batch send completed: " + std::to_string(success_count) +
498:                  "/" + std::to_string(total_count) + " messages sent");
499:         return grpc::Status::OK;

509:     }
510: }
```

---

### 工作流程

```mermaid
sequenceDiagram
    participant Client as Agent Client
    participant Server as RpcServer

    Client->>Server: BatchSendMessages (开始流)
    activate Server

    loop 批量发送
        Client->>Server: Stream Write(msg1)
        Server->>Server: sendMessageToAgent(msg1)
        Client->>Server: Stream Write(msg2)
        Server->>Server: sendMessageToAgent(msg2)
        Client->>Server: Stream Write(msg3)
        Server->>Server: sendMessageToAgent(msg3)
    end

    Client->>Server: Stream Done
    Server-->>Client: Response {success: 2, total: 3}
    deactivate Server
```

---

### 使用示例

**客户端代码**：

```cpp
agent_communication::SendMessageResponse response;
auto writer = stub->BatchSendMessages(&context, &response);

// 批量发送
for (int i = 0; i < 100; ++i) {
    agent_communication::SendMessageRequest req;
    req.set_target_agent("agent_" + std::to_string(i % 10));
    req.mutable_message()->set_content("Message " + std::to_string(i));

    if (!writer->Write(req)) {
        break;  // 写入失败
    }
}

// 结束流并获取响应
writer->WritesDone();
grpc::Status status = writer->Finish();

std::cout << "Sent " << response.message_id() << std::endl;
```

**好处**：

- ✅ 批量处理：减少网络往返
- ✅ 流式发送：无需一次性加载所有数据到内存
- ✅ 高效传输：单个连接传输大量数据

---

## 第3部分：RealTimeCommunication - 双向流

### 方法签名

**定义** ([rpc_server.h:76-78](file:///Users/panyihang/Downloads/Projects/-agent-communication/include/agent_rpc/rpc_server.h#L76-L78)):

```cpp
76: grpc::Status RealTimeCommunication(grpc::ServerContext* context,
77:                                  grpc::ServerReaderWriter<agent_communication::Message,
78:                                                          agent_communication::Message>* stream) override;
```

**关键参数**：

- `ServerReaderWriter<Message, Message>* stream`：双向流

---

### 实现逐行分析

**完整实现** ([rpc_server.cpp:512-546](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/rpc_server.cpp#L512-L546)):

```cpp
512: grpc::Status AgentCommunicationServiceImpl::RealTimeCommunication(
513:     grpc::ServerContext* context,
514:     grpc::ServerReaderWriter<agent_communication::Message,
515:                              agent_communication::Message>* stream) {

516:     try {
519:         agent_communication::Message message;

        // ==== [持续读写] ====

522:         while (stream->Read(&message)) {
                // [读取] 客户端发送的消息

            // ==== [处理消息] ====

524:             message.set_timestamp(...);
                    // [更新] 服务器时间戳

            // ==== [广播] ====

528:             broadcastMessage(message, {});
                    // [转发] 广播给所有其他代理

            // ==== [回写确认] ====

531:             if (!stream->Write(message)) {
                    // [流式写入] 回写消息确认
532:                 break;
                    // [失败] 客户端断开
533:             }
534:         }

536:         LOG_INFO("RealTimeCommunication stream ended");
537:         return grpc::Status::OK;

544:     }
546: }
```

---

### 工作流程

```mermaid
sequenceDiagram
    participant ClientA as Agent A
    participant Server as RpcServer
    participant ClientB as Agent B
    participant ClientC as Agent C

    ClientA->>Server: RealTimeCommunication (开始)
    ClientB->>Server: RealTimeCommunication (开始)
    ClientC->>Server: RealTimeCommunication (开始)

    activate Server

    ClientA->>Server: Stream Write(msgA)
    Server->>Server: broadcastMessage(msgA)
    Server->>ClientB: Stream Write(msgA)
    Server->>ClientC: Stream Write(msgA)
    Server-->>ClientA: Stream Write(msgA) (确认)

    ClientB->>Server: Stream Write(msgB)
    Server->>Server: broadcastMessage(msgB)
    Server->>ClientA: Stream Write(msgB)
    Server->>ClientC: Stream Write(msgB)
    Server-->>ClientB: Stream Write(msgB) (确认)

    deactivate Server
```

---

### 使用示例

**客户端代码**：

```cpp
auto stream = stub->RealTimeCommunication(&context);

// 创建读写线程
std::thread read_thread([&]() {
    agent_communication::Message msg;
    while (stream->Read(&msg)) {
        std::cout << "Received: " << msg.content() << std::endl;
    }
});

std::thread write_thread([&]() {
    for (int i = 0; i < 10; ++i) {
        agent_communication::Message msg;
        msg.set_content("Message " + std::to_string(i));

        if (!stream->Write(msg)) {
            break;
        }

        std::this_thread::sleep_for(std::chrono::seconds(1));
    }

    stream->WritesDone();
});

read_thread.join();
write_thread.join();

grpc::Status status = stream->Finish();
```

**好处**：

- ✅ 实时双向：客户端和服务端同时读写
- ✅ 聊天场景：适合实时通信、多人聊天
- ✅ 灵活：无固定的请求-响应模式

---

## 第4部分：3种流式RPC对比

### 对比表

| 维度         | Server Streaming | Client Streaming   | Bidirectional         |
| ------------ | ---------------- | ------------------ | --------------------- |
| **请求**     | 单个             | 流                 | 流                    |
| **响应**     | 流               | 单个               | 流                    |
| **连接方向** | Server → Client  | Client → Server    | 双向                  |
| **使用场景** | 消息推送、日志流 | 批量上传、文件上传 | 聊天、实时协作        |
| **实现方法** | ListenMessages   | BatchSendMessages  | RealTimeCommunication |
| **复杂度**   | 中               | 中                 | 高                    |

---

### 选择建议

**决策树**：

```
需要流式传输吗?
  ├─ 否 → Unary RPC (SendMessage, BroadcastMessage)
  └─ 是 →
       ├─ 只需服务端推送 → Server Streaming (ListenMessages)
       ├─ 只需客户端批量发送 → Client Streaming (BatchSendMessages)
       └─ 需要双向实时通信 → Bidirectional (RealTimeCommunication)
```

---

## 设计亮点

### 亮点1：队列 + 流结合

**ListenMessages**：

```cpp
while (!context->IsCancelled()) {
    if (queue.try_pop(msg, 1000ms)) {
        writer->Write(msg);  // 流式发送
    }
}
```

**好处**：

- 消息队列解耦生产者/消费者
- 流式传输实时推送

---

### 亮点2：超时机制

```cpp
try_pop(msg, std::chrono::milliseconds(1000))
```

**为什么1秒超时？**

- 避免长时间阻塞
- 定期检查`context->IsCancelled()`
- 及时响应客户端取消

---

### 亮点3：广播 + 双向流

**RealTimeCommunication**：

```cpp
while (stream->Read(&msg)) {
    broadcastMessage(msg, {});  // 广播给其他人
    stream->Write(msg);         // 回写确认
}
```

**实现效果**：

- 多人聊天室
- 所有参与者同步接收消息

---

## 下一部分

继续阅读：[Part 3: HealthService与RpcServer管理](./07_RpcServer_Part3_Management.md)

本部分详细分析了3种流式RPC的实现。下一部分将讲解HealthServiceImpl健康检查服务和RpcServer服务器管理类。
