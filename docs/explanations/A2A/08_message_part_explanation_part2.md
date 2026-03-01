# message_part.hpp + .cpp 模块详解 (Part 2)

> 续前文 [Part 1](./08_message_part_explanation_part1.md)  
> 本部分讲解实现细节、设计模式、使用示例等

---

## 第五部分：实现细节

### 5.1 辅助函数: escape_json_string()

**功能:** 转义JSON字符串中的特殊字符

**完整实现:**

```cpp
static std::string escape_json_string(const std::string& input) {
    std::ostringstream oss;
    for (unsigned char c : input) {  // 使用unsigned char处理UTF-8
        switch (c) {
            case '\"':  oss << "\\\""; break;    // 引号
            case '\\':  oss << "\\\\"; break;    // 反斜杠
            case '\b':  oss << "\\b"; break;     // 退格
            case '\f':  oss << "\\f"; break;     // 换页
            case '\n':  oss << "\\n"; break;     // 换行
            case '\r':  oss << "\\r"; break;     // 回车
            case '\t':  oss << "\\t"; break;     // 制表符
            default:
                if (c < 0x20) {
                    // 控制字符 (0x00-0x1F)
                    oss << "\\u"
                        << std::hex << std::setw(4) << std::setfill('0')
                        << static_cast<int>(c);
                } else {
                    // 正常字符包括UTF-8字节 (0x20-0xFF)
                    oss << static_cast<char>(c);
                }
        }
    }
    return oss.str();
}
```

---

**需要转义的字符:**

| 字符              | 转义后   | 说明     |
| ----------------- | -------- | -------- |
| `"`               | `\"`     | 双引号   |
| `\`               | `\\`     | 反斜杠   |
| `\n`              | `\n`     | 换行     |
| `\t`              | `\t`     | 制表符   |
| `\u0000`-`\u001F` | `\uXXXX` | 控制字符 |

**示例:**

```cpp
std::string input = "Hello\n\"World\"";
std::string escaped = escape_json_string(input);
// escaped = "Hello\\n\\\"World\\\""
```

**为什么用unsigned char?**

- UTF-8的高位字节（0x80-0xFF）在signed char中是负数
- unsigned char确保正确处理所有字节

---

### 5.2 辅助函数: base64_encode()

**功能:** 将二进制数据编码为Base64字符串

**Base64编码原理:**

```
输入: 3个字节（24位）
   ↓
输出: 4个Base64字符（每个6位）

例如: "Man"
M: 77 = 01001101
a: 97 = 01100001
n: 110 = 01101110

拼接: 010011 010110 000101 101110
Base64: T      W      F      u
```

**Base64字符表:**

```
ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789+/
```

**完整实现（简化版）:**

```cpp
static std::string base64_encode(const std::vector<uint8_t>& data) {
    static const char* base64_chars =
        "ABCDEFGHIJKLMNOPQRSTUVWXYZ"
        "abcdefghijklmnopqrstuvwxyz"
        "0123456789+/";

    std::string ret;
    int i = 0;
    uint8_t char_array_3[3];
    uint8_t char_array_4[4];
    size_t in_len = data.size();
    const uint8_t* bytes_to_encode = data.data();

    while (in_len--) {
        char_array_3[i++] = *(bytes_to_encode++);
        if (i == 3) {
            // 3个字节 -> 4个Base64字符
            char_array_4[0] = (char_array_3[0] & 0xfc) >> 2;
            char_array_4[1] = ((char_array_3[0] & 0x03) << 4) +
                             ((char_array_3[1] & 0xf0) >> 4);
            char_array_4[2] = ((char_array_3[1] & 0x0f) << 2) +
                             ((char_array_3[2] & 0xc0) >> 6);
            char_array_4[3] = char_array_3[2] & 0x3f;

            for(i = 0; i < 4; i++)
                ret += base64_chars[char_array_4[i]];
            i = 0;
        }
    }

    // 处理剩余字节（填充'='）
    if (i) {
        for(int j = i; j < 3; j++)
            char_array_3[j] = '\0';

        char_array_4[0] = (char_array_3[0] & 0xfc) >> 2;
        char_array_4[1] = ((char_array_3[0] & 0x03) << 4) +
                         ((char_array_3[1] & 0xf0) >> 4);
        char_array_4[2] = ((char_array_3[1] & 0x0f) << 2) +
                         ((char_array_3[2] & 0xc0) >> 6);

        for (int j = 0; j < i + 1; j++)
            ret += base64_chars[char_array_4[j]];

        while((i++ < 3))
            ret += '=';  // 填充
    }

    return ret;
}
```

**示例:**

```cpp
std::vector<uint8_t> data = {0x4D, 0x61, 0x6E};  // "Man"
std::string encoded = base64_encode(data);
// encoded = "TWFu"
```

---

### 5.3 工厂方法: Part::from_json()

**功能:** 根据JSON字符串中的`"kind"`字段动态创建对应的Part对象

**完整实现:**

```cpp
std::unique_ptr<Part> Part::from_json(const std::string& json) {
    // 1. 提取kind字段
    size_t kind_pos = json.find("\"kind\":");
    if (kind_pos == std::string::npos) {
        return nullptr;
    }

    size_t kind_start = json.find("\"", kind_pos + 7) + 1;
    size_t kind_end = json.find("\"", kind_start);
    std::string kind = json.substr(kind_start, kind_end - kind_start);

    // 2. 根据kind创建对应的Part
    if (kind == "text") {
        size_t text_pos = json.find("\"text\":");
        if (text_pos != std::string::npos) {
            size_t text_start = json.find("\"", text_pos + 7) + 1;
            size_t text_end = json.find("\"", text_start);
            std::string text = json.substr(text_start, text_end - text_start);
            return std::make_unique<TextPart>(text);
        }
    }
    else if (kind == "file") {
        // 简化实现：返回空FilePart
        return std::make_unique<FilePart>("file.dat", "application/octet-stream",
                                         std::vector<uint8_t>());
    }
    else if (kind == "data") {
        size_t data_pos = json.find("\"data\":");
        if (data_pos != std::string::npos) {
            // 提取嵌套的JSON对象
            size_t data_start = data_pos + 7;
            size_t brace_count = 0;
            size_t data_end = data_start;

            for (size_t i = data_start; i < json.length(); ++i) {
                if (json[i] == '{' || json[i] == '[') brace_count++;
                else if (json[i] == '}' || json[i] == ']') {
                    if (brace_count > 0) brace_count--;
                    else {
                        data_end = i;
                        break;
                    }
                }
            }

            std::string data = json.substr(data_start, data_end - data_start);
            return std::make_unique<DataPart>(data);
        }
    }

    return nullptr;
}
```

---

**工作流程:**

```
JSON字符串
    ↓
查找 "kind" 字段
    ↓
提取kind值 (text/file/data)
    ↓
根据kind分支
    ├─ "text" → 提取text字段 → 创建TextPart
    ├─ "file" → 提取file对象 → 创建FilePart
    └─ "data" → 提取data对象 → 创建DataPart
    ↓
返回 std::unique_ptr<Part>
```

**示例:**

```cpp
std::string json = R"({"kind":"text","text":"Hello"})";
std::unique_ptr<Part> part = Part::from_json(json);

if (part && part->kind() == PartKind::Text) {
    TextPart* text_part = static_cast<TextPart*>(part.get());
    std::cout << text_part->text() << std::endl;  // 输出: Hello
}
```

---

## 第六部分：设计模式和最佳实践

### 6.1 使用的设计模式

#### 模式1: 原型模式 (Prototype Pattern)

**定义:** 通过复制现有对象来创建新对象

**实现:**

```cpp
virtual std::unique_ptr<Part> clone() const = 0;

// TextPart实现
std::unique_ptr<Part> clone() const override {
    return std::make_unique<TextPart>(text_);
}
```

**使用场景:**

```cpp
// AgentMessage的拷贝构造函数
AgentMessage::AgentMessage(const AgentMessage& other) {
    for (const auto& part : other.parts_) {
        parts_.push_back(part->clone());  // 深拷贝每个Part
    }
}
```

**优点:**

- 通过虚函数实现多态拷贝
- 避免切片问题
- 自动调用正确的拷贝逻辑

---

#### 模式2: 工厂方法模式 (Factory Method Pattern)

**定义:** 使用方法创建对象，而非直接new

**实现:**

```cpp
static std::unique_ptr<Part> from_json(const std::string& json);
```

**优点:**

- 根据运行时信息（kind字段）决定创建哪种对象
- 封装创建逻辑
- 返回基类指针，支持多态

---

#### 模式3: 多态 (Polymorphism)

**实现:**

```cpp
class Part {
    virtual PartKind kind() const = 0;
    virtual std::string to_json() const = 0;
    virtual std::unique_ptr<Part> clone() const = 0;
};
```

**使用:**

```cpp
std::vector<std::unique_ptr<Part>> parts;
parts.push_back(std::make_unique<TextPart>("Hello"));
parts.push_back(std::make_unique<FilePart>(...));

for (const auto& part : parts) {
    std::cout << part->to_json() << std::endl;  // 多态调用
}
```

---

### 6.2 编码最佳实践

#### 实践1: 使用智能指针管理所有权

```cpp
// ✓ 正确: 使用unique_ptr
std::unique_ptr<Part> part = std::make_unique<TextPart>("Hello");

// ❌ 错误: 裸指针
Part* part = new TextPart("Hello");  // 需要手动delete
```

---

#### 实践2: 返回值优化（RVO）

```cpp
std::unique_ptr<Part> clone() const override {
    return std::make_unique<TextPart>(text_);  // RVO优化
}
```

- 编译器自动优化，避免额外拷贝

---

#### 实践3: const正确性

```cpp
const std::string& text() const { return text_; }  // const成员函数
void set_text(const std::string& text) { text_ = text; }  // 非const
```

---

## 第七部分：使用示例

### 7.1 创建和使用Part

#### 示例1: 创建文本消息

```cpp
// 方法1: 直接构造
auto text_part = std::make_unique<TextPart>("Hello, how can I help you?");

// 方法2: 先创建再设置
auto text_part = std::make_unique<TextPart>();
text_part->set_text("Hello!");

// 序列化
std::string json = text_part->to_json();
// 输出: {"kind":"text","text":"Hello!"}
```

---

#### 示例2: 创建文件Part

```cpp
// 读取文件
std::ifstream file("image.png", std::ios::binary);
std::vector<uint8_t> data((std::istreambuf_iterator<char>(file)),
                          std::istreambuf_iterator<char>());

// 创建FilePart
auto file_part = std::make_unique<FilePart>(
    "image.png",
    "image/png",
    data
);

// 序列化（data会被Base64编码）
std::string json = file_part->to_json();
```

---

#### 示例3: 创建结构化数据Part

```cpp
json tool_call;
tool_call["tool"] = "calculator";
tool_call["params"]["operation"] = "add";
tool_call["params"]["operands"] = {10, 20};

auto data_part = std::make_unique<DataPart>(tool_call.dump());

std::string json = data_part->to_json();
// 输出: {"kind":"data","data":{"tool":"calculator",...}}
```

---

### 7.2 多态集合的使用

#### 示例: 构建包含多种Part的消息

```cpp
std::vector<std::unique_ptr<Part>> parts;

// 添加文本
parts.push_back(std::make_unique<TextPart>("Please analyze this image:"));

// 添加图片
std::vector<uint8_t> image_data = load_image("chart.png");
parts.push_back(std::make_unique<FilePart>("chart.png", "image/png", image_data));

// 添加结构化数据
json metadata;
metadata["source"] = "user_upload";
metadata["timestamp"] = "2026-02-05T15:00:00Z";
parts.push_back(std::make_unique<DataPart>(metadata.dump()));

// 遍历和处理
for (const auto& part : parts) {
    switch (part->kind()) {
        case PartKind::Text:
            std::cout << "Text: " << static_cast<TextPart*>(part.get())->text() << std::endl;
            break;
        case PartKind::File:
            std::cout << "File: " << static_cast<FilePart*>(part.get())->filename() << std::endl;
            break;
        case PartKind::Data:
            std::cout << "Data: " << static_cast<DataPart*>(part.get())->data_json() << std::endl;
            break;
    }
}
```

---

### 7.3 深拷贝示例

```cpp
// 原始Part集合
std::vector<std::unique_ptr<Part>> original;
original.push_back(std::make_unique<TextPart>("Hello"));
original.push_back(std::make_unique<FilePart>("file.txt", "text/plain", data));

// 深拷贝
std::vector<std::unique_ptr<Part>> copy;
for (const auto& part : original) {
    copy.push_back(part->clone());  // 调用原型模式
}

// copy是独立的副本，修改不影响original
static_cast<TextPart*>(copy[0].get())->set_text("Modified");
// original[0]的text仍然是"Hello"
```

---

## 第八部分：常见问题和陷阱

### 8.1 常见错误

#### 错误1: 对象切片

```cpp
// ❌ 错误: 对象切片
Part part = TextPart("Hello");  // TextPart被切片成Part
part.to_json();  // 编译错误: Part是抽象类

// ✓ 正确: 使用指针
std::unique_ptr<Part> part = std::make_unique<TextPart>("Hello");
part->to_json();  // 正确调用TextPart::to_json()
```

---

#### 错误2: 忘记clone导致浅拷贝

```cpp
// ❌ 错误: 浅拷贝（共享指针）
std::vector<std::unique_ptr<Part>> original;
original.push_back(std::make_unique<TextPart>("Hello"));

std::vector<std::unique_ptr<Part>> copy;
copy.push_back(std::move(original[0]));  // 转移所有权，不是拷贝

// ✓ 正确: 深拷贝
copy.push_back(original[0]->clone());
```

---

#### 错误3: 类型转换未检查

```cpp
// ❌ 危险: 未检查类型就转换
std::unique_ptr<Part> part = Part::from_json(json);
TextPart* text_part = static_cast<TextPart*>(part.get());  // 可能不是TextPart!
std::cout << text_part->text();  // 未定义行为

// ✓ 正确: 先检查类型
if (part && part->kind() == PartKind::Text) {
    TextPart* text_part = static_cast<TextPart*>(part.get());
    std::cout << text_part->text();
}
```

---

### 8.2 性能陷阱

#### 陷阱1: 频繁序列化

```cpp
// ⚠️ 低效: 多次序列化同一个Part
for (int i = 0; i < 1000; ++i) {
    std::string json = part->to_json();  // 每次都重新构造JSON
    log(json);
}

// ✓ 优化: 缓存序列化结果
std::string json = part->to_json();
for (int i = 0; i < 1000; ++i) {
    log(json);
}
```

---

#### 陷阱2: 不必要的clone

```cpp
// ⚠️ 低效: 只读访问不需要clone
std::unique_ptr<Part> cloned = part->clone();
std::cout << cloned->to_json();

// ✓ 优化: 直接使用原对象
std::cout << part->to_json();
```

---

## 第九部分：与其他模块的关系

### 9.1 上游依赖

```
types.hpp (PartKind枚举)
    ↓
message_part.hpp
```

---

### 9.2 下游使用方

```
message_part
    ↓
agent_message.cpp
    ↓
├─ add_text_part() → 创建TextPart
├─ add_file_part() → 创建FilePart
└─ add_data_part() → 创建DataPart
```

---

## 第十部分：测试和调试

### 10.1 单元测试

```cpp
#include <gtest/gtest.h>
#include "a2a/models/message_part.hpp"

// 测试1: TextPart创建和序列化
TEST(MessagePartTest, TextPartToJson) {
    TextPart part("Hello, world!");
    std::string json = part.to_json();

    EXPECT_NE(json.find("\"kind\":\"text\""), std::string::npos);
    EXPECT_NE(json.find("\"text\":\"Hello, world!\""), std::string::npos);
}

// 测试2: TextPart clone
TEST(MessagePartTest, TextPartClone) {
    TextPart original("Original");
    auto cloned = original.clone();

    EXPECT_EQ(cloned->kind(), PartKind::Text);

    TextPart* cloned_text = static_cast<TextPart*>(cloned.get());
    EXPECT_EQ(cloned_text->text(), "Original");
}

// 测试3: FilePart Base64编码
TEST(MessagePartTest, FilePartBase64) {
    std::vector<uint8_t> data = {0x4D, 0x61, 0x6E};  // "Man"
    FilePart part("test.txt", "text/plain", data);

    std::string json = part.to_json();
    EXPECT_NE(json.find("\"data\":\"TWFu\""), std::string::npos);  // Base64("Man")
}

// 测试4: 工厂方法
TEST(MessagePartTest, FromJson) {
    std::string json = R"({"kind":"text","text":"Hello"})";
    auto part = Part::from_json(json);

    ASSERT_NE(part, nullptr);
    EXPECT_EQ(part->kind(), PartKind::Text);
}
```

---

## 第十一部分：扩展和演进

### 11.1 可扩展点

#### 扩展1: 添加新的Part类型

```cpp
enum class PartKind {
    Text,
    File,
    Data,
    Audio,   // 新增: 音频
    Video    // 新增: 视频
};

class AudioPart : public Part {
public:
    AudioPart(const std::string& filename,
             const std::vector<uint8_t>& audio_data)
        : filename_(filename), audio_data_(audio_data) {}

    PartKind kind() const override { return PartKind::Audio; }
    std::string to_json() const override { /* ... */ }
    std::unique_ptr<Part> clone() const override {
        return std::make_unique<AudioPart>(filename_, audio_data_);
    }

private:
    std::string filename_;
    std::vector<uint8_t> audio_data_;
};
```

---

## 第十二部分：面试八股文

### 12.1 设计模式题

**Q1: message_part模块使用了哪些设计模式？**

A:

1. **原型模式**: `clone()`方法实现深拷贝
2. **工厂方法模式**: `from_json()`根据类型创建对象
3. **多态**: 基类指针调用派生类方法

---

### 12.2 C++特性题

**Q1: 为什么clone()返回`unique_ptr<Part>`而不是`Part*`?**

A:

- 明确所有权转移
- 自动内存管理（RAII）
- 避免内存泄漏

---

### 12.3 实战题

**Q1: 如何实现Part集合的深拷贝？**

A:

```cpp
std::vector<std::unique_ptr<Part>> deep_copy(
    const std::vector<std::unique_ptr<Part>>& parts
) {
    std::vector<std::unique_ptr<Part>> copy;
    for (const auto& part : parts) {
        copy.push_back(part->clone());
    }
    return copy;
}
```

---

## 第十三部分：参考资料

### 13.1 相关代码

- **头文件:** `a2a/include/a2a/models/message_part.hpp`
- **实现文件:** `a2a/src/models/message_part.cpp`
- **使用示例:** `a2a/src/models/agent_message.cpp`

### 13.2 进一步阅读

- 原型模式详解
- 工厂方法模式
- C++多态和虚函数
- Base64编码原理

---

**文档版本:** v1.0 (Part 2/2 - Complete)  
**最后更新:** 2026-02-05  
**作者:** AI Assistant  
**适用A2A版本:** v0.3.0

---

## 系列文档索引

1. [Part 1: 模块概述、多态设计、三种Part类型](./08_message_part_explanation_part1.md)
2. **Part 2: 实现细节、设计模式、使用示例** (本文档)
