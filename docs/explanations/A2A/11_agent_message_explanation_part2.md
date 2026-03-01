# agent_message.hpp + .cpp 模块详解 (Part 2)

> 续前文 [Part 1](./11_agent_message_explanation_part1.md)  
> 本部分讲解序列化、使用示例、常见问题等

---

## 第七部分：序列化实现

### 7.1 to_json() 实现

```cpp
std::string AgentMessage::to_json() const {
    std::ostringstream oss;
    oss << "{";

    // 1. 必需字段
    oss << "\"messageId\":\"" << message_id_ << "\",";
    oss << "\"role\":\"" << to_string(role_) << "\"";

    // 2. 可选字段
    if (context_id_.has_value()) {
        oss << ",\"contextId\":\"" << *context_id_ << "\"";
    }

    if (task_id_.has_value()) {
        oss << ",\"taskId\":\"" << *task_id_ << "\"";
    }

    // 3. Parts数组
    oss << ",\"parts\":[";
    for (size_t i = 0; i < parts_.size(); ++i) {
        if (i > 0) oss <<",";
        oss << parts_[i]->to_json();  // 调用Part的to_json()
    }
    oss << "]";

    oss << "}";
    return oss.str();
}
```

---

**输出示例:**

```json
{
  "messageId": "msg-1738795845",
  "role": "User",
  "contextId": "ctx-123",
  "taskId": "task-456",
  "parts": [
    { "kind": "text", "text": "Please analyze this image" },
    {
      "kind": "file",
      "file": {
        "filename": "chart.png",
        "mimeType": "image/png",
        "data": "..."
      }
    }
  ]
}
```

---

### 7.2 from_json() 实现

```cpp
AgentMessage AgentMessage::from_json(const std::string& json) {
    AgentMessage msg;

    // 1. 提取messageId
    size_t msg_id_pos = json.find("\"messageId\":");
    if (msg_id_pos != std::string::npos) {
        size_t start = json.find("\"", msg_id_pos + 12) + 1;
        size_t end = json.find("\"", start);
        msg.message_id_ = json.substr(start, end - start);
    }

    // 2. 提取role
    size_t role_pos = json.find("\"role\":");
    if (role_pos != std::string::npos) {
        size_t start = json.find("\"", role_pos + 7) + 1;
        size_t end = json.find("\"", start);
        std::string role_str = json.substr(start, end - start);
        msg.role_ = message_role_from_string(role_str);
    }

    // 3. 提取contextId (可选)
    size_t ctx_id_pos = json.find("\"contextId\":");
    if (ctx_id_pos != std::string::npos) {
        size_t start = json.find("\"", ctx_id_pos + 12) + 1;
        size_t end = json.find("\"", start);
        msg.context_id_ = json.substr(start, end - start);
    }

    // 4. 提取taskId (可选)
    size_t task_id_pos = json.find("\"taskId\":");
    if (task_id_pos != std::string::npos) {
        size_t start = json.find("\"", task_id_pos + 9) + 1;
        size_t end = json.find("\"", start);
        msg.task_id_ = json.substr(start, end - start);
    }

    // 5. 提取parts数组
    size_t parts_pos = json.find("\"parts\":[");
    if (parts_pos != std::string::npos) {
        size_t array_start = parts_pos + 9;
        size_t array_end = json.find("]", array_start);
        std::string parts_json = json.substr(array_start, array_end - array_start);

        // 解析每个part
        int brace_count = 0;
        size_t part_start = 0;

        for (size_t i = 0; i < parts_json.length(); ++i) {
            if (parts_json[i] == '{') {
                if (brace_count == 0) part_start = i;
                brace_count++;
            } else if (parts_json[i] == '}') {
                brace_count--;
                if (brace_count == 0) {
                    // 提取一个完整的Part JSON
                    std::string part_json = parts_json.substr(part_start, i - part_start + 1);
                    auto part = Part::from_json(part_json);
                    if (part) {
                        msg.parts_.push_back(std::move(part));
                    }
                }
            }
        }
    }

    return msg;
}
```

---

**解析流程:**

```
JSON字符串
    ↓
提取messageId, role
    ↓
提取可选字段 (contextId, taskId)
    ↓
定位 "parts":[...]
    ↓
遍历数组，用大括号计数识别每个Part对象边界
    ↓
对每个Part JSON调用 Part::from_json()
    ↓
返回完整AgentMessage
```

---

## 第八部分：使用示例

### 8.1 简单文本消息

```cpp
// 用户发送问题
auto message = AgentMessage::create()
    .with_context_id("ctx-123")
    .with_role(MessageRole::User)
    .with_text("What is the weather today?");

// 序列化发送
std::string json = message.to_json();
client.send_message(json);
```

---

### 8.2 多模态消息（文本+图片）

```cpp
// 用户上传图片并附带问题
auto message = AgentMessage::create()
    .with_context_id("ctx-456")
    .with_role(MessageRole::User)
    .with_text("Please analyze this sales chart");

// 添加图片
std::vector<uint8_t> chart_data = load_file("sales_chart.png");
message.add_file_part("sales_chart.png", "image/png", chart_data);

// 添加metadata
json metadata;
metadata["chart_type"] = "bar";
metadata["period"] = "Q1-2026";
message.add_data_part(metadata.dump());

// 发送
client.send_message(message.to_json());
```

---

### 8.3 Agent响应消息

```cpp
// Agent生成回复
auto response = AgentMessage::create()
    .with_context_id("ctx-456")  // 相同上下文
    .with_task_id("task-001")    // 关联任务
    .with_role(MessageRole::Assistant);

// 添加文本回复
response.add_text_part("Based on the chart, sales increased 25% in Q1.");

// 添加生成的报告
std::string report_content = generate_report();
std::vector<uint8_t> report_data(report_content.begin(), report_content.end());
response.add_file_part("analysis_report.pdf", "application/pdf", report_data);

return response;
```

---

### 8.4 消息拷贝

```cpp
// 原始消息
AgentMessage original;
original.add_text_part("Hello");
original.add_file_part("file.txt", "text/plain", file_data);

// 深拷贝
AgentMessage copy = original;

// 修改副本不影响原始
copy.add_text_part("Additional text");

std::cout << "Original parts count: " << original.parts().size() << std::endl;  // 2
std::cout << "Copy parts count: " << copy.parts().size() << std::endl;          // 3
```

---

### 8.5 提取消息内容

```cpp
void process_message(const AgentMessage& message) {
    std::cout << "Message ID: " << message.message_id() << std::endl;
    std::cout << "Role: " << to_string(message.role()) << std::endl;

    if (message.context_id().has_value()) {
        std::cout << "Context: " << *message.context_id() << std::endl;
    }

    // 遍历所有parts
    for (const auto& part : message.parts()) {
        switch (part->kind()) {
            case PartKind::Text:
                std::cout << "Text: "
                         << static_cast<const TextPart*>(part.get())->text()
                         << std::endl;
                break;

            case PartKind::File:
                std::cout << "File: "
                         << static_cast<const FilePart*>(part.get())->filename()
                         << std::endl;
                break;

            case PartKind::Data:
                std::cout << "Data: "
                         << static_cast<const DataPart*>(part.get())->data_json()
                         << std::endl;
                break;
        }
    }
}
```

---

### 8.6 流式消息组装

```cpp
// SSE流式接收Assistant响应
AgentMessage response = AgentMessage::create()
    .with_role(MessageRole::Assistant);

std::string accumulated_text;

client.send_message_streaming(request, [&](const std::string& event) {
    json event_data = json::parse(event);

    if (event_data["event"] == "content") {
        accumulated_text += event_data["text"].get<std::string>();
    }
    else if (event_data["event"] == "done") {
        response.add_text_part(accumulated_text);
        response.set_message_id(event_data["messageId"]);
    }
});
```

---

## 第九部分：常见问题和陷阱

### 9.1 常见错误

#### 错误1: 忘记深拷贝

```cpp
// ❌ 错误：vector的默认拷贝是浅拷贝unique_ptr（编译错误）
// AgentMessage默认拷贝构造会编译失败，因为unique_ptr不可拷贝

// 如果没有自定义拷贝构造函数：
// AgentMessage msg2 = msg1;  // 编译错误！

// ✓ 正确：我们实现了深拷贝
AgentMessage msg2 = msg1;  // 调用自定义拷贝构造
```

---

#### 错误2: 移动后使用

```cpp
AgentMessage msg1;
msg1.add_text_part("Hello");

AgentMessage msg2 = std::move(msg1);  // 移动

// ❌ 错误：msg1已被移动，处于有效但未定义状态
std::cout << msg1.parts().size();  // 不安全！

// ✓ 正确：只使用msg2
std::cout << msg2.parts().size();
```

---

#### 错误3: Part类型转换未检查

```cpp
// ❌ 危险：不检查类型直接转换
for (const auto& part : message.parts()) {
    auto* text_part = static_cast<TextPart*>(part.get());
    std::cout << text_part->text();  // 如果不是TextPart会崩溃！
}

// ✓ 正确：先检查类型
for (const auto& part : message.parts()) {
    if (part->kind() == PartKind::Text) {
        auto* text_part = static_cast<TextPart*>(part.get());
        std::cout << text_part->text();
    }
}
```

---

### 9.2 性能陷阱

#### 陷阱1: 不必要的拷贝

```cpp
// ⚠️ 低效：拷贝整个消息（包括深拷贝Parts）
void process(AgentMessage message) {  // 按值传递
    // ...
}

// ✓ 高效：按const引用传递
void process(const AgentMessage& message) {
    // ...
}
```

---

#### 陷阱2: 频繁序列化

```cpp
// ⚠️ 低效：多次序列化同一消息
for (int i = 0; i < 100; ++i) {
    std::string json = message.to_json();
    log(json);
}

// ✓ 优化：缓存JSON
std::string json = message.to_json();
for (int i = 0; i < 100; ++i) {
    log(json);
}
```

---

## 第十部分：设计模式总结

### 10.1 组合模式 (Composite Pattern)

**定义:** AgentMessage包含多个Part，统一处理

```cpp
class AgentMessage {
    std::vector<std::unique_ptr<Part>> parts_;  // 组合
};
```

**优点:**

- 统一处理不同类型的Part
- 灵活添加新Part类型
- 支持复杂的消息结构

---

### 10.2 原型模式 (Prototype Pattern)

**定义:** 通过clone()深拷贝Part对象

```cpp
for (const auto& part : other.parts_) {
    parts_.push_back(part->clone());  // 原型模式
}
```

**优点:**

- 多态深拷贝
- 避免对象切片
- 每个Part类型自己实现clone逻辑

---

### 10.3 Builder模式 (Builder Pattern)

**定义:** Fluent API逐步构建消息

```cpp
auto message = AgentMessage::create()
    .with_context_id("ctx-123")
    .with_text("Hello");
```

**优点:**

- 代码可读性强
- 支持链式调用
- 避免过多构造函数参数

---

## 第十一部分：测试和调试

### 11.1 单元测试

```cpp
#include <gtest/gtest.h>
#include "a2a/models/agent_message.hpp"

// 测试1: 深拷贝
TEST(AgentMessageTest, DeepCopy) {
    AgentMessage original;
    original.add_text_part("Hello");
    original.add_file_part("file.txt", "text/plain", {1, 2, 3});

    AgentMessage copy = original;

    // 验证独立性
    copy.add_text_part("World");
    EXPECT_EQ(original.parts().size(), 2);
    EXPECT_EQ(copy.parts().size(), 3);
}

// 测试2: Fluent API
TEST(AgentMessageTest, FluentAPI) {
    auto message = AgentMessage::create()
        .with_context_id("ctx-123")
        .with_role(MessageRole::User)
        .with_text("Test");

    EXPECT_TRUE(message.context_id().has_value());
    EXPECT_EQ(*message.context_id(), "ctx-123");
    EXPECT_EQ(message.role(), MessageRole::User);
    EXPECT_EQ(message.parts().size(), 1);
}

// 测试3: 序列化
TEST(AgentMessageTest, Serialization) {
    auto message = AgentMessage::create()
        .with_message_id("msg-001")
        .with_role(MessageRole::Assistant)
        .with_text("Response");

    std::string json = message.to_json();

    EXPECT_NE(json.find("\"messageId\":\"msg-001\""), std::string::npos);
    EXPECT_NE(json.find("\"role\":\"Assistant\""), std::string::npos);
    EXPECT_NE(json.find("\"parts\":["), std::string::npos);
}

// 测试4: get_text()
TEST(AgentMessageTest, GetText) {
    AgentMessage message;
    message.add_text_part("First text");
    message.add_file_part("file.txt", "text/plain", {});
    message.add_text_part("Second text");

    // get_text()返回第一个TextPart
    EXPECT_EQ(message.get_text(), "First text");
}
```

---

## 第十二部分：面试八股文

### 12.1 设计模式题

**Q1: AgentMessage使用了哪些设计模式？**

A:

1. **组合模式**: 包含多个Part对象
2. **原型模式**: Part::clone()实现深拷贝
3. **Builder模式**: Fluent API链式调用

---

### 12.2 C++特性题

**Q1: 为什么需要自定义拷贝构造函数？**

A:

- `std::vector<std::unique_ptr<Part>>`包含不可拷贝的unique_ptr
- 默认拷贝构造会编译失败
- 需要自定义实现深拷贝（调用Part::clone()）

---

**Q2: 移动构造为什么可以用default？**

A:

- 所有成员都支持移动（string, optional, vector, unique_ptr）
- 编译器生成的默认移动构造已经正确
- unique_ptr自动转移所有权

---

### 12.3 实战题

**Q1: 如何实现消息历史记录？**

A:

```cpp
class MessageHistory {
    std::vector<AgentMessage> messages_;

public:
    void add_message(const AgentMessage& msg) {
        messages_.push_back(msg);  // 深拷贝
    }

    const std::vector<AgentMessage>& get_messages() const {
        return messages_;
    }
};
```

---

**Q2: 如何实现消息去重？**

A:

```cpp
std::set<std::string> seen_ids;

bool is_duplicate(const AgentMessage& msg) {
    if (seen_ids.count(msg.message_id()) > 0) {
        return true;
    }
    seen_ids.insert(msg.message_id());
    return false;
}
```

---

## 第十三部分：与其他模块的关系

### 13.1 上游依赖

```
types.hpp (MessageRole)
    ↓
message_part.hpp (Part及派生类)
    ↓
agent_message.hpp
```

---

### 13.2 下游使用

```
agent_message
    ↓
message_send_params.cpp
    ↓
a2a_client.cpp
    ↓
实际应用
```

---

## 第十四部分：参考资料

### 14.1 相关代码

- **头文件:** `a2a/include/a2a/models/agent_message.hpp`
- **实现文件:** `a2a/src/models/agent_message.cpp`
- **使用示例:** `a2a/src/client/a2a_client.cpp`

### 14.2 进一步阅读

- 组合模式详解
- C++深拷贝vs浅拷贝
- unique_ptr所有权管理

---

**文档版本:** v1.0 (Part 2/2 - Complete)  
**最后更新:** 2026-02-05  
**作者:** AI Assistant  
**适用A2A版本:** v0.3.0

---

## 系列文档索引

1. [Part 1: 结构、深拷贝、组合模式](./11_agent_message_explanation_part1.md)
2. **Part 2: 序列化、使用示例、常见问题** (本文档)
