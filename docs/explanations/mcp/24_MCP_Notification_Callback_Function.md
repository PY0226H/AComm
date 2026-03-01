# MCP 通知回调函数详解

**文档类型**: 补充技术文档  
**创建日期**: 2026-02-04  
**主题**: `notification_callback_` 机制深度讲解

**相关文档**: [后台异步通知机制](./23_MCP_Background_Notification_Mechanism.md)

---

## 📋 目录

1. [概述](#1️⃣-概述)
2. [回调函数定义](#2️⃣-回调函数定义)
3. [设置回调](#3️⃣-设置回调)
4. [调用时机](#4️⃣-调用时机)
5. [实际使用示例](#5️⃣-实际使用示例)
6. [设计模式](#6️⃣-设计模式)

---

## 1️⃣ 概述

### 1.1 什么是 notification*callback*？

`notification_callback_` 是一个**函数对象**（`std::function`），用于处理 MCP Server 主动发送的通知消息。

**核心特点**:

- ✅ 由用户自定义处理逻辑
- ✅ 在后台通知线程中被调用
- ✅ 接收插件名称和通知内容两个参数

---

### 1.2 为什么需要回调？

MCP Server 发送的通知是**主动推送**的，不是请求-响应模式。使用回调可以：

- ✅ 解耦：通知处理逻辑与 MCPClient 分离
- ✅ 灵活：用户可以自定义处理方式（日志、UI更新、事件分发等）
- ✅ 异步：在后台线程中处理，不阻塞主逻辑

---

## 2️⃣ 回调函数定义

### 2.1 类型签名⭐

**定义位置**: `mcp/include/agent_rpc/mcp/mcp_client.h` 第 186 行

```cpp
class MCPClient {
private:
    // ====================================================================
    // 通知回调函数对象
    // ====================================================================
    std::function<void(const std::string&, const std::string&)> notification_callback_;
    //              ↑          ↑                    ↑
    //              |          |                    |
    //          返回值void   参数1: plugin_name   参数2: notification
};
```

**类型拆解**:

```cpp
std::function<void(const std::string&, const std::string&)>
```

- **`std::function`**: C++11 函数包装器，可以存储任何可调用对象（函数、Lambda、函数对象）
- **返回值类型**: `void`（无返回值）
- **参数1**: `const std::string& plugin_name` - 发送通知的插件名称
- **参数2**: `const std::string& notification` - 通知内容（通常是 JSON 字符串）

---

### 2.2 接口定义

**IMCPClient 接口** (`mcp_client.h` 第 102 行):

```cpp
class IMCPClient {
public:
    // ====================================================================
    // 设置通知回调函数
    // ====================================================================
    virtual void setNotificationCallback(
        std::function<void(const std::string&, const std::string&)> callback
    ) = 0;
};
```

**MCPClient 实现** (`mcp_client.h` 第 131 行):

```cpp
class MCPClient : public IMCPClient {
public:
    void setNotificationCallback(
        std::function<void(const std::string&, const std::string&)> callback
    ) override;
};
```

---

## 3️⃣ 设置回调

### 3.1 setNotificationCallback 实现⭐

**代码位置**: `mcp/src/mcp_client.cpp` 第 379-381 行

```cpp
void MCPClient::setNotificationCallback(
    std::function<void(const std::string&, const std::string&)> callback
) {
    // 直接赋值给成员变量
    notification_callback_ = callback;
}
```

**实现非常简单**:

- 仅仅是将传入的 `callback` 赋值给 `notification_callback_`
- 没有线程同步（因为通常在 `connect()` 之前设置）

---

### 3.2 使用示例

#### 示例1: Lambda 表达式（最常用）⭐⭐⭐

```cpp
MCPClient client;

// 设置回调（使用 Lambda）
client.setNotificationCallback([](const std::string& plugin_name,
                                   const std::string& notification) {
    std::cout << "Notification from " << plugin_name << ": "
              << notification << std::endl;
});

// 连接到服务器
client.connect("/usr/local/bin/mcp_server", {});
```

---

#### 示例2: 函数指针

```cpp
// 定义处理函数
void handleNotification(const std::string& plugin_name,
                        const std::string& notification) {
    LOG_INFO("Plugin: " + plugin_name + ", Notification: " + notification);
}

// 设置回调
MCPClient client;
client.setNotificationCallback(handleNotification);
```

---

#### 示例3: 成员函数（捕获 this）⭐⭐

```cpp
class MyApplication {
private:
    MCPClient client_;

public:
    void initialize() {
        // 捕获 this，调用成员函数
        client_.setNotificationCallback([this](const std::string& plugin_name,
                                               const std::string& notification) {
            this->onNotification(plugin_name, notification);
        });

        client_.connect("/usr/local/bin/mcp_server", {});
    }

    void onNotification(const std::string& plugin_name,
                       const std::string& notification) {
        // 可以访问成员变量
        std::cout << "App received notification from " << plugin_name << std::endl;
    }
};
```

---

#### 示例4: MCPServiceIntegrator 实际使用⭐⭐⭐

**代码位置**: `mcp/src/mcp_tool_manager.cpp` 第 239-243 行

```cpp
bool MCPServiceIntegrator::initialize(const std::string& mcp_server_path,
                                      const std::vector<std::string>& mcp_args) {
    // 创建MCP客户端
    mcp_client_ = std::make_shared<MCPClient>();

    // ====================================================================
    // 设置通知回调
    // ====================================================================
    mcp_client_->setNotificationCallback(
        [this](const std::string& plugin_name, const std::string& notification) {
            // 转发给 tool_manager_ 处理
            if (tool_manager_) {
                tool_manager_->processNotification(plugin_name, notification);
            }
        }
    );

    // 连接到MCP服务器
    if (!mcp_client_->connect(mcp_server_path_, mcp_args_)) {
        LOG_ERROR("Failed to connect to MCP server: " + mcp_server_path_);
        return false;
    }

    // 创建工具管理器
    tool_manager_ = std::make_shared<MCPToolManager>(mcp_client_);

    // ...
}
```

**设计思路**:

- `MCPServiceIntegrator` 捕获 `this`
- 将通知转发给 `tool_manager_->processNotification()`
- 实现了分层架构：MCPClient → MCPServiceIntegrator → MCPToolManager

---

## 4️⃣ 调用时机

### 4.1 STDIO 模式调用路径⭐⭐⭐

**调用点**: `mcp/src/mcp_client.cpp` 第 461-472 行

```cpp
void MCPClient::processNotificationsStdio() {
    // ... 读取和解析消息 ...

    while ((pos = line.find('\n')) != std::string::npos) {
        std::string message = line.substr(0, pos);
        line.erase(0, pos + 1);

        if (!message.empty()) {
            MCPResponse response = parseJSONRPCResponse(message);

            // ================================================================
            // 检查是否是通知
            // ================================================================
            if (response.id.empty() && !response.error.empty()) {
                // 这是一个通知

                // 1️⃣ 检查回调是否设置
                if (notification_callback_) {
                    // ====================================================
                    // 2️⃣ 解析通知内容
                    // ====================================================
                    try {
                        Json::Value root;
                        Json::Reader reader;
                        if (reader.parse(message, root)) {
                            std::string method = root["method"].asString();

                            // 只处理 notifications/message 类型
                            if (method == "notifications/message") {
                                const Json::Value& params = root["params"];
                                std::string plugin_name = params["pluginName"].asString();
                                std::string notification = params["notification"].asString();

                                // ============================================
                                // 3️⃣ 调用回调函数 ⭐⭐⭐
                                // ============================================
                                notification_callback_(plugin_name, notification);
                            }
                        }
                    } catch (const std::exception& e) {
                        LOG_WARN("Failed to parse notification: " + std::string(e.what()));
                    }
                }
            } else {
                // 这是一个响应，放入队列
                std::lock_guard<std::mutex> lock(queue_mutex_);
                response_queue_.push(response);
                queue_cv_.notify_one();
            }
        }
    }
}
```

---

### 4.2 调用流程图

```mermaid
sequenceDiagram
    participant Server as MCP Server
    participant Thread as 通知线程<br/>(processNotificationsStdio)
    participant Callback as notification_callback_
    participant App as 用户代码

    Server->>Thread: 1. 发送通知 (stdout)<br/>{"method":"notifications/message",...}

    Thread->>Thread: 2. read() 读取数据
    Thread->>Thread: 3. parseJSONRPCResponse()

    Thread->>Thread: 4. 检查 response.id.empty()
    Note over Thread: id 为空 → 是通知

    Thread->>Thread: 5. 检查 notification_callback_
    Note over Thread: 回调已设置

    Thread->>Thread: 6. 解析 JSON<br/>提取 plugin_name 和 notification

    Thread->>Callback: 7. notification_callback_(<br/>  plugin_name,<br/>  notification<br/>)
    activate Callback

    Callback->>App: 8. 执行用户定义的逻辑
    Note over App: 例如：<br/>- 打印日志<br/>- 更新UI<br/>- 触发事件

    App-->>Callback: 9. 返回
    deactivate Callback

    Thread->>Thread: 10. 继续循环读取
```

---

### 4.3 通知消息格式

**JSON-RPC 通知格式**:

```json
{
  "jsonrpc": "2.0",
  "method": "notifications/message",
  "params": {
    "pluginName": "weather",
    "notification": "Weather data updated successfully"
  }
}
```

**字段说明**:

- `method`: 固定为 `"notifications/message"`
- `params.pluginName`: 发送通知的插件名称
- `params.notification`: 通知内容（可以是字符串或 JSON）

---

## 5️⃣ 实际使用示例

### 5.1 简单日志记录

```cpp
#include <iostream>
#include "agent_rpc/mcp/mcp_client.h"

int main() {
    MCPClient client;

    // ====================================================================
    // 设置回调：简单打印
    // ====================================================================
    client.setNotificationCallback([](const std::string& plugin_name,
                                       const std::string& notification) {
        std::cout << "[NOTIFICATION] Plugin: " << plugin_name
                  << ", Message: " << notification << std::endl;
    });

    // 连接到服务器
    client.connect("/usr/local/bin/mcp_server", {});

    // 主线程继续工作
    // 通知会在后台线程中被处理

    // ...

    client.disconnect();
    return 0;
}
```

**输出示例**:

```
[NOTIFICATION] Plugin: weather, Message: Weather data updated successfully
[NOTIFICATION] Plugin: calculator, Message: Calculation completed
```

---

### 5.2 JSON 解析与分发

```cpp
#include <json/json.h>
#include "agent_rpc/mcp/mcp_client.h"

class NotificationHandler {
public:
    void handle(const std::string& plugin_name, const std::string& notification) {
        // 尝试解析 JSON
        Json::Value root;
        Json::Reader reader;

        if (reader.parse(notification, root)) {
            // 根据插件名称分发
            if (plugin_name == "weather") {
                handleWeatherNotification(root);
            } else if (plugin_name == "calculator") {
                handleCalculatorNotification(root);
            } else {
                std::cout << "Unknown plugin: " << plugin_name << std::endl;
            }
        } else {
            // 不是 JSON，直接处理
            std::cout << "Plain text notification: " << notification << std::endl;
        }
    }

private:
    void handleWeatherNotification(const Json::Value& data) {
        std::cout << "Weather update: "
                  << data["temperature"].asInt() << "°C" << std::endl;
    }

    void handleCalculatorNotification(const Json::Value& data) {
        std::cout << "Calculation result: "
                  << data["result"].asDouble() << std::endl;
    }
};

int main() {
    MCPClient client;
    NotificationHandler handler;

    // 设置回调：使用 handler
    client.setNotificationCallback([&handler](const std::string& plugin_name,
                                               const std::string& notification) {
        handler.handle(plugin_name, notification);
    });

    client.connect("/usr/local/bin/mcp_server", {});

    // ...

    return 0;
}
```

---

### 5.3 事件队列模式⭐⭐

```cpp
#include <queue>
#include <mutex>
#include <condition_variable>
#include "agent_rpc/mcp/mcp_client.h"

class EventQueue {
private:
    struct Event {
        std::string plugin_name;
        std::string notification;
    };

    std::queue<Event> queue_;
    std::mutex mutex_;
    std::condition_variable cv_;

public:
    // 由通知线程调用（生产者）
    void push(const std::string& plugin_name, const std::string& notification) {
        {
            std::lock_guard<std::mutex> lock(mutex_);
            queue_.push({plugin_name, notification});
            cv_.notify_one();
        }
    }

    // 由主线程调用（消费者）
    Event pop() {
        std::unique_lock<std::mutex> lock(mutex_);
        cv_.wait(lock, [this]{ return !queue_.empty(); });

        Event event = queue_.front();
        queue_.pop();
        return event;
    }
};

int main() {
    MCPClient client;
    EventQueue event_queue;

    // ====================================================================
    // 设置回调：放入事件队列
    // ====================================================================
    client.setNotificationCallback([&event_queue](const std::string& plugin_name,
                                                   const std::string& notification) {
        event_queue.push(plugin_name, notification);  // 快速放入队列，立即返回
    });

    client.connect("/usr/local/bin/mcp_server", {});

    // ====================================================================
    // 主线程：从事件队列处理
    // ====================================================================
    std::thread event_processor([&event_queue]() {
        while (true) {
            auto event = event_queue.pop();  // 阻塞等待

            // 处理事件（可能很耗时）
            std::cout << "Processing notification from " << event.plugin_name
                      << ": " << event.notification << std::endl;

            // 复杂的处理逻辑...
        }
    });

    event_processor.join();
    return 0;
}
```

**设计优势**:

- ✅ 回调快速返回（仅放入队列）
- ✅ 不阻塞通知线程
- ✅ 主线程可以按自己的节奏处理事件

---

## 6️⃣ 设计模式

### 6.1 观察者模式 (Observer Pattern)

`notification_callback_` 是**观察者模式**的典型应用：

```
Subject (被观察者)          Observer (观察者)
┌─────────────────┐         ┌──────────────────┐
│  MCP Server     │         │  MCPClient       │
│                 │         │                  │
│  - 发送通知 ────┼────────>│ - 接收通知       │
│                 │         │ - 调用回调       │
└─────────────────┘         └────────┬─────────┘
                                     │
                                     │ notification_callback_
                                     ↓
                            ┌──────────────────┐
                            │  用户代码         │
                            │  - 处理通知      │
                            └──────────────────┘
```

**角色**:

- **Subject**: MCP Server（发送通知）
- **Observer**: `notification_callback_`（处理通知）
- **Concrete Observer**: 用户定义的 Lambda/函数（具体处理逻辑）

---

### 6.2 回调 vs 轮询

**回调模式**（当前实现）:

```cpp
client.setNotificationCallback([](const std::string& plugin_name,
                                   const std::string& notification) {
    // 通知到达时自动调用
    processNotification(plugin_name, notification);
});
```

**优点**:

- ✅ 实时响应
- ✅ 不浪费 CPU（事件驱动）
- ✅ 代码简洁

---

**轮询模式**（假设的替代方案）:

```cpp
while (running) {
    Notification notification = client.popNotification();  // 阻塞或轮询
    if (notification.isValid()) {
        processNotification(notification.plugin_name, notification.content);
    }
    std::this_thread::sleep_for(std::chrono::milliseconds(100));  // 轮询间隔
}
```

**缺点**:

- ❌ 延迟（轮询间隔）
- ❌ CPU 浪费（持续轮询）
- ❌ 代码复杂

---

### 6.3 线程安全注意事项⚠️

**回调在后台线程中执行**，需要注意：

```cpp
class MyApp {
private:
    std::vector<std::string> notifications_;  // 共享数据
    std::mutex mutex_;

public:
    void setupMCP() {
        MCPClient client;

        client.setNotificationCallback([this](const std::string& plugin_name,
                                               const std::string& notification) {
            // ⚠️ 这里在通知线程中执行！

            // ✅ 正确：使用互斥锁保护共享数据
            {
                std::lock_guard<std::mutex> lock(mutex_);
                notifications_.push_back(notification);
            }

            // ❌ 错误：直接访问共享数据（可能竞态条件）
            // notifications_.push_back(notification);  // 不安全！
        });
    }
};
```

---

## 📝 总结

### 核心要点

1. **类型定义**:

   ```cpp
   std::function<void(const std::string&, const std::string&)> notification_callback_;
   ```

2. **设置方法**:

   ```cpp
   client.setNotificationCallback([](const std::string& plugin_name,
                                      const std::string& notification) {
       // 处理逻辑
   });
   ```

3. **调用时机**:
   - 在后台通知线程中
   - 解析到通知消息时
   - 仅当回调被设置时

4. **典型用法**:
   - Lambda 表达式（最常用）
   - 捕获 `this` 调用成员函数
   - 转发给其他组件处理

5. **线程安全**:
   - 回调在通知线程中执行
   - 访问共享数据需要加锁
   - 推荐使用事件队列模式

### 设计优势

✅ **灵活**: 用户自定义处理逻辑  
✅ **解耦**: MCPClient 不关心通知如何处理  
✅ **实时**: 事件驱动，无延迟  
✅ **异步**: 不阻塞主线程

### 最佳实践

1. **在 `connect()` 前设置**: 避免丢失早期通知
2. **快速返回**: 回调中避免耗时操作
3. **线程安全**: 保护共享数据
4. **错误处理**: try-catch 避免回调异常影响通知线程
5. **事件队列**: 复杂处理推荐使用队列模式
