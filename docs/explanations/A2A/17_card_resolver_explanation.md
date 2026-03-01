# card_resolver.hpp + .cpp 模块详解

> **模块位置**: Client Layer (客户端层)  
> **头文件路径**: `a2a/include/a2a/client/card_resolver.hpp` (49行)  
> **实现文件路径**: `a2a/src/client/card_resolver.cpp` (74行)

---

## 第一部分：模块概述

### 1.1 模块定位和作用

`card_resolver` 模块实现了**Agent Card解析器**，负责从Agent服务的标准路径获取AgentCard元数据。

**核心职责:**

- 从标准路径`/.well-known/agent-card.json`获取Agent Card
- 解析JSON为AgentCard对象
- 错误处理和异常转换

**解决的问题:**

- 自动发现Agent能力
- 统一Agent Card获取方式
- 遵循`.well-known`标准

**架构位置:**

```
┌─────────────────────────────────────────┐
│  应用程序                                │
│      ↓                                  │
│  A2ACardResolver ← 你在这里              │
│  └─ get_agent_card()                    │
│      ↓                                  │
│  HTTP GET /.well-known/agent-card.json  │
│      ↓                                  │
│  Agent服务返回AgentCard JSON             │
│      ↓                                  │
│  解析为AgentCard对象                     │
└─────────────────────────────────────────┘
```

**重要性级别:** ⭐⭐⭐ (中等重要)  
Agent发现和能力查询的辅助工具。

---

### 1.2 前置知识要求

**必须掌握:**

- C++ PIMPL模式
- HTTP GET请求
- 前面讲过的：
  - `agent_card` (AgentCard)
  - `http_client` (HttpClient)

**推荐了解:**

- `.well-known`标准（RFC 8615）

---

### 1.3 模块依赖关系

**依赖关系:**

```
agent_card.hpp (AgentCard)
    ↓
http_client.hpp (HttpClient)
    ↓
card_resolver.hpp (本模块)
    ↓
card_resolver.cpp (实现)
```

**下游使用:**

```
card_resolver
    ↓
应用程序（Agent发现）
```

---

## 第二部分：核心概念和术语

### 2.1 .well-known标准

**定义:** RFC 8615定义的标准路径，用于发布服务元数据

**常见用途:**

- `/.well-known/openid-configuration` - OpenID配置
- `/.well-known/security.txt` - 安全联系方式
- `/.well-known/agent-card.json` - A2A Agent元数据

**好处:**

- 统一发现机制
- 无需额外配置
- 自动化工具支持

---

### 2.2 Agent Card获取流程

```
应用程序
    ↓
A2ACardResolver("https://agent.example.com")
    ↓
HTTP GET https://agent.example.com/.well-known/agent-card.json
    ↓
Agent服务返回JSON
    ↓
解析为AgentCard对象
    ↓
应用程序使用AgentCard（检查能力、技能等）
```

---

### 2.3 关键术语表

| 术语        | 英文       | 定义           | 使用场景  |
| ----------- | ---------- | -------------- | --------- |
| 解析器      | Resolver   | 获取并解析资源 | Agent发现 |
| .well-known | Well-known | 标准元数据路径 | 服务发现  |
| Card        | Agent Card | Agent元数据    | 能力查询  |

---

## 第三部分：类接口详解

### 3.1 完整定义

```cpp
class A2ACardResolver {
public:
    // 构造函数
    explicit A2ACardResolver(
        const std::string& base_url,
        const std::string& agent_card_path = "/.well-known/agent-card.json"
    );

    ~A2ACardResolver();

    // 禁止拷贝，允许移动
    A2ACardResolver(const A2ACardResolver&) = delete;
    A2ACardResolver& operator=(const A2ACardResolver&) = delete;
    A2ACardResolver(A2ACardResolver&&) noexcept;
    A2ACardResolver& operator=(A2ACardResolver&&) noexcept;

    // 获取Agent Card
    AgentCard get_agent_card();

    // 获取完整URL
    std::string get_agent_card_url() const;

private:
    class Impl;
    std::unique_ptr<Impl> impl_;
};
```

---

### 3.2 构造函数

```cpp
explicit A2ACardResolver(
    const std::string& base_url,
    const std::string& agent_card_path = "/.well-known/agent-card.json"
);
```

**参数:**

- `base_url`: Agent服务的基础URL
- `agent_card_path`: Agent Card路径（默认标准路径）

**示例:**

```cpp
// 使用默认路径
A2ACardResolver resolver("https://agent.example.com");

// 自定义路径
A2ACardResolver resolver2("https://agent.example.com", "/api/agent-info");
```

---

### 3.3 get_agent_card() - 获取Card

```cpp
AgentCard get_agent_card();
```

**功能:** 发送HTTP GET请求获取并解析AgentCard

**返回:** `AgentCard`对象

**异常:**

- HTTP请求失败
- JSON解析失败

**使用场景:**

- 应用启动时发现Agent
- 检查Agent能力
- 选择合适的Agent

---

### 3.4 get_agent_card_url() - 获取URL

```cpp
std::string get_agent_card_url() const;
```

**功能:** 返回完整的Agent Card URL

**示例输出:**

```
https://agent.example.com/.well-known/agent-card.json
```

---

## 第四部分：实现详解

### 4.1 PIMPL实现

```cpp
class A2ACardResolver::Impl {
public:
    Impl(const std::string& base_url, const std::string& agent_card_path)
        : base_url_(base_url)
        , agent_card_path_(agent_card_path)
        , http_client_() {

        // 1. 去除base_url末尾的'/'
        if (base_url_.back() == '/') {
            base_url_.pop_back();
        }

        // 2. 构造完整URL
        if (agent_card_path_.front() != '/') {
            agent_card_url_ = base_url_ + "/" + agent_card_path_;
        } else {
            agent_card_url_ = base_url_ + agent_card_path_;
        }
    }

    std::string base_url_;
    std::string agent_card_path_;
    std::string agent_card_url_;  // 拼接后的完整URL
    HttpClient http_client_;
};
```

**URL拼接逻辑:**

```
输入:
  base_url = "https://agent.example.com"
  agent_card_path = "/.well-known/agent-card.json"

处理:
  1. 去除base_url末尾'/' (如果有)
  2. 检查agent_card_path是否以'/'开头
  3. 拼接

输出:
  agent_card_url_ = "https://agent.example.com/.well-known/agent-card.json"
```

---

### 4.2 get_agent_card() 实现

```cpp
AgentCard A2ACardResolver::get_agent_card() {
    try {
        // 1. 发送GET请求
        auto response = impl_->http_client_.get(impl_->agent_card_url_);

        // 2. 检查HTTP状态
        if (!response.is_success()) {
            throw A2AException(
                "Failed to fetch agent card: HTTP " + std::to_string(response.status_code),
                ErrorCode::InternalError
            );
        }

        // 3. 解析JSON
        AgentCard card = AgentCard::from_json(response.body);

        return card;

    } catch (const A2AException&) {
        throw;  // 重新抛出A2AException
    } catch (const std::exception& e) {
        // 其他异常转换为A2AException
        throw A2AException(
            std::string("Failed to get agent card: ") + e.what(),
            ErrorCode::InternalError
        );
    }
}
```

**流程:**

```
发送HTTP GET
    ↓
检查status_code
    ↓
解析response.body
    ↓
返回AgentCard
```

**错误处理:**

- HTTP错误 → A2AException
- JSON解析错误 → A2AException

---

## 第五部分：使用示例

### 5.1 基本用法

```cpp
#include <a2a/client/card_resolver.hpp>

try {
    // 创建resolver
    A2ACardResolver resolver("https://agent.example.com");

    // 获取Agent Card
    AgentCard card = resolver.get_agent_card();

    // 使用Card信息
    std::cout << "Agent Name: " << card.name() << std::endl;
    std::cout << "Description: " << card.description() << std::endl;
    std::cout << "Version: " << card.version() << std::endl;

    // 检查能力
    if (card.capabilities().streaming) {
        std::cout << "Supports streaming!" << std::endl;
    }

} catch (const A2AException& e) {
    std::cerr << "Failed to get agent card: " << e.what() << std::endl;
}
```

---

### 5.2 探索Agent技能

```cpp
A2ACardResolver resolver("https://agent.example.com");
AgentCard card = resolver.get_agent_card();

std::cout << "Available skills:" << std::endl;
for (const auto& skill : card.skills()) {
    std::cout << "- " << skill.name << ": " << skill.description << std::endl;
    std::cout << "  Input: ";
    for (const auto& mode : skill.input_modes) {
        std::cout << mode << " ";
    }
    std::cout << std::endl;
}
```

**输出示例:**

```
Available skills:
- code_review: Review code for bugs
  Input: code
- image_generation: Generate images from text
  Input: text
```

---

### 5.3 选择合适的Agent

```cpp
std::vector<std::string> agent_urls = {
    "https://agent1.example.com",
    "https://agent2.example.com",
    "https://agent3.example.com"
};

// 查找支持图片生成的Agent
for (const auto& url : agent_urls) {
    try {
        A2ACardResolver resolver(url);
        AgentCard card = resolver.get_agent_card();

        for (const auto& skill : card.skills()) {
            if (skill.name == "image_generation") {
                std::cout << "Found image generation agent: " << url << std::endl;
                return url;
            }
        }
    } catch (const A2AException& e) {
        std::cerr << "Failed to query " << url << ": " << e.what() << std::endl;
    }
}
```

---

### 5.4 缓存Agent Card

```cpp
class AgentDiscovery {
private:
    std::map<std::string, AgentCard> card_cache_;

public:
    AgentCard get_card(const std::string& agent_url) {
        // 检查缓存
        if (card_cache_.count(agent_url)) {
            return card_cache_[agent_url];
        }

        // 获取并缓存
        A2ACardResolver resolver(agent_url);
        AgentCard card = resolver.get_agent_card();
        card_cache_[agent_url] = card;

        return card;
    }
};
```

---

### 5.5 自定义路径

```cpp
// 使用非标准路径
A2ACardResolver resolver(
    "https://custom-agent.example.com",
    "/api/v1/agent-info"
);

std::string full_url = resolver.get_agent_card_url();
// 输出: https://custom-agent.example.com/api/v1/agent-info

AgentCard card = resolver.get_agent_card();
```

---

## 第六部分：常见问题

### 6.1 常见错误

#### 错误1: CORS问题（浏览器环境）

```
问题：浏览器中无法访问Agent Card
原因：跨域策略
解决：Agent服务需配置CORS头
```

**Agent服务配置:**

```
Access-Control-Allow-Origin: *
Access-Control-Allow-Methods: GET
```

---

#### 错误2: URL拼接错误

```cpp
// ❌ 错误：重复的斜杠
A2ACardResolver resolver("https://agent.example.com/", "/.well-known/agent-card.json");
// 结果: https://agent.example.com/.well-known/agent-card.json (正确，已处理)

// ✓ 实现已自动处理这种情况
```

---

## 第七部分：Agent Card示例

### 7.1 标准Agent Card JSON

```json
{
  "name": "CodeAssistant",
  "description": "AI programming assistant",
  "url": "https://agent.example.com",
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
      "description": "Review code for bugs",
      "inputModes": ["code"],
      "outputModes": ["text"]
    }
  ],
  "preferredTransport": "jsonrpc"
}
```

---

## 第八部分：测试

### 8.1 单元测试

```cpp
#include <gtest/gtest.h>
#include "a2a/client/card_resolver.hpp"

// Mock HTTP服务器
class MockHttpServer {
    // ...返回预定义的Agent Card JSON
};

TEST(CardResolverTest, GetAgentCard) {
    MockHttpServer server;
    server.start(8080);
    server.set_response(R"(
        {
            "name": "TestAgent",
            "description": "Test",
            "url": "http://localhost:8080",
            "version": "1.0.0",
            "protocolVersion": "0.3.0"
        }
    )");

    A2ACardResolver resolver("http://localhost:8080");
    AgentCard card = resolver.get_agent_card();

    EXPECT_EQ(card.name(), "TestAgent");
    EXPECT_EQ(card.version(), "1.0.0");
}

TEST(CardResolverTest, URLConstruction) {
    A2ACardResolver resolver("https://example.com");
    EXPECT_EQ(resolver.get_agent_card_url(),
              "https://example.com/.well-known/agent-card.json");
}
```

---

## 第九部分：面试八股文

### 9.1 基础概念题

**Q1: .well-known路径的作用？**

A:

- RFC 8615定义的标准
- 用于发布服务元数据
- 统一的发现机制

---

### 9.2 设计题

**Q1: 为什么需要CardResolver？**

A:

- **自动发现**: 应用无需硬编码Agent信息
- **标准化**: 遵循.well-known标准
- **解耦**: Agent信息与应用代码分离

---

### 9.3 实战题

**Q1: 如何实现Agent注册中心？**

A:

```cpp
class AgentRegistry {
    std::vector<std::string> agent_urls_;

public:
    std::vector<AgentCard> discover_agents() {
        std::vector<AgentCard> cards;

        for (const auto& url : agent_urls_) {
            try {
                A2ACardResolver resolver(url);
                cards.push_back(resolver.get_agent_card());
            } catch (...) {
                // 跳过失败的Agent
            }
        }

        return cards;
    }
};
```

---

## 第十部分：参考资料

### 10.1 相关代码

- **头文件:** `a2a/include/a2a/client/card_resolver.hpp`
- **实现文件:** `a2a/src/client/card_resolver.cpp`

### 10.2 进一步阅读

- RFC 8615 - Well-Known URIs
- Agent Card规范
- 服务发现模式

---

**文档版本:** v1.0  
**最后更新:** 2026-02-05  
**作者:** AI Assistant  
**适用A2A版本:** v0.3.0

---

## Client Layer 完成标记 ✅

**恭喜！Client Layer（16-17）全部完成:** 16. a2a_client ✅ 17. **card_resolver ✅** (本模块)

**已完成的层:**

- ✅ Core Layer (1-7)
- ✅ Data Models Layer (8-15)
- ✅ Client Layer (16-17)

**下一阶段:** Server Layer (task_manager, task_store, memory_task_store)
