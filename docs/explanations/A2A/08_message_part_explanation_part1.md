# message_part.hpp + .cpp 模块详解 (Part 1)

> **模块位置**: Data Models Layer (数据模型层)  
> **头文件路径**: `a2a/include/a2a/models/message_part.hpp` (102行)  
> **实现文件路径**: `a2a/src/models/message_part.cpp` (167行)

---

## 第一部分：模块概述

### 1.1 模块定位和作用

`message_part` 模块定义了**消息内容的最小组成单元**，使用经典的C++多态设计实现三种不同类型的消息部分。

**核心职责:**

- 定义消息Part的抽象基类（`Part`）
- 实现三种具体Part类型：文本、文件、结构化数据
- 提供序列化（`to_json`）和反序列化（`from_json`）
- 支持深拷贝（`clone`方法，原型模式）
- 使用工厂方法根据类型动态创建对象

**解决的问题:**

- 统一处理不同类型的消息内容
- 支持多态存储（`std::vector<std::unique_ptr<Part>>`）
- 实现类型安全的深拷贝
- 简化JSON序列化/反序列化

**架构位置:**

```
┌─────────────────────────────────────────┐
│      Client/Server (业务逻辑)           │
├─────────────────────────────────────────┤
│      Models (数据模型)                   │
│  AgentMessage (包含多个Part)             │
│      ↓                                  │
│  ┌──────────────┐  ← 你在这里            │
│  │message_part  │ (最小数据单元)         │
│  │ .hpp + .cpp  │                       │
│  └──────────────┘                      │
│      ↓                                  │
│  Part (基类)                            │
│    ├─ TextPart (文本)                   │
│    ├─ FilePart (文件)                   │
│    └─ DataPart (结构化数据)             │
└─────────────────────────────────────────┘
```

**重要性级别:** ⭐⭐⭐⭐⭐ (核心)  
消息系统的基础数据结构，被AgentMessage广泛使用。

---

### 1.2 前置知识要求

**必须掌握:**

- C++多态（虚函数、继承）
- `std::unique_ptr`和所有权语义
- `std::vector`容器

**推荐了解:**

- **原型模式** (Prototype Pattern)
- **工厂方法模式** (Factory Method Pattern)
- Base64编码
- JSON转义规则

**无需了解:**

- 高级模板元编程
- 复杂的设计模式

---

### 1.3 模块依赖关系

**依赖关系:**

```
types.hpp (PartKind枚举)
    ↓
标准库 (string, memory, vector)
    ↓
message_part.hpp (本模块头文件)
    ↓
message_part.cpp (实现)
```

**下游使用:**

```
message_part
    ↓
agent_message.cpp (组合多个Part)
    ↓
message_send_params.cpp (请求参数)
    ↓
a2a_client.cpp (发送消息)
```

---

## 第二部分：核心概念和术语

### 2.1 Part的三种类型

**PartKind枚举**（在types.hpp中定义）：

```cpp
enum class PartKind {
    Text,  // 文本消息
    File,  // 文件（二进制数据）
    Data   // 结构化数据（JSON）
};
```

---

#### 类型1: TextPart（文本）

**用途:** 存储纯文本内容

**示例场景:**

- 用户输入的问题："What is the weather today?"
- Agent的文本回复："The weather is sunny."

**JSON格式:**

```json
{
  "kind": "text",
  "text": "Hello, world!"
}
```

---

#### 类型2: FilePart（文件）

**用途:** 存储二进制文件数据

**示例场景:**

- 用户上传的图片
- Agent生成的PDF报告
- 音频文件

**JSON格式:**

```json
{
  "kind": "file",
  "file": {
    "filename": "report.pdf",
    "mimeType": "application/pdf",
    "data": "JVBERi0xLjQKJeLjz9MK..." // Base64编码
  }
}
```

---

#### 类型3: DataPart（结构化数据）

**用途:** 存储结构化的JSON数据

**示例场景:**

- 工具调用参数
- 复杂的数据结构
- API响应

**JSON格式:**

```json
{
  "kind": "data",
  "data": {
    "tool": "calculator",
    "params": {
      "operation": "add",
      "operands": [1, 2]
    }
  }
}
```

---

### 2.2 关键设计模式

#### 模式1: 原型模式 (Prototype Pattern)

**定义:** 通过拷贝现有对象来创建新对象

**实现:** `clone()` 方法

```cpp
virtual std::unique_ptr<Part> clone() const = 0;
```

**使用场景:** 深拷贝AgentMessage时需要拷贝所有Part

---

#### 模式2: 工厂方法模式 (Factory Method Pattern)

**定义:** 使用静态方法根据类型创建对象

**实现:** `Part::from_json()`

```cpp
static std::unique_ptr<Part> from_json(const std::string& json);
```

**使用场景:** 从JSON反序列化时，根据`"kind"`字段动态创建对应类型的Part

---

### 2.3 关键术语表

| 术语   | 英文         | 定义             | 使用场景       |
| ------ | ------------ | ---------------- | -------------- |
| Part   | Part         | 消息的组成部分   | 消息的最小单元 |
| 多态   | Polymorphism | 同一接口不同实现 | Part基类指针   |
| 克隆   | Clone        | 深拷贝对象       | 原型模式       |
| 工厂   | Factory      | 创建对象的方法   | from_json      |
| Base64 | Base64       | 二进制编码方式   | 文件数据传输   |
| 转义   | Escape       | JSON特殊字符处理 | 字符串序列化   |

---

## 第三部分：数据结构详解

### 3.1 抽象基类: Part

**完整定义:**

```cpp
class Part {
public:
    virtual ~Part() = default;

    // 纯虚函数：必须由派生类实现
    virtual PartKind kind() const = 0;
    virtual std::string to_json() const = 0;
    virtual std::unique_ptr<Part> clone() const = 0;

    // 工厂方法
    static std::unique_ptr<Part> from_json(const std::string& json);
};
```

---

#### 成员函数详解

**函数1: kind()**

```cpp
virtual PartKind kind() const = 0;
```

- **返回**: Part的类型（Text/File/Data）
- **纯虚函数**: 派生类必须实现
- **用途**: 运行时类型识别（RTTI替代）

---

**函数2: to_json()**

```cpp
virtual std::string to_json() const = 0;
```

- **返回**: JSON字符串表示
- **纯虚函数**: 每种Part有不同的JSON格式
- **用途**: 序列化为JSON

---

**函数3: clone()**

```cpp
virtual std::unique_ptr<Part> clone() const = 0;
```

- **返回**: 深拷贝的Part对象（unique_ptr）
- **原型模式**: 通过虚函数实现多态拷贝
- **用途**: 拷贝AgentMessage时拷贝所有Part

**为什么返回unique_ptr?**

- 表达所有权转移
- 自动管理内存
- 避免手动delete

---

**函数4: from_json() (静态)**

```cpp
static std::unique_ptr<Part> from_json(const std::string& json);
```

- **返回**: 根据JSON创建的Part对象
- **工厂方法**: 根据`"kind"`字段决定创建哪种Part
- **用途**: 反序列化

---

### 3.2 派生类1: TextPart

**完整定义:**

```cpp
class TextPart : public Part {
public:
    TextPart() = default;
    explicit TextPart(const std::string& text) : text_(text) {}

    PartKind kind() const override { return PartKind::Text; }

    const std::string& text() const { return text_; }
    void set_text(const std::string& text) { text_ = text; }

    std::string to_json() const override;
    std::unique_ptr<Part> clone() const override {
        return std::make_unique<TextPart>(text_);
    }

private:
    std::string text_;
};
```

---

#### 成员变量

**text\_**

- **类型**: `std::string`
- **作用**: 存储文本内容
- **示例**: "Hello, how can I help you?"

---

#### 成员函数实现

**kind()**

```cpp
PartKind kind() const override { return PartKind::Text; }
```

- 返回固定值`PartKind::Text`

---

**clone()**

```cpp
std::unique_ptr<Part> clone() const override {
    return std::make_unique<TextPart>(text_);
}
```

- 创建新的TextPart，拷贝text\_
- 返回基类指针（多态）

---

**to_json() (实现在.cpp)**

```cpp
std::string TextPart::to_json() const {
    std::ostringstream oss;
    oss << "{"
        << "\"kind\":\"text\","
        << "\"text\":\"" << escape_json_string(text_) << "\""
        << "}";
    return oss.str();
}
```

**输出示例:**

```json
{ "kind": "text", "text": "Hello, world!" }
```

**关键点:**

- 使用`escape_json_string`处理特殊字符
- 手动拼接JSON（简化版，生产环境用nlohmann/json）

---

### 3.3 派生类2: FilePart

**完整定义:**

```cpp
class FilePart : public Part {
public:
    FilePart() = default;
    FilePart(const std::string& filename,
             const std::string& mime_type,
             const std::vector<uint8_t>& data)
        : filename_(filename)
        , mime_type_(mime_type)
        , data_(data) {}

    PartKind kind() const override { return PartKind::File; }

    const std::string& filename() const { return filename_; }
    const std::string& mime_type() const { return mime_type_; }
    const std::vector<uint8_t>& data() const { return data_; }

    void set_filename(const std::string& name) { filename_ = name; }
    void set_mime_type(const std::string& type) { mime_type_ = type; }
    void set_data(const std::vector<uint8_t>& data) { data_ = data; }

    std::string to_json() const override;
    std::unique_ptr<Part> clone() const override {
        return std::make_unique<FilePart>(filename_, mime_type_, data_);
    }

private:
    std::string filename_;
    std::string mime_type_;
    std::vector<uint8_t> data_;
};
```

---

#### 成员变量详解

**filename\_**

- **类型**: `std::string`
- **作用**: 文件名
- **示例**: "report.pdf", "image.png"

**mime*type***

- **类型**: `std::string`
- **作用**: MIME类型
- **示例**: "application/pdf", "image/png", "text/plain"

**data\_**

- **类型**: `std::vector<uint8_t>`
- **作用**: 二进制文件数据
- **为什么用vector?** 动态大小、自动管理内存

---

#### to_json() 实现

```cpp
std::string FilePart::to_json() const {
    std::ostringstream oss;
    oss << "{"
        << "\"kind\":\"file\","
        << "\"file\":{"
        << "\"filename\":\"" << filename_ << "\","
        << "\"mimeType\":\"" << mime_type_ << "\","
        << "\"data\":\"" << base64_encode(data_) << "\""
        << "}}";
    return oss.str();
}
```

**输出示例:**

```json
{
  "kind": "file",
  "file": {
    "filename": "image.png",
    "mimeType": "image/png",
    "data": "iVBORw0KGgoAAAANS..."
  }
}
```

**关键点:**

- 二进制数据使用Base64编码成字符串
- 嵌套的JSON结构（file对象）

---

### 3.4 派生类3: DataPart

**完整定义:**

```cpp
class DataPart : public Part {
public:
    DataPart() = default;
    explicit DataPart(const std::string& data_json) : data_json_(data_json) {}

    PartKind kind() const override { return PartKind::Data; }

    const std::string& data_json() const { return data_json_; }
    void set_data_json(const std::string& json) { data_json_ = json; }

    std::string to_json() const override;
    std::unique_ptr<Part> clone() const override {
        return std::make_unique<DataPart>(data_json_);
    }

private:
    std::string data_json_;
};
```

---

#### 成员变量

**data*json***

- **类型**: `std::string`
- **作用**: 存储JSON字符串
- **示例**: `{"tool":"calc","params":[1,2]}`

**设计思考:** 为什么存储JSON字符串而非解析后的对象？

- ✅ 灵活：不限制数据结构
- ✅ 解耦：不依赖具体的数据类型
- ✅ 性能：避免反复解析/序列化

---

#### to_json() 实现

```cpp
std::string DataPart::to_json() const {
    std::ostringstream oss;
    oss << "{"
        << "\"kind\":\"data\","
        << "\"data\":" << data_json_  // 注意：不加引号，直接嵌入JSON
        << "}";
    return oss.str();
}
```

**输出示例:**

```json
{
  "kind": "data",
  "data": {
    "tool": "calculator",
    "operation": "add"
  }
}
```

**关键点:**

- `data_json_`已经是JSON，直接嵌入
- 不需要转义或Base64编码

---

## 第四部分：API接口详解

### 4.1 创建Part的三种方式

#### 方式1: 直接构造

```cpp
// TextPart
auto text_part = std::make_unique<TextPart>("Hello!");

// FilePart
std::vector<uint8_t> file_data = read_file("image.png");
auto file_part = std::make_unique<FilePart>(
    "image.png",
    "image/png",
    file_data
);

// DataPart
json data;
data["tool"] = "calculator";
data["params"] = {1, 2};
auto data_part = std::make_unique<DataPart>(data.dump());
```

---

#### 方式2: 工厂方法（从JSON）

```cpp
std::string json_str = R"({"kind":"text","text":"Hello"})";
std::unique_ptr<Part> part = Part::from_json(json_str);

// 检查类型
if (part->kind() == PartKind::Text) {
    // 安全转换
    TextPart* text_part = static_cast<TextPart*>(part.get());
    std::cout << text_part->text() << std::endl;
}
```

---

#### 方式3: 克隆现有Part

```cpp
std::unique_ptr<Part> original = std::make_unique<TextPart>("Original");
std::unique_ptr<Part> cloned = original->clone();

// cloned是独立的副本
```

---

### 4.2 多态存储和遍历

**场景:** AgentMessage包含多个不同类型的Part

```cpp
std::vector<std::unique_ptr<Part>> parts;

// 添加不同类型的Part
parts.push_back(std::make_unique<TextPart>("Hello"));
parts.push_back(std::make_unique<FilePart>("image.png", "image/png", data));
parts.push_back(std::make_unique<DataPart>(R"({"key":"value"})"));

// 多态遍历
for (const auto& part : parts) {
    std::cout << "Type: " << part_kind_to_string(part->kind()) << std::endl;
    std::cout << "JSON: " << part->to_json() << std::endl;
}
```

**输出:**

```
Type: Text
JSON: {"kind":"text","text":"Hello"}
Type: File
JSON: {"kind":"file","file":{...}}
Type: Data
JSON: {"kind":"data","data":{"key":"value"}}
```

---

文档将在Part 2继续讲解实现细节、设计模式、使用示例等内容...

---

**文档版本:** v1.0 (Part 1/2)  
**最后更新:** 2026-02-05  
**作者:** AI Assistant  
**适用A2A版本:** v0.3.0
