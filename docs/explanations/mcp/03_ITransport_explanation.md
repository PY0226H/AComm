# ITransport.h 传输层接口详解

**文件路径**: `mcp_server_integrated/src/interface/ITransport.h`  
**行数**: 约60行  
**模块类型**: 传输层 - 接口抽象  
**讲解日期**: 2026-02-02

---

## 📋 目录

1. [模块概述](#1️⃣-模块概述)
2. [接口定义](#2️⃣-接口定义)
3. [核心实现](#3️⃣-核心实现)
4. [线程安全与并发](#4️⃣-线程安全与并发)
5. [性能考量](#5️⃣-性能考量)
6. [使用示例](#6️⃣-使用示例)
7. [设计模式与最佳实践](#7️⃣-设计模式与最佳实践)
8. [测试与验证](#8️⃣-测试与验证)
9. [扩展性与可维护性](#9️⃣-扩展性与可维护性)
10. [参考资料](#🔟-参考资料)
11. [技术八股文](#📚-技术八股文)

---

## 1️⃣ 模块概述

### 1.1 模块定位

`ITransport.h` 定义了 **MCP Server 传输层的抽象接口**，是连接 MCP Server 与不同通信方式的桥梁。

**在架构中的位置**：

```mermaid
graph TD
    A[MCP Server] --> B[ITransport 接口]
    B --> C[StdioTransport]
    B --> D[SseTransport]
    B --> E[自定义Transport]

    C --> F[stdin/stdout]
    D --> G[HTTP Server]
    E --> H[WebSocket/gRPC...]

    style B fill:#f9f,stroke:#333,stroke-width:4px
```

### 1.2 核心职责

1. **定义传输层抽象**：统一的读写接口
2. **支持多种传输方式**：STDIO、SSE、WebSocket 等
3. **提供同步和异步操作**：Read/ReadAsync、Write/WriteAsync
4. **统一生命周期管理**：Start、Stop、IsRunning

### 1.3 设计目标

**为什么要抽象传输层？**

1. **解耦通信机制**
   - MCP Server 不关心底层传输方式
   - 可以轻松切换 STDIO/SSE/WebSocket

2. **支持多种部署场景**
   - 本地部署：STDIO
   - 远程部署：SSE/HTTP
   - 高性能场景：gRPC/WebSocket

3. **简化测试**
   - 可以实现 Mock Transport 进行单元测试
   - 无需真实网络或进程

### 1.4 依赖关系

```
ITransport.h
  ├─ 依赖：
  │   ├─ <string>, <utility>, <future> (STL)
  │   └─ 无其他依赖（纯虚接口）
  └─ 被依赖：
      ├─ StdioTransport
      ├─ SseTransport
      └─ Server (使用传输层)
```

---

## 2️⃣ 接口定义

### 2.1 核心接口

```cpp
namespace vx {

class ITransport {
public:
    virtual ~ITransport() = default;

    // 同步读写
    virtual std::pair<size_t, std::string> Read() = 0;
    virtual void Write(const std::string& json_data) = 0;

    // 异步读写
    virtual std::future<std::pair<size_t, std::string>> ReadAsync() = 0;
    virtual std::future<void> WriteAsync(const std::string& json_data) = 0;

    // 传输信息
    virtual std::string GetName() = 0;      // 传输名称（如 "stdio", "sse"）
    virtual std::string GetVersion() = 0;   // 版本号
    virtual int GetPort() = 0;              // 端口（HTTP传输）

    // 生命周期
    virtual bool Start() = 0;               // 启动传输
    virtual void Stop() = 0;                // 停止传输
    virtual bool IsRunning() = 0;           // 是否运行中
};

} // namespace vx
```

### 2.2 方法详解

#### 2.2.1 同步读写

**Read() - 读取数据**

```cpp
virtual std::pair<size_t, std::string> Read() = 0;
```

- **返回值**：`{字节数, 数据内容}`
- **阻塞行为**：阻塞直到有数据可读
- **使用场景**：顺序处理请求

**Write() - 写入数据**

```cpp
virtual void Write(const std::string& json_data) = 0;
```

- **参数**：JSON 格式的数据
- **行为**：立即写入（可能缓冲）
- **使用场景**：发送响应

---

#### 2.2.2 异步读写

**ReadAsync() - 异步读取**

```cpp
virtual std::future<std::pair<size_t, std::string>> ReadAsync() = 0;
```

- **返回值**：Future，可异步等待结果
- **非阻塞**：立即返回 future
- **使用场景**：高并发服务器

**WriteAsync() - 异步写入**

```cpp
virtual std::future<void> WriteAsync(const std::string& json_data) = 0;
```

- **返回值**：Future，表示写入完成
- **使用场景**：批量写入、流式响应

---

#### 2.2.3 元信息

**GetName() - 传输名称**

```cpp
virtual std::string GetName() = 0;
```

- **示例**：`"stdio"`, `"sse"`, `"websocket"`
- **用途**：日志记录、调试

**GetVersion() - 版本号**

```cpp
virtual std::string GetVersion() = 0;
```

- **格式**：语义化版本，如 `"0.2"`

**GetPort() - 端口号**

```cpp
virtual int GetPort() = 0;
```

- **STDIO 模式**：返回 0（无端口）
- **HTTP/SSE 模式**：返回监听端口，如 8080

---

#### 2.2.4 生命周期

**Start() - 启动传输**

```cpp
virtual bool Start() = 0;
```

- **STDIO**：无需启动，直接返回 true
- **HTTP/SSE**：启动 HTTP Server
- **返回值**：成功返回 true

**Stop() - 停止传输**

```cpp
virtual void Stop() = 0;
```

- **作用**：释放资源、关闭连接

**IsRunning() - 检查状态**

```cpp
virtual bool IsRunning() = 0;
```

- **返回值**：传输是否运行中

---

## 3️⃣ 核心实现

### 3.1 STDIO 实现示例

```cpp
namespace vx::transport {

class Stdio : public ITransport {
public:
    std::pair<size_t, std::string> Read() override {
        std::string line;
        std::getline(std::cin, line);
        return {line.size(), line};
    }

    void Write(const std::string& json_data) override {
        std::cout << json_data << std::endl;
    }

    std::future<std::pair<size_t, std::string>> ReadAsync() override {
        return std::async(std::launch::async, [this]() {
            return Read();
        });
    }

    std::future<void> WriteAsync(const std::string& json_data) override {
        return std::async(std::launch::async, [this, json_data]() {
            Write(json_data);
        });
    }

    std::string GetName() override { return "stdio"; }
    std::string GetVersion() override { return "0.2"; }
    int GetPort() override { return 0; }

    bool Start() override { return true; }  // STDIO 无需启动
    void Stop() override {}
    bool IsRunning() override { return true; }
};

}
```

### 3.2 SSE 实现骨架

```cpp
class SseTransport : public ITransport {
private:
    httplib::Server server_;
    std::atomic<bool> running_{false};
    int port_;

public:
    std::pair<size_t, std::string> Read() override {
        // 从 HTTP 请求队列读取
    }

    void Write(const std::string& json_data) override {
        // 通过 SSE 推送事件
    }

    bool Start() override {
        running_ = true;
        // 启动 HTTP Server
        server_.listen("0.0.0.0", port_);
        return true;
    }

    void Stop() override {
        running_ = false;
        server_.stop();
    }
};
```

---

## 4️⃣ 线程安全与并发

### 4.1 接口本身的线程安全

**ITransport 接口不保证线程安全**，实现类需要自己处理：

```cpp
// ❌ 不安全：多线程同时写入
std::thread t1([&]() { transport->Write(msg1); });
std::thread t2([&]() { transport->Write(msg2); });
// 可能导致输出交错

// ✅ 安全：加锁保护
std::mutex write_mutex;
std::thread t1([&]() {
    std::lock_guard<std::mutex> lock(write_mutex);
    transport->Write(msg1);
});
std::thread t2([&]() {
    std::lock_guard<std::mutex> lock(write_mutex);
    transport->Write(msg2);
});
```

### 4.2 异步操作的线程模型

**ReadAsync/WriteAsync 的实现方式**：

**方式1：使用 std::async**

```cpp
std::future<std::pair<size_t, std::string>> ReadAsync() override {
    return std::async(std::launch::async, [this]() {
        return Read();  // 在新线程执行
    });
}
```

**方式2：使用线程池**

```cpp
class ThreadPoolTransport : public ITransport {
private:
    ThreadPool pool_{4};  // 4个工作线程

public:
    std::future<std::pair<size_t, std::string>> ReadAsync() override {
        return pool_.enqueue([this]() {
            return Read();
        });
    }
};
```

---

## 5️⃣ 性能考量

### 5.1 IO 模型对比

| 模型          | Read()   | ReadAsync() | 适用场景 |
| ------------- | -------- | ----------- | -------- |
| **阻塞 IO**   | 阻塞等待 | 新线程阻塞  | 低并发   |
| **非阻塞 IO** | 轮询     | 事件驱动    | 中并发   |
| **异步 IO**   | -        | 真正异步    | 高并发   |

### 5.2 STDIO vs SSE 性能

**STDIO（管道通信）**：

- **延迟**：极低（微秒级）
- **吞吐量**：高（内存拷贝）
- **CPU 开销**：低
- **适用**：本地部署、低延迟场景

**SSE（HTTP长连接）**：

- **延迟**：较高（毫秒级，网络延迟）
- **吞吐量**：中等（TCP 限制）
- **CPU 开销**：较高（HTTP 解析）
- **适用**：远程部署、分布式场景

### 5.3 性能优化建议

1. **减少拷贝**

```cpp
// ❌ 多次拷贝
std::string data = transport->Read().second;  // 拷贝1
std::string copy = data;                      // 拷贝2

// ✅ 移动语义
auto [size, data] = transport->Read();  // 移动语义
processData(std::move(data));
```

2. **批量写入**

```cpp
// ❌ 逐条写入
for (const auto& msg : messages) {
    transport->Write(msg);  // 多次系统调用
}

// ✅ 批量写入
std::string batch;
for (const auto& msg : messages) {
    batch += msg + "\n";
}
transport->Write(batch);  // 一次系统调用
```

---

## 6️⃣ 使用示例

### 6.1 Server 端使用

```cpp
#include "ITransport.h"
#include "StdioTransport.h"
#include "Server.h"

// 创建传输层
auto transport = std::make_shared<vx::transport::Stdio>();

// 创建 Server
auto server = std::make_shared<vx::mcp::Server>();

// 连接传输层
server->Connect(transport);

// Server 内部循环读取
while (server->IsRunning()) {
    auto [size, data] = transport->Read();  // 阻塞读取
    json request = json::parse(data);
    json response = server->HandleRequest(request);
    transport->Write(response.dump());
}
```

### 6.2 切换传输方式

```cpp
// 根据配置选择传输方式
std::shared_ptr<ITransport> createTransport(const std::string& type) {
    if (type == "stdio") {
        return std::make_shared<vx::transport::Stdio>();
    } else if (type == "sse") {
        auto sse = std::make_shared<vx::transport::Sse>();
        sse->SetPort(8080);
        return sse;
    }
    throw std::runtime_error("Unknown transport type");
}

// 使用
auto transport = createTransport(config.transport_type);
server->Connect(transport);
```

### 6.3 异步读写示例

```cpp
// 异步读取多个请求
std::vector<std::future<std::pair<size_t, std::string>>> futures;
for (int i = 0; i < 10; i++) {
    futures.push_back(transport->ReadAsync());
}

// 等待所有结果
for (auto& future : futures) {
    auto [size, data] = future.get();
    processRequest(data);
}
```

---

## 7️⃣ 设计模式与最佳实践

### 7.1 使用的设计模式

**1. 策略模式 (Strategy Pattern)**

```cpp
// ITransport 是策略接口
// StdioTransport、SseTransport 是具体策略
class Server {
private:
    std::shared_ptr<ITransport> transport_;  // 策略

public:
    void Connect(std::shared_ptr<ITransport> transport) {
        transport_ = transport;  // 注入策略
    }

    void Run() {
        auto [size, data] = transport_->Read();  // 使用策略
    }
};
```

**2. 模板方法模式（可选）**

```cpp
class BaseTransport : public ITransport {
public:
    std::pair<size_t, std::string> Read() final {
        beforeRead();       // 钩子
        auto result = doRead();  // 子类实现
        afterRead(result);  // 钩子
        return result;
    }

protected:
    virtual void beforeRead() {}
    virtual std::pair<size_t, std::string> doRead() = 0;
    virtual void afterRead(const std::pair<size_t, std::string>&) {}
};
```

### 7.2 最佳实践

**✅ DO**：

1. 实现类应该处理线程安全
2. 异常应该通过返回值或异常传播
3. 提供清晰的生命周期管理
4. 记录详细日志

**❌ DON'T**：

1. 不要在接口中假设线程安全
2. 不要忽略 Start()/Stop() 的返回值
3. 不要在 Read() 中永久阻塞（应支持超时）

### 7.3 常见错误

**错误1：忘记调用 Start()**

```cpp
// ❌ 错误
auto transport = std::make_shared<SseTransport>();
server->Connect(transport);  // SSE 未启动，无法接收请求

// ✅ 正确
auto transport = std::make_shared<SseTransport>();
transport->Start();  // 启动 HTTP Server
server->Connect(transport);
```

**错误2：资源泄漏**

```cpp
// ❌ 错误：未调用 Stop()
{
    auto transport = std::make_shared<SseTransport>();
    transport->Start();
    // ... 使用 ...
}  // 析构，但 HTTP Server 可能仍在运行

// ✅ 正确
{
    auto transport = std::make_shared<SseTransport>();
    transport->Start();
    // ... 使用 ...
    transport->Stop();  // 显式停止
}
```

---

## 8️⃣ 测试与验证

### 8.1 Mock Transport

```cpp
class MockTransport : public ITransport {
private:
    std::queue<std::string> read_queue_;
    std::vector<std::string> written_data_;

public:
    // 预设读取数据
    void pushReadData(const std::string& data) {
        read_queue_.push(data);
    }

    std::pair<size_t, std::string> Read() override {
        if (read_queue_.empty()) {
            return {0, ""};
        }
        std::string data = read_queue_.front();
        read_queue_.pop();
        return {data.size(), data};
    }

    void Write(const std::string& json_data) override {
        written_data_.push_back(json_data);
    }

    // 验证写入
    const std::vector<std::string>& getWrittenData() const {
        return written_data_;
    }

    std::string GetName() override { return "mock"; }
    std::string GetVersion() override { return "1.0"; }
    int GetPort() override { return 0; }
    bool Start() override { return true; }
    void Stop() override {}
    bool IsRunning() override { return true; }

    std::future<std::pair<size_t, std::string>> ReadAsync() override {
        return std::async(std::launch::deferred, [this]() { return Read(); });
    }

    std::future<void> WriteAsync(const std::string& json_data) override {
        return std::async(std::launch::deferred, [this, json_data]() { Write(json_data); });
    }
};
```

### 8.2 单元测试

```cpp
TEST(TransportTest, MockTransport) {
    auto transport = std::make_shared<MockTransport>();

    // 预设数据
    transport->pushReadData(R"({"method":"ping"})");

    // 读取测试
    auto [size, data] = transport->Read();
    EXPECT_EQ(data, R"({"method":"ping"})");

    // 写入测试
    transport->Write(R"({"result":"pong"})");
    EXPECT_EQ(transport->getWrittenData().size(), 1);
    EXPECT_EQ(transport->getWrittenData()[0], R"({"result":"pong"})");
}
```

---

## 9️⃣ 扩展性与可维护性

### 9.1 扩展新的传输方式

```cpp
// 扩展：WebSocket 传输
class WebSocketTransport : public ITransport {
private:
    websocket::Server server_;

public:
    std::pair<size_t, std::string> Read() override {
        auto msg = server_.receive();
        return {msg.size(), msg};
    }

    void Write(const std::string& json_data) override {
        server_.send(json_data);
    }

    // ... 其他方法实现
};

// 扩展：gRPC 传输
class GrpcTransport : public ITransport {
    // gRPC 实现
};
```

### 9.2 版本兼容性

**向后兼容的接口扩展**：

```cpp
// v2.0 扩展接口
class ITransport_v2 : public ITransport {
public:
    // 新增方法
    virtual void SetTimeout(int ms) = 0;
    virtual int GetTimeout() const = 0;
};

// 老代码仍然可以使用 ITransport
void oldCode(std::shared_ptr<ITransport> transport) {
    transport->Read();  // 仍然有效
}

// 新代码可以使用扩展接口
void newCode(std::shared_ptr<ITransport_v2> transport) {
    transport->SetTimeout(5000);
    transport->Read();
}
```

---

## 🔟 参考资料

### 10.1 相关代码

- [StdioTransport 实现](../transport/StdioTransport.h)
- [SseTransport 实现](../transport/SseTransport.h)
- [Server 使用示例](../server/Server.cpp)

### 10.2 相关文档

- [STDIO 通信原理](#)
- [Server-Sent Events 规范](https://html.spec.whatwg.org/multipage/server-sent-events.html)
- [异步 IO 模型](https://en.wikipedia.org/wiki/Asynchronous_I/O)

---

## 📚 技术八股文

### Q1: 什么是策略模式？ITransport 如何体现？

**答**：

**策略模式定义**：定义一系列算法，将每个算法封装起来，使它们可以相互替换。

**ITransport 的策略模式**：

```cpp
// 策略接口
class ITransport {
    virtual std::pair<size_t, std::string> Read() = 0;
    virtual void Write(const std::string& data) = 0;
};

// 具体策略1：STDIO
class StdioTransport : public ITransport {
    std::pair<size_t, std::string> Read() override {
        // STDIO 读取策略
        std::getline(std::cin, line);
        return {line.size(), line};
    }
};

// 具体策略2：SSE
class SseTransport : public ITransport {
    std::pair<size_t, std::string> Read() override {
        // HTTP/SSE 读取策略
        return httpServer.receive();
    }
};

// 上下文：Server
class Server {
    std::shared_ptr<ITransport> transport_;  // 持有策略

    void Run() {
        transport_->Read();  // 使用策略，不关心具体实现
    }
};
```

**优点**：

1. 运行时切换算法（STDIO ↔ SSE）
2. 符合开闭原则（新增 WebSocket 无需修改 Server）
3. 消除条件语句（无需 if-else 判断传输类型）

---

### Q2: 同步 IO 和异步 IO 的本质区别？

**答**：

**同步 IO（Sync）**：

```cpp
std::pair<size_t, std::string> Read() {
    // 阻塞等待数据
    std::string line;
    std::getline(std::cin, line);  // 阻塞在这里
    return {line.size(), line};
}

// 调用方也阻塞
auto [size, data] = transport->Read();  // 等待返回
processData(data);
```

**异步 IO（Async）**：

```cpp
std::future<std::pair<size_t, std::string>> ReadAsync() {
    return std::async(std::launch::async, [this]() {
        return Read();  // 在另一个线程执行
    });
}

// 调用方不阻塞
auto future = transport->ReadAsync();  // 立即返回
doOtherWork();  // 可以做其他事
auto [size, data] = future.get();  // 需要时才等待
```

**对比表**：

| 特性         | 同步 IO          | 异步 IO              |
| ------------ | ---------------- | -------------------- |
| **阻塞**     | 阻塞调用线程     | 不阻塞               |
| **实现**     | 直接调用         | Future/Promise、回调 |
| **性能**     | 单线程处理       | 并发处理             |
| **复杂度**   | 简单             | 较复杂               |
| **适用场景** | 低并发、顺序处理 | 高并发、异步处理     |

**真正的异步 IO（AIO）**：

- Linux: `aio_read`, `io_uring`
- Windows: IOCP (I/O Completion Ports)
- macOS: `kqueue`

---

### Q3: std::future 的工作原理？

**答**：

**基本概念**：

```cpp
std::future<int> future = std::async(std::launch::async, []() {
    std::this_thread::sleep_for(1s);
    return 42;
});

// 此时任务在另一个线程执行
doOtherWork();

// 获取结果（阻塞等待完成）
int result = future.get();
```

**内部机制**：

```cpp
// 简化的 future 实现
template<typename T>
class future {
private:
    std::shared_ptr<shared_state<T>> state_;

public:
    T get() {
        std::unique_lock<std::mutex> lock(state_->mutex);
        // 等待任务完成
        state_->cv.wait(lock, [this]() { return state_->ready; });
        return state_->value;
    }
};

template<typename T>
struct shared_state {
    std::mutex mutex;
    std::condition_variable cv;
    T value;
    bool ready = false;
};
```

**关键点**：

1. **共享状态**：future 和 promise 通过共享状态通信
2. **线程同步**：使用互斥锁和条件变量
3. **一次性**：get() 只能调用一次（移动语义）

**wait() 和 get() 的区别**：

```cpp
future.wait();  // 仅等待完成，不返回值
int result = future.get();  // 等待并返回值
```

---

### Q4: 如何实现超时的 Read 操作？

**答**：

**问题**：默认的 Read() 可能永久阻塞

```cpp
auto [size, data] = transport->Read();  // 如果没有数据，卡死
```

**解决方案1：使用 future + 超时**

```cpp
std::pair<size_t, std::string> readWithTimeout(
    ITransport* transport,
    int timeout_ms) {

    auto future = transport->ReadAsync();

    if (future.wait_for(std::chrono::milliseconds(timeout_ms))
        == std::future_status::timeout) {
        throw std::runtime_error("Read timeout");
    }

    return future.get();
}
```

**解决方案2：select/poll（POSIX）**

```cpp
std::pair<size_t, std::string> StdioTransport::readWithTimeout(int timeout_ms) {
    fd_set readfds;
    FD_ZERO(&readfds);
    FD_SET(STDIN_FILENO, &readfds);

    struct timeval tv;
    tv.tv_sec = timeout_ms / 1000;
    tv.tv_usec = (timeout_ms % 1000) * 1000;

    int ret = select(STDIN_FILENO + 1, &readfds, NULL, NULL, &tv);

    if (ret == 0) {
        throw std::runtime_error("Timeout");
    } else if (ret < 0) {
        throw std::runtime_error("select error");
    }

    // 有数据可读
    return Read();
}
```

**解决方案3：定时器 + 线程**

```cpp
std::pair<size_t, std::string> readWithTimeout(
    ITransport* transport,
    int timeout_ms) {

    std::atomic<bool> completed{false};
    std::pair<size_t, std::string> result;
    std::exception_ptr ex;

    // 读取线程
    std::thread reader([&]() {
        try {
            result = transport->Read();
            completed = true;
        } catch (...) {
            ex = std::current_exception();
            completed = true;
        }
    });

    // 超时检测
    auto start = std::chrono::steady_clock::now();
    while (!completed) {
        auto elapsed = std::chrono::steady_clock::now() - start;
        if (elapsed > std::chrono::milliseconds(timeout_ms)) {
            // 超时，强制终止（危险！）
            reader.detach();
            throw std::runtime_error("Timeout");
        }
        std::this_thread::sleep_for(std::chrono::milliseconds(10));
    }

    reader.join();

    if (ex) {
        std::rethrow_exception(ex);
    }

    return result;
}
```

---

### Q5: 虚函数的性能开销有多大？

**答**：

**虚函数调用机制**：

```cpp
class Base {
public:
    virtual void func() {}
};

class Derived : public Base {
public:
    void func() override {}
};

// 调用
Base* obj = new Derived();
obj->func();  // 虚函数调用
```

**汇编层面**：

```assembly
// 直接调用
call 0x12345678  ; 直接地址

// 虚函数调用
mov rax, [rdi]        ; 加载 vtable 指针
mov rax, [rax+8]      ; 加载函数指针（偏移8）
call rax              ; 间接调用
```

**性能开销**：

1. **额外内存访问**：2次（vtable 指针 + 函数指针）
2. **无法内联**：虚函数调用无法在编译时内联
3. **分支预测失败**：间接跳转，CPU 难以预测

**实测数据**（Intel i7）：

- 直接调用：~1 ns
- 虚函数调用：~3-5 ns
- 开销：约 2-4 ns（200-400%）

**对 ITransport 的影响**：

```cpp
// 每次 Read/Write 都有虚函数开销
transport->Read();   // ~5 ns 虚函数开销
transport->Write();  // ~5 ns 虚函数开销

// 但实际 IO 操作远大于虚函数开销
// Read: 微秒到毫秒级（取决于 IO）
// 虚函数开销相对可忽略
```

**优化建议**：

1. 热路径避免虚函数：使用模板或 CRTP
2. 批量操作减少调用次数
3. 对于 IO 密集型，虚函数开销可忽略

---

### Q6: 如何设计一个线程安全的传输层？

**答**：

**挑战**：

- 多线程同时 Read()/Write()
- 数据竞争、输出交错

**方案1：内部加锁**

```cpp
class ThreadSafeTransport : public ITransport {
private:
    std::shared_ptr<ITransport> inner_;
    mutable std::mutex read_mutex_;
    mutable std::mutex write_mutex_;

public:
    std::pair<size_t, std::string> Read() override {
        std::lock_guard<std::mutex> lock(read_mutex_);
        return inner_->Read();
    }

    void Write(const std::string& data) override {
        std::lock_guard<std::mutex> lock(write_mutex_);
        inner_->Write(data);
    }
};
```

**方案2：外部队列**

```cpp
class QueuedTransport {
private:
    std::shared_ptr<ITransport> transport_;
    std::queue<std::string> write_queue_;
    std::mutex queue_mutex_;
    std::condition_variable queue_cv_;
    std::thread writer_thread_;
    std::atomic<bool> running_{true};

public:
    void asyncWrite(const std::string& data) {
        std::lock_guard<std::mutex> lock(queue_mutex_);
        write_queue_.push(data);
        queue_cv_.notify_one();
    }

    void writerLoop() {
        while (running_) {
            std::unique_lock<std::mutex> lock(queue_mutex_);
            queue_cv_.wait(lock, [this]() {
                return !write_queue_.empty() || !running_;
            });

            if (!running_) break;

            std::string data = write_queue_.front();
            write_queue_.pop();
            lock.unlock();

            transport_->Write(data);  // 无锁写入
        }
    }
};
```

---

### Q7: 如何Mock一个依赖外部资源的接口？

**答**：

**问题**：测试 Server 时，不想真正启动 HTTP Server 或创建管道

**解决：使用 Mock 对象**

```cpp
class MockTransport : public ITransport {
private:
    std::queue<std::string> read_queue_;
    std::vector<std::string> written_data_;

public:
    // 测试时预设数据
    void pushReadData(const std::string& data) {
        read_queue_.push(data);
    }

    std::pair<size_t, std::string> Read() override {
        if (read_queue_.empty()) {
            throw std::runtime_error("No data");
        }
        std::string data = read_queue_.front();
        read_queue_.pop();
        return {data.size(), data};
    }

    void Write(const std::string& data) override {
        written_data_.push_back(data);  // 记录写入
    }

    // 验证写入数据
    const std::vector<std::string>& getWritten() const {
        return written_data_;
    }
};

// 测试
TEST(ServerTest, HandleRequest) {
    auto transport = std::make_shared<MockTransport>();
    transport->pushReadData(R"({"method":"ping"})");

    Server server;
    server.Connect(transport);
    server.ProcessOneRequest();

    // 验证响应
    ASSERT_EQ(transport->getWritten().size(), 1);
    EXPECT_TRUE(transport->getWritten()[0].find("pong") != std::string::npos);
}
```

**使用 Google Mock**：

```cpp
class MockTransport : public ITransport {
public:
    MOCK_METHOD(std::pair<size_t, std::string>, Read, (), (override));
    MOCK_METHOD(void, Write, (const std::string&), (override));
    // ...
};

TEST(ServerTest, WithGMock) {
    auto transport = std::make_shared<MockTransport>();

    // 设置期望
    EXPECT_CALL(*transport, Read())
        .WillOnce(Return(std::make_pair(10, R"({"method":"ping"})")));

    EXPECT_CALL(*transport, Write(HasSubstr("pong")))
        .Times(1);

    // 执行测试
    Server server;
    server.Connect(transport);
    server.ProcessOneRequest();
}
```

---

## 📝 总结

`ITransport.h` 通过策略模式实现传输层抽象：

1. ✅ **统一接口**：Read/Write 抽象了底层差异
2. ✅ **多种实现**：支持 STDIO、SSE、WebSocket 等
3. ✅ **同步+异步**：灵活的 IO 模型
4. ✅ **易于测试**：Mock Transport 简化单元测试

掌握传输层抽象，是理解 MCP Server 架构的关键！

**下一个模块**：[StdioTransport - STDIO 传输实现](./04_StdioTransport_explanation.md)
