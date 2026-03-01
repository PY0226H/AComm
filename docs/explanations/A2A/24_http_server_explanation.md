# http_server.hpp 模块详解

> **模块位置**: Examples & Extensions Layer (示例与扩展层)  
> **头文件路径**: `a2a/include/a2a/examples/http_server.hpp` (210行)  
> **实现方式**: Header-only

---

## 第一部分：模块概述

### 1.1 模块定位和作用

`http_server` 模块实现了**简单的HTTP服务器**，使用原始socket API，支持普通HTTP请求和SSE流式响应，无需依赖第三方HTTP库。

**核心职责:**

- 监听HTTP请求
- 路由分发
- SSE流式响应
- 多线程处理

**解决的问题:**

- 提供A2A Agent的HTTP接口
- 无需依赖第三方库（如libmicrohttpd）
- 支持流式响应

**架构位置:**

```
┌─────────────────────────────────────────┐
│  客户端                                  │
│      ↓ HTTP POST                        │
│  HttpServer ← 你在这里                   │
│  ├─ socket监听                           │
│  ├─ 路由分发                             │
│  ├─ 普通响应 (JSON)                      │
│  └─ SSE流式响应                          │
│      ↓                                  │
│  应用Handler                             │
└─────────────────────────────────────────┘
```

**重要性级别:** ⭐⭐⭐⭐ (重要)  
Agent服务端的HTTP接口层。

---

### 1.2 前置知识要求

**必须掌握:**

- socket编程（AF_INET, SOCK_STREAM）
- HTTP协议基础
- std::thread多线程

**推荐了解:**

- Server-Sent Events (SSE)
- 非阻塞I/O

---

## 第二部分：核心概念和术语

### 2.1 Server-Sent Events (SSE)

**HTTP响应格式:**

```
HTTP/1.1 200 OK
Content-Type: text/event-stream
Cache-Control: no-cache
Connection: keep-alive

data: {"event": "thinking", "content": "正在处理..."}

data: {"event": "content", "content": "结果"}

data: {"event": "done"}
```

**特点:**

- 单向流（服务器→客户端）
- 长连接
- 文本格式

---

### 2.2 回调类型

```cpp
// 普通请求处理器：接收body，返回response
using RequestHandler = std::function<std::string(const std::string&)>;

// 流式处理器：接收body和写入回调
using StreamHandler = std::function<void(const std::string&,
                                         std::function<bool(const std::string&)>)>;
```

---

## 第三部分：HttpServer类详解

### 3.1 类定义

```cpp
class HttpServer {
public:
    using RequestHandler = std::function<std::string(const std::string&)>;
    using StreamHandler = std::function<void(const std::string&,
                                             std::function<bool(const std::string&)>)>;

    explicit HttpServer(int port);
    ~HttpServer();

    void register_handler(const std::string& path, RequestHandler handler);
    void register_stream_handler(const std::string& path, StreamHandler handler);

    void start();  // 阻塞式启动
    void stop();

private:
    void handle_client(int client_fd);
    void handle_stream_request(int client_fd, const std::string& body, StreamHandler& handler);

    int port_;
    bool running_;
    std::map<std::string, RequestHandler> handlers_;
    std::map<std::string, StreamHandler> stream_handlers_;
};
```

---

### 3.2 构造和析构

```cpp
explicit HttpServer(int port) : port_(port), running_(false) {}

~HttpServer() {
    stop();  // RAII: 自动停止
}
```

---

### 3.3 start() - 启动服务器

```cpp
void start() {
    running_ = true;

    // 1. 创建socket
    int server_fd = socket(AF_INET, SOCK_STREAM, 0);
    if (server_fd < 0) {
        throw std::runtime_error("Failed to create socket");
    }

    // 2. 设置socket选项（允许重用地址）
    int opt = 1;
    setsockopt(server_fd, SOL_SOCKET, SO_REUSEADDR, &opt, sizeof(opt));

    // 3. 绑定地址
    struct sockaddr_in address;
    address.sin_family = AF_INET;
    address.sin_addr.s_addr = INADDR_ANY;  // 监听所有接口
    address.sin_port = htons(port_);

    if (bind(server_fd, (struct sockaddr*)&address, sizeof(address)) < 0) {
        close(server_fd);
        throw std::runtime_error("Failed to bind to port " + std::to_string(port_));
    }

    // 4. 监听
    if (listen(server_fd, 10) < 0) {  // backlog=10
        close(server_fd);
        throw std::runtime_error("Failed to listen on port " + std::to_string(port_));
    }

    std::cout << "HTTP Server listening on port " << port_ << std::endl;

    // 5. 接受连接（主循环）
    while (running_) {
        struct sockaddr_in client_addr;
        socklen_t client_len = sizeof(client_addr);

        int client_fd = accept(server_fd, (struct sockaddr*)&client_addr, &client_len);
        if (client_fd < 0) {
            continue;
        }

        // 6. 在新线程中处理请求
        std::thread([this, client_fd]() {
            this->handle_client(client_fd);
        }).detach();
    }

    close(server_fd);
}
```

**流程:**

```
创建socket → 绑定端口 → 监听 → 循环接受连接 → 新线程处理
```

---

### 3.4 handle_client() - 处理客户端请求

```cpp
void handle_client(int client_fd) {
    char buffer[8192] = {0};
    ssize_t bytes_read = read(client_fd, buffer, sizeof(buffer) - 1);

    if (bytes_read <= 0) {
        close(client_fd);
        return;
    }

    std::string request(buffer, bytes_read);

    // 解析HTTP请求行
    std::istringstream request_stream(request);
    std::string method, path, version;
    request_stream >> method >> path >> version;

    // 提取请求体
    std::string body;
    size_t body_pos = request.find("\r\n\r\n");
    if (body_pos != std::string::npos) {
        body = request.substr(body_pos + 4);
    }

    // 检查是否需要流式响应
    bool is_stream_request = false;
    if (!body.empty()) {
        is_stream_request = (body.find("\"message/stream\"") != std::string::npos);
    }

    // 优先检查流式处理器
    auto stream_it = stream_handlers_.find(path);
    if (is_stream_request && stream_it != stream_handlers_.end()) {
        handle_stream_request(client_fd, body, stream_it->second);
        return;
    }

    // 查找普通处理器
    std::string response_body;
    int status_code = 200;

    auto it = handlers_.find(path);
    if (it != handlers_.end()) {
        try {
            response_body = it->second(body);
        } catch (const std::exception& e) {
            status_code = 500;
            response_body = std::string("{\"error\":\"") + e.what() + "\"}";
        }
    } else {
        status_code = 404;
        response_body = "{\"error\":\"Not Found\"}";
    }

    // 构造HTTP响应
    std::ostringstream response;
    response << "HTTP/1.1 " << status_code << " OK\r\n";
    response << "Content-Type: application/json\r\n";
    response << "Content-Length: " << response_body.length() << "\r\n";
    response << "Access-Control-Allow-Origin: *\r\n";
    response << "\r\n";
    response << response_body;

    std::string response_str = response.str();
    write(client_fd, response_str.c_str(), response_str.length());

    close(client_fd);
}
```

---

### 3.5 handle_stream_request() - 处理SSE流式请求

```cpp
void handle_stream_request(int client_fd, const std::string& body, StreamHandler& handler) {
    // 1. 发送SSE响应头
    std::ostringstream header;
    header << "HTTP/1.1 200 OK\r\n";
    header << "Content-Type: text/event-stream\r\n";
    header << "Cache-Control: no-cache\r\n";
    header << "Connection: keep-alive\r\n";
    header << "Access-Control-Allow-Origin: *\r\n";
    header << "\r\n";

    std::string header_str = header.str();
    if (write(client_fd, header_str.c_str(), header_str.length()) < 0) {
        close(client_fd);
        return;
    }

    // 2. 调用流式处理器，传入写入回调
    try {
        handler(body, [client_fd](const std::string& event_data) -> bool {
            // 格式化为SSE事件
            std::string sse_event = "data: " + event_data + "\n\n";
            ssize_t written = write(client_fd, sse_event.c_str(), sse_event.length());
            return written > 0;
        });
    } catch (const std::exception& e) {
        // 发送错误事件
        std::string error_event = "data: {\"error\":\"" + std::string(e.what()) + "\"}\n\n";
        write(client_fd, error_event.c_str(), error_event.length());
    }

    close(client_fd);
}
```

**SSE格式:**

```
data: <JSON内容>
<空行>
```

---

## 第四部分：使用示例

### 4.1 基本使用

```cpp
#include <a2a/examples/http_server.hpp>

HttpServer server(8080);

// 注册普通处理器
server.register_handler("/ping", [](const std::string& body) {
    return "{\"status\":\"pong\"}";
});

// 注册流式处理器
server.register_stream_handler("/stream", [](const std::string& body,
                                             std::function<bool(const std::string&)> write) {
    write("{\"event\":\"start\"}");
    std::this_thread::sleep_for(std::chrono::seconds(1));
    write("{\"event\":\"thinking\"}");
    std::this_thread::sleep_for(std::chrono::seconds(1));
    write("{\"event\":\"done\"}");
});

// 启动服务器（阻塞）
server.start();
```

---

### 4.2 与TaskManager集成

```cpp
HttpServer server(8080);
TaskManager task_manager;

// message/send
server.register_handler("/v1/message/send", [&](const std::string& body) {
    MessageSendParams params = MessageSendParams::from_json(body);
    A2AResponse response = task_manager.send_message(params);

    if (response.is_task()) {
        return response.as_task().to_json();
    } else {
        return response.as_message().to_json();
    }
});

// message/stream
server.register_stream_handler("/v1/message/stream",
    [&](const std::string& body, std::function<bool(const std::string&)> write) {

    task_manager.send_message_streaming(params, [&](const std::string& event) {
        write(event);
    });
});

server.start();
```

---

### 4.3 curl测试

```bash
# 普通请求
curl -X POST http://localhost:8080/ping

# 流式请求
curl -N -X POST http://localhost:8080/stream \
  -H "Content-Type: application/json" \
  -d '{"method":"message/stream"}'
```

---

## 第五部分：设计分析

### 5.1 优点

✅ **无依赖:** 只用原始socket API  
✅ **简单:** 代码量少，易于理解  
✅ **支持SSE:** 流式响应

---

### 5.2 缺点

❌ **功能简单:** 不支持HTTPS、压缩等  
❌ **线程模型:** 每个请求一个线程，不适合高并发  
❌ **错误处理:** 不够健壮

---

### 5.3 适用场景

**适合:**

- 开发测试
- 内网部署
- 简单Agent服务

**不适合:**

- 生产环境（建议用Nginx + FastCGI）
- 高并发场景

---

## 第六部分：改进方向

### 6.1 线程池

```cpp
class ThreadPool {
    // 复用线程，避免频繁创建销毁
};

// 使用
thread_pool_.submit([this, client_fd]() {
    handle_client(client_fd);
});
```

---

### 6.2 非阻塞I/O

```cpp
// 使用epoll/kqueue
int epoll_fd = epoll_create1(0);
```

---

## 第七部分：测试

### 7.1 单元测试

```cpp
TEST(HttpServerTest, BasicRequest) {
    HttpServer server(8081);

    server.register_handler("/test", [](const std::string& body) {
        return "{\"result\":\"ok\"}";
    });

    std::thread server_thread([&]() {
        server.start();
    });

    std::this_thread::sleep_for(std::chrono::milliseconds(100));

    // 发送HTTP请求
    auto response = send_http_request("http://localhost:8081/test", "{}");
    EXPECT_EQ(response, "{\"result\":\"ok\"}");

    server.stop();
    server_thread.join();
}
```

---

## 第八部分：面试八股文

**Q1: 为什么用detach而非join？**

A:

- 主线程继续accept新连接
- 分离线程独立运行
- 避免阻塞

---

**Q2: SSE和WebSocket的区别？**

A:

- **SSE**: 单向（服务器→客户端），HTTP协议
- **WebSocket**: 双向，独立协议

---

## 第九部分：参考资料

### 9.1 相关代码

- **头文件:** `a2a/include/a2a/examples/http_server.hpp`

### 9.2 进一步阅读

- socket编程
- SSE标准
- epoll/kqueue

---

**文档版本:** v1.0  
**最后更新:** 2026-02-06  
**作者:** AI Assistant  
**适用A2A版本:** v0.3.0
