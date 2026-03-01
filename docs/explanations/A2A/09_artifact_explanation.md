# artifact.hpp + .cpp 模块详解

> **模块位置**: Data Models Layer (数据模型层)  
> **头文件路径**: `a2a/include/a2a/models/artifact.hpp` (105行)  
> **实现文件路径**: `a2a/src/models/artifact.cpp` (102行)

---

## 第一部分：模块概述

### 1.1 模块定位和作用

`artifact` 模块定义了**Agent产出物**的数据结构，使用Builder模式（Fluent API）提供优雅的构建方式。

**核心职责:**

- 封装Agent的输出产物（文件、报告、分析结果等）
- 支持必需字段（id, name）和可选字段（description, url, content等）
- 使用`std::optional`表达可选字段
- 提供Fluent API（链式调用）便捷构建
- 支持自定义元数据（metadata）

**解决的问题:**

- 统一表示Agent的各种产出物
- 避免构造函数参数过多
- 提供清晰的API构建复杂对象
- 支持灵活的可选字段

**架构位置:**

```
┌─────────────────────────────────────────┐
│      Client/Server (业务逻辑)           │
├─────────────────────────────────────────┤
│      Models (数据模型)                   │
│  AgentTask (包含多个Artifact)            │
│      ↓                                  │
│  ┌──────────┐  ← 你在这里                │
│  │artifact  │ (Agent产出物)              │
│  │.hpp/.cpp │                           │
│  └──────────┘                          │
└─────────────────────────────────────────┘
```

**重要性级别:** ⭐⭐⭐⭐ (重要)  
表示Agent的工作成果。

---

### 1.2 前置知识要求

**必须掌握:**

- C++基础（类、成员函数）
- `std::optional`的使用
- `std::map`容器

**推荐了解:**

- **Builder模式** (Builder Pattern)
- **Fluent API** (Method Chaining)

**无需了解:**

- 复杂的设计模式
- 高级模板编程

---

### 1.3 模块依赖关系

**依赖关系:**

```
标准库 (string, optional, map)
    ↓
artifact.hpp (本模块头文件)
    ↓
artifact.cpp (实现)
```

**下游使用:**

```
artifact
    ↓
agent_task.cpp (任务包含artifacts)
    ↓
a2a_client.cpp (获取任务artifacts)
```

---

## 第二部分：核心概念和术语

### 2.1 Artifact是什么？

**定义:** Artifact是Agent执行任务产生的**输出产物**。

**典型示例:**

| 场景          | Artifact示例          |
| ------------- | --------------------- |
| 代码生成Agent | 生成的Python脚本      |
| 数据分析Agent | Excel报表、可视化图表 |
| 写作Agent     | 生成的文章、报告      |
| 设计Agent     | PNG/SVG设计稿         |

---

### 2.2 Artifact的字段

**必需字段:**

- **id**: 唯一标识符
- **name**: 显示名称

**可选字段:**

- **description**: 描述
- **mime_type**: MIME类型（如`application/pdf`）
- **url**: 访问URL（外部链接）
- **content**: 内嵌内容（文本或Base64）
- **metadata**: 自定义元数据（键值对）

---

### 2.3 Fluent API（链式调用）

**定义:** 返回`*this`引用，支持链式调用的API设计。

**示例:**

```cpp
auto artifact = Artifact::create()
    .with_id("art-001")
    .with_name("report.pdf")
    .with_mime_type("application/pdf")
    .with_url("https://example.com/report.pdf")
    .with_metadata("author", "AI Agent")
    .with_metadata("created_at", "2026-02-05");
```

**优点:**

- 代码可读性强
- 构建复杂对象更直观
- 避免构造函数参数过多

---

### 2.4 关键术语表

| 术语         | 英文            | 定义             | 使用场景         |
| ------------ | --------------- | ---------------- | ---------------- |
| Artifact     | Artifact        | Agent产出物      | 任务结果         |
| Builder模式  | Builder Pattern | 逐步构建复杂对象 | 构造复杂Artifact |
| Fluent API   | Fluent API      | 链式调用接口     | 简化对象创建     |
| Optional字段 | Optional Field  | 可有可无的字段   | description等    |
| Metadata     | Metadata        | 自定义元数据     | 扩展信息         |

---

## 第三部分：数据结构详解

### 3.1 类: Artifact

**完整定义:**

```cpp
class Artifact {
public:
    Artifact() = default;
    Artifact(const std::string& id, const std::string& name);

    // Getters
    const std::string& id() const;
    const std::string& name() const;
    const std::optional<std::string>& description() const;
    const std::optional<std::string>& mime_type() const;
    const std::optional<std::string>& url() const;
    const std::optional<std::string>& content() const;
    const std::map<std::string, std::string>& metadata() const;

    // Setters
    void set_id(const std::string& id);
    void set_name(const std::string& name);
    void set_description(const std::string& desc);
    void set_mime_type(const std::string& type);
    void set_url(const std::string& url);
    void set_content(const std::string& content);
    void add_metadata(const std::string& key, const std::string& value);

    // 序列化
    std::string to_json() const;
    static Artifact from_json(const std::string& json);

    // Fluent API
    static Artifact create();
    Artifact& with_id(const std::string& id);
    Artifact& with_name(const std::string& name);
    Artifact& with_description(const std::string& desc);
    Artifact& with_mime_type(const std::string& type);
    Artifact& with_url(const std::string& url);
    Artifact& with_content(const std::string& content);
    Artifact& with_metadata(const std::string& key, const std::string& value);

private:
    std::string id_;
    std::string name_;
    std::optional<std::string> description_;
    std::optional<std::string> mime_type_;
    std::optional<std::string> url_;
    std::optional<std::string> content_;
    std::map<std::string, std::string> metadata_;
};
```

---

### 3.2 成员变量详解

#### 必需字段

**id\_**

- **类型**: `std::string`
- **作用**: 唯一标识符
- **示例**: "art-001", "report-2026-02-05"

**name\_**

- **类型**: `std::string`
- **作用**: 显示名称
- **示例**: "Sales Report.pdf", "analysis_result.csv"

---

#### 可选字段（使用std::optional）

**description\_**

- **类型**: `std::optional<std::string>`
- **作用**: 描述Artifact的用途或内容
- **示例**: "Monthly sales analysis for Q1 2026"

**mime*type***

- **类型**: `std::optional<std::string>`
- **作用**: MIME类型
- **常见值**:
  - `application/pdf`
  - `text/plain`
  - `image/png`
  - `application/json`

**url\_**

- **类型**: `std::optional<std::string>`
- **作用**: 外部访问URL
- **使用场景**: Artifact存储在云端时
- **示例**: "https://storage.example.com/artifacts/report.pdf"

**content\_**

- **类型**: `std::optional<std::string>`
- **作用**: 内嵌内容
- **使用场景**: 小文件直接嵌入（文本或Base64）
- **示例**:
  ```cpp
  artifact.with_content("Hello, world!");  // 文本
  artifact.with_content(base64_encode(binary_data));  // Base64
  ```

**metadata\_**

- **类型**: `std::map<std::string, std::string>`
- **作用**: 自定义键值对
- **示例**:
  ```cpp
  metadata_["author"] = "AI Agent";
  metadata_["created_at"] = "2026-02-05T17:00:00Z";
  metadata_["format_version"] = "1.0";
  ```

---

### 3.3 为什么使用std::optional？

**对比：**

```cpp
// ❌ 不用optional：用空字符串表示"无"
std::string description_;  // 空字符串表示无描述？

// 问题：歧义
if (description_.empty()) {
    // 是没有描述？还是描述就是空字符串？
}

// ✓ 用optional：明确表达"有"或"无"
std::optional<std::string> description_;

// 清晰
if (description_.has_value()) {
    std::cout << *description_;  // 有描述
} else {
    // 明确没有描述
}
```

**优点:**

- 语义清晰：区分"无值"和"空值"
- 类型安全：必须检查has_value()
- 标准化：C++17标准

---

## 第四部分：API接口详解

### 4.1 构造方式

#### 方式1: 默认构造

```cpp
Artifact artifact;
artifact.set_id("art-001");
artifact.set_name("report.pdf");
```

#### 方式2: 参数构造

```cpp
Artifact artifact("art-001", "report.pdf");
artifact.set_description("Sales report");
```

#### 方式3: Fluent API（推荐）

```cpp
auto artifact = Artifact::create()
    .with_id("art-001")
    .with_name("report.pdf")
    .with_description("Sales report")
    .with_mime_type("application/pdf")
    .with_url("https://example.com/report.pdf")
    .with_metadata("author", "AI Agent");
```

---

### 4.2 Fluent API实现机制

**核心技巧：返回`*this`引用**

```cpp
Artifact& with_id(const std::string& id) {
    id_ = id;
    return *this;  // 返回自身引用
}

Artifact& with_name(const std::string& name) {
    name_ = name;
    return *this;  // 返回自身引用
}
```

**链式调用原理:**

```cpp
Artifact::create()        // 返回Artifact对象
    .with_id("art-001")   // 返回Artifact&，继续调用
    .with_name("report")  // 返回Artifact&，继续调用
    .with_url("...");     // 返回Artifact&
```

---

### 4.3 序列化: to_json()

**实现:**

```cpp
std::string Artifact::to_json() const {
    std::ostringstream oss;
    oss << "{";

    // 必需字段
    oss << "\"id\":\"" << id_ << "\",";
    oss << "\"name\":\"" << name_ << "\"";

    // 可选字段（只在有值时输出）
    if (description_.has_value()) {
        oss << ",\"description\":\"" << *description_ << "\"";
    }

    if (mime_type_.has_value()) {
        oss << ",\"mimeType\":\"" << *mime_type_ << "\"";
    }

    if (url_.has_value()) {
        oss << ",\"url\":\"" << *url_ << "\"";
    }

    if (content_.has_value()) {
        oss << ",\"content\":\"" << *content_ << "\"";
    }

    // Metadata
    if (!metadata_.empty()) {
        oss << ",\"metadata\":{";
        bool first = true;
        for (const auto& [key, value] : metadata_) {
            if (!first) oss << ",";
            oss << "\"" << key << "\":\"" << value << "\"";
            first = false;
        }
        oss << "}";
    }

    oss << "}";
    return oss.str();
}
```

**输出示例:**

```json
{
  "id": "art-001",
  "name": "report.pdf",
  "description": "Sales analysis",
  "mimeType": "application/pdf",
  "url": "https://example.com/report.pdf",
  "metadata": {
    "author": "AI Agent",
    "created_at": "2026-02-05"
  }
}
```

**关键点:**

- 可选字段通过`has_value()`检查
- metadata遍历时处理逗号分隔

---

### 4.4 反序列化: from_json()

**实现（简化版）:**

```cpp
Artifact Artifact::from_json(const std::string& json) {
    Artifact artifact;

    // 提取id
    size_t id_pos = json.find("\"id\":");
    if (id_pos != std::string::npos) {
        size_t start = json.find("\"", id_pos + 5) + 1;
        size_t end = json.find("\"", start);
        artifact.id_ = json.substr(start, end - start);
    }

    // 提取name
    size_t name_pos = json.find("\"name\":");
    if (name_pos != std::string::npos) {
        size_t start = json.find("\"", name_pos + 7) + 1;
        size_t end = json.find("\"", start);
        artifact.name_ = json.substr(start, end - start);
    }

    // 提取可选字段
    size_t desc_pos = json.find("\"description\":");
    if (desc_pos != std::string::npos) {
        size_t start = json.find("\"", desc_pos + 14) + 1;
        size_t end = json.find("\"", start);
        artifact.description_ = json.substr(start, end - start);
    }

    // ... 其他字段类似

    return artifact;
}
```

**注意:** 生产环境应使用`nlohmann/json`库

---

## 第五部分：设计模式和最佳实践

### 5.1 Builder模式

**定义:** 使用多个简单步骤构建复杂对象

**实现:**

```cpp
Artifact::create()          // 创建空对象
    .with_id("...")         // 第1步
    .with_name("...")       // 第2步
    .with_description("...")  // 第3步
    // ... 更多步骤
```

**优点:**

- 避免构造函数参数过多
- 每步含义清晰
- 支持可选参数

**对比传统构造:**

```cpp
// ❌ 构造函数参数过多
Artifact(const std::string& id,
         const std::string& name,
         const std::optional<std::string>& description = {},
         const std::optional<std::string>& mime_type = {},
         const std::optional<std::string>& url = {},
         const std::optional<std::string>& content = {},
         const std::map<std::string, std::string>& metadata = {});

// 使用时：
Artifact artifact("id", "name", std::nullopt, std::nullopt, url, ...);
// 参数顺序容易混淆！

// ✓ Fluent API清晰
Artifact::create()
    .with_id("id")
    .with_name("name")
    .with_url(url);  // 只设置需要的字段
```

---

### 5.2 编码最佳实践

#### 实践1: 使用Fluent API构建

```cpp
// ✓ 推荐：清晰易读
auto artifact = Artifact::create()
    .with_id("art-001")
    .with_name("report.pdf")
    .with_metadata("version", "1.0");

// ⚠️ 可以但不如Fluent API清晰
Artifact artifact;
artifact.set_id("art-001");
artifact.set_name("report.pdf");
artifact.add_metadata("version", "1.0");
```

---

#### 实践2: 检查optional字段

```cpp
//✓ 正确：先检查has_value()
if (artifact.description().has_value()) {
    std::cout << *artifact.description();
}

// ❌ 错误：不检查直接访问
std::cout << *artifact.description();  // 如果无值，崩溃！
```

---

#### 实践3: url vs content选择

```cpp
// 大文件：使用url
auto artifact = Artifact::create()
    .with_id("large-video")
    .with_url("https://cdn.example.com/video.mp4")
    .with_mime_type("video/mp4");

// 小文件/文本：使用content
auto artifact = Artifact::create()
    .with_id("small-text")
    .with_content("Hello, world!")
    .with_mime_type("text/plain");
```

---

## 第六部分：使用示例

### 6.1 代码生成Agent

```cpp
// Agent生成了Python脚本
std::string python_code = R"(
def hello():
    print("Hello from AI!")
)";

auto artifact = Artifact::create()
    .with_id("script-" + generate_uuid())
    .with_name("hello.py")
    .with_description("Generated Python script")
    .with_mime_type("text/x-python")
    .with_content(python_code)
    .with_metadata("language", "python")
   .with_metadata("generated_at", current_timestamp());
```

---

### 6.2 数据分析Agent

```cpp
// Agent生成了Excel报表
auto artifact = Artifact::create()
    .with_id("report-001")
    .with_name("Sales_Analysis_Q1.xlsx")
    .with_description("Quarterly sales analysis with charts")
    .with_mime_type("application/vnd.openxmlformats-officedocument.spreadsheetml.sheet")
    .with_url("https://storage.example.com/reports/q1.xlsx")
    .with_metadata("quarter", "Q1-2026")
    .with_metadata("total_revenue", "1250000")
    .with_metadata("growth_rate", "15.3%");
```

---

### 6.3 设计Agent

```cpp
// Agent生成了PNG图片
std::vector<uint8_t> image_data = generate_logo();
std::string base64_image = base64_encode(image_data);

auto artifact = Artifact::create()
    .with_id("logo-design")
    .with_name("company_logo.png")
    .with_description("AI-generated company logo")
    .with_mime_type("image/png")
    .with_content(base64_image)  // Base64编码
    .with_metadata("width", "512")
    .with_metadata("height", "512")
    .with_metadata("format", "PNG");
```

---

### 6.4 在AgentTask中使用

```cpp
AgentTask task("task-001", "ctx-001");

// 添加多个artifacts
task.add_artifact(
    Artifact::create()
        .with_id("code")
        .with_name("solution.py")
        .with_content(code)
);

task.add_artifact(
    Artifact::create()
        .with_id("doc")
        .with_name("README.md")
        .with_content(documentation)
);

// 后续获取
for (const auto& artifact : task.artifacts()) {
    std::cout << "Artifact: " << artifact.name() << std::endl;
    if (artifact.url().has_value()) {
        std::cout << "  URL: " << *artifact.url() << std::endl;
    }
}
```

---

## 第七部分：常见问题和陷阱

### 7.1 常见错误

#### 错误1: 忘记检查optional

```cpp
// ❌ 错误：直接访问可能无值的optional
std::string url = *artifact.url();  // 可能崩溃

// ✓ 正确：先检查
if (artifact.url().has_value()) {
    std::string url = *artifact.url();
}

// ✓ 或使用value_or
std::string url = artifact.url().value_or("no-url");
```

---

#### 错误2: url和content同时设置

```cpp
// ⚠️ 歧义：到底用哪个？
auto artifact = Artifact::create()
    .with_url("https://example.com/file.pdf")
    .with_content("inline content");  // 两者都有，优先级？

// ✓ 明确：只用一个
// 大文件用url
auto artifact1 = Artifact::create().with_url(url);

// 小文件用content
auto artifact2 = Artifact::create().with_content(content);
```

---

### 7.2 性能考虑

#### 避免不必要的拷贝

```cpp
// ⚠️ 每次to_json都重新构造JSON
for (int i = 0; i < 1000; ++i) {
    log(artifact.to_json());  // 1000次序列化
}

// ✓ 缓存JSON
std::string json = artifact.to_json();
for (int i = 0; i < 1000; ++i) {
    log(json);  // 只序列化一次
}
```

---

## 第八部分：测试和调试

### 8.1 单元测试

```cpp
#include <gtest/gtest.h>
#include "a2a/models/artifact.hpp"

// 测试1: Fluent API构建
TEST(ArtifactTest, FluentAPIBuild) {
    auto artifact = Artifact::create()
        .with_id("art-001")
        .with_name("test.txt")
        .with_description("Test artifact")
        .with_metadata("key", "value");

    EXPECT_EQ(artifact.id(), "art-001");
    EXPECT_EQ(artifact.name(), "test.txt");
    EXPECT_TRUE(artifact.description().has_value());
    EXPECT_EQ(*artifact.description(), "Test artifact");
}

// 测试2: 序列化
TEST(ArtifactTest, Serialization) {
    auto artifact = Artifact::create()
        .with_id("art-002")
        .with_name("report.pdf");

    std::string json = artifact.to_json();

    EXPECT_NE(json.find("\"id\":\"art-002\""), std::string::npos);
    EXPECT_NE(json.find("\"name\":\"report.pdf\""), std::string::npos);
}

// 测试3: optional字段
TEST(ArtifactTest, OptionalFields) {
    Artifact artifact("id", "name");

    EXPECT_FALSE(artifact.description().has_value());
    EXPECT_FALSE(artifact.url().has_value());

    artifact.set_description("desc");
    EXPECT_TRUE(artifact.description().has_value());
    EXPECT_EQ(*artifact.description(), "desc");
}
```

---

## 第九部分：面试八股文

### 9.1 设计模式题

**Q1: Artifact使用了什么设计模式？**

A: **Builder模式**，通过Fluent API实现。

**特征:**

- `create()`创建空对象
- `with_*()`逐步设置属性
- 返回`*this`支持链式调用

---

### 9.2 C++特性题

**Q1: 为什么可选字段用`std::optional`而不是空字符串？**

A:

- **语义清晰**: 区分"无值"和"空值"
- **类型安全**: 必须`has_value()`检查
- **避免歧义**: 空字符串可能是有效值

---

### 9.3 实战题

**Q1: 如何实现Fluent API的链式调用？**

A: 返回`*this`引用

```cpp
Artifact& with_id(const std::string& id) {
    id_ = id;
    return *this;  // 返回自身引用，支持继续调用
}
```

---

## 第十部分：参考资料

### 10.1 相关代码

- **头文件:** `a2a/include/a2a/models/artifact.hpp`
- **实现文件:** `a2a/src/models/artifact.cpp`
- **使用示例:** `a2a/src/models/agent_task.cpp`

### 10.2 进一步阅读

- Builder模式详解
- Fluent API设计原则
- std::optional使用指南

---

**文档版本:** v1.0  
**最后更新:** 2026-02-05  
**作者:** AI Assistant  
**适用A2A版本:** v0.3.0
