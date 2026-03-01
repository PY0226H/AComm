# MCPClient 客户端详解 - STDIO部分 (Part 1)

**文件路径**:

- 头文件：`mcp/include/agent_rpc/mcp/mcp_client.h` (266行)
- 实现：`mcp/src/mcp_client.cpp` (960行)

**模块类型**: 客户端核心 - MCP协议客户端实现  
**讲解范围**: 重点讲解 **STDIO传输模式**（SSE模式仅概述）  
**讲解日期**: 2026-02-02

---

## 📋 目录

1. [模块概述](#1️⃣-模块概述)
2. [数据结构](#2️⃣-数据结构)
3. [架构设计](#3️⃣-架构设计)
4. [连接管理](#4️⃣-连接管理-stdio)
5. [进程管理](#5️⃣-进程管理)

---

## 1️⃣ 模块概述

### 1.1 MCPClient 是什么？

`MCPClient` 是 **MCP (Model Context Protocol) 客户端**的C++实现，负责与MCP服务器通信，提供工具调用、提示获取、资源读取等功能。

**核心职责**：

- 启动/停止 MCP 服务器进程（STDIO模式）
- 维护与服务器的双向通信管道
- 发送 JSON-RPC 请求
- 接收并解析响应
- 处理服务器主动推送的通知

### 1.2 两种传输模式

| 传输模式  | 通信方式                  | 适用场景 | 实现复杂度 |
| --------- | ------------------------- | -------- | ---------- |
| **STDIO** | 标准输入/输出             | 本地进程 | 中         |
| **SSE**   | Server-Sent Events (HTTP) | 远程服务 | 高         |

**本讲解重点**: STDIO 模式（本地进程通信）

---

### 1.3 系统架构

```mermaid
graph TB
    subgraph "Client Process (父进程)"
        MCPClient[MCPClient]
        App[Application<br/>应用层]
        NotifyThread[Notification Thread<br/>通知线程]
        ResponseQueue[Response Queue<br/>响应队列]
    end

    subgraph "Server Process (子进程)"
        MCPServer[MCP Server<br/>可执行文件]
    end

    App -->|connect| MCPClient
    App -->|listTools/callTool| MCPClient

    MCPClient -->|fork/exec| MCPServer
    MCPClient <-->|stdin_pipe<br/>JSON-RPC Request| MCPServer
    MCPClient <-->|stdout_pipe<br/>JSON-RPC Response| MCPServer

    MCPServer -.->|Notification| NotifyThread
    NotifyThread -.->|callback| App

    MCPClient -->|Response| ResponseQueue
    ResponseQueue -->|wait_for| App

    style MCPClient fill:#f96,stroke:#333,stroke-width:4px
    style MCPServer fill:#9cf,stroke:#333,stroke-width:2px
```

---

### 1.4 通信流程

**STDIO 模式工作原理**：

```
1. 父进程（MCPClient）
   ↓
2. fork() 创建子进程
   ↓
3. 子进程 execv() 启动 MCP Server
   ↓
4. 父进程通过管道 (pipe) 与子进程通信
   ├─ stdin_pipe_  (父→子，发送请求)
   └─ stdout_pipe_ (子→父，接收响应)
   ↓
5. JSON-RPC 协议交换消息
   ↓
6. 子进程退出时，父进程 waitpid() 回收
```

**管道通信示意图**：

```
┌─────────────────────────────────┐
│    MCPClient (父进程)            │
│                                  │
│  stdin_pipe_[1] ──┐              │
│                   │              │
│  stdout_pipe_[0] ─┼─┐            │
└───────────────────│─│────────────┘
                    │ │
        ┌───────────┘ └───────────┐
        │                         │
        ↓                         ↑
     stdin                     stdout
        ↓                         ↑
┌───────│─────────────────────────│─┐
│       │   MCP Server (子进程)   │ │
│       │                         │ │
│   接收请求                    发送响应│
└─────────────────────────────────────┘
```

---

## 2️⃣ 数据结构

### 2.1 MCPTransportType - 传输类型

```cpp
enum class MCPTransportType {
    STDIO,      // 标准输入输出（本地进程）
    SSE         // Server-Sent Events（HTTP 远程）
};
```

---

### 2.2 MCPTool - 工具定义

```cpp
struct MCPTool {
    std::string name;           // 工具名称，如 "calculator"
    std::string description;    // 工具描述
    std::string input_schema;   // JSON Schema 定义参数
};
```

**示例**：

```cpp
MCPTool tool;
tool.name = "calculator";
tool.description = "执行数学表达式计算";
tool.input_schema = R"({
    "type": "object",
    "properties": {
        "expression": {"type": "string"}
    },
    "required": ["expression"]
})";
```

---

### 2.3 MCPRequest - 请求结构

```cpp
struct MCPRequest {
    std::string method;   // JSON-RPC 方法，如 "tools/list"
    std::string params;   // JSON 格式参数
    std::string id;       // 请求 ID（用于匹配响应）
};
```

**JSON-RPC 请求示例**：

```json
{
  "jsonrpc": "2.0",
  "method": "tools/call",
  "params": {
    "name": "calculator",
    "arguments": { "expression": "2+3" }
  },
  "id": "call_tool_1706870400"
}
```

---

### 2.4 MCPResponse - 响应结构

```cpp
struct MCPResponse {
    std::string id;       // 对应请求的 ID
    std::string result;   // 成功时的结果 (JSON)
    std::string error;    // 失败时的错误信息
    bool is_error = false; // 是否为错误
};
```

**JSON-RPC 响应示例（成功）**：

```json
{
  "jsonrpc": "2.0",
  "id": "call_tool_1706870400",
  "result": {
    "content": [{ "type": "text", "text": "5" }]
  }
}
```

**JSON-RPC 响应示例（失败）**：

```json
{
  "jsonrpc": "2.0",
  "id": "call_tool_1706870400",
  "error": {
    "code": -32601,
    "message": "Tool not found"
  }
}
```

---

### 2.5 MCPConnectionConfig - 连接配置

```cpp
struct MCPConnectionConfig {
    MCPTransportType transport = MCPTransportType::STDIO;

    // ========== STDIO 模式配置 ==========
    std::string server_path;                    // MCP Server 可执行文件路径
    std::vector<std::string> server_args;       // 启动参数

    // ========== SSE 模式配置 ==========
    std::string sse_url;                        // SSE 服务器 URL
    std::string api_key;                        // API Key
    int connect_timeout_ms = 5000;              // 连接超时
    int request_timeout_ms = 30000;             // 请求超时
    bool verify_ssl = true;                     // SSL 验证
};
```

**STDIO 配置示例**：

```cpp
MCPConnectionConfig config;
config.transport = MCPTransportType::STDIO;
config.server_path = "/path/to/mcp_server";
config.server_args = {"--log-level", "info"};
```

---

## 3️⃣ 架构设计

### 3.1 类结构

```mermaid
classDiagram
    class IMCPClient {
        <<interface>>
        +connect() bool
        +disconnect() void
        +isConnected() bool
        +listTools() vector~MCPTool~
        +callTool() MCPResponse
        +listPrompts() vector~MCPPrompt~
        +listResources() vector~MCPResource~
        +setNotificationCallback() void
    }

    class MCPClient {
        -MCPConnectionConfig config_
        -atomic~bool~ connected_
        -atomic~bool~ running_

        // STDIO 成员
        -int server_pid_
        -int stdin_pipe_
        -int stdout_pipe_

        // 消息队列
        -queue~MCPResponse~ response_queue_
        -mutex queue_mutex_
        -condition_variable queue_cv_
        -thread notification_thread_

        +connect() bool
        +disconnect() void
        +listTools() vector~MCPTool~
        +callTool() MCPResponse

        -startMCPServer() bool
        -stopMCPServer() void
        -sendRequestStdio() bool
        -processNotificationsStdio() void
        -buildJSONRPCRequest() string
        -parseJSONRPCResponse() MCPResponse
    }

    IMCPClient <|-- MCPClient : implements
```

### 3.2 关键成员变量（STDIO部分）

| 变量                   | 类型               | 作用                 |
| ---------------------- | ------------------ | -------------------- |
| `server_pid_`          | int                | 子进程 PID           |
| `stdin_pipe_`          | int                | 向子进程写入的管道FD |
| `stdout_pipe_`         | int                | 从子进程读取的管道FD |
| `connected_`           | atomic\<bool\>     | 是否已连接           |
| `running_`             | atomic\<bool\>     | 通知线程是否运行     |
| response*queue*        | queue<MCPResponse> | 响应队列             |
| `queue_mutex_`         | mutex              | 队列锁               |
| `queue_cv_`            | condition_variable | 队列条件变量         |
| `notification_thread_` | thread             | 通知处理线程         |

---

## 4️⃣ 连接管理 (STDIO)

### 4.1 connect - 连接服务器⭐核心函数

#### 函数签名

```cpp
// 重载1：简化版（仅STDIO）
bool connect(const std::string& server_path, const std::vector<std::string>& args = {});

// 重载2：完整版（支持STDIO + SSE）
bool connect(const MCPConnectionConfig& config);
```

#### 实现代码（详细注释版）

**重载1（简化版）**：

```cpp
bool MCPClient::connect(const std::string& server_path, const std::vector<std::string>& args) {
    // 1️⃣ 构建 STDIO 配置
    MCPConnectionConfig config;
    config.transport = MCPTransportType::STDIO;
    config.server_path = server_path;
    config.server_args = args;

    // 2️⃣ 委托给完整版
    return connect(config);
}
```

**重载2（完整版）**：

```cpp
bool MCPClient::connect(const MCPConnectionConfig& config) {

    // ========================================================================
    // 阶段1: 检查状态
    // ========================================================================

    // 1️⃣ 检查是否已连接
    if (connected_) {
        LOG_WARN("MCP client already connected");
        return true;  // 重复连接，返回成功
    }

    // 2️⃣ 保存配置
    config_ = config;
    transport_type_ = config.transport;

    bool success = false;

    // ========================================================================
    // 阶段2: STDIO 模式连接
    // ========================================================================

    // 3️⃣ 判断传输类型
    if (transport_type_ == MCPTransportType::STDIO) {

        // 3.1 保存服务器路径和参数
        server_path_ = config.server_path;
        server_args_ = config.server_args;

        // 3.2 启动 MCP Server 进程
        if (!startMCPServer()) {
            LOG_ERROR("Failed to start MCP server");
            return false;
        }

        // ====================================================================
        // 阶段3: 设置状态标志
        // ====================================================================

        // 4️⃣ 标记已连接
        connected_ = true;
        running_ = true;

        // ====================================================================
        // 阶段4: 启动通知处理线程
        // ====================================================================

        // 5️⃣ 创建线程处理服务器的异步通知
        notification_thread_ = std::thread([this]() {
            processNotificationsStdio();  // 线程执行函数
        });

        // 5.1 记录成功日志
        LOG_INFO("MCP client connected to server (STDIO): " + server_path_);
        success = true;

    } else if (transport_type_ == MCPTransportType::SSE) {
        // SSE 模式（本讲解忽略）
        // ...
    }

    return success;
}
```

#### connect 流程图

```mermaid
flowchart TD
    Start[开始 connect] --> CheckConnected{已连接?}
    CheckConnected -->|是| ReturnTrue[返回 true]

    CheckConnected -->|否| SaveConfig[保存配置]
    SaveConfig --> CheckType{transport_type?}

    CheckType -->|STDIO| StartServer[startMCPServer]
    CheckType -->|SSE| ConnectSSE[connectSSE<br/>本讲解忽略]

    StartServer --> CheckSuccess{成功?}
    CheckSuccess -->|否| ReturnFalse[返回 false]

    CheckSuccess -->|是| SetFlags[connected=true<br/>running=true]
    SetFlags --> StartThread[启动通知线程<br/>processNotificationsStdio]
    StartThread --> LogInfo[LOG_INFO]
    LogInfo --> ReturnTrue

    ConnectSSE --> SetFlags

    ReturnTrue --> End[结束]
    ReturnFalse --> End

    style StartServer fill:#f96
    style StartThread fill:#9f9
```

---

### 4.2 disconnect - 断开连接

#### 函数签名

```cpp
void disconnect();
```

#### 实现代码

```cpp
void MCPClient::disconnect() {

    // 1️⃣ 检查是否已连接
    if (!connected_) {
        return;  // 未连接，直接返回
    }

    // ========================================================================
    // 阶段1: 停止线程
    // ========================================================================

    // 2️⃣ 设置停止标志
    running_ = false;
    connected_ = false;

    // 3️⃣ 等待通知线程退出joinable() 检查线程是否可join
    if (notification_thread_.joinable()) {
        notification_thread_.join();  // 阻塞等待线程结束
    }

    // ========================================================================
    // 阶段2: 关闭连接
    // ========================================================================

    // 4️⃣ 根据传输类型关闭连接
    if (transport_type_ == MCPTransportType::STDIO) {
        stopMCPServer();  // 停止子进程
    } else if (transport_type_ == MCPTransportType::SSE) {
        disconnectSSE();
    }

    // 5️⃣ 记录日志
    LOG_INFO("MCP client disconnected");
}
```

**disconnect 流程**：

```
1. 检查 connected_
   ↓
2. running_ = false（触发线程退出）
   ↓
3. notification_thread_.join()（等待线程）
   ↓
4. stopMCPServer()（停止子进程）
   ↓
5. 清理资源
```

---

### 4.3 isConnected - 检查连接状态

```cpp
bool isConnected() const override {
    return connected_;  // 原子变量，线程安全
}
```

---

### 4.4 getTransportType - 获取传输类型

```cpp
MCPTransportType getTransportType() const override {
    return transport_type_;
}
```

---

## 5️⃣ 进程管理

### 5.1 startMCPServer - 启动服务器进程⭐核心函数

#### 函数签名

```cpp
bool startMCPServer();  // 私有方法
```

#### 功能说明

**作用**：

1. 创建管道（父子进程通信）
2. fork() 创建子进程
3. 子进程：execv() 启动 MCP Server
4. 父进程：保存管道和PID

#### 实现代码（详细注释版）

```cpp
bool MCPClient::startMCPServer() {

    // ========================================================================
    // 阶段1: 创建管道
    // ========================================================================

    // 1️⃣ 创建管道数组
    //    - stdin_pipe_fd[0]: 读端
    //    - stdin_pipe_fd[1]: 写端
    int stdin_pipe_fd[2];   // 父→子（发送请求）
    int stdout_pipe_fd[2];  // 子→父（接收响应）

    // 2️⃣ 创建管道
    if (pipe(stdin_pipe_fd) == -1 || pipe(stdout_pipe_fd) == -1) {
        LOG_ERROR("Failed to create pipes for MCP server");
        return false;
    }

    // ========================================================================
    // 阶段2: fork 创建子进程
    // ========================================================================

    // 3️⃣ 创建子进程
    server_pid_ = fork();

    if (server_pid_ == -1) {
        // fork 失败
        LOG_ERROR("Failed to fork process for MCP server");
        return false;
    }

    // ========================================================================
    // 阶段3: 子进程逻辑
    // ========================================================================

    if (server_pid_ == 0) {
        // 4️⃣ 子进程代码

        // 4.1 关闭不需要的管道端
        close(stdin_pipe_fd[1]);  // 关闭写端（父进程用）
        close(stdout_pipe_fd[0]); // 关闭读端（父进程用）

        // 4.2 重定向标准输入/输出
        //     - dup2(): 复制文件描述符
        //     - STDIN_FILENO (0): 标准输入
        //     - STDOUT_FILENO (1): 标准输出
        dup2(stdin_pipe_fd[0], STDIN_FILENO);   // stdin  → 管道读端
        dup2(stdout_pipe_fd[1], STDOUT_FILENO); // stdout → 管道写端

        // 4.3 准备 argv 参数
        std::vector<char*> argv;
        argv.push_back(const_cast<char*>(server_path_.c_str()));  // argv[0]

        for (const auto& arg : server_args_) {
            argv.push_back(const_cast<char*>(arg.c_str()));
        }
        argv.push_back(nullptr);  // 必须以 nullptr 结尾

        // 4.4 执行 MCP Server
        //     - execv(): 替换当前进程镜像
        //     - 如果成功，不会返回（进程被替换）
        //     - 如果失败，返回 -1
        execv(server_path_.c_str(), argv.data());

        // 4.5 execv 失败（只有失败才会执行到这里）
        LOG_ERROR("Failed to execute MCP server: " + server_path_);
        exit(1);  // 子进程退出
    }

    // ========================================================================
    // 阶段4: 父进程逻辑
    // ========================================================================

    else {
        // 5️⃣ 父进程代码

        // 5.1 关闭不需要的管道端
        close(stdin_pipe_fd[0]);  // 关闭读端（子进程用）
        close(stdout_pipe_fd[1]); // 关闭写端（子进程用）

        // 5.2 保存管道文件描述符
        stdin_pipe_ = stdin_pipe_fd[1];   // 父进程的写端
        stdout_pipe_ = stdout_pipe_fd[0]; // 父进程的读端

        // 5.3 设置非阻塞模式
        //     - fcntl(): 文件控制
        //     - F_SETFL: 设置文件状态标志
        //     - O_NONBLOCK: 非阻塞模式
        fcntl(stdout_pipe_, F_SETFL, O_NONBLOCK);

        // 5.4 等待服务器启动
        //     - 短暂等待，确保子进程初始化完成
        std::this_thread::sleep_for(std::chrono::milliseconds(100));

        return true;
    }
}
```

#### startMCPServer 流程图

```mermaid
flowchart TD
    Start[startMCPServer] --> CreatePipes[创建管道<br/>pipe stdin_pipe_fd<br/>pipe stdout_pipe_fd]
    CreatePipes --> CheckPipe{pipe<br/>成功?}
    CheckPipe -->|否| Error1[LOG_ERROR<br/>return false]

    CheckPipe -->|是| Fork[fork]
    Fork --> CheckFork{fork<br/>结果?}

    CheckFork -->|<0 失败| Error2[LOG_ERROR<br/>return false]
    CheckFork -->|=0 子进程| ChildProcess
    CheckFork -->|>0 父进程| ParentProcess

    subgraph "子进程逻辑"
        ChildProcess[server_pid=0] --> CloseChild[close stdin_pipe[1]<br/>close stdout_pipe[0]]
        CloseChild --> Dup2[dup2 重定向<br/>stdin → pipe[0]<br/>stdout → pipe[1]]
        Dup2 --> BuildArgv[构建 argv]
        BuildArgv --> Execv[execv 启动 MCP Server]
        Execv -.->|失败| ExecError[LOG_ERROR<br/>exit 1]
        Execv -.->|成功| ServerRunning[MCP Server 运行中]
    end

    subgraph "父进程逻辑"
        ParentProcess[server_pid=子进程PID] --> CloseParent[close stdin_pipe[0]<br/>close stdout_pipe[1]]
        CloseParent --> SavePipes[保存管道FD<br/>stdin_pipe_ = pipe[1]<br/>stdout_pipe_ = pipe[0]]
        SavePipes --> SetNonBlock[fcntl 设置非阻塞<br/>stdout_pipe_]
        SetNonBlock --> Sleep[sleep 100ms<br/>等待服务器启动]
        Sleep --> ReturnTrue[return true]
    end

    Error1 --> End[结束]
    Error2 --> End
    ExecError --> End
    ReturnTrue --> End

    style Fork fill:#f96
    style Execv fill:#9cf
```

---

(继续 Part 2...)
