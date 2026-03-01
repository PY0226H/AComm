# EmbeddingCache LRU缓存详解 (Part 3)

## 技术八股文

**接续**:

- [Part 1 - 核心功能](./12_EmbeddingCache_Part1_Core_Functions.md)
- [Part 2 - TTL与性能](./12_EmbeddingCache_Part2_TTL_Performance_Examples.md)

---

## 📚 技术八股文

### Q1: LRU vs LFU vs FIFO，如何选择缓存淘汰策略？

**答**：

**常见缓存淘汰策略对比**：

| 策略     | 全称                       | 淘汰规则     | 优势         | 劣势           | 适用场景     |
| -------- | -------------------------- | ------------ | ------------ | -------------- | ------------ |
| **LRU**  | Least Recently Used        | 最久未使用   | 简单高效     | 短期突发失效   | 通用场景     |
| **LFU**  | Least Frequently Used      | 使用次数最少 | 热点数据保留 | 早期数据难淘汰 | 长期热点明显 |
| **FIFO** | First In First Out         | 最早进入     | 实现简单     | 不考虑使用情况 | 简单场景     |
| **ARC**  | Adaptive Replacement Cache | 自适应       | 动态调整     | 复杂度高       | Redis等      |
| **2Q**   | Two Queues                 | 双队列       | 防止扫描     | 实现复杂       | 数据库缓存   |

---

**1. LRU（本项目使用）**

**原理**：

> 认为最近使用的数据将来更可能被使用。

**实现**（链表 + 哈希表）：

```cpp
std::list<pair<key, value>>  // 维护顺序
std::unordered_map<key, list::iterator>  // 快速查找
```

**优势**：

- ✅ O(1) 读写
- ✅ 实现简单
- ✅ 适合大多数场景

**劣势**：

- ❌ 突发扫描（Sequential Scan）问题

**突发扫描示例**：

```
缓存: [A, B, C]  max_size=3

大量访问 D, E, F, G, H（一次性）:
[D] → [E] → [F] → ...
A, B, C 被连续驱逐

问题：A, B, C 可能是热点，但被一次性扫描驱逐
```

---

**2. LFU (Least Frequently Used)**

**原理**：

> 淘汰使用次数最少的数据。

**实现**：

```cpp
struct CacheEntry {
    vector<float> embedding;
    int frequency;  // 访问次数
};

// 使用 min-heap 维护频率
```

**优势**：

- ✅ 保留长期热点数据
- ✅ 不受短期扫描影响

**劣势**：

- ❌ 早期数据难淘汰（频率已经很高）
- ❌ 实现复杂度高

**示例**：

```
A: 访问100次（早期）
B: 访问50次（早期）
C: 访问10次（近期，热点）

LFU 会保留 A, B，驱逐 C（不合理）
LRU 会保留 C，驱逐 A（更合理）
```

---

**3. FIFO (First In First Out)**

**原理**：

> 最早进入的数据最先淘汰。

**实现**：

```cpp
std::queue<pair<key, value>>
```

**优势**：

- ✅ 实现极简
- ✅ 公平性

**劣势**：

- ❌ 完全不考虑访问频率
- ❌ 性能通常较差

**对比**：

```
缓存: [A(首次), B, C(频繁访问)]

FIFO: 淘汰 A（仅因为最早）
LRU:  淘汰 A（最久未访问，合理）
```

---

**选择建议**：

| 应用场景          | 推荐策略  | 理由                      |
| ----------------- | --------- | ------------------------- |
| **Web缓存**       | LRU       | 用户行为相对稳定          |
| **数据库查询**    | LRU + 2Q  | 防止全表扫描              |
| **CDN**           | LFU       | 长期热点内容              |
| **会话缓存**      | LRU + TTL | 时效性强                  |
| **Embedding缓存** | **LRU✅** | 查询模式多样，LRU通用性好 |

**为什么 Embedding 缓存选择 LRU？**

1. 用户查询模式相对随机
2. 不存在明显的"扫描"行为
3. 实现简单，性能好
4. 配合 TTL 可以处理过期问题

---

### Q2: 如何实现线程安全的 LRU 缓存？

**答**：

**方案1：粗粒度锁（当前实现）**

```cpp
class LRUCache {
private:
    mutable std::mutex mutex_;

public:
    std::optional<Value> get(const Key& key) {
        std::lock_guard<std::mutex> lock(mutex_);  // 锁住整个方法
        // ... 查找、移动到头部
    }

    void put(const Key& key, const Value& val) {
        std::lock_guard<std::mutex> lock(mutex_);  // 锁住整个方法
        // ... 插入、驱逐
    }
};
```

**优势**：

- ✅ 实现简单
- ✅ 正确性有保证
- ✅ 代码易维护

**劣势**：

- ❌ 所有操作串行化
- ❌ 高并发下性能瓶颈

---

**方案2：分段锁（Segment Lock）**

```cpp
class ShardedLRUCache {
private:
    static const int NUM_SHARDS = 16;

    struct Shard {
        std::mutex mutex;
        std::list<...> list;
        std::unordered_map<...> map;
    };

    Shard shards_[NUM_SHARDS];

    Shard& getShard(const std::string& key) {
        size_t hash = std::hash<std::string>{}(key);
        return shards_[hash % NUM_SHARDS];
    }

public:
    std::optional<Value> get(const Key& key) {
        Shard& shard = getShard(key);
        std::lock_guard<std::mutex> lock(shard.mutex);  // 只锁对应分片
        // ...
    }
};
```

**优势**：

- ✅ 并发度提升（理论上 16倍）
- ✅ 减少锁竞争

**劣势**：

- ⚠️ 实现复杂
- ⚠️ 全局操作（如 size()）需要锁所有分片

---

**方案3：读写锁（Reader-Writer Lock）**

```cpp
class RWLRUCache {
private:
    mutable std::shared_mutex rw_mutex_;

public:
    std::optional<Value> get(const Key& key) {
        // 问题：get() 需要修改链表（moveToFront）
        // 无法使用 shared_lock
        std::unique_lock<std::shared_mutex> lock(rw_mutex_);
        // ...
    }

    void put(...) {
        std::unique_lock<std::shared_mutex> lock(rw_mutex_);
        // ...
    }
```

**问题**：

- ❌ LRU 的 get() 会修改数据结构
- ❌ 无法真正使用"读锁"

**改进**：LRU-K（延迟更新）

```cpp
// 只在第 K 次访问时才移动到头部
// 允许短期内使用 shared_lock
```

---

**方案4：无锁数据结构（Lock-Free）**

```cpp
// 使用 CAS (Compare-And-Swap) 操作
// 极其复杂，不推荐手写
```

**优势**：

- ✅ 极致性能

**劣势**：

- ❌ 实现极其复杂
- ❌ 易出错

---

**性能对比**（1000次并发操作）：

| 方案       | QPS   | 实现复杂度 |
| ---------- | ----- | ---------- |
| 粗粒度锁   | ~10K  | 低         |
| 分段锁(16) | ~100K | 中         |
| 无锁       | ~500K | 极高       |

**推荐**：

- 小规模（QPS < 10K）：粗粒度锁 ✅
- 中规模（QPS 10K-100K）：分段锁
- 大规模（QPS > 100K）：考虑 Redis 等专业缓存

**当前项目**：

- Embedding API QPS < 100（受API限制）
- 粗粒度锁完全够用 ✅

---

### Q3: 缓存穿透、缓存击穿、缓存雪崩，如何应对？

**答**：

**1. 缓存穿透（Cache Penetration）**

**问题**：

> 查询不存在的数据，缓存和数据库都没有，导致每次都打到数据库。

**示例**：

```cpp
// 恶意查询大量不存在的键
for (int i = 0; i < 10000; ++i) {
    auto vec = cache.get("nonexistent_" + std::to_string(i));
    // 未命中，调用 API
    if (!vec) {
        vec = api.embed("nonexistent_" + std::to_string(i));
        // 假设 API 也标记为"不存在"
    }
}
// 10000次 API 调用！
```

**解决方案**：

**方案1：布隆过滤器（Bloom Filter）**

```cpp
class BloomFilterCache {
private:
    BloomFilter bloom_filter_;  // 记录所有可能存在的键
    EmbeddingCache cache_;

public:
    std::optional<vector<float>> get(const std::string& key) {
        // 1. 先查布隆过滤器
        if (!bloom_filter_.mightContain(key)) {
            return std::nullopt;  // 一定不存在，直接返回
        }

        // 2. 可能存在，查缓存
        auto vec = cache_.get(key);
        if (vec) {
            return vec;
        }

        // 3. 调用 API
        // ...
    }
};
```

**方案2：缓存空值**

```cpp
// 对于不存在的键，缓存一个特殊值（如空向量）
cache.put("nonexistent_key", {});  // 空向量表示"不存在"

// 后续查询直接返回，不调用 API
```

---

**2. 缓存击穿（Cache Breakdown）**

**问题**：

> 热点数据过期，大量并发请求同时打到数据库。

**示例**：

```cpp
// T0: 热点键 "popular_query" 过期
// T1: 1000个并发请求同时查询

// 线程1
auto vec1 = cache.get("popular_query");  // 未命中
// 调用 API

// 线程2（同时）
auto vec2 = cache.get("popular_query");  // 也未命中
// 也调用 API

// 线程3-1000...
// 结果：1000次 API 调用！
```

**解决方案**：

**方案1：互斥锁（Mutex Lock）**

```cpp
class BreakdownProtectedCache {
private:
    std::unordered_map<std::string, std::mutex> loading_locks_;
    std::mutex lock_map_mutex_;

public:
    std::vector<float> get(const std::string& key) {
        // 1. 查缓存
        auto vec = cache_.get(key);
        if (vec) {
            return *vec;
        }

        // 2. 缓存未命中，获取该键的锁
        std::unique_lock<std::mutex> lock(getLoadingLock(key));

        // 3. 再次检查缓存（可能已被其他线程加载）
        vec = cache_.get(key);
        if (vec) {
            return *vec;
        }

        // 4. 真正加载
        auto new_vec = api_.embed(key);
        cache_.put(key, new_vec);

        return new_vec;
    }

private:
    std::mutex& getLoadingLock(const std::string& key) {
        std::lock_guard<std::mutex> lock(lock_map_mutex_);
        return loading_locks_[key];  // 每个键一个锁
    }
};
```

**方案2：永不过期**

```cpp
// 热点数据设置 TTL = 0（永不过期）
cache_config.ttl_seconds = 0;

// 通过后台任务定期刷新
void refreshHotData() {
    auto hot_keys = getHotKeys();  // 获取热点键列表
    for (const auto& key : hot_keys) {
        auto new_vec = api_.embed(key);
        cache_.put(key, new_vec);  // 更新缓存
    }
}
```

---

**3. 缓存雪崩（Cache Avalanche）**

**问题**：

> 大量缓存同时过期，导致数据库瞬间压力巨大。

**示例**：

```cpp
// T0: 批量初始化1000个查询（TTL=3600秒）
for (int i = 0; i < 1000; ++i) {
    cache.put("query_" + std::to_string(i), vec);
}

// T1 (3600秒后): 1000个缓存同时过期
// 下一波查询：1000次 API 调用！
```

**解决方案**：

**方案1：随机化 TTL**

```cpp
void put(const std::string& key, const std::vector<float>& vec) {
    // 基础 TTL + 随机抖动
    int base_ttl = 3600;
    int jitter = rand() % 600;  // 0-10分钟随机

    // 动态修改 TTL（需要扩展 CacheEntry）
    putWithTTL(key, vec, base_ttl + jitter);
}
```

**方案2：分批过期**

```cpp
// 将数据分为多个批次，设置不同的 TTL
void batchPut(const vector<string>& keys, const vector<vector<float>>& vecs) {
    int batch_size = 100;
    int ttl_base = 3600;

    for (size_t i = 0; i < keys.size(); ++i) {
        int batch = i / batch_size;
        int ttl = ttl_base + batch * 300;  // 每批相差5分钟

        putWithTTL(keys[i], vecs[i], ttl);
    }
}
```

**方案3：多级缓存**

```cpp
// L1 过期后，L2 仍然有效
// 避免所有级别同时失效
```

---

### Q4: std::list::splice() 的原理和复杂度？

**答**：

**splice 是什么？**

> `std::list::splice()` 是 C++ STL 提供的一个方法，用于在同一个或不同的 list 之间移动节点。

**函数签名**：

```cpp
void splice(
    iterator position,        // 目标位置
    list& other,             // 源 list
    iterator it);            // 要移动的节点
```

**作用**：

> 将 `other` 中的 `it` 节点移动到当前 list 的 `position` 之前。

---

**实现原理**（双向链表）：

```
移动前：
list1: [A] ← → [B] ← → [C]
list2: [X] ← → [Y] ← → [Z]
               ↑ it

操作: list1.splice(list1.begin(), list2, it)

步骤:
1. 断开 Y 的前后连接:
   X.next = Z
   Z.prev = X

2. 插入 Y 到 A 之前:
   Y.next = A
   Y.prev = nullptr（假设 begin 位置）
   A.prev = Y

移动后:
list1: [Y] ← → [A] ← → [B] ← → [C]
list2: [X] ← → [Z]
```

**关键点**：

- ✅ **只修改指针**，不涉及内存分配/释放
- ✅ **不拷贝数据**，直接移动节点
- ✅ **O(1) 复杂度**

---

**为什么 splice 是 O(1)？**

```cpp
// 伪代码实现
void splice(iterator pos, list& other, iterator it) {
    // 1. 断开 it 节点
    it->prev->next = it->next;  // O(1)
    it->next->prev = it->prev;  // O(1)

    // 2. 插入到 pos 之前
    it->next = pos;             // O(1)
    it->prev = pos->prev;       // O(1)
    pos->prev->next = it;       // O(1)
    pos->prev = it;             // O(1)

    // 总计：O(1)
}
```

**对比手动移动**：

```cpp
// ❌ 错误：需要拷贝数据
void moveToFront_BAD(iterator it) {
    auto value = *it;           // 拷贝 pair<string, CacheEntry>
    cache_list_.erase(it);      // O(1)
    cache_list_.push_front(value);  // O(1) + 内存分配
    // 问题：拷贝 CacheEntry（含 1536维向量，~6KB）
}

// ✅ 正确：splice 不拷贝
void moveToFront_GOOD(iterator it) {
    cache_list_.splice(cache_list_.begin(), cache_list_, it);
    // 只修改指针，无拷贝
}
```

---

**性能对比**：

| 操作                 | 时间         | 内存     |
| -------------------- | ------------ | -------- |
| `splice`             | O(1), ~10ns  | 0 拷贝   |
| `erase + push_front` | O(1), ~100ns | 拷贝 6KB |

**结论**：

- splice 是 LRU 缓存的**关键优化**
- 使其真正达到 O(1) 性能

---

### Q5: 如何持久化 LRU 缓存？

**答**：

**需求场景**：

> 应用重启后，缓存数据不丢失。

---

**方案1：定期快照（Snapshot）**

```cpp
class PersistentCache {
private:
    EmbeddingCache cache_;
    std::string snapshot_path_ = "./cache_snapshot.json";

public:
    void saveSnapshot() {
        auto all_items = cache_.getAllItems();  // 需要扩展接口

        json snapshot = json::array();
        for (const auto& [key, entry] : all_items) {
            snapshot.push_back({
                {"key", key},
                {"embedding", entry.embedding},
                {"created_at", entry.created_at.time_since_epoch().count()}
            });
        }

        std::ofstream file(snapshot_path_);
        file << snapshot.dump(2);
        file.close();
    }

    void loadSnapshot() {
        std::ifstream file(snapshot_path_);
        if (!file.is_open()) {
            return;  // 没有快照
        }

        json snapshot = json::parse(file);
        for (const auto& item : snapshot) {
            std::string key = item["key"];
            std::vector<float> embedding = item["embedding"];

            cache_.put(key, embedding);
        }

        LOG_INFO("Loaded " + std::to_string(snapshot.size()) + " items from snapshot");
    }

    // 定期保存
    void startPeriodicSnapshot() {
        std::thread([this]() {
            while (true) {
                std::this_thread::sleep_for(std::chrono::minutes(10));
                saveSnapshot();
            }
        }).detach();
    }
};
```

---

**方案2：WAL (Write-Ahead Log)**

```cpp
class WALCache {
private:
    std::ofstream wal_file_;

public:
    void put(const std::string& key, const std::vector<float>& vec) {
        // 1. 先写日志
        writeWAL("PUT", key, vec);

        // 2. 再写缓存
        cache_.put(key, vec);
    }

    void remove(const std::string& key) {
        writeWAL("REMOVE", key, {});
        cache_.remove(key);
    }

private:
    void writeWAL(const std::string& op, const std::string& key, const std::vector<float>& vec) {
        json log_entry = {
            {"op", op},
            {"key", key},
            {"embedding", vec},
            {"timestamp", time(nullptr)}
        };

        wal_file_ << log_entry.dump() << "\n";
        wal_file_.flush();  // 立即刷盘
    }

    void replayWAL() {
        std::ifstream file("cache.wal");
        std::string line;

        while (std::getline(file, line)) {
            json log = json::parse(line);

            if (log["op"] == "PUT") {
                cache_.put(log["key"], log["embedding"]);
            } else if (log["op"] == "REMOVE") {
                cache_.remove(log["key"]);
            }
        }
    }
};
```

---

**方案3：使用 Redis 作为持久化后端**

```cpp
class RedisBackedCache {
private:
    EmbeddingCache local_cache_;  // L1
    RedisClient redis_;           // L2 (持久化)

public:
    std::optional<std::vector<float>> get(const std::string& key) {
        // 1. 查本地缓存
        auto vec = local_cache_.get(key);
        if (vec) {
            return vec;
        }

        // 2. 查 Redis
        auto redis_vec = redis_.get(key);
        if (redis_vec) {
            local_cache_.put(key, *redis_vec);  // 提升到 L1
            return redis_vec;
        }

        return std::nullopt;
    }

    void put(const std::string& key, const std::vector<float>& vec) {
        // 同时写入本地和 Redis
        local_cache_.put(key, vec);
        redis_.put(key, vec);
    }
};
```

---

**方案对比**：

| 方案      | 优势     | 劣势         | 适用场景       |
| --------- | -------- | ------------ | -------------- |
| **快照**  | 实现简单 | 丢失最近数据 | 可容忍少量丢失 |
| **WAL**   | 不丢数据 | 性能开销大   | 金融等关键系统 |
| **Redis** | 成熟稳定 | 依赖外部服务 | 分布式系统     |

**推荐**（Embedding缓存）：

- ✅ **快照方式**
- 理由：Embedding 数据可重新生成，不是关键数据

---

## 📝 总结

**EmbeddingCache 核心要点**：

1. **数据结构**：
   - `std::list`：双向链表维护 LRU 顺序
   - `std::unordered_map`：哈希表实现 O(1) 查找
   - 两者配合：`map[key] → list::iterator`

2. **LRU 算法**：
   - **get()**: 移到头部（最近使用）
   - **put()**: 插入头部，满时驱逐尾部
   - **splice()**: O(1) 节点移动

3. **TTL 机制**：
   - 懒惰检查（Lazy Expiration）
   - 访问时检查，过期即删除
   - 可配置过期时间

4. **线程安全**：
   - 粗粒度锁（`std::mutex`）
   - 所有公共方法加锁
   - 简单但足够用

5. **性能**：
   - 所有操作 O(1)
   - ~4μs/次 get
   - ~5μs/次 put
   - 100倍加速（vs API）

6. **最佳实践**：
   - max_size = 预期查询数 × 2-3
   - TTL = 1-6小时
   - 监控命中率
   - 键规范化

**与其他组件协作**：

- EmbeddingService: 提供向量数据源
- VectorIndex: 缓存减少重复向量化
- ToolRetriever: 加速工具检索

**下一步**：学习 `ToolRetriever`（工具检索器，集成前述所有组件）！
