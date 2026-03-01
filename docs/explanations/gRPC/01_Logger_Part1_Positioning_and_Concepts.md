# Logger 日志系统详解 Part 1: 模块定位与核心概念

> 本文档是Logger模块的第一部分，涵盖**模块定位**和**核心概念与数据结构**

---

## 第1部分：模块定位

### 1.1 问题背景

**没有日志系统会怎样？**

在分布式RPC系统中，如果没有统一的日志系统，会面临以下严重问题：

1. **调试困难**：
   - 多进程、多线程环境下，使用printf/cout调试信息混乱无序
   - 无法区分不同线程的输出
   - 无法知道日志的来源文件和行号
   - 无时间戳，无法还原事件发生顺序

2. **故障排查困难**：
   - 系统出错时，无法快速定位问题发生的时间点
   - 缺乏调用栈和上下文信息
   - 无法区分错误级别（是普通警告还是致命错误？）

3. **性能问题**：
   - 同步IO会阻塞主线程
   - 频繁的文件写入影响系统吞吐量
   - 无法控制日志级别，生产环境打印大量调试信息

4. **运维困难**：
   - 日志文件无限增长，占满磁盘空间
   - 无法按时间或大小轮转日志
   - 分析日志需要人工grep，效率低

**现有方案的不足**：

- `std::cout/printf`: 无格式化、无级别、无线程安全
- 简单封装: 功能单一，无法满足生产环境需求
- 第三方库: 引入额外依赖，增加系统复杂度

### 1.2 模块职责

**Logger模块的核心职责**：

> 提供线程安全的、异步的、可配置的、多级别的日志记录能力，支持控制台和文件输出，具备日志轮转功能。

**✅ Logger负责**：

- 提供统一的日志记录API（trace/debug/info/warn/error/fatal）
- 支持6个日志级别，可运行时动态调整
- 异步日志处理，避免阻塞主线程
- 多种输出方式：控制台（彩色）、文件
- 日志格式化，包含时间戳、级别、线程ID、源文件位置
- 文件轮转，按大小自动切分日志文件
- 结构化日志，支持携带自定义字段
- 线程安全，多线程环境下可靠工作

**❌ Logger不负责**：

- 日志的集中存储和聚合（需要ELK等外部系统）
- 日志的检索和分析（需要日志分析工具）
- 日志的加密和压缩
- 分布式追踪（需要单独的Tracing系统，如Jaeger）
- 日志的远程传输（虽然可通过自定义Appender扩展）

**在整个Agent-Communication系统中的定位**：

- **基础设施层**：最底层的组件，零依赖
- **被广泛使用**：所有其他模块都使用Logger
- **第一个初始化**：框架启动时最先初始化Logger

### 1.3 依赖关系

#### 依赖关系图

```mermaid
graph TD
    Logger[Logger模块] --> StdLib[C++标准库]

    RpcServer[RpcServer] --> Logger
    RpcClient[RpcClient] --> Logger
    CircuitBreaker[CircuitBreaker] --> Logger
    LoadBalancer[LoadBalancer] --> Logger
    ServiceRegistry[ServiceRegistry] --> Logger
    Metrics[Metrics] --> Logger
    RpcFramework[RpcFramework] --> Logger

    style Logger fill:#4CAF50,stroke:#2E7D32,color:#fff
    style StdLib fill:#9E9E9E,stroke:#616161,color:#fff
```

#### 上游依赖

**唯一依赖：C++标准库**

| 标准库组件              | 用途         | 头文件                 |
| ----------------------- | ------------ | ---------------------- |
| std::mutex              | 线程同步     | `<mutex>`              |
| std::thread             | 异步日志线程 | `<thread>`             |
| std::queue              | 日志消息队列 | `<queue>`              |
| std::condition_variable | 线程通信     | `<condition_variable>` |
| std::atomic             | 无锁状态标志 | `<atomic>`             |
| std::fstream            | 文件IO       | `<fstream>`            |
| std::chrono             | 时间戳       | `<chrono>`             |

**为什么零项目依赖？**

- 作为基础设施，必须最先初始化
- 避免循环依赖
- 保持模块独立性和可复用性

#### 下游依赖

**所有其他模块都依赖Logger**：

- `RpcServer`: 记录服务启动、请求处理、错误
- `RpcClient`: 记录连接状态、请求发送、响应接收
- `CircuitBreaker`: 记录熔断器状态变化
- `LoadBalancer`: 记录负载均衡决策
- `ServiceRegistry`: 记录服务注册、发现、健康检查
- `Metrics`: 记录监控指标的收集
- `RpcFramework`: 记录框架初始化、生命周期事件

**典型日志调用示例**：

```cpp
// RpcServer中的使用
LOG_INFO("RPC server started on " + server_address);
LOG_ERROR("Failed to process request: " + error_message);

// CircuitBreaker中的使用
LOG_WARN("Circuit breaker opened for service: " + service_name);
```

---

## 第2部分：核心概念与数据结构

### 2.1 核心概念定义

#### 概念1：日志级别 (LogLevel)

**定义**：日志级别表示日志消息的重要程度和紧急程度，用于过滤和分类日志。

**枚举定义** ([logger.h:18-25](file:///Users/panyihang/Downloads/Projects/-agent-communication/include/agent_rpc/logger.h#L18-L25))：

```cpp
enum class LogLevel {
    TRACE = 0,  // 最详细的跟踪信息
    DEBUG = 1,  // 调试信息
    INFO  = 2,  // 一般信息性消息
    WARN  = 3,  // 警告信息
    ERROR = 4,  // 错误信息
    FATAL = 5   // 严重错误，可能导致程序终止
};
```

**级别语义**：

| 级别  | 数值 | 用途             | 使用场景举例                            |
| ----- | ---- | ---------------- | --------------------------------------- |
| TRACE | 0    | 最详细的执行轨迹 | 函数进入/退出、循环每次迭代、变量值变化 |
| DEBUG | 1    | 调试信息         | 中间计算结果、分支判断、对象状态        |
| INFO  | 2    | 一般信息         | 服务启动、配置加载、连接建立、请求成功  |
| WARN  | 3    | 警告             | 使用默认配置、重试操作、非致命错误      |
| ERROR | 4    | 错误             | 请求处理失败、连接断开、资源不足        |
| FATAL | 5    | 致命错误         | 初始化失败、无法恢复的错误、即将崩溃    |

**级别的数值意义**：

- 数值越大，重要性越高
- 日志过滤：只输出级别 >= 配置级别的日志
- 例如：设置级别为INFO(2)，则TRACE(0)和DEBUG(1)不会输出

**设计理由**：

- 使用`enum class`而非`enum`：避免名称空间污染
- 显式指定数值：明确级别的优先顺序
- 6个级别：足够细粒度，又不过于复杂（参考spdlog、log4j等主流日志库）

#### 概念2：日志条目 (LogEntry)

**定义**：日志条目是日志系统处理的基本单位，包含一条日志的完整信息。

**结构定义** ([logger.h:41-50](file:///Users/panyihang/Downloads/Projects/-agent-communication/include/agent_rpc/logger.h#L41-L50))：

```cpp
struct LogEntry {
    LogLevel level;                              // 日志级别
    std::string message;                         // 日志消息内容
    std::string source_file;                     // 源文件名
    int line_number;                             // 源代码行号
    std::string function_name;                   // 函数名
    std::thread::id thread_id;                   // 线程ID
    std::chrono::system_clock::time_point timestamp; // 时间戳
    std::map<std::string, std::string> fields;   // 结构化字段（可选）
};
```

**字段详解**：

- `level`: 该条日志的级别，用于过滤和格式化
- `message`: 实际的日志内容，用户提供
- `source_file`: 日志产生的源文件路径（通过`__FILE__`宏获取）
- `line_number`: 源代码行号（通过`__LINE__`宏获取）
- `function_name`: 函数名（通过`__FUNCTION__`宏获取）
- `thread_id`: 产生日志的线程ID，用于区分多线程环境下的日志
- `timestamp`: 日志产生的精确时间点（系统时钟）
- `fields`: 可选的结构化字段，用于携带额外的键值对信息

**类比理解**：
类似于一个"日志快照"，记录了一条日志产生时的完整上下文。

#### 概念3：日志格式化 (Log Formatting)

**定义**：将LogEntry转换为可读字符串的过程。

**格式模板** ([logger.h:36](file:///Users/panyihang/Downloads/Projects/-agent-communication/include/agent_rpc/logger.h#L36))：

```cpp
std::string log_format = "[%Y-%m-%d %H:%M:%S.%f] [%l] [%t] [%s:%n] %v";
```

**占位符说明**：

| 占位符                 | 含义                             | 示例                      |
| ---------------------- | -------------------------------- | ------------------------- |
| `%Y-%m-%d %H:%M:%S.%f` | 时间戳（年-月-日 时:分:秒.毫秒） | `2026-02-09 08:20:30.123` |
| `%l`                   | 日志级别                         | `INFO`, `ERROR`           |
| `%t`                   | 线程ID                           | `140735268663296`         |
| `%s`                   | 源文件名                         | `rpc_server.cpp`          |
| `%n`                   | 行号                             | `125`                     |
| `%f`                   | 函数名                           | `handleRequest`           |
| `%v`                   | 日志消息                         | 用户提供的消息内容        |

**格式化示例**：

输入LogEntry：

```cpp
level = INFO
message = "Server started"
source_file = "main.cpp"
line_number = 42
...
```

输出字符串：

```
[2026-02-09 08:20:30.123] [INFO ] [140735268663296] [main.cpp:42] Server started
```

#### 概念4：日志输出器 (LogAppender)

**定义**：负责将格式化后的日志写入具体目标（控制台、文件等）的组件。

**设计模式**：策略模式

- `LogAppender`是抽象接口
- `ConsoleAppender`、`FileAppender`是具体策略

**为什么需要Appender抽象？**

- 解耦：日志的生成和输出分离
- 扩展性：可以轻松添加新的输出方式（网络、数据库等）
- 灵活性：可以同时输出到多个目标

### 2.2 枚举和常量

#### LogLevel枚举

已在2.1节详细说明。

#### 默认配置常量

**定义位置** ([logger.h:28-38](file:///Users/panyihang/Downloads/Projects/-agent-communication/include/agent_rpc/logger.h#L28-L38))

| 常量             | 默认值           | 理由                                |
| ---------------- | ---------------- | ----------------------------------- |
| `level`          | `LogLevel::INFO` | 生产环境常用级别，过滤掉TRACE/DEBUG |
| `log_file`       | `""` (空)        | 开发环境优先控制台，无需文件        |
| `console_output` | `true`           | 开发调试时方便查看                  |
| `file_output`    | `false`          | 默认不写文件，避免权限问题          |
| `async_logging`  | `true`           | 异步避免阻塞，生产环境必需          |
| `max_file_size`  | `100MB`          | 平衡单文件大小和文件数量            |
| `max_files`      | `10`             | 保留足够历史，又不占用过多空间      |
| `color_output`   | `true`           | 控制台彩色输出，提升可读性          |

**max_file_size = 100MB的理由**：

- 太小：频繁轮转，产生大量小文件
- 太大：单文件难以打开和分析
- 100MB：适合vim/less等工具查看，又能容纳足够日志

**max_files = 10的理由**：

- 假设每小时产生1个100MB文件
- 10个文件 = 10小时的历史日志
- 总占用 = 1GB，可接受

### 2.3 配置结构

#### LogConfig结构体

**定义** ([logger.h:28-38](file:///Users/panyihang/Downloads/Projects/-agent-communication/include/agent_rpc/logger.h#L28-L38))：

```cpp
struct LogConfig {
    LogLevel level = LogLevel::INFO;
    std::string log_file = "";
    bool console_output = true;
    bool file_output = false;
    bool async_logging = true;
    size_t max_file_size = 100 * 1024 * 1024; // 100MB
    int max_files = 10;
    std::string log_format = "[%Y-%m-%d %H:%M:%S.%f] [%l] [%t] [%s:%n] %v";
    bool color_output = true;
};
```

**字段详解**：

##### level - 日志级别

- **类型**：`LogLevel`
- **默认值**：`LogLevel::INFO`
- **作用**：只输出级别 >= level的日志
- **运行时可变**：是（通过`Logger::setLevel()`）

##### log_file - 日志文件路径

- **类型**：`std::string`
- **默认值**：`""`（空字符串）
- **作用**：文件输出的路径，空表示不输出到文件
- **示例**：`"/var/log/myapp/server.log"`
- **注意**：路径必须有写权限

##### console_output - 是否输出到控制台

- **类型**：`bool`
- **默认值**：`true`
- **作用**：控制是否创建ConsoleAppender

##### file_output - 是否输出到文件

- **类型**：`bool`
- **默认值**：`false`
- **作用**：控制是否创建FileAppender
- **前提**：`log_file`不为空

##### async_logging - 是否异步日志

- **类型**：`bool`
- **默认值**：`true`
- **作用**：
  - true: 使用异步日志线程，主线程不阻塞
  - false: 同步写入，可能影响性能
- **推荐**：生产环境必须true

##### max_file_size - 单个日志文件最大大小

- **类型**：`size_t`（字节数）
- **默认值**：`100 * 1024 * 1024` (100MB)
- **作用**：触发文件轮转的阈值
- **推荐范围**：10MB - 500MB

##### max_files - 保留的历史文件数

- **类型**：`int`
- **默认值**：`10`
- **作用**：轮转时保留的最大文件数，超过会删除最旧的
- **示例**：
  ```
  app.log      (当前)
  app.1.log    (历史1)
  app.2.log    (历史2)
  ...
  app.10.log   (历史10，最老)
  ```

##### log_format - 格式模板

- **类型**：`std::string`
- **默认值**：`"[%Y-%m-%d %H:%M:%S.%f] [%l] [%t] [%s:%n] %v"`
- **作用**：定义日志的输出格式
- **可扩展**：支持自定义格式

##### color_output - 彩色输出

- **类型**：`bool`
- **默认值**：`true`
- **作用**：控制台输出时是否使用ANSI颜色代码
- **注意**：文件输出时应设为false

**配置项之间的依赖关系**：

```mermaid
graph TD
    A[file_output=true] -->|需要| B[log_file非空]
    C[async_logging=true] -->|创建| D[AsyncLogger]
    E[console_output=true] -->|创建| F[ConsoleAppender]
    G[file_output=true] -->|创建| H[FileAppender]
    H -->|使用| I[max_file_size]
    H -->|使用| J[max_files]
```

---

## 下一部分

继续阅读：[Part 2: LogFormatter类详解](./01_Logger_Part2_LogFormatter.md)

本部分涵盖了Logger模块的定位、核心概念和数据结构。下一部分将详细分析LogFormatter类的成员变量和方法实现。
