# MCP 后台异步通知机制详解

**创建日期**: 2026-02-04  
**主题**: MCPClient 后台通知线程架构

**相关代码**: `mcp/src/mcp_client.cpp`, `mcp/include/agent_rpc/mcp/mcp_client.h`

---

## 📋 目录

1. [概述](#1️⃣-概述)
2. [架构设计](#2️⃣-架构设计)
3. [通知线程实现](#3️⃣-通知线程实现)
4. [生产者-消费者模式](#4️⃣-生产者-消费者模式)
5. [线程同步机制](#5️⃣-线程同步机制)
6. [完整工作流程](#6️⃣-完整工作流程)

---

## 1️⃣ 概述

### 1.1 为什么需要后台通知？

MCP Server 可以主动向客户端发送通知（notifications），这些通知不是对某个请求的响应，而是服务器主动推送的消息。

**典型场景**:

- **插件事件通知**: 插件完成长时间任务后通知客户端
- **状态变化通知**: 服务器状态改变（如工具列表更新）
- **日志消息**: 服务器发送调试或错误日志

**问题**：主线程可能正在执行其他操作（如发送请求、处理响应），无法及时接收通知。

**解决方案**：创建**独立的后台线程**持续监听 MCP Server 的 stdout，接收并处理通知。

---

### 1.2 通知 vs 响应

```json
// 响应（Response）- 有 id 字段
{
  "jsonrpc": "2.0",
  "id": "call_tool_1738712345",
  "result": {
    "content": [{"type": "text", "text": "Hello"}]
  }
}

// 通知（Notification）- 无 id 字段
{
  "jsonrpc": "2.0",
  "method": "notifications/message",
  "params": {
    "pluginName": "weather",
    "notification": "Data updated"
  }
}
```

**区分标准**:

- **响应**: 包含 `id` 字段（对应某个请求）
- **通知**: 无 `id` 字段，包含 `method` 字段

---

## 2️⃣ 架构设计

### 2.1 整体架构⭐⭐⭐

```mermaid
flowchart TB
    subgraph Main["主线程"]
        App[AI应用]
        Client[MCPClient]
        Queue[响应队列<br/>response_queue_]
    end

    subgraph Background["后台线程"]
        NotifyThread[通知处理线程<br/>processNotificationsStdio]
        Buffer[读取缓冲<br/>char buffer[4096]]
    end

    subgraph Server["MCP Server进程"]
        ServerProc[MCP Server]
        Stdout[stdout管道]
    end

    App -->|callTool| Client
    Client -->|发送请求<br/>stdin| ServerProc

    ServerProc -->|响应/通知<br/>stdout| Stdout

    Stdout -->|read| NotifyThread
    NotifyThread -->|解析| Buffer

    NotifyThread -->|响应| Queue
    NotifyThread -->|通知| Callback[notification_callback_]

    Queue -->|receiveResponse| Client
    Client -->|返回结果| App

    style NotifyThread fill:#fc9,stroke:#f66,stroke-width:3px
    style Queue fill:#9cf
    style Callback fill:#9f9
```

---

### 2.2 关键数据结构

```cpp
class MCPClient {
private:
    // ====================================================================
    // 通知线程相关
    // ====================================================================

    // 1️⃣ 线程对象
    std::thread notification_thread_;           // 后台通知处理线程

    // 2️⃣ 运行状态标志
    std::atomic<bool> connected_{false};        // 连接状态
    std::atomic<bool> running_{false};          // 运行状态（控制线程循环）

    // 3️⃣ 响应队列（生产者-消费者）
    std::queue<MCPResponse> response_queue_;    // 响应队列
    std::mutex queue_mutex_;                    // 队列互斥锁
    std::condition_variable queue_cv_;          // 条件变量（用于唤醒）

    // 4️⃣ 通知回调
    std::function<void(const std::string&, const std::string&)> notification_callback_;

    // 5️⃣ STDIO管道
    int stdout_pipe_{-1};                       // MCP Server stdout 管道
};
```

---

## 3️⃣ 通知线程实现

### 3.1 线程启动⭐⭐⭐

**代码位置**: `mcp_client.cpp` 第 40-70 行

```cpp
bool MCPClient::connect(const MCPConnectionConfig& config) {
    transport_type_ = config.transport;

    if (transport_type_ == MCPTransportType::STDIO) {
        server_path_ = config.server_path;
        server_args_ = config.server_args;

        // ====================================================================
        // 步骤1: 启动 MCP Server 子进程
        // ====================================================================
        if (!startMCPServer()) {  // fork/exec 创建子进程
            LOG_ERROR("Failed to start MCP server");
            return false;
        }

        // ====================================================================
        // 步骤2: 设置连接和运行标志
        // ====================================================================
        connected_ = true;   // 标记已连接
        running_ = true;     // 启动线程循环

        // ====================================================================
        // 步骤3: 创建后台通知线程 ⭐
        // ====================================================================
        notification_thread_ = std::thread([this]() {
            processNotificationsStdio();  // 线程函数
        });

        LOG_INFO("MCP client connected to server (STDIO): " + server_path_);
        return true;
    }

    // ... SSE 模式类似 ...
}
```

**关键点**:

1. **Lambda表达式**: `[this]()` 捕获 `this` 指针
2. **立即执行**: 线程创建后立即开始运行
3. **Detached vs Joinable**: 默认 joinable（需要在 `disconnect()` 中 `join()`）

---

### 3.2 通知处理函数⭐⭐⭐

**代码位置**: `mcp_client.cpp` 第 434-498 行

```cpp
void MCPClient::processNotificationsStdio() {
    // ====================================================================
    // 前置检查
    // ====================================================================
    if (stdout_pipe_ == -1) {
        LOG_ERROR("MCP server stdout pipe not available");
        return;
    }

    // ====================================================================
    // 缓冲区
    // ====================================================================
    char buffer[4096];           // 读取缓冲区（4KB）
    std::string line;            // 累积的行数据

    // ====================================================================
    // 主循环：持续读取 stdout
    // ====================================================================
    while (running_) {  // ← running_ = true 时持续运行

        // 1️⃣ 从管道读取数据
        ssize_t bytes_read = read(stdout_pipe_, buffer, sizeof(buffer) - 1);

        if (bytes_read > 0) {
            // ================================================================
            // 情况1: 成功读取数据
            // ================================================================

            buffer[bytes_read] = '\0';  // 添加字符串终止符
            line += buffer;              // 累积到 line

            // 2️⃣ 处理完整的行（以 \n 分隔）
            size_t pos = 0;
            while ((pos = line.find('\n')) != std::string::npos) {
                std::string message = line.substr(0, pos);  // 提取一行
                line.erase(0, pos + 1);                      // 删除已处理的行

                if (!message.empty()) {
                    // 3️⃣ 解析 JSON-RPC 消息
                    MCPResponse response = parseJSONRPCResponse(message);

                    // ============================================================
                    // 4️⃣ 区分通知和响应
                    // ============================================================

                    // 通知：id 为空 && error 不为空（这里的判断逻辑可能需要调整）
                    if (response.id.empty() && !response.error.empty()) {
                        // ====================================================
                        // 这是一个通知
                        // ====================================================

                        if (notification_callback_) {
                            // 解析通知内容
                            try {
                                Json::Value root;
                                Json::Reader reader;
                                if (reader.parse(message, root)) {
                                    std::string method = root["method"].asString();

                                    // 处理 notifications/message 类型
                                    if (method == "notifications/message") {
                                        const Json::Value& params = root["params"];
                                        std::string plugin_name = params["pluginName"].asString();
                                        std::string notification = params["notification"].asString();

                                        // 5️⃣ 调用回调函数
                                        notification_callback_(plugin_name, notification);
                                    }
                                }
                            } catch (const std::exception& e) {
                                LOG_WARN("Failed to parse notification: " + std::string(e.what()));
                            }
                        }
                    } else {
                        // ====================================================
                        // 这是一个响应
                        // ====================================================

                        // 6️⃣ 放入响应队列（生产者）
                        {
                            std::lock_guard<std::mutex> lock(queue_mutex_);
                            response_queue_.push(response);
                            queue_cv_.notify_one();  // 唤醒等待的消费者
                        }
                    }
                }
            }

        } else if (bytes_read == 0) {
            // ================================================================
            // 情况2: 管道关闭（EOF）
            // ================================================================
            LOG_WARN("MCP server stdout pipe closed");
            break;  // 退出循环

        } else {
            // ================================================================
            // 情况3: 读取错误
            // ================================================================
            if (errno != EAGAIN && errno != EWOULDBLOCK) {
                LOG_ERROR("Error reading from MCP server stdout");
                break;  // 退出循环
            }
            // EAGAIN/EWOULDBLOCK: 非阻塞模式下暂无数据，继续循环
        }
    }

    // 线程结束
    LOG_INFO("Notification thread stopped");
}
```

---

### 3.3 线程停止

**代码位置**: `mcp_client.cpp` `disconnect()` 方法

```cpp
void MCPClient::disconnect() {
    if (!connected_) {
        return;
    }

    // ====================================================================
    // 步骤1: 停止线程循环
    // ====================================================================
    running_ = false;  // ← 触发 while(running_) 退出
    connected_ = false;

    // ====================================================================
    // 步骤2: 等待线程结束
    // ====================================================================
    if (notification_thread_.joinable()) {
        notification_thread_.join();  // 阻塞等待线程完成
    }

    // ====================================================================
    // 步骤3: 清理资源
    // ====================================================================
    if (stdout_pipe_ != -1) {
        close(stdout_pipe_);
        stdout_pipe_ = -1;
    }

    if (stdin_pipe_ != -1) {
        close(stdin_pipe_);
        stdin_pipe_ = -1;
    }

    // 停止 MCP Server 子进程
    stopMCPServer();

    LOG_INFO("MCP client disconnected");
}
```

---

## 4️⃣ 生产者-消费者模式

### 4.1 模式概述

**生产者**: 通知线程（`processNotificationsStdio`）  
**消费者**: 主线程（`receiveResponse`）  
**缓冲区**: `response_queue_`（共享队列）

```mermaid
sequenceDiagram
    participant Producer as 生产者<br/>(通知线程)
    participant Queue as 响应队列<br/>response_queue_
    participant Consumer as 消费者<br/>(主线程)

    Note over Producer: 读取 stdout
    Producer->>Producer: 解析 JSON-RPC
    Producer->>Producer: 判断：响应

    Producer->>Queue: 1. lock(queue_mutex_)
    activate Queue
    Producer->>Queue: 2. response_queue_.push(response)
    Producer->>Queue: 3. queue_cv_.notify_one()
    Producer->>Queue: 4. unlock(queue_mutex_)
    deactivate Queue

    Note over Consumer: 等待响应
    Consumer->>Queue: 1. lock(queue_mutex_)
    activate Queue
    Consumer->>Queue: 2. queue_cv_.wait(...)
    Note over Consumer: 阻塞等待

    Queue-->>Consumer: 3. 被唤醒
    Consumer->>Queue: 4. response_queue_.front()
    Consumer->>Queue: 5. response_queue_.pop()
    Consumer->>Queue: 6. unlock(queue_mutex_)
    deactivate Queue

    Consumer->>Consumer: 处理响应
```

---

### 4.2 生产者代码⭐

**通知线程：放入队列**

```cpp
// 在 processNotificationsStdio() 中
// 6️⃣ 放入响应队列（生产者）
{
    std::lock_guard<std::mutex> lock(queue_mutex_);  // RAII 自动锁
    response_queue_.push(response);                  // 放入队列
    queue_cv_.notify_one();                          // 唤醒一个等待的线程
}  // lock 自动释放
```

**关键点**:

- `std::lock_guard`: RAII 方式自动管理锁
- `notify_one()`: 唤醒一个等待的消费者（如果有）

---

### 4.3 消费者代码⭐

**主线程：从队列取出**

```cpp
MCPResponse MCPClient::receiveResponse() {
    MCPResponse response;

    // ====================================================================
    // 等待队列非空
    // ====================================================================
    {
        std::unique_lock<std::mutex> lock(queue_mutex_);  // 可手动解锁

        // wait 直到队列非空
        queue_cv_.wait(lock, [this]() {
            return !response_queue_.empty();  // 条件满足时返回
        });

        // 此时队列非空，取出响应
        response = response_queue_.front();
        response_queue_.pop();

    }  // lock 自动释放

    return response;
}
```

**关键点**:

- `std::unique_lock`: 允许手动 `lock()/unlock()`
- `queue_cv_.wait(lock, predicate)`:
  - 阻塞等待，直到条件满足
  - 自动释放锁，等待被唤醒
  - 被唤醒后重新获取锁，检查条件

---

## 5️⃣ 线程同步机制

### 5.1 互斥锁 (Mutex)

**作用**: 保护共享资源 `response_queue_`，防止竞态条件

```cpp
std::mutex queue_mutex_;  // 保护 response_queue_
```

**使用方式**:

```cpp
// 写入（生产者）
{
    std::lock_guard<std::mutex> lock(queue_mutex_);  // 自动锁
    response_queue_.push(response);
}  // 自动解锁

// 读取（消费者）
{
    std::unique_lock<std::mutex> lock(queue_mutex_);  // 可手动锁
    // ... 操作队列 ...
}  // 自动解锁
```

---

### 5.2 条件变量 (Condition Variable)

**作用**: 线程间通信，避免忙等待

```cpp
std::condition_variable queue_cv_;
```

**工作原理**:

```cpp
// 生产者：通知消费者
queue_cv_.notify_one();  // 唤醒一个等待的线程

// 消费者：等待通知
queue_cv_.wait(lock, []{ return !response_queue_.empty(); });
```

**内部流程**:

1. 消费者调用 `wait()` → 释放锁 → 进入等待状态
2. 生产者获取锁 → 放入数据 → `notify_one()` → 释放锁
3. 消费者被唤醒 → 重新获取锁 → 检查条件 → 继续执行

---

### 5.3 原子变量 (Atomic)

**作用**: 线程安全的标志读写，无需锁

```cpp
std::atomic<bool> running_{false};
std::atomic<bool> connected_{false};
```

**使用场景**:

```cpp
// 主线程：设置标志
running_ = false;  // 原子写入

// 通知线程：检查标志
while (running_) {  // 原子读取
    // ... 处理通知 ...
}
```

**优势**:

- 无锁操作（性能高）
- 保证原子性（不会读到中间状态）

---

## 6️⃣ 完整工作流程

### 6.1 端到端流程⭐⭐⭐

```mermaid
sequenceDiagram
    participant App as AI应用<br/>(主线程)
    participant Client as MCPClient<br/>(主线程)
    participant NotifyThread as 通知线程<br/>(后台)
    participant Server as MCP Server<br/>(子进程)

    Note over App,Server: === 初始化阶段 ===

    App->>Client: connect(config)
    Client->>Server: fork/exec 启动
    activate Server

    Client->>NotifyThread: 创建线程<br/>std::thread([this](){...})
    activate NotifyThread

    Note over NotifyThread: while(running_) {<br/>  read(stdout_pipe_)<br/>}

    Client-->>App: 返回 true

    Note over App,Server: === 运行阶段 ===

    App->>Client: callTool("calculator", args)
    Client->>Server: 发送 JSON-RPC 请求<br/>(stdin)

    Note over Server: 处理请求...

    Server->>NotifyThread: 发送响应<br/>(stdout)
    NotifyThread->>NotifyThread: read() 读取数据
    NotifyThread->>NotifyThread: 解析 JSON-RPC
    NotifyThread->>NotifyThread: 判断：是响应

    NotifyThread->>NotifyThread: lock(queue_mutex_)
    NotifyThread->>NotifyThread: response_queue_.push()
    NotifyThread->>NotifyThread: queue_cv_.notify_one()
    NotifyThread->>NotifyThread: unlock()

    Client->>Client: receiveResponse()
    Client->>Client: lock(queue_mutex_)
    Client->>Client: queue_cv_.wait(...)
    Note over Client: 被唤醒
    Client->>Client: response_queue_.pop()
    Client->>Client: unlock()

    Client-->>App: 返回 MCPResponse

    Note over App,Server: === 通知场景 ===

    Server->>NotifyThread: 发送通知<br/>(stdout)
    NotifyThread->>NotifyThread: read() 读取
    NotifyThread->>NotifyThread: 解析 JSON-RPC
    NotifyThread->>NotifyThread: 判断：是通知
    NotifyThread->>NotifyThread: notification_callback_(...)

    Note over NotifyThread: 回调处理通知

    Note over App,Server: === 关闭阶段 ===

    App->>Client: disconnect()
    Client->>Client: running_ = false

    Note over NotifyThread: while(running_)<br/>退出循环

    Client->>NotifyThread: join() 等待
    NotifyThread-->>Client: 线程结束
    deactivate NotifyThread

    Client->>Server: kill(server_pid_)
    deactivate Server

    Client-->>App: 返回
```

---

### 6.2 关键时序

| 时间点 | 事件                  | 所在线程    |
| ------ | --------------------- | ----------- |
| T0     | `connect()` 调用      | 主线程      |
| T1     | fork/exec MCP Server  | 主线程      |
| T2     | 创建通知线程          | 主线程      |
| T3     | 通知线程开始运行      | 通知线程    |
| T4     | `callTool()` 发送请求 | 主线程      |
| T5     | Server 处理请求       | Server 进程 |
| T6     | 通知线程读取响应      | 通知线程    |
| T7     | 响应放入队列 + notify | 通知线程    |
| T8     | 主线程从队列取出响应  | 主线程      |
| T9     | `disconnect()` 调用   | 主线程      |
| T10    | `running_ = false`    | 主线程      |
| T11    | 通知线程循环退出      | 通知线程    |
| T12    | `join()` 等待线程结束 | 主线程      |
| T13    | 清理资源              | 主线程      |

---

## 📝 总结

### 核心要点

1. **后台线程**:
   - 独立于主线程运行
   - 持续读取 MCP Server stdout
   - 解析 JSON-RPC 消息

2. **生产者-消费者**:
   - 生产者：通知线程（放入队列）
   - 消费者：主线程（取出队列）
   - 缓冲区：`response_queue_`

3. **线程同步**:
   - **互斥锁**: 保护队列
   - **条件变量**: 唤醒等待
   - **原子变量**: 控制循环

4. **消息区分**:
   - **响应**: 有 `id`，放入队列
   - **通知**: 无 `id`，调用回调

5. **生命周期**:
   - 创建：`connect()` 中创建线程
   - 运行：`while(running_)` 循环
   - 停止：`running_=false` + `join()`

### 设计优势

✅ **异步处理**: 不阻塞主线程  
✅ **线程安全**: 互斥锁 + 条件变量  
✅ **资源管理**: RAII + `join()` 等待  
✅ **解耦合**: 通知和响应分开处理

### 可能的改进

- 添加队列大小限制（防止内存溢出）
- 支持多个消费者线程
- 优化通知回调为异步（避免阻塞通知线程）
