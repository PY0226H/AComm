# RpcFramework 框架数据结构详解 Part 1: 核心数据结构

> 本文档详细讲解RpcFramework模块中的**核心数据结构**（RpcConfig、ServiceEndpoint、MessageQueue），暂不涉及RpcFramework类的实现

---

## 📌 重要说明

根据推荐阅读顺序，本文档**只讲解数据结构部分**：

- ✅ **RpcConfig** - 框架配置模型
- ✅ **ServiceEndpoint** - 服务端点信息
- ✅ **MessageQueue<T>** - 线程安全消息队列
- ✅ **回调函数类型定义**

⚠️ **暂时跳过**：

- ❌ **RpcFramework类** - 框架主类的实现（将在后续模块讲解）

---

## 第1部分：模块定位

### 1.1 为什么先学数据结构？

**学习策略**：先理解数据，再理解行为

1. **配置是框架的骨架**：
   - RpcConfig定义了框架的所有可调参数
   - 决定了框架的行为（超时、重试、SSL等）
   - 是initialize()的输入

2. **服务端点是核心概念**：
   - ServiceEndpoint是服务发现的基本单位
   - 负载均衡器选择端点
   - 熔断器监控端点健康

3. **消息队列是通信基础**：
   - RpcServer用它存储待处理消息
   - 生产者-消费者模式的基础
   - 理解异步消息传递的关键

**类比**：

- 数据结构 = 建筑图纸
- 类实现 = 施工过程

先看图纸（数据结构），才能理解施工（类实现）。

---

### 1.2 依赖关系

**这些数据结构的依赖**：

```mermaid
graph TD
    RpcConfig[RpcConfig结构体] --> STL1[C++标准库<br/>string, int, bool]
    ServiceEndpoint[ServiceEndpoint结构体] --> STL2[C++标准库<br/>map, chrono]
    MessageQueue[MessageQueue模板] --> STL3[C++标准库<br/>queue, mutex, condition_variable]

    RpcFramework[RpcFramework类] --> RpcConfig
    RpcFramework --> ServiceEndpoint
    RpcServer[RpcServer] --> MessageQueue

    style RpcConfig fill:#4CAF50,stroke:#2E7D32,color:#fff
    style ServiceEndpoint fill:#4CAF50,stroke:#2E7D32,color:#fff
    style MessageQueue fill:#4CAF50,stroke:#2E7D32,color:#fff
    style RpcFramework fill:#ccc,stroke:#999,color:#333
```

**核心特点**：

- ✅ **零项目依赖**：只依赖C++标准库
- ✅ **纯数据结构**：没有复杂逻辑
- ✅ **被广泛使用**：几乎所有模块都需要

---

## 第2部分：核心数据结构详解

## 📦 RpcConfig 结构体

### 2.1 职责和定位

**职责**：定义整个RPC框架的配置参数

**为什么需要配置结构？**

- 统一配置：所有参数在一个地方
- 类型安全：编译期检查
- 默认值：开箱即用
- 可扩展：轻松添加新配置

---

### 2.2 字段详解

**结构体定义** ([rpc_framework.h:35-47](file:///Users/panyihang/Downloads/Projects/-agent-communication/include/agent_rpc/rpc_framework.h#L35-L47)):

```cpp
35: struct RpcConfig {
36:     std::string server_address = "0.0.0.0:50051";
37:     int max_message_size = 4 * 1024 * 1024;  // 4MB
38:     int max_receive_message_size = 4 * 1024 * 1024;  // 4MB
39:     int timeout_seconds = 30;
40:     int max_retry_attempts = 3;
41:     int heartbeat_interval = 30;
42:     bool enable_ssl = false;
43:     std::string ssl_cert_path;
44:     std::string ssl_key_path;
45:     std::string log_level = "INFO";
46:     std::string registry_address = "localhost:8500";
47: };
```

---

#### 字段1: server_address

**声明** ([rpc_framework.h:36](file:///Users/panyihang/Downloads/Projects/-agent-communication/include/agent_rpc/rpc_framework.h#L36)):

```cpp
std::string server_address = "0.0.0.0:50051";
```

**用途**：RPC服务器监听的地址和端口

**格式说明**：

- `0.0.0.0`: 监听所有网络接口
- `50051`: gRPC的常用端口（可自定义）

**配置示例**：

```cpp
RpcConfig config;

// 只监听本地
config.server_address = "127.0.0.1:50051";

// 指定IP
config.server_address = "192.168.1.100:8080";

// 使用域名
config.server_address = "rpc.example.com:50051";
```

**默认值选择**：

- `0.0.0.0`: 适合容器环境，暴露给外部
- 生产环境建议：明确指定IP

---

#### 字段2-3: max_message_size, max_receive_message_size

**声明** ([rpc_framework.h:37-38](file:///Users/panyihang/Downloads/Projects/-agent-communication/include/agent_rpc/rpc_framework.h#L37-L38)):

```cpp
int max_message_size = 4 * 1024 * 1024;  // 4MB
int max_receive_message_size = 4 * 1024 * 1024;  // 4MB
```

**用途**：

- `max_message_size`: 发送消息的最大大小
- `max_receive_message_size`: 接收消息的最大大小

**为什么需要限制？**

- 防止内存溢出
- 防止恶意攻击（发送超大消息）
- gRPC默认限制4MB

**配置建议**：

| 场景               | 建议值             |
| ------------------ | ------------------ |
| 小消息（文本）     | 1MB                |
| 中等消息（JSON）   | 4MB（默认）        |
| 大消息（文件传输） | 16MB-64MB          |
| 流式传输           | 保持默认，分块发送 |

**注意**：

- 过大：内存占用高，性能差
- 过小：传输失败

---

#### 字段4: timeout_seconds

**声明** ([rpc_framework.h:39](file:///Users/panyihang/Downloads/Projects/-agent-communication/include/agent_rpc/rpc_framework.h#L39)):

```cpp
int timeout_seconds = 30;
```

**用途**：RPC调用的超时时间（秒）

**超时的重要性**：

```cpp
// 无超时
auto response = stub->Call(request);
// 如果服务挂起，永远等待 ❌

// 有超时
context.set_deadline(...);
auto response = stub->Call(request);
// 30秒后超时，返回错误 ✅
```

**配置建议**：

| 场景       | 建议值                     |
| ---------- | -------------------------- |
| 快速查询   | 5-10秒                     |
| 一般操作   | 30秒（默认）               |
| 长时间任务 | 60-300秒                   |
| 需要重试   | 较短（如10秒），靠重试保证 |

---

#### 字段5: max_retry_attempts

**声明** ([rpc_framework.h:40](file:///Users/panyihang/Downloads/Projects/-agent-communication/include/agent_rpc/rpc_framework.h#L40)):

```cpp
int max_retry_attempts = 3;
```

**用途**：RPC调用失败后的最大重试次数

**重试策略**：

```
第1次调用失败 → 重试1
第2次调用失败 → 重试2
第3次调用失败 → 重试3
仍失败 → 返回错误
```

**配置建议**：

| 场景               | 建议值 | 原因         |
| ------------------ | ------ | ------------ |
| 幂等操作（查询）   | 3-5次  | 重试安全     |
| 非幂等（创建订单） | 0-1次  | 避免重复     |
| 高可用要求         | 5-10次 | 最大努力     |
| 有熔断器           | 2-3次  | 配合熔断使用 |

**与timeout的关系**：

```
总耗时 ≤ timeout * (max_retry_attempts + 1)
例：30秒 * (3 + 1) = 120秒最大等待
```

---

#### 字段6: heartbeat_interval

**声明** ([rpc_framework.h:41](file:///Users/panyihang/Downloads/Projects/-agent-communication/include/agent_rpc/rpc_framework.h#L41)):

```cpp
int heartbeat_interval = 30;
```

**用途**：心跳检测的间隔时间（秒）

**心跳的作用**：

- 检测连接是否存活
- 保持连接活跃（防NAT超时）
- 及时发现故障节点

**工作机制**：

```
Client → [30秒] → Heartbeat → Server
Client → [30秒] → Heartbeat → Server
Server无响应 → 标记为不健康
```

**配置建议**：

| 网络环境   | 建议值               |
| ---------- | -------------------- |
| 局域网     | 30-60秒              |
| 公网       | 15-30秒（防NAT超时） |
| 高延迟网络 | 60-120秒             |
| 不需要心跳 | 0（禁用）            |

---

#### 字段7-9: SSL相关

**声明** ([rpc_framework.h:42-44](file:///Users/panyihang/Downloads/Projects/-agent-communication/include/agent_rpc/rpc_framework.h#L42-L44)):

```cpp
bool enable_ssl = false;
std::string ssl_cert_path;
std::string ssl_key_path;
```

**用途**：启用SSL/TLS加密通信

**SSL配置示例**：

```cpp
RpcConfig config;
config.enable_ssl = true;
config.ssl_cert_path = "/path/to/server.crt";
config.ssl_key_path = "/path/to/server.key";
```

**为什么需要SSL？**

- ✅ 加密传输：防窃听
- ✅ 身份验证：防伪造
- ✅ 数据完整性：防篡改

**使用场景**：

- 公网通信：**必须**使用
- 内网通信：可选（性能考虑）
- 开发环境：通常禁用

**性能影响**：

- SSL握手：增加100-200ms延迟
- 加密/解密：增加10-20% CPU

---

#### 字段10: log_level

**声明** ([rpc_framework.h:45](file:///Users/panyihang/Downloads/Projects/-agent-communication/include/agent_rpc/rpc_framework.h#L45)):

```cpp
std::string log_level = "INFO";
```

**用途**：日志级别

**支持的级别** (从详细到简略)：

```
TRACE → DEBUG → INFO → WARN → ERROR → FATAL
```

**转换逻辑** ([rpc_framework.cpp:21-25](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/rpc_framework.cpp#L21-L25)):

```cpp
21: log_config.level = (config.log_level == "TRACE") ? LogLevel::TRACE :
22:                   (config.log_level == "DEBUG") ? LogLevel::DEBUG :
23:                   (config.log_level == "INFO") ? LogLevel::INFO :
24:                   (config.log_level == "WARN") ? LogLevel::WARN :
25:                   (config.log_level == "ERROR") ? LogLevel::ERROR : LogLevel::FATAL;
```

**使用建议**：

| 环境     | 建议级别     | 原因             |
| -------- | ------------ | ---------------- |
| 开发     | DEBUG        | 详细信息便于调试 |
| 测试     | INFO（默认） | 关键信息         |
| 生产     | WARN         | 减少日志量       |
| 故障排查 | TRACE/DEBUG  | 临时调整         |

---

#### 字段11: registry_address

**声明** ([rpc_framework.h:46](file:///Users/panyihang/Downloads/Projects/-agent-communication/include/agent_rpc/rpc_framework.h#L46)):

```cpp
std::string registry_address = "localhost:8500";
```

**用途**：服务注册中心的地址

**注册中心判断逻辑** ([rpc_framework.cpp:40-46](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/rpc_framework.cpp#L40-L46)):

```cpp
40: if (config.registry_address.find("consul") != std::string::npos) {
41:     registry_ = std::make_shared<ConsulServiceRegistry>();
42: } else if (config.registry_address.find("etcd") != std::string::npos) {
43:     registry_ = std::make_shared<EtcdServiceRegistry>();
44: } else {
45:     registry_ = std::make_shared<MemoryServiceRegistry>();
46: }
```

**配置示例**：

```cpp
// Consul
config.registry_address = "consul://localhost:8500";

// Etcd
config.registry_address = "etcd://localhost:2379";

// 内存模式（测试用）
config.registry_address = "memory";
```

---

### 2.3 使用示例

#### 示例1：默认配置

```cpp
#include "agent_rpc/rpc_framework.h"

// 使用所有默认值
RpcConfig config;
// server_address = "0.0.0.0:50051"
// timeout_seconds = 30
// ...

auto& framework = RpcFramework::getInstance();
framework.initialize(config);
```

#### 示例2：自定义配置

```cpp
RpcConfig config;

// 网络配置
config.server_address = "192.168.1.100:8080";
config.timeout_seconds = 60;
config.max_retry_attempts = 5;

// SSL配置
config.enable_ssl = true;
config.ssl_cert_path = "/etc/rpc/server.crt";
config.ssl_key_path = "/etc/rpc/server.key";

// 服务发现
config.registry_address = "consul://consul.example.com:8500";

// 日志
config.log_level = "DEBUG";

framework.initialize(config);
```

#### 示例3：生产环境配置模板

```cpp
RpcConfig getProdConfig() {
    RpcConfig config;

    // 限制消息大小（16MB）
    config.max_message_size = 16 * 1024 * 1024;
    config.max_receive_message_size = 16 * 1024 * 1024;

    // 合理超时和重试
    config.timeout_seconds = 30;
    config.max_retry_attempts = 3;

    // 频繁心跳（公网环境）
    config.heartbeat_interval = 15;

    // 启用SSL
    config.enable_ssl = true;
    config.ssl_cert_path = "/etc/ssl/certs/server.crt";
    config.ssl_key_path = "/etc/ssl/private/server.key";

    // 生产日志级别
    config.log_level = "WARN";

    // Consul集群
    config.registry_address = "consul://consul-prod:8500";

    return config;
}
```

---

## 下一部分

继续阅读：[Part 2: ServiceEndpoint与MessageQueue](./04_RpcFramework_DataStructures_Part2.md)

本部分详细分析了RpcConfig结构体的11个配置字段。下一部分将讲解ServiceEndpoint和MessageQueue<T>的实现。
