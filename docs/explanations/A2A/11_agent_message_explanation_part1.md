# agent_message.hpp + .cpp 模块详解 (Part 1)

> **模块位置**: Data Models Layer (数据模型层)  
> **头文件路径**: `a2a/include/a2a/models/agent_message.hpp` (165行)  
> **实现文件路径**: `a2a/src/models/agent_message.cpp` (103行)

---

## 第一部分：模块概述

### 1.1 模块定位和作用

`agent_message` 模块定义了**A2A协议中的消息结构**，是Agent之间通信的核心数据模型。

**核心职责:**

- 封装完整的消息结构（ID、角色、内容部分）
- 组合多个Part（文本、文件、结构化数据）
- 提供深拷贝支持（拷贝Parts的多态对象）
- Fluent API便捷构建消息
- 序列化/反序列化为A2A协议JSON

**解决的问题:**

- 统一消息格式
- 支持多模态内容（文本+图片+数据）
- 深拷贝多态对象集合
- 跟踪消息上下文（context_id, task_id）

**架构位置:**

```
┌─────────────────────────────────────────┐
│  A2A Protocol Communication              │
├─────────────────────────────────────────┤
│  User → A2AClient                       │
│      ↓                                  │
│  AgentMessage ← 你在这里                 │
│  ├─ message_id (必需)                   │
│  ├─ role (User/Assistant)               │
│  ├─ context_id (可选)                   │
│  ├─ task_id (可选)                      │
│  └─ parts[] (Part组合)                  │
│      ├─ TextPart                        │
│      ├─ FilePart                        │
│      └─ DataPart                        │
└─────────────────────────────────────────┘
```

**重要性级别:** ⭐⭐⭐⭐⭐ (核心)  
消息通信的基础数据结构。

---

### 1.2 前置知识要求

**必须掌握:**

- C++拷贝语义（拷贝构造、拷贝赋值）
- `std::unique_ptr`和移动语义
- `std::vector`容器
- `std::optional`

**推荐了解:**

- **组合模式** (Composite Pattern)
- **原型模式** (Prototype Pattern，Part的clone)
- 深拷贝 vs 浅拷贝

**无需了解:**

- 高级模板元编程

---

### 1.3 模块依赖关系

**依赖关系:**

```
types.hpp (MessageRole枚举)
    ↓
message_part.hpp (Part及其派生类)
    ↓
agent_message.hpp (本模块)
    ↓
agent_message.cpp (实现)
```

**下游使用:**

```
agent_message
    ↓
message_send_params.cpp (发送消息参数)
    ↓
a2a_client.cpp (发送/接收消息)
```

---

## 第二部分：核心概念和术语

### 2.1 MessageRole枚举

**定义（在types.hpp中）:**

```cpp
enum class MessageRole {
    User,       // 用户消息
    Assistant   // Agent助手消息
};
```

**使用场景:**

- **User**: 用户发送给Agent的请求
- **Assistant**: Agent返回给用户的响应

---

### 2.2 消息标识符

**message_id (必需)**

- 消息的唯一标识符
- 示例: `"msg-1738795845"`

**context_id (可选)**

- 对话上下文ID
- 多轮对话共享同一个context_id
- 示例: `"ctx-123"`

**task_id (可选)**

- 关联的任务ID
- 将消息与特定任务关联
- 示例: `"task-456"`

---

### 2.3 组合模式

**定义:** AgentMessage包含多个Part，每个Part是不同类型的内容。

**示例结构:**

```
AgentMessage
├─ TextPart: "Please analyze this image"
├─ FilePart: image.png
└─ DataPart: {"resolution": "1920x1080"}
```

---

### 2.4 关键术语表

| 术语   | 英文        | 定义                | 使用场景     |
| ------ | ----------- | ------------------- | ------------ |
| 消息   | Message     | Agent通信的基本单元 | 发送/接收    |
| 角色   | Role        | User或Assistant     | 区分消息来源 |
| 部分   | Part        | 消息内容的组成单元  | 多模态内容   |
| 深拷贝 | Deep Copy   | 拷贝包括Part对象    | 消息复制     |
| 组合   | Composition | 包含多个Part        | 多内容消息   |

---

## 第三部分：数据结构详解

### 3.1 类: AgentMessage

**完整定义（简化）:**

```cpp
class AgentMessage {
public:
    // 构造/拷贝/移动
    AgentMessage() = default;
    AgentMessage(const AgentMessage& other);
    AgentMessage& operator=(const AgentMessage& other);
    AgentMessage(AgentMessage&&) = default;
    AgentMessage& operator=(AgentMessage&&) = default;

    // Getters
    const std::string& message_id() const;
    const std::optional<std::string>& context_id() const;
    const std::optional<std::string>& task_id() const;
    MessageRole role() const;
    const std::vector<std::unique_ptr<Part>>& parts() const;

    // Setters
    void set_message_id(const std::string& id);
    void set_context_id(const std::string& id);
    void set_task_id(const std::string& id);
    void set_role(MessageRole role);

    // 添加Part
    void add_text_part(const std::string& text);
    void add_file_part(const std::string& filename,
                      const std::string& mime_type,
                      const std::vector<uint8_t>& data);
    void add_data_part(const std::string& data_json);
    void add_part(std::unique_ptr<Part> part);

    // 便捷方法
    std::string get_text() const;

    // 序列化
    std::string to_json() const;
    static AgentMessage from_json(const std::string& json);

    // Fluent API
    static AgentMessage create();
    AgentMessage& with_message_id(const std::string& id);
    AgentMessage& with_context_id(const std::string& id);
    AgentMessage& with_task_id(const std::string& id);
    AgentMessage& with_role(MessageRole role);
    AgentMessage& with_text(const std::string& text);

private:
    std::string message_id_;
    std::optional<std::string> context_id_;
    std::optional<std::string> task_id_;
    MessageRole role_ = MessageRole::User;
    std::vector<std::unique_ptr<Part>> parts_;
};
```

---

### 3.2 成员变量详解

**message*id***

- **类型**: `std::string`
- **作用**: 消息唯一标识符
- **必需**: 是

**context*id***

- **类型**: `std::optional<std::string>`
- **作用**: 对话上下文ID
- **使用场景**: 多轮对话

**task*id***

- **类型**: `std::optional<std::string>`
- **作用**: 关联任务ID
- **使用场景**: 任务相关消息

**role\_**

- **类型**: `MessageRole`
- **作用**: 消息角色
- **默认值**: `MessageRole::User`

**parts\_**

- **类型**: `std::vector<std::unique_ptr<Part>>`
- **作用**: 消息内容部分（多态集合）
- **关键点**:
  - 使用unique_ptr管理多态对象
  - 支持Text/File/Data三种Part

---

### 3.3 深拷贝实现

#### 拷贝构造函数

```cpp
AgentMessage(const AgentMessage& other)
    : message_id_(other.message_id_)
    , context_id_(other.context_id_)
    , task_id_(other.task_id_)
    , role_(other.role_)
{
    // 深拷贝parts_（调用Part::clone()）
    for (const auto& part : other.parts_) {
        parts_.push_back(part->clone());
    }
}
```

**关键点:**

1. 拷贝所有简单成员（string, optional, enum）
2. **深拷贝parts\_**: 调用每个Part的`clone()`方法
3. `clone()`返回`unique_ptr<Part>`，支持多态

---

#### 拷贝赋值运算符

```cpp
AgentMessage& operator=(const AgentMessage& other) {
    if (this != &other) {  // 自赋值检查
        message_id_ = other.message_id_;
        context_id_ = other.context_id_;
        task_id_ = other.task_id_;
        role_ = other.role_;

        // 深拷贝parts_
        parts_.clear();  // 先清空现有parts
        for (const auto& part : other.parts_) {
            parts_.push_back(part->clone());
        }
    }
    return *this;
}
```

**关键点:**

1. **自赋值检查**: `if (this != &other)`
2. **清空现有parts**: `parts_.clear()`
3. **深拷贝新parts**: 调用`clone()`

---

#### 移动构造/赋值（默认）

```cpp
AgentMessage(AgentMessage&&) = default;
AgentMessage& operator=(AgentMessage&&) = default;
```

**为什么可以默认？**

- `std::unique_ptr`自动支持移动
- `std::vector`自动支持移动
- 所有成员都是可移动的

---

## 第四部分：深拷贝详解

### 4.1 为什么需要深拷贝？

**场景:** 复制包含多态对象的消息

```cpp
AgentMessage msg1;
msg1.add_text_part("Hello");
msg1.add_file_part("image.png", "image/png", image_data);

// 拷贝消息
AgentMessage msg2 = msg1;  // 必须深拷贝parts_
```

---

**如果是浅拷贝（错误）:**

```cpp
// ❌ 浅拷贝会怎样？
// msg1.parts_ 和 msg2.parts_ 指向同一个Part对象
// 修改 msg2 会影响 msg1！
```

---

**深拷贝（正确）:**

```cpp
// ✓ 深拷贝：每个Part都clone一份
// msg1.parts_[0] 和 msg2.parts_[0] 是独立的对象
// 修改 msg2 不影响 msg1
```

---

### 4.2 深拷贝流程图

```
原始消息 (msg1)
    ↓
拷贝构造 AgentMessage msg2 = msg1
    ↓
1. 拷贝message_id_, context_id_, task_id_, role_
    ↓
2. 遍历 other.parts_
    ↓
3. 对每个part调用 part->clone()
   ├─ TextPart::clone() → 新TextPart对象
   ├─ FilePart::clone() → 新FilePart对象
   └─ DataPart::clone() → 新DataPart对象
    ↓
4. parts_.push_back(cloned_part)
    ↓
新消息 (msg2) - 完全独立的副本
```

---

### 4.3 多态深拷贝的关键

**问题:** `std::vector<std::unique_ptr<Part>>`如何深拷贝？

**不能直接拷贝unique_ptr:**

```cpp
// ❌ 编译错误：unique_ptr不可拷贝
parts_ = other.parts_;
```

**必须通过clone():**

```cpp
// ✓ 正确：调用虚函数clone()
for (const auto& part : other.parts_) {
    parts_.push_back(part->clone());  // Part::clone()是虚函数
}
```

---

**clone()的多态特性:**

```cpp
// 假设other.parts_包含:
// parts_[0] = TextPart("Hello")
// parts_[1] = FilePart(...)

for (const auto& part : other.parts_) {
    // part的类型是 Part* (基类指针)
    // 但调用的是派生类的clone()实现：
    //   - TextPart::clone() 如果part是TextPart
    //   - FilePart::clone() 如果part是FilePart
    parts_.push_back(part->clone());
}
```

---

## 第五部分：添加Part的方法

### 5.1 add_text_part()

```cpp
void add_text_part(const std::string& text) {
    parts_.push_back(std::make_unique<TextPart>(text));
}
```

**使用:**

```cpp
message.add_text_part("Hello, how can I help you?");
```

---

### 5.2 add_file_part()

```cpp
void add_file_part(const std::string& filename,
                  const std::string& mime_type,
                  const std::vector<uint8_t>& data) {
    parts_.push_back(std::make_unique<FilePart>(filename, mime_type, data));
}
```

**使用:**

```cpp
std::vector<uint8_t> image_data = load_image("chart.png");
message.add_file_part("chart.png", "image/png", image_data);
```

---

### 5.3 add_data_part()

```cpp
void add_data_part(const std::string& data_json) {
    parts_.push_back(std::make_unique<DataPart>(data_json));
}
```

**使用:**

```cpp
json metadata;
metadata["timestamp"] = "2026-02-05";
message.add_data_part(metadata.dump());
```

---

### 5.4 add_part() (通用)

```cpp
void add_part(std::unique_ptr<Part> part) {
    parts_.push_back(std::move(part));
}
```

**使用:**

```cpp
auto part = std::make_unique<TextPart>("Custom text");
message.add_part(std::move(part));  // 转移所有权
```

---

### 5.5 get_text() 便捷方法

```cpp
std::string get_text() const {
    for (const auto& part : parts_) {
        if (part->kind() == PartKind::Text) {
            return static_cast<const TextPart*>(part.get())->text();
        }
    }
    return "";
}
```

**作用:** 获取第一个TextPart的内容

**使用场景:** 纯文本消息快速提取

**示例:**

```cpp
std::string text = message.get_text();
std::cout << "User said: " << text << std::endl;
```

---

## 第六部分：Fluent API

### 6.1 create() 工厂方法

```cpp
static AgentMessage create() {
    AgentMessage msg;
    msg.message_id_ = "msg-" + std::to_string(std::time(nullptr));
    return msg;
}
```

**作用:** 创建带自动生成ID的消息

**示例:**

```cpp
auto message = AgentMessage::create();
// message_id_ = "msg-1738795845" (时间戳)
```

---

### 6.2 Fluent API方法

```cpp
AgentMessage& with_message_id(const std::string& id) {
    message_id_ = id;
    return *this;
}

AgentMessage& with_context_id(const std::string& id) {
    context_id_ = id;
    return *this;
}

AgentMessage& with_task_id(const std::string& id) {
    task_id_ = id;
    return *this;
}

AgentMessage& with_role(MessageRole role) {
    role_ = role;
    return *this;
}

AgentMessage& with_text(const std::string& text) {
    add_text_part(text);
    return *this;
}
```

---

### 6.3 链式调用示例

```cpp
auto message = AgentMessage::create()
    .with_context_id("ctx-123")
    .with_task_id("task-456")
    .with_role(MessageRole::User)
    .with_text("Please analyze the sales data");

// 等价于:
// AgentMessage message = AgentMessage::create();
// message.set_context_id("ctx-123");
// message.set_task_id("task-456");
// message.set_role(MessageRole::User);
// message.add_text_part("Please analyze the sales data");
```

---

文档将在Part 2继续讲解序列化、使用示例、常见问题等内容...

---

**文档版本:** v1.0 (Part 1/2)  
**最后更新:** 2026-02-05  
**作者:** AI Assistant  
**适用A2A版本:** v0.3.0
