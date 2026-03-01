# qwen_client.hpp 模块详解

> **模块位置**: Examples & Extensions Layer (示例与扩展层)  
> **头文件路径**: `a2a/include/a2a/examples/qwen_client.hpp` (133行)  
> **实现方式**: Header-only

---

## 第一部分：模块概述

### 1.1 模块定位和作用

`qwen_client` 模块封装了**阿里百炼通义千问API**，提供简单易用的接口调用大语言模型，展示如何将A2A Agent与真实AI模型集成。

**核心职责:**

- 调用通义千问API
- 构造请求JSON
- 解析响应内容
- 错误处理

**解决的问题:**

- 简化AI模型调用
- 统一API接口
- 错误处理封装

**架构位置:**

```
┌─────────────────────────────────────────┐
│  A2A Agent (业务逻辑)                    │
│      ↓                                  │
│  QwenClient ← 你在这里                   │
│  ├─ chat() (调用AI)                     │
│  ├─ 构造请求JSON                         │
│  └─ 解析响应                             │
│      ↓                                  │
│  HTTP POST (libcurl)                    │
│      ↓                                  │
│  阿里百炼API                             │
└─────────────────────────────────────────┘
```

**重要性级别:** ⭐⭐⭐ (实用)  
展示如何对接真实AI模型。

---

### 1.2 前置知识要求

**必须掌握:**

- libcurl HTTP客户端
- nlohmann/json
- 通义千问API文档

**推荐了解:**

- Bearer Token认证
- OpenAI兼容API格式

---

## 第二部分：核心概念和术语

### 2.1 通义千问API格式

**请求格式:**

```json
{
  "model": "qwen-plus",
  "input": {
    "messages": [
      { "role": "system", "content": "你是一个助手" },
      { "role": "user", "content": "你好" }
    ]
  },
  "parameters": {
    "result_format": "message"
  }
}
```

**响应格式:**

```json
{
  "output": {
    "choices": [
      {
        "message": {
          "role": "assistant",
          "content": "你好！有什么可以帮助你的吗？"
        }
      }
    ]
  }
}
```

---

### 2.2 Bearer Token认证

```
Authorization: Bearer sk-xxxxxxxxxxxxx
```

---

## 第三部分：QwenClient类详解

### 3.1 类定义

```cpp
class QwenClient {
public:
    explicit QwenClient(const std::string& api_key,
                       const std::string& model = "qwen-plus");
    ~QwenClient();

    std::string chat(const std::string& system_prompt,
                    const std::string& user_message);

private:
    static size_t write_callback(void* contents, size_t size, size_t nmemb, void* userp);
    std::string send_post_request(const std::string& data);

    std::string api_key_;
    std::string model_;
    std::string api_url_;
};
```

---

### 3.2 构造和析构

```cpp
explicit QwenClient(const std::string& api_key,
                   const std::string& model = "qwen-plus")
    : api_key_(api_key)
    , model_(model)
    , api_url_("https://dashscope.aliyuncs.com/api/v1/services/aigc/text-generation/generation") {
    curl_global_init(CURL_GLOBAL_DEFAULT);
}

~QwenClient() {
    curl_global_cleanup();
}
```

**参数:**

- `api_key`: 阿里百炼API密钥
- `model`: 模型名称（如"qwen-plus", "qwen-turbo", "qwen-max"）

---

### 3.3 chat() - 调用AI模型

```cpp
std::string chat(const std::string& system_prompt,
                const std::string& user_message) {
    // 1. 构造请求JSON
    json request_body = {
        {"model", model_},
        {"input", {
            {"messages", json::array({
                {{"role", "system"}, {"content", system_prompt}},
                {{"role", "user"}, {"content", user_message}}
            })}
        }},
        {"parameters", {
            {"result_format", "message"}
        }}
    };

    std::string request_str = request_body.dump();

    // 2. 发送HTTP请求
    std::string response = send_post_request(request_str);

    // 3. 解析响应
    try {
        json response_json = json::parse(response);

        // 4. 检查错误
        if (response_json.contains("code")) {
            std::string error_msg = "API Error: " +
                response_json.value("message", "Unknown error");
            throw std::runtime_error(error_msg);
        }

        // 5. 提取回复内容
        if (response_json.contains("output") &&
            response_json["output"].contains("choices") &&
            !response_json["output"]["choices"].empty()) {

            auto& choice = response_json["output"]["choices"][0];
            if (choice.contains("message") &&
                choice["message"].contains("content")) {
                return choice["message"]["content"].get<std::string>();
            }
        }

        throw std::runtime_error("Invalid response format");

    } catch (const json::exception& e) {
        throw std::runtime_error(std::string("JSON parse error: ") + e.what());
    }
}
```

**流程:**

```
构造请求 → 发送HTTP → 解析响应 → 提取内容
```

---

### 3.4 send_post_request() - 发送POST请求

```cpp
std::string send_post_request(const std::string& data) {
    CURL* curl = curl_easy_init();
    if (!curl) {
        throw std::runtime_error("Failed to initialize CURL");
    }

    std::string response_data;

    // 设置请求头
    struct curl_slist* headers = nullptr;
    headers = curl_slist_append(headers, "Content-Type: application/json");
    std::string auth_header = "Authorization: Bearer " + api_key_;
    headers = curl_slist_append(headers, auth_header.c_str());

    // 配置CURL
    curl_easy_setopt(curl, CURLOPT_URL, api_url_.c_str());
    curl_easy_setopt(curl, CURLOPT_HTTPHEADER, headers);
    curl_easy_setopt(curl, CURLOPT_POSTFIELDS, data.c_str());
    curl_easy_setopt(curl, CURLOPT_WRITEFUNCTION, write_callback);
    curl_easy_setopt(curl, CURLOPT_WRITEDATA, &response_data);
    curl_easy_setopt(curl, CURLOPT_TIMEOUT, 30L);  // 30秒超时

    // 执行请求
    CURLcode res = curl_easy_perform(curl);

    // 清理
    curl_slist_free_all(headers);
    curl_easy_cleanup(curl);

    if (res != CURLE_OK) {
        throw std::runtime_error(std::string("CURL error: ") +
                               curl_easy_strerror(res));
    }

    return response_data;
}
```

---

## 第四部分：使用示例

### 4.1 基本使用

```cpp
#include <a2a/examples/qwen_client.hpp>

// 创建客户端
QwenClient client("sk-your-api-key-here", "qwen-plus");

// 调用AI
std::string response = client.chat(
    "你是一个数学助手",
    "计算 123 * 456"
);

std::cout << "AI回复: " << response << std::endl;
```

**输出:**

```
AI回复: 123 * 456 = 56088
```

---

### 4.2 与TaskManager集成

```cpp
class MathAgent {
private:
    QwenClient qwen_client_;
    TaskManager task_manager_;

public:
    MathAgent(const std::string& api_key)
        : qwen_client_(api_key, "qwen-plus") {

        // 设置消息处理回调
        task_manager_.set_on_message_received(
            [this](const MessageSendParams& params) {
                return this->handle_message(params);
            }
        );
    }

    A2AResponse handle_message(const MessageSendParams& params) {
        // 创建任务
        auto task = task_manager_.create_task();

        // 提取用户消息
        std::string user_text = params.message().get_text();

        // 调用通义千问
        std::string ai_response = qwen_client_.chat(
            "你是一个数学计算助手，请帮助用户解决数学问题。",
            user_text
        );

        // 创建回复消息
        auto reply = AgentMessage::create()
            .with_role(MessageRole::Assistant)
            .with_text(ai_response);

        // 添加到任务历史
        task_manager_.update_status(task.id(), TaskState::Completed, &reply);

        // 返回任务
        return A2AResponse(task_manager_.get_task(task.id()));
    }
};
```

---

### 4.3 多轮对话

```cpp
QwenClient client("sk-xxx");

// 第一轮
std::string response1 = client.chat(
    "你是一个友好的助手",
    "你好，介绍一下自己"
);

// 第二轮
std::string response2 = client.chat(
    "你是一个友好的助手。之前用户说：'你好，介绍一下自己'，你回复：'" + response1 + "'",
    "那你能做什么呢？"
);
```

**注意:** 当前实现是无状态的，需要手动维护上下文

---

## 第五部分：API密钥获取

### 5.1 阿里百炼平台

1. 访问：https://dashscope.aliyun.com/
2. 注册/登录
3. 创建API密钥
4. 获取形如 `sk-xxxxxxxxx` 的密钥

---

## 第六部分：错误处理

### 6.1 常见错误

```cpp
try {
    QwenClient client("invalid-key");
    std::string response = client.chat("system", "user");
} catch (const std::runtime_error& e) {
    std::cerr << "错误: " << e.what() << std::endl;
}
```

**可能的错误:**

- `CURL error`: 网络问题
- `API Error: Invalid API key`: 密钥错误
- `JSON parse error`: 响应格式异常

---

## 第七部分：改进建议

### 7.1 流式响应

```cpp
// 当前实现不支持流式，可以改进为：
void chat_stream(const std::string& system_prompt,
                const std::string& user_message,
                std::function<void(const std::string&)> on_chunk) {
    // 使用SSE接收流式响应
}
```

---

### 7.2 上下文管理

```cpp
class QwenClientWithHistory {
private:
    std::vector<std::pair<std::string, std::string>> history_;

public:
    std::string chat(const std::string& user_message) {
        // 自动维护历史
        history_.push_back({"user", user_message});

        // 构造包含历史的请求
        json messages;
        for (const auto& [role, content] : history_) {
            messages.push_back({{"role", role}, {"content", content}});
        }

        // 发送请求...
    }
};
```

---

## 第八部分：测试

### 8.1 单元测试

```cpp
TEST(QwenClientTest, BasicChat) {
    // 需要真实API密钥
    std::string api_key = std::getenv("QWEN_API_KEY");
    if (api_key.empty()) {
        GTEST_SKIP() << "QWEN_API_KEY not set";
    }

    QwenClient client(api_key);

    std::string response = client.chat("你是助手", "1+1等于几？");

    EXPECT_FALSE(response.empty());
    EXPECT_NE(response.find("2"), std::string::npos);
}
```

---

## 第九部分：面试八股文

**Q1: 为什么用Bearer Token而非API Key Header？**

A:

- **标准化**: Bearer Token是OAuth 2.0标准
- **安全性**: 统一认证方式
- **兼容性**: 多数API支持

---

**Q2: 如何优化多次调用的性能？**

A:

- **连接复用**: 使用HTTP keep-alive
- **批量请求**: 一次发送多个消息
- **异步调用**: 并发处理

---

## 第十部分：参考资料

### 10.1 相关代码

- **头文件:** `a2a/include/a2a/examples/qwen_client.hpp`

### 10.2 进一步阅读

- 阿里百炼API文档
- OpenAI API格式
- libcurl文档

---

**文档版本:** v1.0  
**最后更新:** 2026-02-06  
**作者:** AI Assistant  
**适用A2A版本:** v0.3.0

---

## 🎉 A2A代码库完整索引完成！

**恭喜！这是第25个也是最后一个模块！**

**完整进度总结：**

- ✅ Core Layer (1-7): 基础协议层
- ✅ Data Models Layer (8-15): 数据模型层
- ✅ Client Layer (16-17): 客户端层
- ✅ Server Layer (18-20): 服务端层
- ✅ Examples & Extensions Layer (21-25): 示例与扩展层

**总计：25个核心模块，全部讲解完成！** 🎊
