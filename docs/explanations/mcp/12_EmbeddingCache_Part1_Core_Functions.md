# EmbeddingCache LRU缓存详解

**文件路径**:

- 头文件：`mcp/include/agent_rpc/mcp/rag/embedding_cache.h` (157行)
- 实现：`mcp/src/rag/embedding_cache.cpp` (172行)

**模块类型**: RAG核心组件 - LRU缓存实现  
**讲解日期**: 2026-02-02

---

## 📋 目录

1. [模块概述](#1️⃣-模块概述)
2. [数据结构](#2️⃣-数据结构)
3. [LRU 算法原理](#3️⃣-lru-算法原理)
4. [核心功能详解](#4️⃣-核心功能详解)
5. [线程安全](#5️⃣-线程安全)
6. [TTL 过期机制](#6️⃣-ttl-过期机制)
7. [性能分析](#7️⃣-性能分析)
8. [使用示例](#8️⃣-使用示例)
9. [最佳实践](#9️⃣-最佳实践)
10. [技术八股文](#📚-技术八股文)

---

## 1️⃣ 模块概述

### 1.1 模块定位

`EmbeddingCache` 是一个**LRU (Least Recently Used) 缓存**，用于缓存文本的向量化结果，避免重复调用 API。

**在 RAG 系统中的位置**：

```mermaid
graph TD
    User[用户查询] --> CachedService[CachedEmbeddingService]

    CachedService --> Check{检查缓存}
    Check -->|命中| Cache[EmbeddingCache]
    Check -->|未命中| API[EmbeddingService API]

    API -->|向量| CachedService
    API -->|存入| Cache
    Cache -->|向量| CachedService

    CachedService --> Result[返回向量]

    style Cache fill:#f96,stroke:#333,stroke-width:4px
```

### 1.2 核心职责

| 功能类别    | 职责               | 对应方法             |
| ----------- | ------------------ | -------------------- |
| **读取**    | 从缓存获取向量     | `get()`              |
| **写入**    | 存入缓存           | `put()`              |
| **检查**    | 检查键是否存在     | `contains()`         |
| **删除**    | 移除指定键         | `remove()`           |
| **清空**    | 清空所有缓存       | `clear()`            |
| **统计**    | 获取命中率等信息   | `getStats()`         |
| **LRU管理** | 驱逐最久未使用条目 | `evictLRU()` (私有)  |
| **TTL管理** | 检查过期           | `isExpired()` (私有) |

### 1.3 设计特点

**优势**：

- ✅ **LRU 策略**: 淘汰最久未使用的数据
- ✅ **TTL 支持**: 缓存自动过期
- ✅ **线程安全**: 所有公共方法加锁
- ✅ **O(1) 操作**: 读写都是常数时间复杂度
- ✅ **统计信息**: 命中率、驱逐次数等

**关键数据结构**：

- `std::list`: 双向链表，维护 LRU 顺序
- `std::unordered_map`: 哈希表，快速查找

---

## 2️⃣ 数据结构

### 2.1 CacheConfig - 缓存配置

#### 结构定义

```cpp
struct CacheConfig {
    size_t max_size = 1000;           // 最大缓存条目数
    int ttl_seconds = 3600;           // 缓存过期时间（秒）
    bool enabled = true;              // 是否启用缓存
};
```

#### 字段详解

| 字段          | 类型   | 默认值       | 作用         | 建议值     |
| ------------- | ------ | ------------ | ------------ | ---------- |
| `max_size`    | size_t | 1000         | 最大缓存项数 | 100-10000  |
| `ttl_seconds` | int    | 3600 (1小时) | 缓存时长     | 3600-86400 |
| `enabled`     | bool   | true         | 缓存开关     | true       |

**配置示例**：

```cpp
// 场景1：小型应用
CacheConfig config;
config.max_size = 100;        // 100个查询
config.ttl_seconds = 1800;    // 30分钟

// 场景2：中型应用
config.max_size = 1000;       // 1000个查询（默认）
config.ttl_seconds = 3600;    // 1小时（默认）

// 场景3：大型应用
config.max_size = 10000;      // 10000个查询
config.ttl_seconds = 86400;   // 24小时

// 场景4：禁用缓存（测试）
config.enabled = false;
```

---

### 2.2 CacheStats - 缓存统计

#### 结构定义

```cpp
struct CacheStats {
    size_t hits = 0;                  // 缓存命中次数
    size_t misses = 0;                // 缓存未命中次数
    size_t evictions = 0;             // 驱逐次数
    size_t size = 0;                  // 当前缓存大小

    float hitRate() const {
        size_t total = hits + misses;
        return total > 0 ? static_cast<float>(hits) / total : 0.0f;
    }
};
```

#### 字段详解

| 字段        | 类型   | 含义                 | 示例 |
| ----------- | ------ | -------------------- | ---- |
| `hits`      | size_t | 缓存命中次数         | 800  |
| `misses`    | size_t | 缓存未命中次数       | 200  |
| `evictions` | size_t | 因容量满被驱逐的次数 | 50   |
| `size`      | size_t | 当前缓存中的条目数   | 1000 |

**hitRate()** - 命中率计算：

```cpp
命中率 = hits / (hits + misses)

示例：
- hits = 800, misses = 200
- 命中率 = 800 / (800 + 200) = 0.8 (80%)
```

---

### 2.3 CacheEntry - 缓存条目（私有）

#### 结构定义

```cpp
struct CacheEntry {
    std::vector<float> embedding;                         // 向量数据
    std::chrono::steady_clock::time_point created_at;     // 创建时间
};
```

**字段说明**：

- `embedding`: 缓存的向量（1536维浮点数组）
- `created_at`: 条目创建时间，用于 TTL 检查

---

### 2.4 核心数据结构组合

```cpp
class EmbeddingCache {
private:
    // 类型别名
    using CacheList = std::list<std::pair<std::string, CacheEntry>>;
    using CacheMap = std::unordered_map<std::string, CacheList::iterator>;

    CacheConfig config_;
    CacheList cache_list_;            // 双向链表：头部 = 最近使用
    CacheMap cache_map_;              // 哈希表：文本 → 链表迭代器
    mutable std::mutex mutex_;

    mutable CacheStats stats_;
    std::string last_evicted_key_;
};
```

**数据结构关系图**：

```
cache_map_ (哈希表)
┌───────────────────┐
│ "Hello" → iter1   │──┐
│ "World" → iter2   │──┼──┐
│ "Test"  → iter3   │──┼──┼──┐
└───────────────────┘  │  │  │
                       ↓  ↓  ↓
cache_list_ (双向链表，头→尾 = 新→旧)
┌──────┐   ┌──────┐   ┌──────┐
│"Test"│←→ │"World│←→ │"Hello"│
│[vec] │   │[vec] │   │[vec] │
└──────┘   └──────┘   └──────┘
  ↑ 最新              最旧 ↑
  (头)                (尾，下次被驱逐)
```

**为什么这样设计？**

| 需求         | 数据结构        | 复杂度          |
| ------------ | --------------- | --------------- |
| **快速查找** | `unordered_map` | O(1)            |
| **LRU 顺序** | `list`          | O(1) 移动到头部 |
| **快速驱逐** | `list`          | O(1) 删除尾部   |

---

## 3️⃣ LRU 算法原理

### 3.1 什么是 LRU？

**LRU (Least Recently Used)**：最近最少使用算法

**核心思想**：

> 如果一个数据最近被访问过，那么将来被访问的概率也更高。

**淘汰策略**：

> 当缓存满时，删除最久没有被使用的数据。

---

### 3.2 LRU 操作演示

**初始状态**（max_size = 3）：

```
缓存为空
链表: []
Map: {}
```

**操作1: put("A", vec_A)**

```
链表: [A]  ← 头部（最新）
Map: {"A" → iter_A}
```

**操作2: put("B", vec_B)**

```
链表: [B] ← [A]
Map: {"A" → iter_A, "B" → iter_B}
```

**操作3: put("C", vec_C)**

```
链表: [C] ← [B] ← [A]
Map: {"A" → iter_A, "B" → iter_B, "C" → iter_C}
缓存已满！
```

**操作4: get("A")**（访问A，移到头部）

```
链表: [A] ← [C] ← [B]
Map: 不变
```

**操作5: put("D", vec_D)**（缓存满，驱逐尾部B）

```
驱逐: B（最久未使用）
链表: [D] ← [A] ← [C]
Map: {"A" → iter_A, "C" → iter_C, "D" → iter_D}
```

---

### 3.3 LRU 操作流程图

```mermaid
flowchart TD
    Start[开始 get/put] --> Lock[加锁]

    Lock --> Find{在 Map 中<br/>查找键}

    Find -->|找到| CheckExpire{检查是否<br/>过期?}
    CheckExpire -->|过期| RemoveExpired[删除过期条目]
    RemoveExpired --> Miss[返回 Miss]

    CheckExpire -->|未过期| MoveToFront[移到链表头部]
    MoveToFront --> Hit[返回 Hit]

    Find -->|未找到| CheckPut{put 操作?}
    CheckPut -->|否| Miss

    CheckPut -->|是| CheckFull{缓存满?}
    CheckFull -->|是| EvictLRU[驱逐尾部<br/>最旧条目]

    CheckFull -->|否| AddToFront
    EvictLRU --> AddToFront[添加到头部]

    AddToFront --> UpdateMap[更新 Map]
    UpdateMap --> Success[完成]

    Hit --> Success
    Miss --> Success
    Success --> Unlock[解锁]
    Unlock --> End[结束]
```

---

## 4️⃣ 核心功能详解

### 4.1 构造函数

```cpp
EmbeddingCache::EmbeddingCache(const CacheConfig& config)
    : config_(config) {
    // 只需保存配置，不需要初始化其他成员
    // cache_list_ 和 cache_map_ 默认构造为空
}
```

**简单明了**：

- 拷贝配置
- 其他成员自动初始化为空

---

### 4.2 get - 获取缓存⭐核心函数

#### 函数签名

```cpp
std::optional<std::vector<float>> get(const std::string& text);
```

#### 功能说明

**作用**：从缓存中获取文本对应的向量。

**参数**：

- `text`：文本键（查询的文本）

**返回值**：

- `std::optional<std::vector<float>>`：
  - 有值：缓存命中，返回向量
  - `std::nullopt`：缓存未命中（不存在或已过期）

**副作用**：

- ✅ 命中时，将条目移到链表头部（更新 LRU 顺序）
- ✅ 过期时，自动删除该条目
- ✅ 更新统计信息（hits / misses）

#### 实现代码（详细注释版）

```cpp
std::optional<std::vector<float>> EmbeddingCache::get(const std::string& text) {

    // ========================================================================
    // 阶段1: 检查缓存是否启用
    // ========================================================================

    // 1️⃣ 如果缓存被禁用
    //    - 直接返回 nullopt
    //    - 不加锁（快速路径）
    if (!config_.enabled) {
        stats_.misses++;  // ⚠️ 这里没有加锁，可能存在竞态条件
        return std::nullopt;
    }

    // ========================================================================
    // 阶段2: 加锁并查找
    // ========================================================================

    // 2️⃣ 加锁
    std::lock_guard<std::mutex> lock(mutex_);

    // 3️⃣ 在 Map 中查找
    auto it = cache_map_.find(text);
    if (it == cache_map_.end()) {
        // 3.1 不存在：缓存未命中
        stats_.misses++;
        return std::nullopt;
    }

    // ========================================================================
    // 阶段3: 检查过期
    // ========================================================================

    // 4️⃣ 检查条目是否过期
    //    - it->second: CacheList::iterator (指向链表节点)
    //    - it->second->second: CacheEntry
    if (isExpired(it->second->second)) {
        // 4.1 过期：删除条目

        // 4.1.1 从链表删除
        cache_list_.erase(it->second);

        // 4.1.2 从 Map 删除
        cache_map_.erase(it);

        // 4.1.3 记录未命中
        stats_.misses++;

        return std::nullopt;
    }

    // ========================================================================
    // 阶段4: 命中，更新 LRU
    // ========================================================================

    // 5️⃣ 移动到链表头部
    //    - 标记为"最近使用"
    moveToFront(it);

    // 6️⃣ 增加命中次数
    stats_.hits++;

    // 7️⃣ 返回向量
    //    - it->second: 链表迭代器
    //    - it->second->second: CacheEntry
    //    - it->second->second.embedding: vector<float>
    return it->second->second.embedding;
}
```

#### Map 和 List 的层次关系

```cpp
// cache_map_ 结构：
unordered_map<string, CacheList::iterator>
             ↑        ↑
             键       值（迭代器）

// 访问路径：
auto it = cache_map_.find("Hello");
// it: unordered_map<...>::iterator

it->first;   // string: "Hello"
it->second;  // CacheList::iterator (指向链表节点)

// 链表节点结构：
pair<string, CacheEntry>
     ↑       ↑
     键      值

it->second->first;   // string: "Hello" (再次)
it->second->second;  // CacheEntry

// 访问向量：
it->second->second.embedding;  // vector<float>
```

#### 使用示例

```cpp
EmbeddingCache cache(config);

// 先存入
cache.put("Hello", {0.1, 0.2, 0.3, ...});

// 获取
auto vec_opt = cache.get("Hello");
if (vec_opt) {
    std::cout << "Cache hit! Vector size: " << vec_opt->size() << std::endl;
    // 使用向量
    auto& vec = *vec_opt;
} else {
    std::cout << "Cache miss!" << std::endl;
    // 需要调用 API
}
```

---

### 4.3 put - 存入缓存⭐核心函数

#### 函数签名

```cpp
void put(const std::string& text, const std::vector<float>& embedding);
```

#### 功能说明

**作用**：将文本和对应的向量存入缓存。

**参数**：

- `text`：文本键
- `embedding`：向量值

**返回值**：无

**行为**：

- **键已存在**：更新向量，刷新创建时间，移到头部
- **键不存在**：插入新条目到头部
- **缓存已满**：先驱逐尾部（最旧），再插入

#### 实现代码（详细注释版）

```cpp
void EmbeddingCache::put(const std::string& text, const std::vector<float>& embedding) {

    // ========================================================================
    // 阶段1: 检查是否启用
    // ========================================================================

    // 1️⃣ 缓存禁用：直接返回
    if (!config_.enabled) {
        return;
    }

    // ========================================================================
    // 阶段2: 加锁并查找
    // ========================================================================

    // 2️⃣ 加锁
    std::lock_guard<std::mutex> lock(mutex_);

    // 3️⃣ 查找键是否已存在
    auto it = cache_map_.find(text);
    if (it != cache_map_.end()) {
        // ====================================================================
        // 子阶段2.1: 更新现有条目
        // ====================================================================

        // 3.1 更新向量
        it->second->second.embedding = embedding;

        // 3.2 刷新创建时间
        //     - 重置 TTL 计时
        it->second->second.created_at = std::chrono::steady_clock::now();

        // 3.3 移到头部（最近使用）
        moveToFront(it);

        // 3.4 完成（不需要驱逐）
        return;
    }

    // ========================================================================
    // 阶段3: 插入新条目
    // ========================================================================

    // 4️⃣ 检查容量
    //    - >= max_size：需要驱逐
    //    - 使用 while 循环，防止 max_size 被动态修改
    while (cache_list_.size() >= config_.max_size && !cache_list_.empty()) {
        evictLRU();  // 驱逐最久未使用的条目
    }

    // 5️⃣ 创建新条目
    CacheEntry entry;
    entry.embedding = embedding;
    entry.created_at = std::chrono::steady_clock::now();

    // 6️⃣ 插入到链表头部
    //    - push_front: O(1)
    //    - {text, entry}: pair<string, CacheEntry>
    cache_list_.push_front({text, entry});

    // 7️⃣ 更新 Map
    //    - cache_list_.begin(): 指向新插入的节点
    cache_map_[text] = cache_list_.begin();

    // 8️⃣ 更新统计
    stats_.size = cache_list_.size();
}
```

#### put 操作流程图

```mermaid
flowchart TD
    Start[开始 put] --> Enabled{enabled?}
    Enabled -->|否| End[直接返回]

    Enabled -->|是| Lock[加锁]
    Lock --> Find{键存在?}

    Find -->|是| UpdateVec[更新 embedding]
    UpdateVec --> UpdateTime[刷新 created_at]
    UpdateTime --> MoveToFront[移到头部]
    MoveToFront --> End

    Find -->|否| CheckFull{size >= max_size?}
    CheckFull -->|是| Evict[驱逐尾部]
    Evict --> CheckFull

    CheckFull -->|否| CreateEntry[创建 CacheEntry]
    CreateEntry --> PushFront[push_front 到链表]
    PushFront --> UpdateMap[更新 Map]
    UpdateMap --> UpdateStats[更新 stats.size]
    UpdateStats --> End[结束]
```

---

### 4.4 evictLRU - 驱逐最久未使用条目（私有）

#### 函数签名

```cpp
void evictLRU();  // 私有方法
```

#### 功能说明

**作用**：删除链表尾部的条目（最久未使用）。

**调用时机**：

- `put()` 插入新条目前，缓存已满时

#### 实现代码

```cpp
void EmbeddingCache::evictLRU() {
    // 1️⃣ 检查链表是否为空
    if (cache_list_.empty()) {
        return;  // 无条目可驱逐
    }

    // 2️⃣ 获取尾部节点（最久未使用）
    //    - cache_list_.back(): 返回 pair<string, CacheEntry>&
    auto& back = cache_list_.back();

    // 3️⃣ 记录被驱逐的键（用于测试/调试）
    last_evicted_key_ = back.first;

    // 4️⃣ 从 Map 中删除
    //    - back.first: string (键)
    cache_map_.erase(back.first);

    // 5️⃣ 从链表删除尾部
    //    - pop_back(): O(1)
    cache_list_.pop_back();

    // 6️⃣ 更新统计
    stats_.evictions++;
    stats_.size = cache_list_.size();
}
```

**驱逐示例**：

```
驱逐前：
链表: [D] ← [C] ← [B] ← [A]  (A 最旧)
Map: {"A"→iter_A, "B"→iter_B, "C"→iter_C, "D"→iter_D}

驱逐后：
链表: [D] ← [C] ← [B]
Map: {"B"→iter_B, "C"→iter_C, "D"→iter_D}
last_evicted_key_ = "A"
```

---

### 4.5 moveToFront - 移到头部（私有）

#### 函数签名

```cpp
void moveToFront(CacheMap::iterator it);  // 私有方法
```

#### 功能说明

**作用**：将指定条目移到链表头部，标记为"最近使用"。

**参数**：

- `it`：Map 的迭代器，指向要移动的条目

#### 实现代码

```cpp
void EmbeddingCache::moveToFront(CacheMap::iterator it) {
    // 使用 list::splice() 移动节点
    //    - splice(position, list, it): 将 it 指向的节点移动到 position 之前
    //    - cache_list_.begin(): 链表头部
    //    - it->second: 要移动的节点（CacheList::iterator）
    cache_list_.splice(
        cache_list_.begin(),   // 目标位置：头部
        cache_list_,           // 源链表（同一个链表）
        it->second             // 要移动的节点
    );
}
```

**splice 操作说明**：

```cpp
// splice: 在同一个 list 内移动节点，O(1) 复杂度
// - 不涉及内存分配/释放
// - 只修改指针

移动前：
[D] ← [C] ← [B] ← [A]
      ↑ 要移动

移动后（C 移到头部）：
[C] ← [D] ← [B] ← [A]
```

---

### 4.6 contains - 检查键是否存在

#### 函数签名

```cpp
bool contains(const std::string& text) const;
```

#### 功能说明

**作用**：检查键是否存在（**不更新 LRU 顺序**）。

**参数**：

- `text`：文本键

**返回值**：

- `true`：键存在且未过期
- `false`：键不存在或已过期

**重要**：

- ⚠️ 不会移动条目到头部
- ⚠️ 不会更新统计信息

#### 实现代码

```cpp
bool EmbeddingCache::contains(const std::string& text) const {
    // 1️⃣ 缓存禁用
    if (!config_.enabled) {
        return false;
    }

    // 2️⃣ 加锁
    std::lock_guard<std::mutex> lock(mutex_);

    // 3️⃣ 查找键
    auto it = cache_map_.find(text);
    if (it == cache_map_.end()) {
        return false;  // 不存在
    }

    // 4️⃣ 检查是否过期
    return !isExpired(it->second->second);
}
```

**contains vs get 对比**：

| 操作         | contains | get              |
| ------------ | -------- | ---------------- |
| **返回值**   | bool     | optional<vector> |
| **返回数据** | 否       | 是               |
| **更新 LRU** | ❌ 否    | ✅ 是            |
| **更新统计** | ❌ 否    | ✅ 是            |
| **用途**     | 快速检查 | 获取并使用       |

---

### 4.7 remove - 移除指定键

#### 函数签名

```cpp
bool remove(const std::string& text);
```

#### 功能说明

**作用**：删除指定键的缓存条目。

**参数**：

- `text`：要删除的键

**返回值**：

- `true`：删除成功
- `false`：键不存在

#### 实现代码

```cpp
bool EmbeddingCache::remove(const std::string& text) {
    // 1️⃣ 加锁
    std::lock_guard<std::mutex> lock(mutex_);

    // 2️⃣ 查找键
    auto it = cache_map_.find(text);
    if (it == cache_map_.end()) {
        return false;  // 不存在
    }

    // 3️⃣ 从链表删除
    cache_list_.erase(it->second);

    // 4️⃣ 从 Map 删除
    cache_map_.erase(it);

    // 5️⃣ 更新统计
    stats_.size = cache_list_.size();

    return true;
}
```

---

### 4.8 clear - 清空缓存

```cpp
void EmbeddingCache::clear() {
    std::lock_guard<std::mutex> lock(mutex_);

    cache_list_.clear();  // 清空链表
    cache_map_.clear();   // 清空 Map
    stats_.size = 0;
}
```

---

### 4.9 size - 获取缓存大小

```cpp
size_t EmbeddingCache::size() const {
    std::lock_guard<std::mutex> lock(mutex_);
    return cache_list_.size();
}
```

---

### 4.10 getStats - 获取统计信息

```cpp
CacheStats EmbeddingCache::getStats() const {
    std::lock_guard<std::mutex> lock(mutex_);
    stats_.size = cache_list_.size();  // 更新当前大小
    return stats_;  // 拷贝返回
}
```

---

### 4.11 resetStats - 重置统计

```cpp
void EmbeddingCache::resetStats() {
    std::lock_guard<std::mutex> lock(mutex_);
    stats_.hits = 0;
    stats_.misses = 0;
    stats_.evictions = 0;
    stats_.size = cache_list_.size();  // 保留当前大小
}
```

---

## 5️⃣ 线程安全

### 5.1 线程安全保证

**所有公共方法都是线程安全的**：

```cpp
// ✅ 安全：多线程并发访问
std::thread t1([&]() { cache.get("Hello"); });
std::thread t2([&]() { cache.put("World", vec); });
std::thread t3([&]() { cache.getStats(); });
```

**锁策略**：

- 使用 `std::mutex`
- `lock_guard` 自动管理生命周期
- 粗粒度锁（整个方法锁定）

---

### 5.2 潜在的竞态条件

**⚠️ 问题代码**（`get()` 中）：

```cpp
if (!config_.enabled) {
    stats_.misses++;  // ← 没有加锁！
    return std::nullopt;
}
```

**风险**：

- 多线程同时 `misses++`
- 可能丢失部分计数

**修复**：

```cpp
if (!config_.enabled) {
    std::lock_guard<std::mutex> lock(mutex_);  // 加锁
    stats_.misses++;
    return std::nullopt;
}
```

**或者使用原子操作**：

```cpp
struct CacheStats {
    std::atomic<size_t> hits{0};
    std::atomic<size_t> misses{0};
    // ...
};
```

---

(继续Part 2...)
