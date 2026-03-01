# RpcClient RPC客户端详解 Part 3: 流式RPC与总结

> 本文档是RpcClient模块的最后部分，包含3种流式RPC的客户端实现和完整总结

---

## 📦 流式RPC客户端实现

### 流式RPC vs Unary RPC

**客户端角度**：

| 类型                 | 读取     | 写入     | 使用场景     |
| -------------------- | -------- | -------- | ------------ |
| **Unary**            | 一次     | 一次     | 普通请求     |
| **Server Streaming** | 循环读取 | 一次     | 监听推送     |
| **Client Streaming** | 一次     | 循环写入 | 批量上传     |
| **Bidirectional**    | 循环读取 | 循环写入 | 实时双向通信 |

---

## 第1部分：listenMessages - 服务端流

### 方法签名

**定义** ([rpc_client.h:56-59](file:///Users/panyihang/Downloads/Projects/-agent-communication/include/agent_rpc/rpc_client.h#L56-L59)):

```cpp
56: void listenMessages(const std::string& agent_id,
57:                    MessageHandler handler,
58:                    int max_messages = 10,
59:                    int timeout_seconds = 30);
```

---

### 实现分析

**完整实现** ([rpc_client.cpp:457-493](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/rpc_client.cpp#L457-L493)):

```cpp
457: void RpcClient::listenMessages(const std::string& agent_id,
458:                               MessageHandler handler,
459:                               int max_messages,
460:                               int timeout_seconds) {

467:         agent_communication::ReceiveMessageRequest request;
468:         request.set_agent_id(agent_id);
469:         request.set_max_messages(max_messages);
470:         request.set_timeout_seconds(timeout_seconds);

472:         grpc::ClientContext context;
473:         auto deadline = std::chrono::system_clock::now() +
474:                        std::chrono::seconds(timeout_seconds);
475:         context.set_deadline(deadline);

        // ==== [创建流读取器] ====

476:         agent_communication::Message message;
477:         auto reader = stub_->ListenMessages(&context, request);

        // ==== [循环读取] ====

479:         while (reader->Read(&message)) {
480:             if (handler) {
481:                 handler(message);
                    // [回调] 处理每条消息
482:             }
483:         }

        // ==== [结束流] ====

485:         grpc::Status status = reader->Finish();
486:         if (!status.ok()) {
487:             LOG_ERROR("ListenMessages stream error: " + status.error_message());
488:         }

492:     }
493: }
```

---

### 使用示例

```cpp
client.listenMessages("agent_001", [](const auto& msg) {
    std::cout << "Received: " << msg.content() << std::endl;
    // 处理消息...
});

// 流结束后才会返回
```

**特点**：

- 阻塞直到流结束
- 每收到一条消息就调用回调
- 适合长时间监听

---

## 第2部分：batchSendMessages - 客户端流

### 实现分析

**完整实现** ([rpc_client.cpp:495-543](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/rpc_client.cpp#L495-L543)):

```cpp
495: bool RpcClient::batchSendMessages(
496:     const std::vector<agent_communication::SendMessageRequest>& requests) {

505:         grpc::ClientContext context;
506:         auto deadline = std::chrono::system_clock::now() +
507:                        std::chrono::seconds(60);
508:         context.set_deadline(deadline);

509:         agent_communication::SendMessageResponse response;

        // ==== [创建流写入器] ====

510:         auto writer = stub_->BatchSendMessages(&context, &response);

        // ==== [循环写入] ====

512:         for (const auto& request : requests) {
513:             if (!writer->Write(request)) {
514:                 LOG_ERROR("Failed to write batch request");
515:                 break;
516:             }
517:         }

        // ==== [结束流] ====

519:         writer->WritesDone();
520:         grpc::Status status = writer->Finish();

        // ==== [检查结果] ====

522:         if (status.ok()) {
529:             LOG_INFO("Batch send completed: " + response.message_id());
530:             return response.status().code() == 0;
531:         } else {
532:             LOG_ERROR("Batch send error: " + status.error_message());
533:             return false;
534:         }

542:     }
543: }
```

---

### 使用示例

```cpp
std::vector<agent_communication::SendMessageRequest> requests;

// 准备100条消息
for (int i = 0; i < 100; ++i) {
    agent_communication::SendMessageRequest req;
    req.set_target_agent("agent_" + std::to_string(i % 10));
    req.mutable_message()->set_content("Message " + std::to_string(i));
    requests.push_back(req);
}

// 批量发送
bool success = client.batchSendMessages(requests);
```

**好处**：

- 单个连接发送大量消息
- 减少网络往返
- 提高吞吐量

---

## 第3部分：RealTimeCommunication - 双向流

### 启动实时通信

**方法签名** ([rpc_client.h:65-67](file:///Users/panyihang/Downloads/Projects/-agent-communication/include/agent_rpc/rpc_client.h#L65-L67)):

```cpp
65: void startRealTimeCommunication(const std::string& agent_id,
66:                                MessageHandler incoming_handler,
67:                                std::function<void()> connection_handler = nullptr);
```

**实现** ([rpc_client.cpp:545-563](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/rpc_client.cpp#L545-L563)):

```cpp
545: void RpcClient::startRealTimeCommunication(const std::string& agent_id,
546:                                           MessageHandler incoming_handler,
547:                                           std::function<void()> connection_handler) {

548:     if (real_time_running_) {
549:         LOG_WARN("Real-time communication already running");
550:         return;
551:     }

553:     real_time_running_ = true;
554:     message_handler_ = incoming_handler;

    // ==== [启动线程] ====

556:     real_time_thread_ = std::thread([this, agent_id, connection_handler]() {
557:         realTimeCommunicationLoop();
558:     });

    // ==== [回调通知] ====

560:     if (connection_handler) {
561:         connection_handler();
            // [通知] 连接已建立
562:     }
563: }
```

---

### 双向流循环

**实现** ([rpc_client.cpp:679-711](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/rpc_client.cpp#L679-L711)):

```cpp
679: void RpcClient::realTimeCommunicationLoop() {
680:     try {
681:         grpc::ClientContext context;

        // ==== [创建双向流] ====

682:         real_time_stream_ = stub_->RealTimeCommunication(&context);

        // ==== [发送线程] ====

685:         std::thread send_thread([this]() {
686:             agent_communication::Message message;
687:             while (real_time_running_) {
688:                 // 这里可以实现消息发送逻辑
689:                 std::this_thread::sleep_for(std::chrono::milliseconds(100));
690:             }
691:         });

        // ==== [接收循环] ====

694:         agent_communication::Message message;
695:         while (real_time_running_ && real_time_stream_->Read(&message)) {
696:             if (message_handler_) {
697:                 message_handler_(message);
                    // [回调] 处理接收到的消息
698:             }
699:         }

        // ==== [清理] ====

701:         send_thread.join();
702:         grpc::Status status = real_time_stream_->Finish();

704:         if (!status.ok()) {
705:             LOG_ERROR("Real-time communication error: " + status.error_message());
706:         }

710:     }
711: }
```

---

### 停止实时通信

**实现** ([rpc_client.cpp:565-580](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/rpc_client.cpp#L565-L580)):

```cpp
565: void RpcClient::stopRealTimeCommunication() {
566:     if (real_time_running_) {
567:         real_time_running_ = false;

        // ==== [关闭流] ====

569:         std::lock_guard<std::mutex> lock(real_time_mutex_);
570:         if (real_time_stream_) {
571:             real_time_stream_->WritesDone();
                // [结束] 写入
572:         }

        // ==== [等待线程] ====

574:         if (real_time_thread_.joinable()) {
575:             real_time_thread_.join();
576:         }

578:         LOG_INFO("Real-time communication stopped");
579:     }
580: }
```

---

### 使用示例

```cpp
// 启动实时通信
client.startRealTimeCommunication(
    "agent_001",

    // 接收消息回调
    [](const auto& msg) {
        std::cout << "Real-time message: " << msg.content() << std::endl;
    },

    // 连接建立回调
    []() {
        std::cout << "Real-time connection established" << std::endl;
    }
);

// 运行一段时间...
std::this_thread::sleep_for(std::chrono::minutes(5));

// 停止
client.stopRealTimeCommunication();
```

---

## 第10部分：总结与展望

### 10.1 核心要点回顾

1. **连接管理**：
   - connect/disconnect
   - 自动重连（5次，指数退避）
   - Channel和Stub管理

2. **心跳机制**：
   - registerAgent后自动启动
   - 心跳失败自动重连
   - 30秒间隔

3. **10个RPC方法**：
   - 7个Unary：sendMessage, receiveMessages, broadcastMessage, getAgents, registerAgent, unregisterAgent, sendHeartbeat
   - 3个Streaming：listenMessages, batchSendMessages, realTimeCommunication

4. **关键特性**：
   - 统一错误处理模式
   - 完整指标记录
   - 灵活超时配置

---

### 10.2 已识别的问题和改进建议

#### 问题1：realTimeCommunicationLoop发送线程空转

**当前** ([rpc_client.cpp:685-691](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/rpc_client.cpp#L685-L691)):

```cpp
std::thread send_thread([this]() {
    agent_communication::Message message;
    while (real_time_running_) {
        // 这里可以实现消息发送逻辑
        std::this_thread::sleep_for(std::chrono::milliseconds(100));
    }
});
```

**问题**：发送线程什么都不做

**改进**：

```cpp
// 添加发送队列
std::queue<agent_communication::Message> send_queue_;
std::mutex send_queue_mutex_;
std::condition_variable send_queue_cv_;

// 提供发送接口
void sendRealTimeMessage(const Message& msg) {
    std::lock_guard<std::mutex> lock(send_queue_mutex_);
    send_queue_.push(msg);
    send_queue_cv_.notify_one();
}

// 发送线程
std::thread send_thread([this]() {
    while (real_time_running_) {
        std::unique_lock<std::mutex> lock(send_queue_mutex_);
        send_queue_cv_.wait(lock, [this] {
            return !send_queue_.empty() || !real_time_running_;
        });

        if (!send_queue_.empty()) {
            auto msg = send_queue_.front();
            send_queue_.pop();
            lock.unlock();

            real_time_stream_->Write(msg);
        }
    }
});
```

---

#### 问题2：reconnect()没有被主动调用

**当前**：reconnect()只在heartbeatLoop中被调用

**改进**：在其他RPC方法失败时也尝试重连

```cpp
bool RpcClient::sendMessage(...) {
    try {
        grpc::Status status = stub_->SendMessage(...);

        if (!status.ok()) {
            if (status.error_code() == grpc::StatusCode::UNAVAILABLE) {
                // 尝试重连
                if (reconnect()) {
                    // 重试一次
                    status = stub_->SendMessage(...);
                }
            }
        }
    }
}
```

---

#### 问题3：没有连接状态监听

**需求**：监听连接状态变化

**改进**：

```cpp
enum class ConnectionState {
    DISCONNECTED,
    CONNECTING,
    CONNECTED,
    RECONNECTING
};

class RpcClient {
    std::function<void(ConnectionState)> connection_state_handler_;

    void setConnectionStateHandler(std::function<void(ConnectionState)> handler) {
        connection_state_handler_ = handler;
    }

    void notifyConnectionState(ConnectionState state) {
        if (connection_state_handler_) {
            connection_state_handler_(state);
        }
    }
};

// 使用
client.setConnectionStateHandler([](ConnectionState state) {
    switch (state) {
        case CONNECTED:
            std::cout << "Connected!" << std::endl;
            break;
        case DISCONNECTED:
            std::cout << "Disconnected" << std::endl;
            break;
        //...
    }
});
```

---

### 10.3 扩展方向

#### 1. 支持多服务器

```cpp
class RpcClient {
    std::vector<std::string> server_addresses_;
    int current_server_index_ = 0;

    bool connectNext() {
        current_server_index_ = (current_server_index_ + 1) % server_addresses_.size();
        return connect(server_addresses_[current_server_index_]);
    }
};
```

#### 2. 请求重试

```cpp
template<typename Func>
bool retryOnFailure(Func&& func, int max_retries = 3) {
    for (int i = 0; i < max_retries; ++i) {
        if (func()) {
            return true;
        }
        std::this_thread::sleep_for(std::chrono::seconds(i + 1));
    }
    return false;
}

// 使用
bool success = retryOnFailure([&]() {
    return client.sendMessage(msg, "agent_001");
}, 3);
```

#### 3. 连接池

```cpp
class RpcClientPool {
    std::vector<std::unique_ptr<RpcClient>> clients_;
    std::queue<RpcClient*> available_;
    std::mutex mutex_;

    RpcClient* acquire() {
        std::lock_guard<std::mutex> lock(mutex_);
        if (available_.empty()) {
            auto client = std::make_unique<RpcClient>();
            client->connect(server_address_);
            auto ptr = client.get();
            clients_.push_back(std::move(client));
            return ptr;
        } else {
            auto client = available_.front();
            available_.pop();
            return client;
        }
    }

    void release(RpcClient* client) {
        std::lock_guard<std::mutex> lock(mutex_);
        available_.push(client);
    }
};
```

---

## 文档导航

本RpcClient模块讲解共3个部分：

1. **[Part 1: 模块定位与核心机制](./08_RpcClient_Part1_Connection.md)**
   - 问题背景、模块职责
   - 类架构、成员变量详解
   - 连接管理（connect、disconnect、reconnect）
   - 心跳机制（自动启动、自动重连）

2. **[Part 2: Unary RPC方法封装](./08_RpcClient_Part2_Unary.md)**
   - 7个Unary方法详解
   - 统一错误处理模式
   - 超时管理战略
   - 指标记录机制

3. **[Part 3: 流式RPC与总结](./08_RpcClient_Part3_Streaming.md)** (本文档)
   - listenMessages（服务端流）
   - batchSendMessages（客户端流）
   - RealTimeCommunication（双向流）
   - 3个改进建议
   - 扩展方向

---

## 检查清单

- ✅ 第1部分：模块定位
- ✅ 第2部分：核心概念（连接、心跳）
- ✅ 第3部分：详细类设计
- ✅ 第4部分：实现原理（逐行分析）
- ✅ 第5部分：使用场景与示例
- ✅ 第6部分：设计模式（自动重连、指数退避）
- ✅ 第9部分：问题诊断（3个已识别问题）
- ✅ 第10部分：总结展望

---

**文档完成时间**：2026-02-09  
**对应代码**：Agent-Communication RpcClient模块  
**相关文件**：

- [rpc_client.h](file:///Users/panyihang/Downloads/Projects/-agent-communication/include/agent_rpc/rpc_client.h)
- [rpc_client.cpp](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/rpc_client.cpp)

**下一模块**：根据学习路径，接下来应该学习**RpcFramework（框架主类）**模块，它整合所有组件提供统一入口。
