# agent_card.hpp + .cpp 模块详解

> **模块位置**: Data Models Layer (数据模型层)  
> **头文件路径**: `a2a/include/a2a/models/agent_card.hpp` (171行)  
> **实现文件路径**: `a2a/src/models/agent_card.cpp` (241行)

---

## 第一部分：模块概述

### 1.1 模块定位和作用

`agent_card` 模块定义了**Agent的元数据卡片**，类似AI Agent的"身份证"或"简历"，描述Agent的能力、技能、提供商等信息。

**核心职责:**

- 封装Agent的基本信息（名称、描述、版本）
- 声明Agent的能力（streaming、push notifications等）
- 列举Agent的技能（AgentSkill）
- 定义支持的输入/输出模式（text, image, audio等）
- 标识Agent的提供商信息（AgentProvider）
- 提供Agent发现和选择的元数据

**解决的问题:**

- 统一Agent元数据格式
- Agent能力发现（客户端如何知道Agent支持什么？）
- 服务注册和发现
- 协议版本兼容性

**架构位置:**

```
┌─────────────────────────────────────────┐
│  Agent Registry (注册中心)               │
│  └─ list() → AgentCard[]                │
│      ↓                                  │
│  AgentCard ← 你在这里                    │
│  ├─ name, description, url              │
│  ├─ capabilities (能力)                  │
│  ├─ skills[] (技能列表)                  │
│  ├─ input_modes/output_modes            │
│  └─ provider (提供商)                    │
│      ↓                                  │
│  A2AClient 根据Card选择Agent             │
└─────────────────────────────────────────┘
```

**重要性级别:** ⭐⭐⭐⭐ (重要)  
Agent发现和描述的核心数据结构。

---

### 1.2 前置知识要求

**必须掌握:**

- C++结构体和类
- `std::vector`, `std::optional`

**推荐了解:**

- 服务注册与发现模式
- 语义版本控制

**无需了解:**

- 复杂的设计模式

---

### 1.3 模块依赖关系

**依赖关系:**

```
types.hpp (AgentTransport枚举)
    ↓
agent_card.hpp (本模块)
    ↓
agent_card.cpp (实现)
```

**下游使用:**

```
agent_card
    ↓
card_resolver.cpp (解析卡片)
    ↓
agent_registry.cpp (注册中心)
    ↓
应用层（选择Agent）
```

---

## 第二部分：核心概念和术语

### 2.1 Agent Card概念

**定义:** Agent Card是Agent的"自我介绍"，包含所有关键元数据。

**类比:**

- Web API的OpenAPI/Swagger文档
- Android App的APK manifest
- Python package的setup.py/pyproject.toml

---

### 2.2 四个核心结构

```
AgentCard (主类: Agent卡片)
├─ AgentCapabilities (能力标志)
├─ AgentSkill[] (技能列表)
└─ AgentProvider (提供商信息)
```

---

### 2.3 关键术语表

| 术语       | 英文       | 定义            | 示例             |
| ---------- | ---------- | --------------- | ---------------- |
| Card       | Agent Card | Agent元数据卡片 | Agent简历        |
| Capability | Capability | Agent的能力特性 | streaming        |
| Skill      | Skill      | Agent的具体技能 | image_generation |
| Mode       | Mode       | 输入/输出模式   | text, image      |
| Provider   | Provider   | Agent提供商     | OpenAI, Google   |

---

## 第三部分：AgentCapabilities详解

### 3.1 结构定义

```cpp
struct AgentCapabilities {
    bool streaming = false;            // 支持流式响应
    bool push_notifications = false;   // 支持推送通知
    bool task_management = true;       // 支持任务管理

    std::string to_json() const;
    static AgentCapabilities from_json(const std::string& json);
};
```

---

### 3.2 能力说明

**streaming**

- **含义**: Agent支持SSE流式响应
- **场景**: 实时打字效果、长文本生成
- **默认值**: `false`

**push_notifications**

- **含义**: Agent可主动推送通知
- **场景**: 任务完成通知、状态变更
- **默认值**: `false`

**task_management**

- **含义**: Agent支持任务管理（task.get/cancel等）
- **场景**: 长时间任务、异步处理
- **默认值**: `true`

---

### 3.3 to_json() 实现

```cpp
std::string AgentCapabilities::to_json() const {
    std::ostringstream oss;
    oss << "{"
        << "\"streaming\":" << (streaming ? "true" : "false") << ","
        << "\"pushNotifications\":" << (push_notifications ? "true" : "false") << ","
        << "\"taskManagement\":" << (task_management ? "true" : "false")
        << "}";
    return oss.str();
}
```

**输出示例:**

```json
{
  "streaming": true,
  "pushNotifications": false,
  "taskManagement": true
}
```

---

## 第四部分：AgentSkill详解

### 4.1 结构定义

```cpp
struct AgentSkill {
    std::string name;                       // 技能名称
    std::string description;                // 技能描述
    std::vector<std::string> input_modes;   // 支持的输入模式
    std::vector<std::string> output_modes;  // 支持的输出模式

    std::string to_json() const;
    static AgentSkill from_json(const std::string& json);
};
```

---

### 4.2 字段说明

**name**

- **示例**: "image_generation", "code_review", "data_analysis"

**description**

- **示例**: "Generate images from text descriptions"

**input_modes**

- **示例**: `["text"]`, `["text", "image"]`
- **常见值**: "text", "image", "audio", "video", "file"

**output_modes**

- **示例**: `["image"]`, `["text", "image"]`

---

### 4.3 使用示例

```cpp
AgentSkill skill;
skill.name = "image_generation";
skill.description = "Generate images from text prompts using DALL-E";
skill.input_modes = {"text"};
skill.output_modes = {"image"};
```

**JSON输出:**

```json
{
  "name": "image_generation",
  "description": "Generate images from text prompts using DALL-E",
  "inputModes": ["text"],
  "outputModes": ["image"]
}
```

---

## 第五部分：AgentProvider详解

### 5.1 结构定义

```cpp
struct AgentProvider {
    std::string name;                      // 提供商名称
    std::string organization;              // 组织名称
    std::optional<std::string> url;        // 提供商URL

    std::string to_json() const;
    static AgentProvider from_json(const std::string& json);
};
```

---

### 5.2 使用示例

```cpp
AgentProvider provider;
provider.name = "GPT-4";
provider.organization = "OpenAI";
provider.url = "https://openai.com";
```

**JSON输出:**

```json
{
  "name": "GPT-4",
  "organization": "OpenAI",
  "url": "https://openai.com"
}
```

---

## 第六部分：AgentCard详解

### 6.1 类定义（简化）

```cpp
class AgentCard {
public:
    AgentCard() = default;

    // 基本信息
    const std::string& name() const;
    const std::string& description() const;
    const std::string& url() const;
    const std::string& version() const;
    const std::string& protocol_version() const;

    // 可选信息
    const std::optional<std::string>& icon_url() const;
    const std::optional<std::string>& documentation_url() const;

    // 能力和技能
    const AgentCapabilities& capabilities() const;
    const std::vector<AgentSkill>& skills() const;

    // 模式
    const std::vector<std::string>& default_input_modes() const;
    const std::vector<std::string>& default_output_modes() const;

    // 传输方式
    AgentTransport preferred_transport() const;

    // 提供商
    const std::optional<AgentProvider>& provider() const;

    // Fluent API
    AgentCard& with_name(const std::string& name);
    AgentCard& with_description(const std::string& desc);
    AgentCard& with_capabilities(const AgentCapabilities& caps);
    AgentCard& with_skill(const AgentSkill& skill);
    // ... 更多

private:
    std::string name_;
    std::string description_;
    std::string url_;
    std::string version_;
    std::string protocol_version_ = "0.3.0";
    std::optional<std::string> icon_url_;
    std::optional<std::string> documentation_url_;
    AgentCapabilities capabilities_;
    std::vector<std::string> default_input_modes_ = {"text"};
    std::vector<std::string> default_output_modes_ = {"text"};
    std::vector<AgentSkill> skills_;
    AgentTransport preferred_transport_ = AgentTransport::JsonRpc;
    std::optional<AgentProvider> provider_;
};
```

---

### 6.2 成员变量详解

**基本信息（必需）**

- `name_`: Agent名称，如"CodeAssistant"
- `description_`: 简短描述
- `url_`: Agent服务URL
- `version_`: Agent版本，如"1.0.0"
- `protocol_version_`: A2A协议版本，默认"0.3.0"

**可选信息**

- `icon_url_`: Agent图标URL
- `documentation_url_`: 文档链接

**能力和技能**

- `capabilities_`: Agent能力标志
- `skills_`: Agent技能列表

**输入/输出模式**

- `default_input_modes_`: 默认输入模式，默认`["text"]`
- `default_output_modes_`: 默认输出模式，默认`["text"]`

**传输方式**

- `preferred_transport_`: 首选传输方式，默认`JsonRpc`

**提供商**

- `provider_`: Agent提供商信息

---

### 6.3 完整示例

```cpp
auto card = AgentCard::create()
    .with_name("CodeAssistant")
    .with_description("AI programming assistant")
    .with_url("https://api.example.com/code-assistant")
    .with_version("1.0.0")
    .with_capabilities(AgentCapabilities{
        .streaming = true,
        .push_notifications = false,
        .task_management = true
    })
    .with_input_mode("text")
    .with_input_mode("code")
    .with_output_mode("text")
    .with_output_mode("code")
    .with_skill(AgentSkill{
        .name = "code_review",
        .description = "Review code for bugs and improvements",
        .input_modes = {"code"},
        .output_modes = {"text"}
    })
    .with_skill(AgentSkill{
        .name = "code_generation",
        .description = "Generate code from natural language",
        .input_modes = {"text"},
        .output_modes = {"code"}
    });
```

---

## 第七部分：JSON序列化

### 7.1 完整JSON示例

```json
{
  "name": "CodeAssistant",
  "description": "AI programming assistant",
  "url": "https://api.example.com/code-assistant",
  "version": "1.0.0",
  "protocolVersion": "0.3.0",
  "capabilities": {
    "streaming": true,
    "pushNotifications": false,
    "taskManagement": true
  },
  "defaultInputModes": ["text", "code"],
  "defaultOutputModes": ["text", "code"],
  "skills": [
    {
      "name": "code_review",
      "description": "Review code for bugs and improvements",
      "inputModes": ["code"],
      "outputModes": ["text"]
    },
    {
      "name": "code_generation",
      "description": "Generate code from natural language",
      "inputModes": ["text"],
      "outputModes": ["code"]
    }
  ],
  "preferredTransport": "jsonrpc",
  "iconUrl": "https://example.com/icon.png",
  "documentationUrl": "https://docs.example.com",
  "provider": {
    "name": "ExampleAI",
    "organization": "Example Corp",
    "url": "https://example.com"
  }
}
```

---

## 第八部分：使用示例

### 8.1 创建AI助手Card

```cpp
AgentCapabilities caps;
caps.streaming = true;
caps.task_management = true;

auto card = AgentCard::create()
    .with_name("ChatAssistant")
    .with_description("General purpose AI chat assistant")
    .with_url("https://api.example.com/chat")
    .with_version("2.5.0")
    .with_capabilities(caps)
    .with_skill(AgentSkill{
        .name = "conversation",
        .description = "Natural language conversation",
        .input_modes = {"text"},
        .output_modes = {"text"}
    });
```

---

### 8.2 注册Agent到注册中心

```cpp
// Agent启动时注册自己
AgentRegistry registry("https://registry.example.com");

auto my_card = AgentCard::create()
    .with_name("MyAgent")
    .with_description("My custom agent")
    .with_url("https://my-agent.example.com")
    .with_version("1.0.0");

registry.register_agent(my_card);
```

---

### 8.3 客户端发现Agent

```cpp
// 客户端查询可用Agent
A2AClient client;
std::vector<AgentCard> agents = client.list_agents();

// 选择支持流式的Agent
for (const auto& card : agents) {
    if (card.capabilities().streaming) {
        std::cout << "Found streaming agent: " << card.name() << std::endl;
    }
}
```

---

## 第九部分：常见问题

### 9.1 常见错误

#### 错误1: 技能输入/输出模式不匹配

```cpp
// ❌ 错误：技能支持image输出，但Agent默认输出只有text
card.set_default_output_modes({"text"});
card.add_skill(AgentSkill{
    .name = "image_gen",
    .output_modes = {"image"}  // 不匹配！
});

// ✓ 正确：确保默认模式包含所有技能使用的模式
card.add_output_mode("text");
card.add_output_mode("image");
```

---

## 第十部分：面试八股文

### 10.1 基础概念题

**Q1: AgentCard包含哪些主要信息？**

A:

1. 基本信息（name, description, url, version）
2. 能力标志（capabilities）
3. 技能列表（skills）
4. 输入/输出模式（input/output modes）
5. 提供商信息（provider）

---

### 10.2 设计题

**Q1: 为什么需要AgentCard？**

A:

- **服务发现**: 客户端如何知道有哪些Agent可用？
- **能力匹配**: 客户端如何选择合适的Agent？
- **版本兼容**: 如何确保协议兼容性？

---

## 第十一部分：参考资料

### 11.1 相关代码

- **头文件:** `a2a/include/a2a/models/agent_card.hpp`
- **实现文件:** `a2a/src/models/agent_card.cpp`
- **使用示例:** `a2a/src/examples/agent_registry.cpp`

### 11.2 进一步阅读

- 服务注册与发现
- OpenAPI规范
- 语义版本控制

---

**文档版本:** v1.0  
**最后更新:** 2026-02-05  
**作者:** AI Assistant  
**适用A2A版本:** v0.3.0
