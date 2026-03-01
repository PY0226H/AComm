# ToolRetriever 工具检索器详解 (Part 3)

## 使用示例、最佳实践与技术八股

**接续**:

- [Part 1 - 架构与生命周期](./13_ToolRetriever_Part1_Architecture_and_Lifecycle.md)
- [Part 2 - 索引与检索](./13_ToolRetriever_Part2_Indexing_and_Retrieval.md)

---

## 8️⃣ 完整使用示例

### 8.1 基础使用流程

```cpp
#include "agent_rpc/mcp/rag/tool_retriever.h"
#include <iostream>

int main() {
    // ========================================================================
    // 1. 配置检索器
    // ========================================================================

    RetrieverConfig config;

    // 1.1 Embedding 配置
    config.embedding_config.loadApiKeyFromEnv();
    config.embedding_config.model = "text-embedding-v2";
    config.embedding_config.dimension = 1536;

    // 1.2 缓存配置
    config.cache_config.max_size = 1000;
    config.cache_config.ttl_seconds = 3600;

    // 1.3 检索配置
    config.top_k = 5;
    config.similarity_threshold = 0.3f;

    // 1.4 持久化配置
    config.index_path = "./data/tool_index.json";
    config.auto_save_index = true;

    // ========================================================================
    // 2. 创建并初始化检索器
    // ========================================================================

    ToolRetriever retriever(config);

    if (!retriever.initialize()) {
        std::cerr << "Failed to initialize retriever" << std::endl;
        return 1;
    }

    // ========================================================================
    // 3. 索引工具
    // ========================================================================

    std::vector<ToolInfo> tools = {
        {
            "calculator",
            "执行数学表达式计算，支持 +, -, *, /, ^, sqrt 等运算",
            R"({"type":"object","properties":{"expression":{"type":"string","description":"要计算的数学表达式"}}})"
        },
        {
            "weather",
            "查询指定城市的天气信息，包括温度、湿度、天气状况",
            R"({"type":"object","properties":{"city":{"type":"string","description":"城市名称"}}})"
        },
        {
            "search",
            "搜索网络内容，支持关键词搜索",
            R"({"type":"object","properties":{"query":{"type":"string","description":"搜索关键词"}}})"
        }
    };

    retriever.indexTools(tools);

    std::cout << "Indexed " << retriever.getIndexSize() << " tools" << std::endl;

    // ========================================================================
    // 4. 检索工具
    // ========================================================================

    auto results = retriever.retrieve("帮我计算 2+3");

    std::cout << "\n检索结果:" << std::endl;
    for (const auto& tool : results) {
        std::cout << "- " << tool.name
                  << " (相关性: " << std::fixed << std::setprecision(2)
                  << tool.relevance_score << ")" << std::endl;
        std::cout << "  " << tool.description << std::endl;
    }

    // ========================================================================
    // 5. 查看缓存统计
    // ========================================================================

    auto stats = retriever.getCacheStats();
    std::cout << "\n缓存统计:" << std::endl;
    std::cout << "- 命中率: " << std::fixed << std::setprecision(2)
              << stats.hitRate() * 100 << "%" << std::endl;
    std::cout << "- 命中次数: " << stats.hits << std::endl;
    std::cout << "- 未命中次数: " << stats.misses << std::endl;

    // ========================================================================
    // 6. 关闭检索器（自动保存索引）
    // ========================================================================

    retriever.shutdown();

    return 0;
}
```

**输出示例**：

```
Indexed 3 tools

检索结果:
- calculator (相关性: 0.98)
  执行数学表达式计算，支持 +, -, *, /, ^, sqrt 等运算

缓存统计:
- 命中率: 0.00%
- 命中次数: 0
- 未命中次数: 4
```

---

### 8.2 集成到 MCP Agent

```cpp
#include "agent_rpc/mcp/mcp_agent_integration.h"
#include "agent_rpc/mcp/rag/tool_retriever.h"

class RAGEnabledAgent {
private:
    MCPClient mcp_client_;
    ToolRetriever retriever_;

public:
    RAGEnabledAgent(const MCPClientConfig& mcp_config, const RetrieverConfig& rag_config)
        : mcp_client_(mcp_config), retriever_(rag_config) {}

    bool initialize() {
        // 1. 初始化 MCP 客户端
        if (!mcp_client_.connect()) {
            LOG_ERROR("Failed to connect MCP client");
            return false;
        }

        // 2. 初始化检索器
        if (!retriever_.initialize()) {
            LOG_ERROR("Failed to initialize retriever");
            return false;
        }

        // 3. 获取所有 MCP 工具
        auto mcp_tools = mcp_client_.getTools();

        // 4. 索引工具
        retriever_.indexTools(mcp_tools);

        LOG_INFO("Initialized with " + std::to_string(retriever_.getIndexSize()) + " tools");
        return true;
    }

    std::string handleUserQuery(const std::string& query) {
        // 1. 检索相关工具（Top-3）
        auto relevant_tools = retriever_.retrieve(query, 3);

        if (relevant_tools.empty()) {
            return "没有找到相关工具";
        }

        // 2. 转换为 Function Calling 格式
        std::string llm_functions = ToolRetriever::toFunctionCallingFormat(relevant_tools);

        // 3. 调用 LLM（伪代码）
        std::string llm_request = buildLLMRequest(query, llm_functions);
        std::string llm_response = callLLM(llm_request);

        // 4. 解析 LLM 响应，调用工具
        auto function_call = parseFunctionCall(llm_response);
        if (function_call.has_value()) {
            // 调用 MCP 工具
            auto result = mcp_client_.callTool(
                function_call->name,
                function_call->arguments);

            return result.content;
        }

        return llm_response;
    }

private:
    std::string buildLLMRequest(const std::string& query, const std::string& functions) {
        json request = {
            {"model", "gpt-4"},
            {"messages", json::array({{{"role", "user"}, {"content", query}}})},
            {"functions", json::parse(functions)}
        };
        return request.dump();
    }
};
```

**使用示例**：

```cpp
int main() {
    MCPClientConfig mcp_config;
    mcp_config.transport_type = "stdio";
    mcp_config.command = "./mcp_server";

    RetrieverConfig rag_config;
    rag_config.embedding_config.loadApiKeyFromEnv();
    rag_config.top_k = 3;

    RAGEnabledAgent agent(mcp_config, rag_config);

    if (!agent.initialize()) {
        return 1;
    }

    // 用户查询
    std::string response = agent.handleUserQuery("帮我计算 (2+3)*5");
    std::cout << response << std::endl;
    // 输出: 25

    return 0;
}
```

---

### 8.3 批量更新工具

```cpp
class DynamicToolManager {
private:
    ToolRetriever& retriever_;

public:
    DynamicToolManager(ToolRetriever& retriever) : retriever_(retriever) {}

    // 添加新工具
    void addNewTool(const ToolInfo& tool) {
        retriever_.addTool(tool);
        LOG_INFO("Added new tool: " + tool.name);
    }

    // 移除过时工具
    void removeDeprecatedTool(const std::string& tool_name) {
        if (retriever_.removeTool(tool_name)) {
            LOG_INFO("Removed tool: " + tool_name);
        }
    }

    // 批量更新工具
    void updateTools(const std::vector<ToolInfo>& new_tools) {
        // 1. 获取当前所有工具
        auto current_tools = retriever_.getAllTools();

        // 2. 构建新工具名称集合
        std::unordered_set<std::string> new_tool_names;
        for (const auto& tool : new_tools) {
            new_tool_names.insert(tool.name);
        }

        // 3. 移除不在新列表中的工具
        for (const auto& tool : current_tools) {
            if (new_tool_names.find(tool.name) == new_tool_names.end()) {
                retriever_.removeTool(tool.name);
                LOG_INFO("Removed outdated tool: " + tool.name);
            }
        }

        // 4. 添加/更新新工具
        for (const auto& tool : new_tools) {
            retriever_.addTool(tool);  // addTool 会覆盖现有工具
        }

        // 5. 保存索引
        retriever_.saveIndex();

        LOG_INFO("Updated tools, now " + std::to_string(retriever_.getIndexSize()) + " total");
    }
};
```

---

## 9️⃣ 最佳实践

### 9.1 配置调优

**Top-K 选择**：

| 场景           | 推荐 top_k | 理由           |
| -------------- | ---------- | -------------- |
| **单一任务**   | 1-3        | LLM 更专注     |
| **多步骤任务** | 5-7        | 需要备选方案   |
| **探索性查询** | 7-10       | 用户不确定需求 |

**相似度阈值**：

| threshold   | 效果           | 适用场景   |
| ----------- | -------------- | ---------- |
| **0.2-0.3** | 宽松，召回率高 | 工具数量少 |
| **0.4-0.6** | 平衡           | 通用场景   |
| **0.7-0.9** | 严格，精确率高 | 工具数量多 |

**示例配置**：

```cpp
// 场景1：10个工具，用户查询精确
config.top_k = 3;
config.similarity_threshold = 0.5;

// 场景2：100个工具，查询模糊
config.top_k = 5;
config.similarity_threshold = 0.3;

// 场景3：关键业务，要求高精度
config.top_k = 2;
config.similarity_threshold = 0.7;
```

---

### 9.2 索引优化

**1. 工具描述优化**

```cpp
// ❌ 不佳：描述过于简单
ToolInfo tool1;
tool1.name = "calculator";
tool1.description = "计算";  // 太简单

// ✅ 良好：描述详细，包含关键词
ToolInfo tool2;
tool2.name = "calculator";
tool2.description = "执行数学表达式计算，支持四则运算（+, -, *, /）、幂运算（^）、开方（sqrt）、三角函数（sin, cos, tan）等";
```

**为什么？**

- 更详细的描述 → 更丰富的向量表示
- 包含更多关键词 → 提高检索准确率

**2. 批量索引 vs 逐个索引**

```cpp
// ❌ 低效：逐个索引（100次API调用）
for (const auto& tool : tools) {
    retriever.addTool(tool);
}

// ✅ 高效：批量索引（建议扩展 indexTools 使用 embedBatch）
retriever.indexTools(tools);  // 可优化为1次批量API调用
```

---

### 9.3 缓存策略

**场景1：生产环境**

```cpp
config.cache_config.max_size = 10000;      // 大容量
config.cache_config.ttl_seconds = 3600;    // 1小时
```

**场景2：开发/测试**

```cpp
config.cache_config.max_size = 100;        // 小容量
config.cache_config.ttl_seconds = 60;      // 1分钟（快速过期）
```

**场景3：演示/离线**

```cpp
config.cache_config.max_size = 1000;
config.cache_config.ttl_seconds = 0;       // 永不过期
```

---

### 9.4 持久化策略

**自动保存**（推荐）：

```cpp
config.auto_save_index = true;
config.index_path = "./data/tool_index.json";

// shutdown() 时自动保存
```

**手动保存**：

```cpp
config.auto_save_index = false;

// 定期手动保存
std::thread([&]() {
    while (true) {
        std::this_thread::sleep_for(std::chrono::minutes(10));
        retriever.saveIndex();
        LOG_INFO("Index saved");
    }
}).detach();
```

**版本控制**：

```cpp
// 为索引文件添加时间戳
std::string timestamp = getCurrentTimestamp();  // "20260202_223000"
config.index_path = "./data/tool_index_" + timestamp + ".json";
```

---

### 9.5 错误处理

```cpp
class RobustRetriever {
private:
    ToolRetriever retriever_;

public:
    std::vector<RetrievedTool> safeRetrieve(const std::string& query) {
        try {
            return retriever_.retrieve(query);

        } catch (const std::exception& e) {
            LOG_ERROR("Retrieval failed: " + std::string(e.what()));

            // 降级：返回所有工具
            LOG_WARN("Falling back to returning all tools");
            return retriever_.getAllTools();
        }
    }

    void safeIndexTools(const std::vector<ToolInfo>& tools) {
        // 逐个索引，跳过失败的
        int success = 0;
        for (const auto& tool : tools) {
            try {
                retriever_.addTool(tool);
                success++;
            } catch (const std::exception& e) {
                LOG_ERROR("Failed to index " + tool.name + ": " + e.what());
                // 继续处理下一个
            }
        }

        LOG_INFO("Successfully indexed " + std::to_string(success) + "/" +
                std::to_string(tools.size()) + " tools");
    }
};
```

---

## 🔟 性能优化

### 10.1 性能基线

**索引性能**（100个工具）：

```
无缓存、无批量优化:
- 100次 API 调用
- 耗时: ~20秒

有缓存、无批量优化:
- 首次: 100次 API 调用 (~20秒)
- 后续 refresh: 0次 API 调用 (缓存命中)

有缓存、有批量优化 (embedBatch):
- 首次: 1次批量 API 调用 (~2秒)
- 后续: 0次 API 调用
```

**检索性能**（1000次查询）：

```
缓存命中率 80%:
- API 调用: 200次
- 总耗时: ~40秒
- 平均: 40ms/次

缓存命中率 0%:
- API 调用: 1000次
- 总耗时: ~200秒
- 平均: 200ms/次
```

---

### 10.2 优化建议

**1. 预热缓存**

```cpp
void warmUpCache(ToolRetriever& retriever) {
    std::vector<std::string> common_queries = {
        "计算数学表达式",
        "查询天气",
        "搜索信息",
        "翻译文本"
    };

    for (const auto& query : common_queries) {
        retriever.retrieve(query);  // 触发缓存
    }
}
```

**2. 批量检索**

```cpp
// 扩展: 批量检索（减少重复向量化）
std::vector<std::vector<RetrievedTool>> retrieveBatch(
    const std::vector<std::string>& queries) {

    // 1. 批量向量化（1次API调用）
    auto query_embeddings = embedding_service_->embedBatch(queries);

    // 2. 批量搜索
    std::vector<std::vector<RetrievedTool>> results;
    for (const auto& emb : query_embeddings) {
        auto search_results = index_->search(emb, top_k, threshold);
        results.push_back(convertToRetrievedTools(search_results));
    }

    return results;
}
```

---

## 📚 技术八股文

### Q1: 为什么选择 Top-K 检索而不是返回所有工具？

**答**：

**问题背景**：

> 为什么不把所有工具都发送给 LLM，而是只返回 Top-K？

**原因**：

**1. LLM 上下文长度限制**

```
GPT-4 上下文: 8K tokens
100个工具 × 500 tokens/工具 = 50K tokens
→ 无法放入上下文
```

**2. 注意力稀释**

```
研究表明：LLM 在长上下文中的注意力会下降
→ 工具越多，选择准确率越低

示例：
- 5个工具: 95% 准确率
- 20个工具: 80% 准确率
- 100个工具: 60% 准确率
```

**3. 推理速度**

```
Input tokens = 工具数量 × 平均token数
→ 更多工具 → 更长输入 → 更慢响应

示例（GPT-4）：
- 5个工具: ~1秒
- 50个工具: ~3秒
- 100个工具: ~5秒
```

**4. 成本**

```
GPT-4 价格: $0.03/1K input tokens

5个工具:  2.5K tokens → $0.075
50个工具: 25K tokens →  $0.75
100个工具: 50K tokens → $1.5
→ 成本差异20倍
```

**Top-K 的优势**：

- ✅ 减少上下文长度
- ✅ 提高LLM选择准确率
- ✅ 加快响应速度
- ✅ 降低API成本

**如何选择 K？**

```
K = min(可用工具数, LLM最佳注意力窗口)

推荐值：
- GPT-3.5: K=3-5
- GPT-4: K=5-7
- Claude: K=7-10
```

---

### Q2: 如何处理冷启动问题（Cold Start）？

**答**：

**问题**：

> 新应用启动时，缓存为空，所有查询都需要调用API，性能差。

**解决方案**：

**方案1：预热索引**

```cpp
void coldStartOptimization(ToolRetriever& retriever) {
    // 1. 使用批量API（如果支持）
    //    - 一次性索引所有工具
    auto all_tools = loadToolsFromConfig();
    retriever.indexTools(all_tools);  // 理想情况：1次批量API调用

    // 2. 预热热门查询
    auto hot_queries = loadHotQueriesFromLog();  // 从日志分析
    for (const auto& query : hot_queries) {
        retriever.retrieve(query);  // 触发缓存
    }

    // 3. 保存缓存快照
    //    - 下次启动直接加载
    saveCacheSnapshot();
}
```

**方案2：持久化缓存**

```cpp
// 启动时加载缓存快照
void loadCacheSnapshot(EmbeddingCache& cache) {
    std::ifstream file("./data/cache_snapshot.json");
    json cache_data = json::parse(file);

    for (const auto& item : cache_data) {
        cache.put(item["text"], item["embedding"]);
    }
}

// 定期保存缓存快照
void saveCacheSnapshot(const EmbeddingCache& cache) {
    // 实现省略
}
```

**方案3：异步初始化**

```cpp
class AsyncRetriever {
public:
    void initializeAsync() {
        initialization_future_ = std::async(std::launch::async, [this]() {
            // 后台初始化
            retriever_.initialize();
            retriever_.indexTools(tools_);
            LOG_INFO("Async initialization complete");
        });
    }

    std::vector<RetrievedTool> retrieve(const std::string& query) {
        // 等待初始化完成
        if (initialization_future_.valid()) {
            initialization_future_.wait();
        }

        return retriever_.retrieve(query);
    }

private:
    ToolRetriever retriever_;
    std::future<void> initialization_future_;
};
```

---

### Q3: 如何评估检索质量？

**答**：

**评估指标**：

**1. Recall@K（召回率）**

```
Recall@K = 正确工具在Top-K中 / 所有相关工具

示例：
- 查询："计算 2+3"
- 相关工具：[calculator, math]
- Top-3结果：[calculator, weather, search]
- Recall@3 = 1/2 = 0.5 (50%)
```

**2. Precision@K（精确率）**

```
Precision@K = Top-K中相关工具数 / K

示例：
- Top-3结果：[calculator, weather, search]
- 相关：[calculator]
- Precision@3 = 1/3 = 0.33 (33%)
```

**3. MRR（Mean Reciprocal Rank）**

```
MRR = 1 / 第一个相关工具的排名

示例：
- Top-3：[weather, calculator, search]
- calculator 排名第2
- MRR = 1/2 = 0.5
```

**4. NDCG（归一化折损累积增益）**

```
考虑排名位置和相关性分数

NDCG = DCG / IDCG
→ 完美排序时 NDCG=1
```

**实现评估**：

```cpp
class RetrieverEvaluator {
public:
    struct EvalResult {
        float recall;
        float precision;
        float mrr;
    };

    EvalResult evaluate(
        ToolRetriever& retriever,
        const std::vector<std::pair<std::string, std::vector<std::string>>>& test_set) {

        float total_recall = 0;
        float total_precision = 0;
        float total_mrr = 0;

        for (const auto& [query, relevant_tools] : test_set) {
            auto results = retriever.retrieve(query, 5);

            // 计算 Recall@5
            int found = 0;
            for (const auto& tool : results) {
                if (std::find(relevant_tools.begin(), relevant_tools.end(), tool.name)
                    != relevant_tools.end()) {
                    found++;
                }
            }
            total_recall += (float)found / relevant_tools.size();

            // 计算 Precision@5
            total_precision += (float)found / results.size();

            // 计算 MRR
            for (size_t i = 0; i < results.size(); ++i) {
                if (std::find(relevant_tools.begin(), relevant_tools.end(), results[i].name)
                    != relevant_tools.end()) {
                    total_mrr += 1.0 / (i + 1);
                    break;
                }
            }
        }

        int n = test_set.size();
        return {total_recall / n, total_precision / n, total_mrr / n};
    }
};

// 使用
std::vector<std::pair<std::string, std::vector<std::string>>> test_set = {
    {"计算 2+3", {"calculator", "math"}},
    {"查询北京天气", {"weather"}},
    {"搜索信息", {"search", "google"}}
};

auto result = evaluator.evaluate(retriever, test_set);
std::cout << "Recall@5: " << result.recall << std::endl;
std::cout << "Precision@5: " << result.precision << std::endl;
std::cout << "MRR: " << result.mrr << std::endl;
```

---

## 📝 总结

**ToolRetriever 核心要点**：

1. **集成层**：
   - 协调 EmbeddingService, EmbeddingCache, VectorIndex
   - 提供统一的工具检索接口

2. **关键流程**：
   - **索引**: buildToolText → getEmbedding → addToIndex
   - **检索**: getEmbedding(query) → search → 返回Top-K

3. **性能优化**：
   - 缓存查询向量（避免重复API调用）
   - 持久化索引（避免重复索引）
   - 批量操作（减少API调用次数）

4. **最佳实践**：
   - 详细的工具描述
   - 合理的 top_k 和threshold
   - 预热缓存
   - 错误处理

5. **评估指标**：
   - Recall@K (召回率)
   - Precision@K (精确率)
   - MRR (平均倒数排名)

**ToolRetriever 在 RAG 系统中的作用**：

```
用户查询 → ToolRetriever → Top-K 工具 → LLM → 函数调用 → 执行工具
```

**下一步**：学习客户端核心组件或测试与集成！
