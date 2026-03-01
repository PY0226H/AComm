# EmbeddingService 向量化服务详解

**文件路径**:

- 头文件：`mcp/include/agent_rpc/mcp/rag/embedding_service.h` (144行)
- 实现：`mcp/src/rag/embedding_service.cpp` (292行)

**模块类型**: RAG核心组件 - 文本到向量的转换服务  
**讲解日期**: 2026-02-02

---

## 📋 目录

1. [模块概述](#1️⃣-模块概述)
2. [配置结构](#2️⃣-配置结构)
3. [核心功能详解](#3️⃣-核心功能详解)
4. [HTTP API 调用](#4️⃣-http-api-调用)
5. [重试机制](#5️⃣-重试机制)
6. [错误处理](#6️⃣-错误处理)
7. [使用示例](#7️⃣-使用示例)
8. [最佳实践](#8️⃣-最佳实践)
9. [性能优化](#9️⃣-性能优化)
10. [参考资料](#🔟-参考资料)
11. [技术八股文](#📚-技术八股文)

---

## 1️⃣ 模块概述

### 1.1 模块定位

`EmbeddingService` 是 RAG 系统的**文本向量化引擎**，负责将自然语言文本转换为高维向量表示。

**在 RAG 系统中的位置**：

```mermaid
graph TD
    UserQuery[用户查询文本] --> EmbeddingService[EmbeddingService]
    ToolDesc[工具描述文本] --> EmbeddingService

    EmbeddingService -->|HTTP POST| DashScope[阿里云 DashScope API]
    DashScope -->|JSON Response| EmbeddingService

    EmbeddingService -->|query_vector| VectorIndex[VectorIndex]
    EmbeddingService -->|tool_vectors| VectorIndex

    VectorIndex -->|search| Results[相似度搜索结果]

    style EmbeddingService fill:#f96,stroke:#333,stroke-width:4px
```

### 1.2 核心职责

| 功能类别         | 职责               | 对应方法                   |
| ---------------- | ------------------ | -------------------------- |
| **单文本向量化** | 将一段文本转为向量 | `embed()`                  |
| **批量向量化**   | 同时处理多个文本   | `embedBatch()`             |
| **HTTP 通信**    | 调用 DashScope API | `sendPostRequest()`        |
| **重试机制**     | 指数退避重试       | `callApiWithRetry()`       |
| **响应解析**     | 解析 JSON 响应     | `parseEmbeddingResponse()` |
| **配置管理**     | API Key、模型等    | `EmbeddingConfig`          |

### 1.3 技术特点

**使用的第三方服务**：

- **阿里云 DashScope** (百炼平台)
- **模型**: `text-embedding-v2`
- **向量维度**: 1536 (默认)

**关键技术**：

- ✅ **libcurl**: HTTP 客户端
- ✅ **nlohmann/json**: JSON 解析
- ✅ **指数退避**: 智能重试策略
- ✅ **环境变量**: 安全存储 API Key

**设计特点**：

- ✅ **健壮性**: 3次重试 + 超时保护
- ✅ **易用性**: 自动批量处理
- ✅ **可测试**: 重试回调支持
- ⚠️ **外部依赖**: 需要网络和 API Key

---

## 2️⃣ 配置结构

### 2.1 EmbeddingConfig - 服务配置

#### 结构定义

```cpp
struct EmbeddingConfig {
    std::string api_key;                          // DashScope API Key
    std::string model = "text-embedding-v2";      // 模型名称
    int dimension = 1536;                         // 向量维度
    int max_retries = 3;                          // 最大重试次数
    int timeout_ms = 10000;                       // 超时时间 (毫秒)
    int initial_retry_delay_ms = 1000;            // 初始重试延迟 (毫秒)
    std::string api_url = "https://dashscope.aliyuncs.com/api/v1/services/embeddings/text-embedding/text-embedding";

    bool loadApiKeyFromEnv();  // 从环境变量加载 API Key
    bool validate() const;     // 验证配置有效性
};
```

#### 字段详解

| 字段                     | 类型   | 默认值                | 作用                  | 备注               |
| ------------------------ | ------ | --------------------- | --------------------- | ------------------ |
| `api_key`                | string | (空)                  | DashScope API 密钥    | **必须设置**       |
| `model`                  | string | `"text-embedding-v2"` | 向量化模型            | 阿里云提供的模型名 |
| `dimension`              | int    | 1536                  | 向量维度              | 与模型对应         |
| `max_retries`            | int    | 3                     | 最大重试次数          | 失败后重试 0-3 次  |
| `timeout_ms`             | int    | 10000                 | HTTP 超时时间（毫秒） | 单次请求最长10秒   |
| `initial_retry_delay_ms` | int    | 1000                  | 首次重试延迟（毫秒）  | 指数退避的基数     |
| `api_url`                | string | DashScope URL         | API 端点地址          | 可替换为自定义服务 |

---

### 2.2 loadApiKeyFromEnv - 从环境变量加载

#### 函数签名

```cpp
bool loadApiKeyFromEnv();
```

#### 功能说明

**作用**：从环境变量 `DASHSCOPE_API_KEY` 读取 API Key。

**返回值**：

- `true`: 成功读取到非空 API Key
- `false`: 环境变量不存在或为空

**调用时机**：

- EmbeddingService 构造时自动调用
- 也可以手动调用

#### 实现代码

```cpp
bool EmbeddingConfig::loadApiKeyFromEnv() {
    // 1️⃣ 读取环境变量
    //    - std::getenv() 返回 const char* 或 nullptr
    const char* key = std::getenv("DASHSCOPE_API_KEY");

    // 2️⃣ 检查是否存在且非空
    //    - key != nullptr: 环境变量存在
    //    - key[0] != '\0': 不是空字符串
    if (key && key[0] != '\0') {
        api_key = key;  // 保存到 api_key 字段
        return true;
    }

    // 3️⃣ 失败：环境变量不存在或为空
    return false;
}
```

#### 使用示例

```cpp
// 方式1：自动加载
EmbeddingConfig config;
if (config.loadApiKeyFromEnv()) {
    std::cout << "API Key loaded from environment" <<std::endl;
} else {
    std::cout << "Please set DASHSCOPE_API_KEY" << std::endl;
}

// 方式2：手动设置
EmbeddingConfig config2;
config2.api_key = "sk-xxxxxxxxxxxxx";

// 方式3：在 shell 中设置
// export DASHSCOPE_API_KEY="sk-xxxxxxxxxxxxx"
```

---

### 2.3 validate - 验证配置

#### 函数签名

```cpp
bool validate() const;
```

#### 功能说明

**作用**：检查配置是否有效，所有必需字段是否正确。

**返回值**：

- `true`: 配置有效，可以使用
- `false`: 配置无效

**调用时机**：

- `embedBatch()` 调用前自动验证
- 初始化后手动验证

#### 实现代码

```cpp
bool EmbeddingConfig::validate() const {
    // 1️⃣ 检查 API Key
    if (api_key.empty()) {
        return false;  // ❌ API Key 必须提供
    }

    // 2️⃣ 检查模型名称
    if (model.empty()) {
        return false;  // ❌ 模型名不能为空
    }

    // 3️⃣ 检查维度
    if (dimension <= 0) {
        return false;  // ❌ 维度必须 > 0
    }

    // 4️⃣ 检查重试次数
    if (max_retries < 0) {
        return false;  // ❌ 重试次数不能为负
    }

    // 5️⃣ 检查超时时间
    if (timeout_ms <= 0) {
        return false;  // ❌ 超时时间必须 > 0
    }

    // 6️⃣ 所有检查通过
    return true;
}
```

#### 验证规则总结

| 字段          | 有效条件   | 无效示例     |
| ------------- | ---------- | ------------ |
| `api_key`     | 非空字符串 | `""` (空)    |
| `model`       | 非空字符串 | `""` (空)    |
| `dimension`   | > 0        | `0`, `-1`    |
| `max_retries` | ≥ 0        | `-1`         |
| `timeout_ms`  | > 0        | `0`, `-1000` |

---

### 2.4 RetryStats - 重试统计

#### 结构定义

```cpp
struct RetryStats {
    int total_attempts = 0;                  // 总尝试次数
    int successful_attempts = 0;             // 成功次数
    int failed_attempts = 0;                 // 失败次数
    std::vector<int> retry_delays_ms;        // 每次重试的延迟时间
};
```

#### 字段说明

| 字段                  | 含义                 | 示例                 |
| --------------------- | -------------------- | -------------------- |
| `total_attempts`      | 总共尝试了几次       | 4（首次+3次重试）    |
| `successful_attempts` | 成功次数（通常0或1） | 1                    |
| `failed_attempts`     | 失败次数             | 3                    |
| `retry_delays_ms`     | 每次重试等待的时间   | `[1000, 2000, 4000]` |

#### 使用示例

```cpp
EmbeddingService service(config);

// 调用 API
service.embed("Hello world");

// 获取统计
const RetryStats& stats = service.getLastRetryStats();

std::cout << "Total attempts: " << stats.total_attempts << std::endl;
std::cout << "Successful: " << stats.successful_attempts << std::endl;
std::cout << "Failed: " << stats.failed_attempts << std::endl;

if (!stats.retry_delays_ms.empty()) {
    std::cout << "Retry delays (ms): ";
    for (int delay : stats.retry_delays_ms) {
        std::cout << delay << " ";
    }
    std::cout << std::endl;
}

// 输出示例（第二次重试成功）：
// Total attempts: 3
// Successful: 1
// Failed: 2
// Retry delays (ms): 1000 2000
```

---

## 3️⃣ 核心功能详解

### 3.1 构造函数与析构函数

#### EmbeddingService - 构造函数

```cpp
EmbeddingService::EmbeddingService(const EmbeddingConfig& config)
    : config_(config) {

    // 1️⃣ 如果配置中没有 API Key，尝试从环境变量加载
    //    - 这提供了一种便捷的默认行为
    if (config_.api_key.empty()) {
        config_.loadApiKeyFromEnv();
    }

    // 2️⃣ 初始化 libcurl 全局资源
    //    - CURL_GLOBAL_DEFAULT: 默认初始化（包括 SSL）
    //    - ⚠️ 必须在第一个 CURL 操作前调用
    //    - ⚠️ 在多线程程序中，应该在 main() 开始时调用
    curl_global_init(CURL_GLOBAL_DEFAULT);
}
```

**关键点**：

- `config_`：拷贝配置（值传递），内部持有独立副本
- 自动加载环境变量：减少用户代码量
- `curl_global_init`：全局初始化，整个程序只需调用一次

#### ~EmbeddingService - 析构函数

```cpp
EmbeddingService::~EmbeddingService() {
    // 清理 libcurl 全局资源
    //    - 与 curl_global_init 配对
    //    - 释放 SSL 库等资源
    curl_global_cleanup();
}
```

**注意**：

- ⚠️ 如果有多个 `EmbeddingService` 实例，`curl_global_cleanup()` 会被多次调用
- ⚠️ 更好的做法是在 main() 结束时统一调用一次

**改进建议**：

```cpp
// 推荐：在 main() 中管理全局资源
int main() {
    curl_global_init(CURL_GLOBAL_DEFAULT);

    {
        EmbeddingService service1(config);
        EmbeddingService service2(config);
        // 使用服务...
    }

    curl_global_cleanup();  // 只调用一次
    return 0;
}
```

---

### 3.2 embed - 单文本向量化

#### 函数签名

```cpp
std::vector<float> embed(const std::string& text);
```

#### 功能说明

**作用**：将单个文本转换为向量。

**参数**：

- `text`：输入文本（任意长度，API 有限制通常 <8000 token）

**返回值**：

- `std::vector<float>`：向量（维度为 `config.dimension`，默认1536）

**异常**：

- `std::runtime_error`：API 调用失败、网络错误、配置无效等

**调用时机**：

- 用户查询向量化
- 单个工具描述向量化

#### 实现代码

```cpp
std::vector<float> EmbeddingService::embed(const std::string& text) {
    // 1️⃣ 调用批量接口
    //    - 将单个文本包装成大小为1的数组：{text}
    //    - 复用 embedBatch() 的逻辑
    auto results = embedBatch({text});

    // 2️⃣ 检查结果
    //    - embedBatch() 返回 vector<vector<float>>
    //    - 正常情况应该有 1 个结果
    if (results.empty()) {
        throw std::runtime_error("Empty embedding result");
    }

    // 3️⃣ 返回第一个（也是唯一的）向量
    return results[0];
}
```

#### 设计思想

**为什么不重复实现？**

- ✅ 代码复用：避免重复的 HTTP 调用、重试、解析逻辑
- ✅ 一致性：保证单文本和批量文本使用相同的处理流程
- ✅ 可维护性：只需维护一份核心逻辑

**性能考虑**：

- ⚠️ 单个文本也会走一次完整的 HTTP 请求
- ⚠️ 如果有多个单文本需要向量化，应该使用 `embedBatch()`

#### 使用示例

```cpp
EmbeddingService service(config);

// 向量化用户查询
std::string query = "如何使用计算器？";
std::vector<float> query_vec = service.embed(query);

std::cout << "Vector dimension: " << query_vec.size() << std::endl;
// 输出: Vector dimension: 1536

std::cout << "First 5 values: ";
for (int i = 0; i < 5; ++i) {
    std::cout << query_vec[i] << " ";
}
std::cout << std::endl;
// 输出: First 5 values: 0.123 -0.456 0.789 ...
```

---

### 3.3 embedBatch - 批量向量化 ⭐核心函数

#### 函数签名

```cpp
std::vector<std::vector<float>> embedBatch(const std::vector<std::string>& texts);
```

#### 功能说明

**作用**：同时向量化多个文本，提高效率。

**参数**：

- `texts`：文本列表（可以包含多个文本）

**返回值**：

- `std::vector<std::vector<float>>`：向量列表
- 返回值与输入顺序一致：`results[i]` 对应 `texts[i]`

**异常**：

- `std::runtime_error`：配置无效、API 错误、网络错误等

**调用时机**：

- 批量向量化工具描述（初始化索引时）
- 需要同时处理多条文本时

#### 实现代码（详细注释版）

```cpp
std::vector<std::vector<float>> EmbeddingService::embedBatch(
    const std::vector<std::string>& texts) {

    // ========================================================================
    // 阶段1: 输入验证
    // ========================================================================

    // 1️⃣ 空输入检查
    if (texts.empty()) {
        return {};  // 直接返回空结果
    }

    // 2️⃣ 配置验证
    //    - 检查 API Key、模型等必需字段
    //    - 如果无效，抛出异常（不进行 API 调用）
    if (!config_.validate()) {
        throw std::runtime_error("Invalid EmbeddingConfig: API key may be missing");
    }

    // ========================================================================
    // 阶段2: 构造请求 JSON
    // ========================================================================

    // 3️⃣ 创建文本数组
    json texts_array = json::array();

    for (const auto& text : texts) {
        // 3.1 处理空文本
        //     - DashScope API 不接受空字符串
        //     - 使用空格代替
        if (!text.empty()) {
            texts_array.push_back(text);
        } else {
            texts_array.push_back(" ");  // 空文本 → " "
        }
    }

    // 4️⃣ 构造完整请求体
    //    - DashScope API 格式要求
    json request_body = {
        {"model", config_.model},           // 模型名称
        {"input", {
            {"texts", texts_array}          // 文本数组
        }},
        {"parameters", {
            {"text_type", "query"}          // 文本类型：query 或 document
        }}
    };

    // 5️⃣ 序列化为 JSON 字符串
    std::string request_str = request_body.dump();

    // ========================================================================
    // 阶段3: 调用 API（带重试）
    // ========================================================================

    // 6️⃣ 调用 API
    //    - callApiWithRetry() 负责重试逻辑
    //    - 可能抛出异常
    std::string response = callApiWithRetry(request_str);

    // ========================================================================
    // 阶段4: 解析响应
    // ========================================================================

    // 7️⃣ 解析 JSON 响应，提取向量
    //    - parseEmbeddingResponse() 处理响应格式
    //    - 返回向量列表
    return parseEmbeddingResponse(response);
}
```

#### DashScope API 格式说明

**请求格式**：

```json
{
  "model": "text-embedding-v2",
  "input": {
    "texts": ["第一段文本", "第二段文本", "第三段文本"]
  },
  "parameters": {
    "text_type": "query"
  }
}
```

**字段说明**：

- `model`：使用的模型名称
- `input.texts`：要向量化的文本数组
- `parameters.text_type`：
  - `"query"`：查询文本（用于搜索）
  - `"document"`：文档文本（被搜索的内容）

**响应格式**（后续在 `parseEmbeddingResponse` 中解析）：

```json
{
  "output": {
    "embeddings": [
      {
        "embedding": [0.123, -0.456, 0.789, ...],  // 1536个浮点数
        "text_index": 0
      },
      {
        "embedding": [0.111, -0.222, 0.333, ...],
        "text_index": 1
      }
    ]
  },
  "usage": {
    "total_tokens": 15
  },
  "request_id": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
}
```

#### 使用示例

```cpp
EmbeddingService service(config);

// 批量向量化工具描述
std::vector<std::string> tool_descriptions = {
    "Evaluates mathematical expressions like 2+3*4",
    "Get current weather for a city",
    "Search for information on the web"
};

// 调用 API
auto vectors = service.embedBatch(tool_descriptions);

std::cout << "Embedded " << vectors.size() << " texts" << std::endl;
// 输出: Embedded 3 texts

for (size_t i = 0; i < vectors.size(); ++i) {
    std::cout << "Text " << i << ": dimension=" << vectors[i].size() << std::endl;
}
// 输出:
// Text 0: dimension=1536
// Text 1: dimension=1536
// Text 2: dimension=1536
```

#### 性能优势

**批量 vs 单个**：

| 场景         | embedBatch (批量)  | embed (单个调用多次)  |
| ------------ | ------------------ | --------------------- |
| **10个文本** | 1次 HTTP 请求      | 10次 HTTP 请求        |
| **网络延迟** | ~100ms x 1 = 100ms | ~100ms x 10 = 1000ms  |
| **API 费用** | 按 token 计费      | 按 token 计费（相同） |
| **吞吐量**   | 高                 | 低                    |

**推荐**：

- ✅ 初始化时批量向量化所有工具
- ✅ 多个查询可以合并批量处理
- ❌ 避免在循环中逐个调用 `embed()`

---

(文档第一部分结束，继续创建第二部分...)
