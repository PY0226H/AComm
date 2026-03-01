# EmbeddingService 向量化服务详解 (Part 3)

## 使用示例、最佳实践与技术八股

**接续**:

- [Part 1 - 配置与基础功能](./11_EmbeddingService_Part1_Config_and_Basic.md)
- [Part 2 - HTTP与重试机制](./11_EmbeddingService_Part2_HTTP_and_Retry.md)

---

## 7️⃣ 使用示例

### 7.1 基本使用

```cpp
#include "agent_rpc/mcp/rag/embedding_service.h"
#include <iostream>

int main() {
    // ========================================================================
    // 1. 配置服务
    // ========================================================================

    EmbeddingConfig config;

    // 方式1：从环境变量加载 API Key
    if (!config.loadApiKeyFromEnv()) {
        std::cerr << "Please set DASHSCOPE_API_KEY environment variable" << std::endl;
        return 1;
    }

    // 方式2：手动设置 API Key
    // config.api_key = "sk-xxxxxxxxxxxxx";

    // 可选：自定义配置
    config.model = "text-embedding-v2";
    config.dimension = 1536;
    config.max_retries = 3;
    config.timeout_ms = 10000;

    // ========================================================================
    // 2. 创建服务
    // ========================================================================

    EmbeddingService service(config);

    // ========================================================================
    // 3. 单文本向量化
    // ========================================================================

    try {
        std::string query = "如何使用计算器？";
        auto query_vec = service.embed(query);

        std::cout << "Query vector dimension: " << query_vec.size() << std::endl;
        // 输出: Query vector dimension: 1536

        // 查看重试统计
        const auto& stats = service.getLastRetryStats();
        std::cout << "API attempts: " << stats.total_attempts << std::endl;

    } catch (const std::exception& e) {
        std::cerr << "Error: " << e.what() << std::endl;
    }

    // ========================================================================
    // 4. 批量向量化
    // ========================================================================

    try {
        std::vector<std::string> texts = {
            "计算数学表达式",
            "查询天气信息",
            "搜索网络内容"
        };

        auto vectors = service.embedBatch(texts);

        std::cout << "Embedded " << vectors.size() << " texts" << std::endl;
        for (size_t i = 0; i < vectors.size(); ++i) {
            std::cout << "  Text " << i << ": " << vectors[i].size() << " dimensions" << std::endl;
        }

    } catch (const std::exception& e) {
        std::cerr << "Batch error: " << e.what() << std::endl;
    }

    return 0;
}
```

---

### 7.2 集成到 RAG 系统

```cpp
#include "agent_rpc/mcp/rag/embedding_service.h"
#include "agent_rpc/mcp/rag/vector_index.h"
#include "agent_rpc/mcp/mcp_client.h"

class ToolRetrieverExample {
private:
    EmbeddingService embedding_service_;
    VectorIndex vector_index_;

public:
    ToolRetrieverExample(const EmbeddingConfig& config)
        : embedding_service_(config) {}

    // 初始化：从 MCP 服务器加载工具并构建索引
    void initialize(MCPClient& mcp_client) {
        // 1. 获取所有工具
        auto tools = mcp_client.getTools();

        std::cout << "Loading " << tools.size() << " tools..." << std::endl;

        // 2. 批量向量化所有工具描述
        std::vector<std::string> descriptions;
        for (const auto& tool : tools) {
            descriptions.push_back(tool.description);
        }

        auto vectors = embedding_service_.embedBatch(descriptions);

        // 3. 构建索引
        for (size_t i = 0; i < tools.size(); ++i) {
            IndexedTool indexed_tool;
            indexed_tool.name = tools[i].name;
            indexed_tool.description = tools[i].description;
            indexed_tool.input_schema = tools[i].input_schema;
            indexed_tool.embedding = vectors[i];

            vector_index_.addTool(indexed_tool);
        }

        std::cout << "Index built with " << vector_index_.size() << " tools" << std::endl;
    }

    // 搜索：根据用户查询找到相关工具
    std::vector<SearchResult> search(const std::string& query, int top_k = 5) {
        // 1. 向量化查询
        auto query_vec = embedding_service_.embed(query);

        // 2. 在索引中搜索
        auto results = vector_index_.search(query_vec, top_k, 0.7);

        return results;
    }
};

// 使用示例
int main() {
    // 配置
    EmbeddingConfig config;
    config.loadApiKeyFromEnv();

    // 创建检索器
    ToolRetrieverExample retriever(config);

    // 初始化（加载工具）
    MCPClient client("stdio", "./path/to/mcp_server");
    retriever.initialize(client);

    // 搜索
    auto results = retriever.search("计算 2+3", 3);

    std::cout << "Found " << results.size() << " relevant tools:" << std::endl;
    for (const auto& result : results) {
        std::cout << "  - " << result.tool.name
                  << " (similarity: " << result.similarity << ")" << std::endl;
    }

    return 0;
}
```

---

### 7.3 错误处理最佳实践

```cpp
class RobustEmbeddingService {
private:
    EmbeddingService service_;

public:
    RobustEmbeddingService(const EmbeddingConfig& config)
        : service_(config) {}

    // 带错误处理的向量化
    std::optional<std::vector<float>> safeEmbed(const std::string& text) {
        try {
            return service_.embed(text);

        } catch (const std::runtime_error& e) {
            // 记录详细错误信息
            LOG_ERROR("Embedding failed for text: '" + text + "'");
            LOG_ERROR("Error: " + std::string(e.what()));

            // 检查重试统计
            const auto& stats = service_.getLastRetryStats();
            LOG_ERROR("Retry stats: " + std::to_string(stats.total_attempts) +
                     " attempts, " + std::to_string(stats.failed_attempts) + " failed");

            return std::nullopt;  // 返回空
        }
    }

    // 带降级策略的批量向量化
    std::vector<std::vector<float>> embedBatchWithFallback(
        const std::vector<std::string>& texts) {

        try {
            // 尝试批量处理
            return service_.embedBatch(texts);

        } catch (const std::exception& e) {
            LOG_WARN("Batch embedding failed, falling back to individual calls");

            // 降级：逐个处理
            std::vector<std::vector<float>> results;
            for (const auto& text : texts) {
                auto vec_opt = safeEmbed(text);
                if (vec_opt) {
                    results.push_back(*vec_opt);
                } else {
                    // 失败的文本使用零向量
                    results.push_back(std::vector<float>(1536, 0.0f));
                }
            }

            return results;
        }
    }
};
```

---

### 7.4 测试用例

```cpp
#include <gtest/gtest.h>
#include "agent_rpc/mcp/rag/embedding_service.h"

class EmbeddingServiceTest : public ::testing::Test {
protected:
    void SetUp() override {
        config_.api_key = "test-api-key";  // 使用测试 API Key
        config_.max_retries = 2;
        config_.timeout_ms = 5000;
    }

    EmbeddingConfig config_;
};

// 测试：单文本向量化
TEST_F(EmbeddingServiceTest, EmbedSingleText) {
    EmbeddingService service(config_);

    auto vec = service.embed("Hello world");

    EXPECT_EQ(vec.size(), 1536);  // 检查维度
    EXPECT_FLOAT_EQ(VectorIndex::cosineSimilarity(vec, vec), 1.0f);  // 自相似度=1
}

// 测试：批量向量化
TEST_F(EmbeddingServiceTest, EmbedBatch) {
    EmbeddingService service(config_);

    std::vector<std::string> texts = {"Hello", "World", "Test"};
    auto vectors = service.embedBatch(texts);

    EXPECT_EQ(vectors.size(), 3);
    for (const auto& vec : vectors) {
        EXPECT_EQ(vec.size(), 1536);
    }
}

// 测试：重试机制
TEST_F(EmbeddingServiceTest, RetryOnFailure) {
    config_.max_retries = 3;
    EmbeddingService service(config_);

    // 设置重试回调，验证重试被触发
    int retry_count = 0;
    service.setRetryCallback([&](int attempt, int delay) {
        retry_count = attempt;
        EXPECT_GT(delay, 0);  // 延迟应该 > 0
    });

    // 模拟失败场景（需要 mock API）
    // ...
}

// 测试：余弦相似度
TEST_F(EmbeddingServiceTest, CosineSimilarity) {
    std::vector<float> a = {1, 2, 3};
    std::vector<float> b = {4, 5, 6};

    float similarity = EmbeddingService::cosineSimilarity(a, b);

    EXPECT_NEAR(similarity, 0.974, 0.001);  // 预期值约为 0.974
}
```

---

## 8️⃣ 最佳实践

### 8.1 配置管理

**推荐方式**：

```cpp
// ✅ 推荐：从环境变量加载
EmbeddingConfig config;
if (!config.loadApiKeyFromEnv()) {
    LOG_ERROR("DASHSCOPE_API_KEY not set");
    exit(1);
}

// ❌ 不推荐：硬编码 API Key
config.api_key = "sk-xxxxxxxxxxxxx";  // 泄露风险
```

**环境变量设置**：

```bash
# Linux/Mac
export DASHSCOPE_API_KEY="sk-xxxxxxxxxxxxx"

# Windows
set DASHSCOPE_API_KEY=sk-xxxxxxxxxxxxx

# Docker
docker run -e DASHSCOPE_API_KEY="sk-xxx" ...

# Kubernetes
apiVersion: v1
kind: Secret
metadata:
  name: dashscope-api-key
data:
  key: <base64-encoded-key>
```

---

### 8.2 批量处理策略

**场景1：初始化索引（100+ 工具）**

```cpp
// ✅ 推荐：一次性批量处理
auto all_vectors = service.embedBatch(all_descriptions);

// ❌ 不推荐：循环调用 embed()
for (const auto& desc : all_descriptions) {
    auto vec = service.embed(desc);  // 100次 HTTP 请求！
}
```

**场景2：实时查询（用户输入）**

```cpp
// ✅ 可以：单个查询直接调用
auto query_vec = service.embed(user_query);  // 1次 HTTP 请求

// ⚠️ 如果有多个查询，考虑批量
std::vector<std::string> queries = {user_query1, user_query2, user_query3};
auto query_vecs = service.embedBatch(queries);  // 1次 HTTP 请求
```

---

### 8.3 缓存策略

```cpp
#include "agent_rpc/mcp/rag/embedding_cache.h"

class CachedEmbeddingService {
private:
    EmbeddingService service_;
    EmbeddingCache cache_;  // LRU 缓存

public:
    CachedEmbeddingService(const EmbeddingConfig& config, size_t cache_size = 1000)
        : service_(config), cache_(cache_size) {}

    std::vector<float> embed(const std::string& text) {
        // 1. 检查缓存
        auto cached_vec = cache_.get(text);
        if (cached_vec) {
            return *cached_vec;  // 缓存命中
        }

        // 2. 调用 API
        auto vec = service_.embed(text);

        // 3. 存入缓存
        cache_.put(text, vec);

        return vec;
    }
};

// 使用示例
CachedEmbeddingService cached_service(config, 1000);  // 缓存1000个文本

// 第一次：调用 API
auto vec1 = cached_service.embed("Hello");

// 第二次：从缓存读取（无 HTTP 请求）
auto vec2 = cached_service.embed("Hello");
```

**缓存效果**：

- 热门查询：缓存命中率 ~80%
- API 调用减少 ~80%
- 响应时间：~100ms → ~1ms

---

### 8.4 超时与重试配置

**场景1：内网环境（稳定）**

```cpp
config.timeout_ms = 5000;         // 5秒超时
config.max_retries = 1;           // 仅重试1次
config.initial_retry_delay_ms = 500;  // 快速重试
```

**场景2：公网环境（不稳定）**

```cpp
config.timeout_ms = 15000;        // 15秒超时
config.max_retries = 3;           // 重试3次
config.initial_retry_delay_ms = 2000;  // 较长延迟
```

**场景3：生产环境（高可用）**

```cpp
config.timeout_ms = 10000;
config.max_retries = 5;           // 更多重试
config.initial_retry_delay_ms = 1000;

// 监控重试统计
const auto& stats = service.getLastRetryStats();
if (stats.failed_attempts > 2) {
    LOG_WARN("High retry rate detected");
    // 触发告警
}
```

---

### 8.5 错误处理策略

**级别1：记录日志，继续执行**

```cpp
try {
    auto vec = service.embed(text);
} catch (const std::exception& e) {
    LOG_ERROR("Embedding failed: " + std::string(e.what()));
    // 使用默认值继续
    return std::vector<float>(1536, 0.0f);
}
```

**级别2：降级到备用方案**

```cpp
try {
    return service.embed(text);
} catch (const std::exception& e) {
    LOG_WARN("Primary embedding service failed, using fallback");
    // 使用本地模型或简单特征
    return localEmbeddingFallback(text);
}
```

**级别3：失败快速，向上抛出**

```cpp
try {
    return service.embed(text);
} catch (const std::exception& e) {
    LOG_ERROR("Embedding failed: " + std::string(e.what()));
    throw;  // 重新抛出，让上层处理
}
```

---

## 9️⃣ 性能优化

### 9.1 性能基线

**单次 API 调用耗时**：

```
网络延迟:    ~50-100ms
API 处理:    ~100-200ms
JSON 解析:   ~1-5ms
------------------------
总计:        ~150-300ms
```

**批量处理性能**：

```
1个文本:   ~200ms  (200ms/文本)
10个文本:  ~300ms  (30ms/文本)
100个文本: ~2000ms (20ms/文本)
```

---

### 9.2 优化技巧

**1. 批量大小优化**

```cpp
// 问题：一次性发送太多文本可能超时
std::vector<std::string> texts(1000);  // 1000个文本

// 解决：分批处理
std::vector<std::vector<float>> all_vectors;

const int BATCH_SIZE = 25;  // 每批25个
for (size_t i = 0; i < texts.size(); i += BATCH_SIZE) {
    size_t end = std::min(i + BATCH_SIZE, texts.size());
    std::vector<std::string> batch(texts.begin() + i, texts.begin() + end);

    auto vectors = service.embedBatch(batch);
    all_vectors.insert(all_vectors.end(), vectors.begin(), vectors.end());
}
```

**推荐批量大小**：

- DashScope API: **25-50 个文本/批**
- 单个文本长度: **< 512 tokens**

---

**2. 并行处理**

```cpp
#include <future>
#include <vector>

std::vector<std::vector<float>> parallelEmbedBatch(
    const std::vector<std::string>& texts,
    int num_workers = 4) {

    // 分割任务
    int chunk_size = texts.size() / num_workers;
    std::vector<std::future<std::vector<std::vector<float>>>> futures;

    for (int i = 0; i < num_workers; ++i) {
        size_t start = i * chunk_size;
        size_t end = (i == num_workers - 1) ? texts.size() : (i + 1) * chunk_size;

        std::vector<std::string> chunk(texts.begin() + start, texts.begin() + end);

        // 异步调用
        futures.push_back(std::async(std::launch::async, [this, chunk]() {
            EmbeddingService service(config_);  // 每个线程独立的service
            return service.embedBatch(chunk);
        }));
    }

    // 收集结果
    std::vector<std::vector<float>> all_vectors;
    for (auto& future : futures) {
        auto vectors = future.get();
        all_vectors.insert(all_vectors.end(), vectors.begin(), vectors.end());
    }

    return all_vectors;
}

// 性能提升：4个worker → 4倍加速
```

**⚠️ 注意**：

- 需要多个 API Key（或确认 API 支持并发）
- 注意 API 速率限制（QPM/QPS）

---

**3. 连接复用**

```cpp
// libcurl 支持连接复用（Keep-Alive）
// 但当前实现每次创建新的 CURL 句柄

// 优化：复用 CURL 句柄
class OptimizedEmbeddingService {
private:
    CURL* curl_;  // 复用的句柄

public:
    OptimizedEmbeddingService(const EmbeddingConfig& config) {
        curl_ = curl_easy_init();
        // 设置 Keep-Alive
        curl_easy_setopt(curl_, CURLOPT_TCP_KEEPALIVE, 1L);
    }

    ~OptimizedEmbeddingService() {
        curl_easy_cleanup(curl_);
    }

    // 复用 curl_ 进行请求
    std::string sendRequest(const std::string& data) {
        // ... 使用相同的 curl_ 句柄
    }
};

// 性能提升：~10-20% (减少 TCP 握手开销)
```

---

## 🔟 参考资料

### 10.1 相关代码

- [embedding_cache.h](./embedding_cache.h) - LRU 缓存实现
- [vector_index.h](./vector_index.h) - 向量索引
- [tool_retriever.h](./tool_retriever.h) - 工具检索器

### 10.2 外部资源

- [阿里云 DashScope 文档](https://help.aliyun.com/zh/dashscope/)
- [libcurl 文档](https://curl.se/libcurl/c/)
- [nlohmann/json 库](https://github.com/nlohmann/json)
- [指数退避最佳实践](https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/)

---

## 📚 技术八股文

### Q1: 指数退避（Exponential Backoff）的原理和优势？

**答**：

**原理**：

```
重试延迟 = 基础延迟 × 2^(重试次数-1) + 随机抖动

示例（基础延迟=1000ms）：
- 重试1: 1000ms × 2^0 = 1000ms
- 重试2: 1000ms × 2^1 = 2000ms
- 重试3: 1000ms × 2^2 = 4000ms
- 重试4: 1000ms × 2^3 = 8000ms
```

**为什么使用指数增长？**

1. **快速恢复**：首次重试延迟短，适合处理瞬时故障
2. **避免雪崩**：后续延迟指数增长，给服务器恢复时间
3. **资源友好**：长时间故障时不会频繁重试

**对比线性退避**：

| 策略         | 重试1 | 重试2 | 重试3 | 总耗时 | 适用场景           |
| ------------ | ----- | ----- | ----- | ------ | ------------------ |
| **固定延迟** | 1s    | 1s    | 1s    | 3s     | 瞬时故障（快）     |
| **线性退避** | 1s    | 2s    | 3s    | 6s     | 中等故障           |
| **指数退避** | 1s    | 2s    | 4s    | 7s     | 长时间故障（更好） |

**为什么加入抖动（Jitter）？**

**问题**（无抖动）：

```
1000个客户端同时失败：
T=0s:  1000个请求失败
T=1s:  1000个请求同时重试 → 服务器压力峰值 → 再次失败
T=3s:  1000个请求再次同时重试 → 雪崩
```

**解决**（有抖动）：

```
1000个客户端，延迟范围 [1000ms, 1250ms]：
T=1.0-1.25s: 请求分散重试 → 负载平滑
```

**实现方式**：

```cpp
// 方案1：Uniform Jitter（均匀分布）
int jitter = std::rand() % (base_delay / 4 + 1);  // 0-25%

// 方案2：Full Jitter（AWS 推荐）
int jitter = std::rand() % (base_delay + 1);
int final_delay = jitter;  // 完全随机在 [0, base_delay]

// 方案3：Decorrelated Jitter
int final_delay = std::rand() % (3 * base_delay);
```

**推荐阅读**：

- [AWS: Exponential Backoff And Jitter](https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/)

---

### Q2: libcurl vs 其他 HTTP 库，如何选择？

**答**：

**常见C++ HTTP 库对比**：

| 库              | 优势                       | 劣势                  | 适用场景 |
| --------------- | -------------------------- | --------------------- | -------- |
| **libcurl**     | 成熟稳定、跨平台、广泛使用 | C API 不够现代        | 生产环境 |
| **cpp-httplib** | Header-only、简单易用      | 功能较少              | 小项目   |
| **Boost.Beast** | 高性能、异步               | 依赖Boost、学习曲线陡 | 高并发   |
| **cpr**         | C++ 封装 libcurl、易用     | 额外依赖              | 快速开发 |
| **POCO**        | 功能丰富                   | 依赖重                | 企业级   |

**为什么选择 libcurl？**

✅ **优势**：

1. **稳定性**：20+ 年历史，久经考验
2. **跨平台**：Windows/Linux/Mac/嵌入式
3. **协议支持**：HTTP/HTTPS/FTP/SMTP 等
4. **SSL/TLS**：完整的安全传输支持
5. **社区活跃**：问题容易找到解决方案

⚠️ **劣势**：

1. **C API**：需要手动管理资源
2. **回调函数**：不如现代 C++ 优雅
3. **同步阻塞**：默认是阻塞式 IO

**使用建议**：

```cpp
// 场景1：简单 HTTP 请求 → cpp-httplib
#include "httplib.h"
httplib::Client cli("http://example.com");
auto res = cli.Get("/api");

// 场景2：生产环境、需要稳定性 → libcurl
CURL* curl = curl_easy_init();
// ...

// 场景3：高并发、异步 IO → Boost.Beast
boost::beast::http::async_write(...);

// 场景4：快速开发、易用性优先 → cpr
auto r = cpr::Get(cpr::Url{"http://example.com/api"});
```

**当前项目选择 libcurl 的理由**：

- ✅ RAG 系统对性能要求不高（QPS < 100）
- ✅ 需要可靠的 HTTPS 支持
- ✅ 跨平台部署（服务器/边缘设备）
- ✅ 团队熟悉 libcurl

---

### Q3: 如何实现 API 调用的速率限制（Rate Limiting）？

**答**：

**问题场景**：

```
DashScope API 限制：
- QPM (Query Per Minute): 60次/分钟
- QPS (Query Per Second): 10次/秒

如果超过限制：
- HTTP 429 Too Many Requests
- 需要等待后重试
```

**解决方案1：令牌桶算法**

```cpp
#include <chrono>
#include <mutex>
#include <thread>

class RateLimiter {
private:
    int capacity_;           // 桶容量（最大令牌数）
    int tokens_;            // 当前令牌数
    int refill_rate_;       // 每秒补充的令牌数
    std::chrono::steady_clock::time_point last_refill_;
    std::mutex mutex_;

public:
    RateLimiter(int qps)
        : capacity_(qps), tokens_(qps), refill_rate_(qps),
          last_refill_(std::chrono::steady_clock::now()) {}

    void acquire() {
        std::unique_lock<std::mutex> lock(mutex_);

        // 补充令牌
        auto now = std::chrono::steady_clock::now();
        auto elapsed = std::chrono::duration_cast<std::chrono::seconds>(now - last_refill_).count();

        tokens_ = std::min(capacity_, tokens_ + static_cast<int>(elapsed * refill_rate_));
        last_refill_ = now;

        // 等待直到有令牌
        while (tokens_ == 0) {
            lock.unlock();
            std::this_thread::sleep_for(std::chrono::milliseconds(100));
            lock.lock();

            // 重新补充
            now = std::chrono::steady_clock::now();
            elapsed = std::chrono::duration_cast<std::chrono::seconds>(now - last_refill_).count();
            tokens_ = std::min(capacity_, tokens_ + static_cast<int>(elapsed * refill_rate_));
            last_refill_ = now;
        }

        // 消耗一个令牌
        tokens_--;
    }
};

// 使用
class RateLimitedEmbeddingService {
private:
    EmbeddingService service_;
    RateLimiter rate_limiter_;  // 10 QPS

public:
    RateLimitedEmbeddingService(const EmbeddingConfig& config)
        : service_(config), rate_limiter_(10) {}

    std::vector<float> embed(const std::string& text) {
        rate_limiter_.acquire();  // 等待令牌
        return service_.embed(text);
    }
};
```

**解决方案2：固定窗口计数器**

```cpp
class SimpleRateLimiter {
private:
    int limit_;  // 限制（如60次/分钟）
    int count_;  // 当前窗口计数
    std::chrono::steady_clock::time_point window_start_;
    std::chrono::seconds window_duration_;
    std::mutex mutex_;

public:
    SimpleRateLimiter(int limit_per_minute)
        : limit_(limit_per_minute), count_(0),
          window_start_(std::chrono::steady_clock::now()),
          window_duration_(60) {}

    bool tryAcquire() {
        std::lock_guard<std::mutex> lock(mutex_);

        auto now = std::chrono::steady_clock::now();
        auto elapsed = std::chrono::duration_cast<std::chrono::seconds>(now - window_start_);

        // 新窗口
        if (elapsed >= window_duration_) {
            count_ = 0;
            window_start_ = now;
        }

        // 检查是否超限
        if (count_ < limit_) {
            count_++;
            return true;
        }

        return false;  // 超限
    }
};
```

**对比**：

| 算法         | 优势                   | 劣势           |
| ------------ | ---------------------- | -------------- |
| **令牌桶**   | 允许突发流量、平滑限流 | 实现稍复杂     |
| **固定窗口** | 实现简单               | 临界点突发问题 |
| **滑动窗口** | 更精确                 | 内存开销大     |

---

### Q4: 如何处理 API Key 泄露？

**答**：

**风险**：

- 💰 费用滥用（API 调用产生费用）
- 🔒 配额耗尽（影响正常业务）
- 🕵️ 数据泄露（某些 API 可能访问敏感数据）

**防护措施**：

**1. 存储安全**

```cpp
// ❌ 错误：硬编码
const std::string API_KEY = "sk-xxxxxxxxxxxxx";  // Git 泄露！

// ✅ 正确：环境变量
const char* api_key = std::getenv("DASHSCOPE_API_KEY");

// ✅ 更好：密钥管理服务
std::string api_key = loadFromVault("dashscope/api_key");
```

**2. 传输安全**

```cpp
// ✅ 使用 HTTPS（不是 HTTP）
config.api_url = "https://dashscope.aliyuncs.com/...";  // ✓

// ❌ 不要在日志中打印
LOG_INFO("API Key: " + config.api_key);  // 危险！

// ✅ 打印时脱敏
std::string masked = config.api_key.substr(0, 7) + "****";
LOG_INFO("Using API Key: " + masked);  // sk-xxxx****
```

**3. 访问控制**

```cpp
// 最小权限原则
class SecureEmbeddingService {
private:
    EmbeddingService service_;
    std::string allowed_users_;  // 白名单

public:
    std::vector<float> embed(const std::string& text, const std::string& user_id) {
        // 验证用户
        if (!isAllowed(user_id)) {
            throw std::runtime_error("Unauthorized");
        }

        return service_.embed(text);
    }
};
```

**4. 监控和告警**

```cpp
// 监控异常流量
class MonitoredEmbeddingService {
private:
    int request_count_ = 0;
    const int ALERT_THRESHOLD = 1000;  // 每小时1000次

public:
    std::vector<float> embed(const std::string& text) {
        request_count_++;

        if (request_count_ > ALERT_THRESHOLD) {
            LOG_ALERT("Unusual high request rate detected!");
            sendAlert("Possible API key abuse");
        }

        return service_.embed(text);
    }
};
```

**5. 定期轮换**

```bash
# 定期更换 API Key（如每30天）
# 配合密钥管理服务使用
./rotate_api_key.sh
```

---

### Q5: 如何估算 Embedding API 的费用？

**答**：

**DashScope 文本向量化费用**（2024年数据，仅供参考）：

- **价格**: ¥0.0007 / 1K tokens
- **免费额度**: 试用期 100万 tokens

**费用计算**：

```
费用 = (总 token 数 / 1000) × 0.0007 元

示例：
- 1条文本 ≈ 50 tokens
- 1000条工具描述 ≈ 50K tokens
- 费用 = (50,000 / 1000) × 0.0007 = ¥0.035
```

**Token 估算**：

```cpp
// 粗略估算（中文：1字≈2tokens，英文：1词≈1.3tokens）
int estimateTokens(const std::string& text) {
    int chinese_chars = 0;
    int english_words = 0;

    // 统计中文字符和英文单词
    // ...

    return chinese_chars * 2 + english_words * 1.3;
}

// 费用估算
double estimateCost(const std::vector<std::string>& texts) {
    int total_tokens = 0;
    for (const auto& text : texts) {
        total_tokens += estimateTokens(text);
    }

    return (total_tokens / 1000.0) * 0.0007;  // 人民币
}
```

**费用优化建议**：

1. ✅ **缓存**：避免重复向量化相同文本
2. ✅ **批量**：减少API调用次数（虽然费用相同）
3. ✅ **简化描述**：工具描述尽量简洁
4. ⚠️ **监控**：设置费用告警

**月度费用预估**（RAG 系统）：

```
场景：100个工具，每天100次用户查询

初始化：
- 100条工具描述 × 50 tokens = 5K tokens
- 费用：¥0.0035

日常运行：
- 100次查询/天 × 10 tokens/查询 = 1K tokens/天
- 月费用：1K × 30 × 0.0007 / 1000 = ¥0.021

总计：¥0.0245/月（非常低）
```

---

## 📝 总结

**EmbeddingService 核心要点**：

1. **功能**：
   - 调用阿里云 DashScope API 生成文本向量
   - 支持单文本和批量向量化
   - 内置指数退避重试机制

2. **关键组件**：
   - `EmbeddingConfig`：配置管理
   - `embedBatch()`：核心API调用
   - `callApiWithRetry()`：重试逻辑
   - `sendPostRequest()`：HTTP通信

3. **最佳实践**：
   - ✅ 环境变量管理 API Key
   - ✅ 批量处理提高效率
   - ✅ 缓存减少API调用
   - ✅ 监控重试统计

4. **性能优化**：
   - 批量大小：25-50个/批
   - 并行处理：多worker
   - 连接复用：Keep-Alive

5. **错误处理**：
   - 指数退避重试（3次默认）
   - 详细的错误日志
   - 优雅降级策略

**下一步**：学习 `EmbeddingCache`（LRU缓存实现）！
