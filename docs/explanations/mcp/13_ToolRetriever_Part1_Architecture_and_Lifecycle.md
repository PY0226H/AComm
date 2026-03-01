# ToolRetriever 工具检索器详解 (Part 1)

**文件路径**:

- 头文件：`mcp/include/agent_rpc/mcp/rag/tool_retriever.h` (213行)
- 实现：`mcp/src/rag/tool_retriever.cpp` (329行)

**模块类型**: RAG核心组件 - 集成层（整合所有RAG组件）  
**讲解日期**: 2026-02-02

---

## 📋 目录

1. [模块概述](#1️⃣-模块概述)
2. [数据结构](#2️⃣-数据结构)
3. [架构设计](#3️⃣-架构设计)
4. [生命周期管理](#4️⃣-生命周期管理)
5. [工具索引](#5️⃣-工具索引)
6. [工具检索](#6️⃣-工具检索)
7. [辅助功能](#7️⃣-辅助功能)

---

## 1️⃣ 模块概述

### 1.1 模块定位

`ToolRetriever` 是 **RAG 系统的集成层**，负责协调所有 RAG 组件，提供端到端的工具检索服务。

**在系统中的位置**：

```mermaid
graph TB
    subgraph "外部系统"
        User[用户查询] --> MCPAgent[MCP Agent]
    end

    subgraph "ToolRetriever 集成层"
        ToolRetriever[ToolRetriever<br/>工具检索器]
    end

    subgraph "RAG 核心组件"
        EmbeddingService[EmbeddingService<br/>向量化服务]
        EmbeddingCache[EmbeddingCache<br/>LRU缓存]
        VectorIndex[VectorIndex<br/>向量索引]
    end

    subgraph "外部API"
        DashScope[DashScope API]
    end

    MCPAgent --> ToolRetriever

    ToolRetriever --> EmbeddingCache
    ToolRetriever --> EmbeddingService
    ToolRetriever --> VectorIndex

    EmbeddingService --> DashScope

    ToolRetriever -.->|返回| MCPAgent

    style ToolRetriever fill:#f96,stroke:#333,stroke-width:4px
```

### 1.2 核心职责

| 功能类别     | 职责              | 对应方法                            |
| ------------ | ----------------- | ----------------------------------- |
| **生命周期** | 初始化/关闭检索器 | `initialize()`, `shutdown()`        |
| **工具索引** | 构建向量索引      | `indexTools()`, `addTool()`         |
| **工具检索** | 语义搜索工具      | `retrieve()`                        |
| **持久化**   | 保存/加载索引     | `saveIndex()`, `loadIndex()`        |
| **格式转换** | 转为LLM格式       | `toFunctionCallingFormat()`         |
| **统计信息** | 获取缓存/索引状态 | `getCacheStats()`, `getIndexSize()` |

### 1.3 工作流程

**完整的检索流程**：

```mermaid
sequenceDiagram
    participant User as 用户
    participant Agent as MCP Agent
    participant Retr as ToolRetriever
    participant Cache as EmbeddingCache
    participant Embed as EmbeddingService
    participant Index as VectorIndex
    participant API as DashScope API

    User->>Agent: "帮我计算 2+3"
    Agent->>Retr: retrieve("帮我计算 2+3")

    Retr->>Cache: get("帮我计算 2+3")
    Cache-->>Retr: nullopt (未命中)

    Retr->>Embed: embed("帮我计算 2+3")
    Embed->>API: POST /api/v1/services/embeddings
    API-->>Embed: [0.123, -0.456, ...]
    Embed-->>Retr: vector<float>

    Retr->>Cache: put("帮我计算 2+3", vec)

    Retr->>Index: search(vec, top_k=5)
    Index-->>Retr: [calculator(0.98), math(0.85), ...]

    Retr-->>Agent: [RetrievedTool...]
    Agent->>Agent: 调用 calculator
    Agent-->>User: "结果是 5"
```

### 1.4 设计特点

**优势**：

- ✅ **统一接口**: 封装所有 RAG 复杂性
- ✅ **自动缓存**: 无需手动管理
- ✅ **持久化**: 索引可保存/加载
- ✅ **灵活配置**: 支持多种参数调优
- ✅ **线程安全**: 依赖的组件都是线程安全的

**依赖组件**：

```cpp
std::unique_ptr<EmbeddingService> embedding_service_;  // 向量化
std::unique_ptr<EmbeddingCache> cache_;                // 缓存
std::unique_ptr<VectorIndex> index_;                   // 索引
```

---

## 2️⃣ 数据结构

### 2.1 RetrieverConfig - 检索器配置

#### 结构定义

```cpp
struct RetrieverConfig {
    EmbeddingConfig embedding_config;     // Embedding 服务配置
    CacheConfig cache_config;             // 缓存配置
    int top_k = 5;                        // 返回工具数量
    float similarity_threshold = 0.3f;    // 相似度阈值
    bool enable_validation = false;       // 是否启用验证
    int validation_timeout_ms = 5000;     // 验证超时
    std::string index_path;               // 索引文件路径
    bool auto_save_index = true;          // 是否自动保存索引
};
```

#### 字段详解

| 字段                    | 类型            | 默认值 | 作用       | 建议值                                                                |
| ----------------------- | --------------- | ------ | ---------- | --------------------------------------------------------------------- |
| `embedding_config`      | EmbeddingConfig | -      | API配置    | 见[EmbeddingService](./11_EmbeddingService_Part1_Config_and_Basic.md) |
| `cache_config`          | CacheConfig     | -      | 缓存配置   | 见[EmbeddingCache](./12_EmbeddingCache_Part1_Core_Functions.md)       |
| `top_k`                 | int             | 5      | 返回工具数 | 3-10                                                                  |
| `similarity_threshold`  | float           | 0.3    | 最低相似度 | 0.3-0.7                                                               |
| `enable_validation`     | bool            | false  | 工具验证   | 暂未实现                                                              |
| `validation_timeout_ms` | int             | 5000   | 验证超时   | -                                                                     |
| `index_path`            | string          | ""     | 索引文件   | "./tool_index.json"                                                   |
| `auto_save_index`       | bool            | true   | 自动保存   | true                                                                  |

**配置示例**：

```cpp
RetrieverConfig config;

// 1. Embedding 配置
config.embedding_config.api_key = "sk-xxxxxxxxxxxxx";
config.embedding_config.model = "text-embedding-v2";
config.embedding_config.dimension = 1536;

// 2. 缓存配置
config.cache_config.max_size = 1000;     // 缓存1000个查询
config.cache_config.ttl_seconds = 3600;  // 1小时过期

// 3. 检索配置
config.top_k = 5;                        // 返回5个工具
config.similarity_threshold = 0.5f;      // 相似度 >= 0.5

// 4. 持久化配置
config.index_path = "./data/tool_index.json";
config.auto_save_index = true;
```

---

### 2.2 RetrievedTool - 检索结果

#### 结构定义

```cpp
struct RetrievedTool {
    std::string name;                     // 工具名称
    std::string description;              // 工具描述
    std::string input_schema;             // 输入参数 JSON Schema
    float relevance_score;                // 相关性分数 [0, 1]
};
```

**字段说明**：

| 字段              | 类型   | 含义        | 示例                      |
| ----------------- | ------ | ----------- | ------------------------- |
| `name`            | string | 工具名称    | "calculator"              |
| `description`     | string | 工具描述    | "执行数学计算"            |
| `input_schema`    | string | JSON Schema | `{"type": "object", ...}` |
| `relevance_score` | float  | 相关性分数  | 0.98 (98%相关)            |

**示例数据**：

```cpp
RetrievedTool tool;
tool.name = "calculator";
tool.description = "执行数学表达式计算，支持 +, -, *, /, ^, sqrt 等运算";
tool.input_schema = R"({
    "type": "object",
    "properties": {
        "expression": {
            "type": "string",
            "description": "要计算的数学表达式"
        }
    },
    "required": ["expression"]
})";
tool.relevance_score = 0.98;
```

---

### 2.3 RAGMCPConfig - RAG-MCP 集成配置

```cpp
struct RAGMCPConfig {
    bool enabled = false;                 // 是否启用 RAG-MCP
    RetrieverConfig retriever_config;     // 检索器配置
};
```

**用途**：

- 在 MCP Agent 中启用 RAG 功能
- 通过配置开关控制

**示例**：

```cpp
RAGMCPConfig rag_mcp_config;
rag_mcp_config.enabled = true;
rag_mcp_config.retriever_config.top_k = 3;
rag_mcp_config.retriever_config.index_path = "./index.json";

// 传递给 MCP Agent
MCPAgent agent(rag_mcp_config);
```

---

## 3️⃣ 架构设计

### 3.1 组件协作图

```mermaid
classDiagram
    class ToolRetriever {
        -EmbeddingService* embedding_service_
        -EmbeddingCache* cache_
        -VectorIndex* index_
        -RetrieverConfig config_
        -bool initialized_

        +initialize() bool
        +shutdown() void
        +indexTools(tools) void
        +retrieve(query) vector~RetrievedTool~
        +saveIndex() bool
        +loadIndex() bool
    }

    class EmbeddingService {
        +embed(text) vector~float~
        +embedBatch(texts) vector~vector~float~~
    }

    class EmbeddingCache {
        +get(text) optional~vector~float~~
        +put(text, vec) void
        +getStats() CacheStats
    }

    class VectorIndex {
        +addTool(tool) void
        +search(query_vec) vector~SearchResult~
        +saveToFile(path) bool
        +loadFromFile(path) bool
    }

    ToolRetriever --> EmbeddingService : uses
    ToolRetriever --> EmbeddingCache : uses
    ToolRetriever --> VectorIndex : uses
```

### 3.2 数据流图

**工具索引流程**：

```
ToolInfo (MCP工具)
    ↓
buildToolText()  // 构建文本表示
    ↓
"Tool: calculator\nDescription: ..."
    ↓
getEmbedding()  // 获取向量（带缓存）
    ↓ (缓存未命中)
EmbeddingService.embed()
    ↓
DashScope API
    ↓
[0.123, -0.456, 0.789, ...]  (1536维)
    ↓
cache_.put()  // 存入缓存
    ↓
IndexedTool
    ↓
VectorIndex.addTool()
    ↓
存入索引
```

**工具检索流程**：

```
用户查询："帮我计算 2+3"
    ↓
getEmbedding(query)  // 获取查询向量
    ↓ (检查缓存)
cache_.get() → 命中/未命中
    ↓ (未命中)
EmbeddingService.embed()
    ↓
query_vec: [0.234, -0.567, ...]
    ↓
index_.search(query_vec, top_k=5, threshold=0.3)
    ↓
[SearchResult...]  // 按相似度排序
    ↓
转换为 RetrievedTool
    ↓
[calculator(0.98), math(0.85), ...]
    ↓
返回给调用者
```

---

## 4️⃣ 生命周期管理

### 4.1 构造函数与析构函数

#### 构造函数

```cpp
ToolRetriever::ToolRetriever(const RetrieverConfig& config)
    : config_(config) {
    // 只保存配置，实际初始化在 initialize() 中
}
```

**设计考虑**：

- 不在构造函数中初始化组件（可能失败）
- 采用**两阶段初始化**（构造 + initialize）

#### 析构函数

```cpp
ToolRetriever::~ToolRetriever() {
    if (initialized_) {
        shutdown();  // 自动清理
    }
}
```

**RAII原则**：

- 析构时自动调用 `shutdown()`
- 保存索引（如果配置了 `auto_save_index`）

---

### 4.2 initialize - 初始化⭐核心函数

#### 函数签名

```cpp
bool initialize();
```

#### 功能说明

**作用**：初始化检索器，创建所有子组件。

**返回值**：

- `true`：初始化成功
- `false`：初始化失败（已记录日志）

**调用时机**：

- 在使用检索器之前，必须先调用

#### 实现代码（详细注释版）

```cpp
bool ToolRetriever::initialize() {

    // ========================================================================
    // 阶段1: 检查状态
    // ========================================================================

    // 1️⃣ 检查是否已初始化
    if (initialized_) {
        LOG_WARN("ToolRetriever already initialized");
        return true;  // 重复初始化，返回成功
    }

    try {
        // ====================================================================
        // 阶段2: 创建子组件
        // ====================================================================

        // 2️⃣ 创建 Embedding 服务
        //    - make_unique: 分配堆内存并返回 unique_ptr
        //    - 传递 embedding_config
        embedding_service_ = std::make_unique<EmbeddingService>(config_.embedding_config);

        // 3️⃣ 创建缓存
        //    - 传递 cache_config
        cache_ = std::make_unique<EmbeddingCache>(config_.cache_config);

        // 4️⃣ 创建索引
        //    - 默认构造（空索引）
        index_ = std::make_unique<VectorIndex>();

        // ====================================================================
        // 阶段3: 加载持久化索引（可选）
        // ====================================================================

        // 5️⃣ 检查是否配置了索引路径
        if (!config_.index_path.empty()) {

            // 5.1 尝试加载索引
            if (!index_->loadFromFile(config_.index_path)) {
                // 5.2 文件不存在或加载失败
                LOG_INFO("Creating new vector index");
                // 不抛异常，继续使用空索引
            }
        }

        // ====================================================================
        // 阶段4: 标记初始化完成
        // ====================================================================

        // 6️⃣ 设置初始化标志
        initialized_ = true;

        // 6.1 记录成功日志
        LOG_INFO("ToolRetriever initialized successfully");

        return true;

    } catch (const std::exception& e) {
        // ====================================================================
        // 阶段5: 异常处理
        // ====================================================================

        // 7️⃣ 记录错误日志
        LOG_ERROR("Failed to initialize ToolRetriever: " + std::string(e.what()));

        // 7.1 返回失败
        return false;
    }
}
```

#### 初始化流程图

```mermaid
flowchart TD
    Start[开始 initialize] --> Check{已初始化?}
    Check -->|是| Return[返回 true]

    Check -->|否| CreateEmbed[创建 EmbeddingService]
    CreateEmbed --> CreateCache[创建 EmbeddingCache]
    CreateCache --> CreateIndex[创建 VectorIndex]

    CreateIndex --> CheckPath{index_path<br/>非空?}
    CheckPath -->|是| TryLoad{loadFromFile}
    TryLoad -->|成功| SetFlag
    TryLoad -->|失败| LogNew[LOG_INFO: Creating new index]
    LogNew --> SetFlag

    CheckPath -->|否| SetFlag[设置 initialized=true]
    SetFlag --> LogSuccess[LOG_INFO: 初始化成功]
    LogSuccess --> Return

    CreateEmbed -.->|异常| Catch[捕获异常]
    CreateCache -.->|异常| Catch
    CreateIndex -.->|异常| Catch

    Catch --> LogError[LOG_ERROR]
    LogError --> ReturnFalse[返回 false]

    Return --> End[结束]
    ReturnFalse --> End
```

#### 使用示例

```cpp
RetrieverConfig config;
config.embedding_config.loadApiKeyFromEnv();
config.cache_config.max_size = 1000;
config.index_path = "./data/tool_index.json";

ToolRetriever retriever(config);

// 必须先初始化
if (!retriever.initialize()) {
    std::cerr << "Failed to initialize retriever" << std::endl;
    return 1;
}

// 现在可以使用
auto results = retriever.retrieve("计算 2+3");
```

---

### 4.3 shutdown - 关闭检索器

#### 函数签名

```cpp
void shutdown();
```

#### 功能说明

**作用**：关闭检索器，释放资源，保存索引（如果配置）。

**调用时机**：

- 应用退出时
- 析构函数自动调用

#### 实现代码（详细注释版）

```cpp
void ToolRetriever::shutdown() {

    // 1️⃣ 检查是否已初始化
    if (!initialized_) {
        return;  // 未初始化，无需关闭
    }

    // ========================================================================
    // 阶段1: 保存索引（如果配置）
    // ========================================================================

    // 2️⃣ 检查是否需要自动保存
    if (config_.auto_save_index && !config_.index_path.empty()) {
        saveIndex();  // 保存索引到文件
    }

    // ========================================================================
    // 阶段2: 释放资源
    // ========================================================================

    // 3️⃣ 释放 EmbeddingService
    //    - unique_ptr::reset(): 删除对象并设为 nullptr
    embedding_service_.reset();

    // 4️⃣ 释放 EmbeddingCache
    cache_.reset();

    // 5️⃣ 释放 VectorIndex
    index_.reset();

    // ========================================================================
    // 阶段3: 重置状态
    // ========================================================================

    // 6️⃣ 清除初始化标志
    initialized_ = false;

    // 6.1 记录日志
    LOG_INFO("ToolRetriever shutdown");
}
```

**shutdown 流程**：

```
1. 检查 initialized_
   ↓ (true)
2. auto_save_index && !index_path.empty()?
   ↓ (true)
3. saveIndex()  // 保存到文件
   ↓
4. embedding_service_.reset()  // 释放
   ↓
5. cache_.reset()
   ↓
6. index_.reset()
   ↓
7. initialized_ = false
   ↓
8. LOG_INFO("shutdown")
```

---

### 4.4 isInitialized - 检查初始化状态

```cpp
bool isInitialized() const { return initialized_; }
```

**用途**：

- 在调用其他方法前检查
- 所有公共方法都会检查此状态

**示例**：

```cpp
if (!retriever.isInitialized()) {
    std::cerr << "Retriever not initialized!" << std::endl;
    return;
}

auto results = retriever.retrieve("query");
```

---

## 5️⃣ 工具索引

### 5.1 buildToolText - 构建工具文本表示（私有）⭐关键函数

#### 函数签名

```cpp
static std::string buildToolText(const ToolInfo& tool);  // 私有静态方法
```

#### 功能说明

**作用**：将 `ToolInfo` 转换为可向量化的文本表示。

**参数**：

- `tool`：MCP 工具信息

**返回值**：

- `std::string`：格式化的文本

**为什么需要？**

- Embedding API 需要文本输入
- 需要包含工具的所有语义信息（名称、描述、参数）

#### 实现代码（详细注释版）

```cpp
std::string ToolRetriever::buildToolText(const ToolInfo& tool) {

    // 1️⃣ 创建字符串流（高效拼接）
    std::ostringstream oss;

    // ========================================================================
    // 阶段1: 添加工具名称
    // ========================================================================

    // 2️⃣ 格式：Tool: <name>
    oss << "Tool: " << tool.name << "\n";

    // ========================================================================
    // 阶段2: 添加工具描述
    // ========================================================================

    // 3️⃣ 格式：Description: <description>
    oss << "Description: " << tool.description << "\n";

    // ========================================================================
    // 阶段3: 解析并添加参数信息（可选）
    // ========================================================================

    // 4️⃣ 检查是否有 input_schema
    if (!tool.input_schema.empty()) {
        try {
            // 4.1 解析 JSON Schema
            json schema = json::parse(tool.input_schema);

            // 4.2 检查是否有 properties 字段
            if (schema.contains("properties")) {
                oss << "Parameters: ";

                // 4.3 遍历所有参数
                for (auto& [key, value] : schema["properties"].items()) {
                    // 4.3.1 添加参数名
                    oss << key;

                    // 4.3.2 添加参数描述（如果有）
                    if (value.contains("description")) {
                        oss << " (" << value["description"].get<std::string>() << ")";
                    }

                    // 4.3.3 添加分隔符
                    oss << ", ";
                }
            }

        } catch (...) {
            // 5️⃣ JSON 解析失败：忽略
            //    - 不影响主流程
            //    - 只使用名称和描述
        }
    }

    // ========================================================================
    // 阶段4: 返回结果
    // ========================================================================

    // 6️⃣ 转换为 string
    return oss.str();
}
```

#### 输出示例

**输入**（ToolInfo）：

```cpp
ToolInfo tool;
tool.name = "calculator";
tool.description = "执行数学表达式计算";
tool.input_schema = R"({
    "type": "object",
    "properties": {
        "expression": {
            "type": "string",
            "description": "要计算的数学表达式"
        },
        "precision": {
            "type": "integer",
            "description": "小数精度"
        }
    }
})";
```

**输出**（buildToolText结果）：

```
Tool: calculator
Description: 执行数学表达式计算
Parameters: expression (要计算的数学表达式), precision (小数精度),
```

**为什么这样设计？**

1. **包含语义信息**：
   - 工具名称
   - 详细描述
   - 参数名称和含义

2. **易于向量化**：
   - 纯文本格式
   - Embedding 模型可以理解

3. **避免噪音**：
   - 不包含 JSON 结构本身（`{`, `}`, `"type"` 等）
   - 只提取语义相关内容

**对比原始 JSON Schema**（不适合直接向量化）：

```json
{
  "type": "object",
  "properties": {
    "expression": {
      "type": "string",
      "description": "要计算的数学表达式"
    }
  }
}
```

❌ 包含大量结构信息（type, properties等），干扰语义

---

(继续Part 2...)
