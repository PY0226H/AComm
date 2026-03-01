# ToolRetriever 工具检索器详解 (Part 2)

## 工具索引与检索

**接续**: [Part 1 - 架构与生命周期](./13_ToolRetriever_Part1_Architecture_and_Lifecycle.md)

---

## 5️⃣ 工具索引（续）

### 5.2 getEmbedding - 获取向量（带缓存）⭐核心函数

#### 函数签名

```cpp
std::vector<float> getEmbedding(const std::string& text);  // 私有方法
```

#### 功能说明

**作用**：获取文本的向量表示，自动使用缓存优化性能。

**参数**：

- `text`：要向量化的文本

**返回值**：

- `std::vector<float>`：1536维向量

**调用时机**：

- `addTool()`: 索引工具时
- `retrieve()`: 检索工具时

#### 实现代码（详细注释版）

```cpp
std::vector<float> ToolRetriever::getEmbedding(const std::string& text) {

    // ========================================================================
    // 阶段1: 尝试从缓存获取
    // ========================================================================

    // 1️⃣ 检查缓存是否可用
    if (cache_) {
        // 1.1 从缓存查询
        auto cached = cache_->get(text);

        // 1.2 缓存命中
        if (cached.has_value()) {
            // 返回缓存的向量（避免API调用）
            return cached.value();
        }
    }

    // ========================================================================
    // 阶段2: 缓存未命中，调用API
    // ========================================================================

    // 2️⃣ 调用 EmbeddingService
    //    - 可能抛出异常（网络错误、API错误等）
    std::vector<float> embedding = embedding_service_->embed(text);

    // ========================================================================
    // 阶段3: 存入缓存
    // ========================================================================

    // 3️⃣ 检查缓存是否可用
    if (cache_) {
        // 3.1 存入缓存（供下次使用）
        cache_->put(text, embedding);
    }

    // ========================================================================
    // 阶段4: 返回向量
    // ========================================================================

    // 4️⃣ 返回向量
    return embedding;
}
```

#### 缓存流程图

```mermaid
flowchart TD
    Start[getEmbedding text] --> CheckCache{cache_<br/>存在?}

    CheckCache -->|否| CallAPI
    CheckCache -->|是| TryGet[cache_->get text]

    TryGet --> HasValue{has_value?}
    HasValue -->|是| ReturnCached[返回缓存向量]
    HasValue -->|否| CallAPI[embedding_service_->embed]

    CallAPI --> API[DashScope API]
    API --> GetVec[获取向量]

    GetVec --> CheckCache2{cache_<br/>存在?}
    CheckCache2 -->|是| PutCache[cache_->put]
    CheckCache2 -->|否| Return

    PutCache --> Return[返回新向量]
    ReturnCached --> End[结束]
    Return --> End

    style TryGet fill:#9f9,stroke:#333
    style CallAPI fill:#f99,stroke:#333
```

#### 性能对比

**无缓存**（每次都调用API）：

```cpp
// 假设索引100个工具，每个查询检索1次
总API调用 = 100(索引) + N(查询次数)
假设N=1000: 总调用 = 1100次
```

**有缓存**（重复查询命中）：

```cpp
// 假设重复查询率 80%
总API调用 = 100(索引) + 1000×0.2(查询,20%未命中) = 300次

节省 = (1100 - 300) / 1100 = 72.7%
```

---

### 5.3 indexTools - 批量索引工具

#### 函数签名

```cpp
void indexTools(const std::vector<ToolInfo>& tools);
```

#### 功能说明

**作用**：批量为工具生成向量并添加到索引。

**参数**：

- `tools`：MCP 工具列表

**调用时机**：

- 应用启动时，初始化索引
- 工具列表更新时

#### 实现代码（详细注释版）

```cpp
void ToolRetriever::indexTools(const std::vector<ToolInfo>& tools) {

    // 1️⃣ 检查初始化状态
    if (!initialized_) {
        LOG_ERROR("ToolRetriever not initialized");
        return;
    }

    // 2️⃣ 记录开始日志
    LOG_INFO("Indexing " + std::to_string(tools.size()) + " tools");

    // ========================================================================
    // 阶段1: 逐个添加工具
    // ========================================================================

    // 3️⃣ 遍历所有工具
    for (const auto& tool : tools) {
        addTool(tool);  // 调用 addTool（包含错误处理）
    }

    // ========================================================================
    // 阶段2: 记录完成日志
    // ========================================================================

    // 4️⃣ 记录实际索引的工具数
    //    - 可能少于输入（某些工具可能失败）
    LOG_INFO("Indexed " + std::to_string(index_->size()) + " tools");
}
```

**为什么不批量调用 embedBatch？**

当前实现是逐个调用 `addTool`，可以优化为：

```cpp
// 优化版本（未实现）
void indexTools_Optimized(const std::vector<ToolInfo>& tools) {
    // 1. 批量构建文本
    std::vector<std::string> texts;
    for (const auto& tool : tools) {
        texts.push_back(buildToolText(tool));
    }

    // 2. 批量向量化（1次API调用）
    auto embeddings = embedding_service_->embedBatch(texts);

    // 3. 批量添加到索引
    for (size_t i = 0; i < tools.size(); ++i) {
        IndexedTool indexed_tool;
        indexed_tool.name = tools[i].name;
        indexed_tool.description = tools[i].description;
        indexed_tool.input_schema = tools[i].input_schema;
        indexed_tool.embedding = embeddings[i];

        index_->addTool(indexed_tool);
        cache_->put(texts[i], embeddings[i]);  // 缓存
    }
}

// 性能提升：100个工具
// 原版：100次API调用
// 优化版：1次API批量调用（快100倍）
```

---

### 5.4 addTool - 添加单个工具

#### 函数签名

```cpp
void addTool(const ToolInfo& tool);
```

#### 功能说明

**作用**：为单个工具生成向量并添加到索引。

**参数**：

- `tool`：MCP 工具信息

#### 实现代码（详细注释版）

```cpp
void ToolRetriever::addTool(const ToolInfo& tool) {

    // 1️⃣ 检查初始化状态
    if (!initialized_) {
        LOG_ERROR("ToolRetriever not initialized");
        return;
    }

    try {
        // ====================================================================
        // 阶段1: 构建工具文本
        // ====================================================================

        // 2️⃣ 调用 buildToolText
        //    - 将 ToolInfo 转为文本表示
        std::string tool_text = buildToolText(tool);

        // 示例输出：
        // Tool: calculator
        // Description: 执行数学表达式计算
        // Parameters: expression (要计算的数学表达式),

        // ====================================================================
        // 阶段2: 生成向量
        // ====================================================================

        // 3️⃣ 获取向量（带缓存）
        //    - 可能抛出异常
        std::vector<float> embedding = getEmbedding(tool_text);

        // ====================================================================
        // 阶段3: 构建 IndexedTool
        // ====================================================================

        // 4️⃣ 创建 IndexedTool 对象
        IndexedTool indexed_tool;
        indexed_tool.name = tool.name;
        indexed_tool.description = tool.description;
        indexed_tool.input_schema = tool.input_schema;
        indexed_tool.embedding = embedding;  // 关键：向量

        // ====================================================================
        // 阶段4: 添加到索引
        // ====================================================================

        // 5️⃣ 添加到 VectorIndex
        //    - 如果工具已存在，会被覆盖
        index_->addTool(indexed_tool);

        // 5.1 记录成功日志
        LOG_INFO("Added tool to index: " + tool.name);

    } catch (const std::exception& e) {
        // ====================================================================
        // 阶段5: 异常处理
        // ====================================================================

        // 6️⃣ 记录错误（但不中断整个流程）
        LOG_ERROR("Failed to add tool " + tool.name + ": " + e.what());

        // 不抛出异常，允许继续处理其他工具
    }
}
```

#### addTool 流程图

```mermaid
flowchart TD
    Start[addTool] --> CheckInit{initialized?}
    CheckInit -->|否| LogError[LOG_ERROR]
    CheckInit -->|是| BuildText[buildToolText]

    BuildText --> Text["Tool: calculator\nDescription: ..."]
    Text --> GetEmbed[getEmbedding]

    GetEmbed --> Cache{缓存命中?}
    Cache -->|是| UseCache[使用缓存向量]
    Cache -->|否| CallAPI[调用 API]

    CallAPI --> Vec["[0.123, -0.456, ...]"]
    UseCache --> Vec

    Vec --> CreateIndexed[创建 IndexedTool]
    CreateIndexed --> AddToIndex[index_->addTool]

    AddToIndex --> LogSuccess[LOG_INFO: Added]
    LogSuccess --> End[结束]

    GetEmbed -.->|异常| Catch[catch exception]
    Catch --> LogErrorDetail[LOG_ERROR: Failed]
    LogErrorDetail --> End

    LogError --> End
```

---

### 5.5 removeTool - 移除工具

```cpp
bool ToolRetriever::removeTool(const std::string& tool_name) {
    if (!initialized_) {
        return false;
    }
    // 直接委托给 VectorIndex
    return index_->removeTool(tool_name);
}
```

**简单直接**：

- 检查初始化
- 调用索引的 `removeTool`

---

### 5.6 refreshIndex - 刷新索引

#### 函数签名

```cpp
void refreshIndex();
```

#### 功能说明

**作用**：重新生成所有工具的向量（清空缓存后重建）。

**使用场景**：

- Embedding 模型升级
- 工具描述批量修改

#### 实现代码

```cpp
void ToolRetriever::refreshIndex() {
    if (!initialized_) {
        return;
    }

    // 1️⃣ 获取所有工具
    auto tools = index_->getAllTools();

    // 2️⃣ 清空索引
    index_->clear();

    // 3️⃣ 重新索引每个工具
    for (const auto& tool : tools) {
        // 转换为 ToolInfo
        ToolInfo info;
        info.name = tool.name;
        info.description = tool.description;
        info.input_schema = tool.input_schema;

        // 重新添加（会生成新向量）
        addTool(info);
    }
}
```

**注意**：

- ⚠️ 会重新调用 API（即使缓存有数据）
- ⚠️ 耗时操作（100个工具约需20秒）

---

### 5.7 saveIndex & loadIndex - 持久化

#### saveIndex - 保存索引

```cpp
bool ToolRetriever::saveIndex() {
    // 1. 检查初始化和路径
    if (!initialized_ || config_.index_path.empty()) {
        return false;
    }

    // 2. 委托给 VectorIndex
    return index_->saveToFile(config_.index_path);
}
```

**保存内容**：

```json
{
  "version": "1.0",
  "model": "text-embedding-v2",
  "dimension": 1536,
  "tools": [
    {
      "name": "calculator",
      "description": "执行数学表达式计算",
      "input_schema": "{...}",
      "embedding": [0.123, -0.456, ...],
      "created_at": 1706870400,
      "updated_at": 1706870400
    },
    ...
  ]
}
```

#### loadIndex - 加载索引

```cpp
bool ToolRetriever::loadIndex() {
    if (!initialized_ || config_.index_path.empty()) {
        return false;
    }
    return index_->loadFromFile(config_.index_path);
}
```

**使用示例**：

```cpp
// 初始化时自动加载
retriever.initialize();  // 内部会调用 loadIndex

// 手动保存
retriever.saveIndex();

// 手动加载
retriever.loadIndex();
```

---

## 6️⃣ 工具检索

### 6.1 retrieve - 检索工具⭐核心函数

#### 函数签名

```cpp
std::vector<RetrievedTool> retrieve(const std::string& query);
std::vector<RetrievedTool> retrieve(const std::string& query, int top_k);
```

#### 功能说明

**作用**：根据用户查询，检索最相关的工具。

**参数**：

- `query`：用户查询（自然语言）
- `top_k`：返回工具数量（默认使用配置）

**返回值**：

- `std::vector<RetrievedTool>`：检索结果，按相关性降序

#### 实现代码（详细注释版）

```cpp
// 重载1：使用配置的 top_k
std::vector<RetrievedTool> ToolRetriever::retrieve(const std::string& query) {
    return retrieve(query, config_.top_k);  // 委托给重载2
}

// 重载2：自定义 top_k
std::vector<RetrievedTool> ToolRetriever::retrieve(const std::string& query, int top_k) {

    // ========================================================================
    // 阶段1: 前置检查
    // ========================================================================

    // 1️⃣ 检查初始化状态
    if (!initialized_) {
        LOG_ERROR("ToolRetriever not initialized");
        return {};  // 返回空列表
    }

    // 2️⃣ 检查索引是否为空
    if (index_->size() == 0) {
        LOG_WARN("Index is empty, returning empty results");
        return {};
    }

    try {
        // ====================================================================
        // 阶段2: 向量化查询
        // ====================================================================

        // 3️⃣ 获取查询向量（带缓存）
        //    - 用户可能重复相同查询
        //    - 缓存可以避免重复API调用
        std::vector<float> query_embedding = getEmbedding(query);

        // ====================================================================
        // 阶段3: 向量搜索
        // ====================================================================

        // 4️⃣ 在索引中搜索
        //    - query_embedding: 查询向量
        //    - top_k: 返回数量
        //    - similarity_threshold: 最低相似度（配置）
        auto search_results = index_->search(
            query_embedding,
            top_k,
            config_.similarity_threshold);

        // ====================================================================
        // 阶段4: 转换结果格式
        // ====================================================================

        // 5️⃣ 创建结果列表
        std::vector<RetrievedTool> results;
        results.reserve(search_results.size());

        // 6️⃣ 遍历搜索结果
        for (const auto& sr : search_results) {
            // 6.1 创建 RetrievedTool
            RetrievedTool tool;
            tool.name = sr.tool.name;
            tool.description = sr.tool.description;
            tool.input_schema = sr.tool.input_schema;
            tool.relevance_score = sr.similarity;  // 相关性分数

            // 6.2 添加到结果
            results.push_back(tool);
        }

        // ====================================================================
        // 阶段5: 记录日志
        // ====================================================================

        // 7️⃣ 记录检索日志
        //    - 截断查询（避免日志过长）
        LOG_INFO("Retrieved " + std::to_string(results.size()) +
                " tools for query: " + query.substr(0, 50) + "...");

        // 8️⃣ 返回结果
        return results;

    } catch (const std::exception& e) {
        // ====================================================================
        // 阶段6: 异常处理
        // ====================================================================

        // 9️⃣ 记录错误
        LOG_ERROR("Failed to retrieve tools: " + std::string(e.what()));

        // 🔟 返回空列表（而不是抛异常）
        return {};
    }
}
```

#### retrieve 流程图

```mermaid
sequenceDiagram
    participant User as 用户
    participant Retr as ToolRetriever
    participant Cache as EmbeddingCache
    participant Embed as EmbeddingService
    participant Index as VectorIndex

    User->>Retr: retrieve("计算 2+3")

    Retr->>Retr: 检查 initialized
    Retr->>Retr: 检查 index.size() > 0

    Retr->>Cache: get("计算 2+3")
    alt 缓存命中
        Cache-->>Retr: vector<float>
    else 缓存未命中
        Retr->>Embed: embed("计算 2+3")
        Embed-->>Retr: vector<float>
        Retr->>Cache: put("计算 2+3", vec)
    end

    Retr->>Index: search(query_vec, top_k=5, threshold=0.3)
    Index-->>Retr: [SearchResult...]

    Retr->>Retr: 转换为 RetrievedTool
    Retr->>Retr: LOG_INFO

    Retr-->>User: [calculator(0.98), math(0.85), ...]
```

---

### 6.2 检索示例

**示例1：基本检索**

```cpp
ToolRetriever retriever(config);
retriever.initialize();

// 索引工具
std::vector<ToolInfo> tools = {
    {"calculator", "执行数学表达式计算", "{...}"},
    {"weather", "查询天气信息", "{...}"},
    {"search", "搜索网络内容", "{...}"}
};
retriever.indexTools(tools);

// 检索
auto results = retriever.retrieve("帮我计算 2+3");

for (const auto& tool : results) {
    std::cout << tool.name
              << " (相关性: " << tool.relevance_score << ")"
              << std::endl;
}

// 输出:
// calculator (相关性: 0.98)
// math (相关性: 0.72)
```

**示例2：自定义 top_k**

```cpp
// 只返回最相关的3个
auto results = retriever.retrieve("查询北京天气", 3);
```

**示例3：低相关度查询**

```cpp
// 相似度阈值 = 0.3
auto results = retriever.retrieve("你好");

// 可能返回空（所有工具相似度 < 0.3）
if (results.empty()) {
    std::cout << "没有找到相关工具" << std::endl;
}
```

---

### 6.3 getAllTools - 获取所有工具

#### 函数签名

```cpp
std::vector<RetrievedTool> getAllTools() const;
```

#### 功能说明

**作用**：返回索引中的所有工具（不进行检索）。

**使用场景**：

- 显示所有可用工具
- 调试/测试

#### 实现代码

```cpp
std::vector<RetrievedTool> ToolRetriever::getAllTools() const {
    // 1️⃣ 检查初始化
    if (!initialized_) {
        return {};
    }

    // 2️⃣ 从索引获取所有工具
    auto indexed_tools = index_->getAllTools();

    // 3️⃣ 创建结果列表
    std::vector<RetrievedTool> results;
    results.reserve(indexed_tools.size());

    // 4️⃣ 转换格式
    for (const auto& tool : indexed_tools) {
        RetrievedTool rt;
        rt.name = tool.name;
        rt.description = tool.description;
        rt.input_schema = tool.input_schema;
        rt.relevance_score = 1.0f;  // 全部返回，相关性设为1
        results.push_back(rt);
    }

    return results;
}
```

---

## 7️⃣ 辅助功能

### 7.1 toFunctionCallingFormat - 转换为LLM格式

#### 函数签名

```cpp
static std::string toFunctionCallingFormat(const std::vector<RetrievedTool>& tools);
```

#### 功能说明

**作用**：将检索结果转换为 LLM Function Calling 格式（JSON）。

**参数**：

- `tools`：检索到的工具

**返回值**：

- `std::string`：JSON 格式的函数定义

#### 实现代码

```cpp
std::string ToolRetriever::toFunctionCallingFormat(const std::vector<RetrievedTool>& tools) {

    // 1️⃣ 创建 JSON 数组
    json functions = json::array();

    // 2️⃣ 遍历所有工具
    for (const auto& tool : tools) {

        // 2.1 创建函数对象
        json func = {
            {"name", tool.name},
            {"description", tool.description}
        };

        // 2.2 解析 input_schema
        if (!tool.input_schema.empty()) {
            try {
                // 尝试解析 JSON
                func["parameters"] = json::parse(tool.input_schema);
            } catch (...) {
                // 解析失败，使用空对象
                func["parameters"] = json::object();
            }
        } else {
            func["parameters"] = json::object();
        }

        // 2.3 添加到数组
        functions.push_back(func);
    }

    // 3️⃣ 转换为格式化 JSON 字符串
    //    - dump(2): 缩进2个空格
    return functions.dump(2);
}
```

#### 输出示例

**输入**：

```cpp
std::vector<RetrievedTool> tools = {
    {"calculator", "执行数学表达式计算", R"({"type":"object","properties":{"expression":{"type":"string"}}})", 0.98}
};

std::string llm_format = ToolRetriever::toFunctionCallingFormat(tools);
```

**输出**（JSON）：

```json
[
  {
    "name": "calculator",
    "description": "执行数学表达式计算",
    "parameters": {
      "type": "object",
      "properties": {
        "expression": {
          "type": "string"
        }
      }
    }
  }
]
```

**用途**：

```cpp
// 发送给 OpenAI API
{
  "model": "gpt-4",
  "messages": [...],
  "functions": <toFunctionCallingFormat 的输出>
}
```

---

### 7.2 getIndexSize - 获取索引大小

```cpp
size_t ToolRetriever::getIndexSize() const {
    if (!initialized_) {
        return 0;
    }
    return index_->size();
}
```

---

### 7.3 getCacheStats - 获取缓存统计

```cpp
CacheStats ToolRetriever::getCacheStats() const {
    if (!initialized_ || !cache_) {
        return CacheStats{};
    }
    return cache_->getStats();
}
```

**使用示例**：

```cpp
auto stats = retriever.getCacheStats();

std::cout << "缓存命中率: " << stats.hitRate() * 100 << "%" << std::endl;
std::cout << "缓存大小: " << stats.size << std::endl;
std::cout << "命中次数: " << stats.hits << std::endl;
std::cout << "未命中次数: " << stats.misses << std::endl;
```

---

(继续Part 3: 完整示例、最佳实践、技术八股...)
