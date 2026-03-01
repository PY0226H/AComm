# Calculator.cpp 示例插件详解

**文件路径**: `mcp_server_integrated/plugins/calculator/Calculator.cpp`  
**行数**: 277行  
**模块类型**: MCP插件 - 数学计算工具集  
**讲解日期**: 2026-02-02

---

## 📋 目录

1. [模块概述](#1️⃣-模块概述)
2. [接口实现](#2️⃣-接口实现)
3. [核心实现](#3️⃣-核心实现)
4. [工具定义](#4️⃣-工具定义)
5. [表达式解析器](#5️⃣-表达式解析器)
6. [错误处理](#6️⃣-错误处理)
7. [最佳实践](#7️⃣-最佳实践)
8. [测试与验证](#8️⃣-测试与验证)
9. [扩展性](#9️⃣-扩展性)
10. [参考资料](#🔟-参考资料)
11. [技术八股文](#📚-技术八股文)

---

## 1️⃣ 模块概述

### 1.1 模块定位

Calculator 是一个**完整的 MCP 插件示例**，提供 8 个数学计算工具，展示了如何实现 PluginAPI 接口。

**架构位置**：

```mermaid
graph TD
    Client[AI Agent] -->|tools/call| Server[MCP Server]
    Server --> Loader[PluginsLoader]
    Loader --> Calc[Calculator Plugin]

    Calc --> T1[calculator - 表达式解析]
    Calc --> T2[add - 加法]
    Calc --> T3[subtract - 减法]
    Calc --> T4[multiply - 乘法]
    Calc --> T5[divide - 除法]
    Calc --> T6[power - 幂运算]
    Calc --> T7[sqrt - 平方根]
    Calc --> T8[factorial - 阶乘]

    T1 --> Parser[ExpressionParser]
    Parser --> P1[+/- 加减]
    Parser --> P2[*/% 乘除取模]
    Parser --> P3[^ 幂运算]
    Parser --> P4[sin/cos/tan...]

    style Calc fill:#f96,stroke:#333,stroke-width:4px
```

### 1.2 核心职责

1. **实现 PluginAPI**：提供 8 个标准化接口函数
2. **工具定义**：8个数学工具，每个有 JSON Schema
3. **表达式解析**：支持 +、-、\*、/、%、^、括号、数学函数
4. **错误处理**：除零、溢出、语法错误等
5. **内存管理**：返回动态分配的 C 字符串

### 1.3 提供的工具

| 工具名         | 描述           | 参数                   | 示例                         |
| -------------- | -------------- | ---------------------- | ---------------------------- |
| **calculator** | 解析数学表达式 | expression: string     | `"2*pi*r"`                   |
| **add**        | 加法           | a, b: number           | `{a:1, b:2}` → 3             |
| **subtract**   | 减法           | a, b: number           | `{a:5, b:3}` → 2             |
| **multiply**   | 乘法           | a, b: number           | `{a:4, b:7}` → 28            |
| **divide**     | 除法           | a, b: number           | `{a:10, b:2}` → 5            |
| **power**      | 幂运算         | base, exponent: number | `{base:2, exponent:8}` → 256 |
| **sqrt**       | 平方根         | number: number (≥0)    | `{number:16}` → 4            |
| **factorial**  | 阶乘           | n: integer (0-20)      | `{n:5}` → 120                |

---

## 2️⃣ 接口实现

### 2.1 PluginAPI 完整实现

```cpp
// 1. 基本信息
const char* GetNameImpl() {
    return "calculator-tools";
}

const char* GetVersionImpl() {
    return "1.0.0";
}

PluginType GetTypeImpl() {
    return PLUGIN_TYPE_TOOLS;  // 工具类型插件
}

// 2. 生命周期
int InitializeImpl() {
    return 1;  // 成功初始化
}

void ShutdownImpl() {
    // 清理资源（当前无需清理）
}

// 3. 工具相关
int GetToolCountImpl() {
    return sizeof(methods) / sizeof(methods[0]);  // 8个工具
}

const PluginTool* GetToolImpl(int index) {
    if (index < 0 || index >= GetToolCountImpl()) return nullptr;
    return &methods[index];  // 返回工具定义
}

// 4. 请求处理
char* HandleRequestImpl(const char* req) {
    // 解析请求 → 调用对应工具 → 返回结果
    // (详见后文)
}

// 5. 填充 PluginAPI 结构体
static PluginAPI plugin = {
    GetNameImpl, GetVersionImpl, GetTypeImpl, InitializeImpl,
    HandleRequestImpl, ShutdownImpl, GetToolCountImpl, GetToolImpl,
    nullptr,  // GetPromptCount (不是 PROMPTS 插件)
    nullptr,  // GetPrompt
    nullptr,  // GetResourceCount
    nullptr   // GetResource
};

// 6. 导出函数
extern "C" PLUGIN_API PluginAPI* CreatePlugin() {
    return &plugin;
}

extern "C" PLUGIN_API void DestroyPlugin(PluginAPI*) {
    // 清理（当前无需）
}
```

**关键点**：

- `extern "C"`：C 语言链接，避免 C++ 名称修饰
- `PLUGIN_API`：Windows DLL 导出标记
- 返回静态 `plugin` 对象指针：生命周期贯穿插件加载期间

---

## 3️⃣ 核心实现

### 3.1 HandleRequestImpl 处理流程

```mermaid
sequenceDiagram
    participant Main as main.cpp
    participant Plugin as Calculator Plugin
    participant Parser as ExpressionParser

    Main->>Plugin: HandleRequestImpl(JSON请求)
    Plugin->>Plugin: json::parse(req)
    Plugin->>Plugin: 提取 toolName 和 arguments

    alt toolName == "calculator"
        Plugin->>Parser: evaluate(expression)
        Parser-->>Plugin: double result
        Plugin->>Plugin: 构造文本响应
    else toolName == "add/subtract/..."
        Plugin->>Plugin: 直接计算 a + b
        Plugin->>Plugin: 构造文本响应
    else toolName == "factorial"
        Plugin->>Plugin: factorial(n)
        Plugin->>Plugin: 构造文本响应
    else 未知工具
        Plugin->>Plugin: throw error
    end

    Plugin->>Plugin: 构造 JSON 响应
    Plugin->>Plugin: new char[] 分配内存
    Plugin-->>Main: 返回 C 字符串指针

    Note over Main: main.cpp 负责 delete[]
```

### 3.2 HandleRequestImpl 源码

```cpp
char* HandleRequestImpl(const char* req) {
    json response;
    response["content"] = json::array();
    response["isError"] = false;

    try {
        // 1. 解析请求
        auto request = json::parse(req);
        std::string toolName = request["params"]["name"].get<std::string>();
        auto args = request["params"]["arguments"];

        std::string resultText;
        double result = 0;

        // 2. 根据工具名分发
        if (toolName == "calculator") {
            std::string expr = args["expression"].get<std::string>();
            result = ExpressionParser::evaluate(expr);

            std::ostringstream oss;
            oss.precision(15);  // 高精度输出
            oss << result;
            resultText = expr + " = " + oss.str();
        }
        else if (toolName == "add") {
            double a = args["a"].get<double>();
            double b = args["b"].get<double>();
            result = a + b;
            resultText = std::to_string(a) + " + " + std::to_string(b) + " = " + std::to_string(result);
        }
        else if (toolName == "subtract") {
            double a = args["a"].get<double>();
            double b = args["b"].get<double>();
            result = a - b;
            resultText = std::to_string(a) + " - " + std::to_string(b) + " = " + std::to_string(result);
        }
        else if (toolName == "multiply") {
            double a = args["a"].get<double>();
            double b = args["b"].get<double>();
            result = a * b;
            resultText = std::to_string(a) + " * " + std::to_string(b) + " = " + std::to_string(result);
        }
        else if (toolName == "divide") {
            double a = args["a"].get<double>();
            double b = args["b"].get<double>();
            if (b == 0) throw std::runtime_error("Division by zero");
            result = a / b;
            resultText = std::to_string(a) + " / " + std::to_string(b) + " = " + std::to_string(result);
        }
        else if (toolName == "power") {
            double base = args["base"].get<double>();
            double exponent = args["exponent"].get<double>();
            result = std::pow(base, exponent);
            resultText = std::to_string(base) + " ^ " + std::to_string(exponent) + " = " + std::to_string(result);
        }
        else if (toolName == "sqrt") {
            double num = args["number"].get<double>();
            if (num < 0) throw std::runtime_error("Cannot sqrt negative number");
            result = std::sqrt(num);
            resultText = "sqrt(" + std::to_string(num) + ") = " + std::to_string(result);
        }
        else if (toolName == "factorial") {
            int n = args["n"].get<int>();
            long long factResult = factorial(n);
            resultText = std::to_string(n) + "! = " + std::to_string(factResult);
        }
        else {
            throw std::runtime_error("Unknown tool: " + toolName);
        }

        // 3. 构造响应内容
        json content;
        content["type"] = "text";
        content["text"] = resultText;
        response["content"].push_back(content);

    } catch (const std::exception& e) {
        // 错误处理
        response["isError"] = true;
        json errorContent;
        errorContent["type"] = "text";
        errorContent["text"] = std::string("Error: ") + e.what();
        response["content"].push_back(errorContent);
    }

    // 4. 分配内存并返回
    std::string resultStr = response.dump();
    char* buffer = new char[resultStr.length() + 1];
    strcpy(buffer, resultStr.c_str());
    return buffer;  // ⚠️ main.cpp 负责 delete[]
}
```

**响应格式示例**：

```json
{
  "content": [
    {
      "type": "text",
      "text": "2 + 3 = 5"
    }
  ],
  "isError": false
}
```

---

## 4️⃣ 工具定义

### 4.1 工具数组

```cpp
static PluginTool methods[] = {
    {
        "calculator",
        "Evaluates a mathematical expression",
        "{\"type\":\"object\",\"properties\":{\"expression\":{\"type\":\"string\",\"description\":\"Math expression\"}},\"required\":[\"expression\"]}"
    },
    {
        "add",
        "Adds two numbers",
        "{\"type\":\"object\",\"properties\":{\"a\":{\"type\":\"number\"},\"b\":{\"type\":\"number\"}},\"required\":[\"a\",\"b\"]}"
    },
    {
        "subtract",
        "Subtracts b from a",
        "{\"type\":\"object\",\"properties\":{\"a\":{\"type\":\"number\"},\"b\":{\"type\":\"number\"}},\"required\":[\"a\",\"b\"]}"
    },
    // ... 更多工具
};
```

### 4.2 JSON Schema 详解

**calculator 工具的 Schema**：

```json
{
  "type": "object",
  "properties": {
    "expression": {
      "type": "string",
      "description": "Math expression to evaluate (supports +, -, *, /, ^, sin, cos, etc.)"
    }
  },
  "required": ["expression"]
}
```

**add 工具的 Schema**：

```json
{
  "type": "object",
  "properties": {
    "a": { "type": "number" },
    "b": { "type": "number" }
  },
  "required": ["a", "b"]
}
```

**factorial 工具的 Schema（带约束）**：

```json
{
  "type": "object",
  "properties": {
    "n": {
      "type": "integer",
      "minimum": 0,
      "maximum": 20
    }
  },
  "required": ["n"]
}
```

---

## 5️⃣ 表达式解析器

### 5.1 设计概述

**ExpressionParser** 是一个**递归下降解析器**，支持：

- **运算符**：`+`, `-`, `*`, `/`, `%`, `^`
- **括号**：`(`、`)`
- **数学函数**：sin, cos, tan, sqrt, abs, log, exp, floor, ceil, round
- **负数**：`-5`, `-(2+3)`

**运算符优先级**：

```
1. 函数、括号、数字      (最高)
2. 一元负号 -
3. 幂运算 ^              (右结合)
4. 乘除取模 *, /, %
5. 加减 +, -             (最低)
```

### 5.2 解析流程

```mermaid
graph TD
    A[evaluate] --> B[removeSpaces]
    B --> C[parseExpression]
    C --> D[parseTerm]
    D --> E[parsePower]
    E --> F[parseFactor]

    F --> G{当前字符?}
    G -->|数字| H[parseNumber]
    G -->|字母| I[parseFunction]
    G -->|左括号| C
    G -->|负号| F

    I --> J{函数名?}
    J -->|sin/cos/tan| K[std::sin/cos/tan]
    J -->|sqrt| L[std::sqrt]
    J -->|log| M[std::log]
    J -->|未知| N[throw error]
```

### 5.3 核心解析函数

**解析表达式（加减）**：

```cpp
static double parseExpression(const std::string& expr, size_t& pos) {
    double result = parseTerm(expr, pos);  // 先解析乘除

    // 循环处理 + 和 -
    while (pos < expr.length() && (expr[pos] == '+' || expr[pos] == '-')) {
        char op = expr[pos++];
        double term = parseTerm(expr, pos);

        if (op == '+') result += term;
        else result -= term;
    }

    return result;
}
```

**解析项（乘除取模）**：

```cpp
static double parseTerm(const std::string& expr, size_t& pos) {
    double result = parsePower(expr, pos);  // 先解析幂运算

    // 循环处理 *, /, %
    while (pos < expr.length() && (expr[pos] == '*' || expr[pos] == '/' || expr[pos] == '%')) {
        char op = expr[pos++];
        double factor = parsePower(expr, pos);

        if (op == '*') {
            result *= factor;
        }
        else if (op == '/') {
            if (factor == 0) throw std::runtime_error("Division by zero");
            result /= factor;
        }
        else {  // %
            if (factor == 0) throw std::runtime_error("Modulo by zero");
            result = std::fmod(result, factor);
        }
    }

    return result;
}
```

**解析幂运算（右结合）**：

```cpp
static double parsePower(const std::string& expr, size_t& pos) {
    double base = parseFactor(expr, pos);

    // 右结合：2^3^4 = 2^(3^4)
    if (pos < expr.length() && expr[pos] == '^') {
        pos++;
        double exponent = parsePower(expr, pos);  // 递归调用自己
        return std::pow(base, exponent);
    }

    return base;
}
```

**解析因子（数字、括号、函数、负号）**：

```cpp
static double parseFactor(const std::string& expr, size_t& pos) {
    // 1. 处理负号
    if (pos < expr.length() && expr[pos] == '-') {
        pos++;
        return -parseFactor(expr, pos);  // 递归处理
    }

    // 2. 处理正号
    if (pos < expr.length() && expr[pos] == '+') {
        pos++;
        return parseFactor(expr, pos);
    }

    // 3. 处理括号
    if (pos < expr.length() && expr[pos] == '(') {
        pos++;
        double result = parseExpression(expr, pos);  // 递归解析括号内

        if (pos >= expr.length() || expr[pos] != ')') {
            throw std::runtime_error("Missing closing parenthesis");
        }
        pos++;
        return result;
    }

    // 4. 处理函数 (sin, cos, sqrt, etc.)
    if (pos < expr.length() && std::isalpha(expr[pos])) {
        return parseFunction(expr, pos);
    }

    // 5. 处理数字
    return parseNumber(expr, pos);
}
```

**解析函数**：

```cpp
static double parseFunction(const std::string& expr, size_t& pos) {
    // 读取函数名
    std::string funcName;
    while (pos < expr.length() && std::isalpha(expr[pos])) {
        funcName += expr[pos++];
    }

    // 期望左括号
    if (pos >= expr.length() || expr[pos] != '(') {
        throw std::runtime_error("Expected '(' after function");
    }
    pos++;

    // 解析参数
    double arg = parseExpression(expr, pos);

    // 期望右括号
    if (pos >= expr.length() || expr[pos] != ')') {
        throw std::runtime_error("Missing ')' for function");
    }
    pos++;

    // 调用对应函数
    if (funcName == "sin") return std::sin(arg);
    if (funcName == "cos") return std::cos(arg);
    if (funcName == "tan") return std::tan(arg);
    if (funcName == "sqrt") return std::sqrt(arg);
    if (funcName == "abs") return std::abs(arg);
    if (funcName == "log") return std::log(arg);
    if (funcName == "log10") return std::log10(arg);
    if (funcName == "exp") return std::exp(arg);
    if (funcName == "floor") return std::floor(arg);
    if (funcName == "ceil") return std::ceil(arg);
    if (funcName == "round") return std::round(arg);

    throw std::runtime_error("Unknown function: " + funcName);
}
```

**解析数字**：

```cpp
static double parseNumber(const std::string& expr, size_t& pos) {
    size_t start = pos;

    // 读取数字和小数点
    while (pos < expr.length() && (std::isdigit(expr[pos]) || expr[pos] == '.')) {
        pos++;
    }

    if (start == pos) {
        throw std::runtime_error("Expected number");
    }

    // 转换为 double
    return std::stod(expr.substr(start, pos - start));
}
```

### 5.4 解析示例

**输入**：`"2 + 3 * 4"`

```
evaluate("2 + 3 * 4")
  ↓ removeSpaces → "2+3*4"
  ↓ parseExpression(pos=0)
    ↓ parseTerm(pos=0)
      ↓ parsePower(pos=0)
        ↓ parseFactor(pos=0)
          ↓ parseNumber(pos=0) → 2.0, pos=1
      ← 2.0
    ← 2.0
    pos=1, expr[1]='+' → 进入循环
    ↓ parseTerm(pos=2)
      ↓ parsePower(pos=2)
        ↓ parseFactor(pos=2)
          ↓ parseNumber(pos=2) → 3.0, pos=3
      ← 3.0
      pos=3, expr[3]='*' → 进入循环
      ↓ parsePower(pos=4)
        ↓ parseFactor(pos=4)
          ↓ parseNumber(pos=4) → 4.0, pos=5
      ← 4.0
      result = 3.0 * 4.0 = 12.0
    ← 12.0
    result = 2.0 + 12.0 = 14.0
  ← 14.0
```

**结果**：`14.0`

---

## 6️⃣ 错误处理

### 6.1 错误类型

| 错误                     | 触发条件   | 示例           |
| ------------------------ | ---------- | -------------- |
| **Division by zero**     | b=0 时除法 | `{a:10, b:0}`  |
| **Modulo by zero**       | b=0 时取模 | `"10 % 0"`     |
| **Cannot sqrt negative** | 对负数开方 | `{number:-16}` |
| **Factorial overflow**   | n > 20     | `{n:25}`       |
| **Invalid expression**   | 语法错误   | `"2 + + 3"`    |
| **Missing parenthesis**  | 括号不匹配 | `"(2+3"`       |
| **Unknown function**     | 未知函数名 | `"myFunc(5)"`  |
| **Expected number**      | 数字缺失   | `"2 + "`       |

### 6.2 错误处理机制

```cpp
char* HandleRequestImpl(const char* req) {
    json response;
    response["content"] = json::array();
    response["isError"] = false;

    try {
        // 处理请求...

    } catch (const std::exception& e) {
        // 捕获所有异常
        response["isError"] = true;

        json errorContent;
        errorContent["type"] = "text";
        errorContent["text"] = std::string("Error: ") + e.what();

        response["content"].push_back(errorContent);
    }

    // 无论成功或失败，都返回有效的 JSON
    std::string resultStr = response.dump();
    char* buffer = new char[resultStr.length() + 1];
    strcpy(buffer, resultStr.c_str());
    return buffer;
}
```

**错误响应示例**：

```json
{
  "content": [
    {
      "type": "text",
      "text": "Error: Division by zero"
    }
  ],
  "isError": true
}
```

---

## 7️⃣ 最佳实践

### 7.1 内存管理

**动态分配 C 字符串**：

```cpp
// ✅ 正确：分配新内存
std::string resultStr = response.dump();
char* buffer = new char[resultStr.length() + 1];  // +1 for '\0'
strcpy(buffer, resultStr.c_str());
return buffer;

// ❌ 错误：返回临时对象的指针
return response.dump().c_str();  // 悬空指针！

// ❌ 错误：返回栈上字符串
char result[100];
sprintf(result, "%f", value);
return result;  // 栈内存，函数返回后失效！
```

**main.cpp 中的释放**：

```cpp
char* res_ptr = plugin.instance->HandleRequest(request.dump().c_str());

if (res_ptr) {
    // 使用 res_ptr...
    json result = json::parse(res_ptr);

    // ⚠️ 必须释放
    delete[] res_ptr;
}
```

### 7.2 精度控制

**高精度输出**：

```cpp
std::ostringstream oss;
oss.precision(15);  // 15位有效数字
oss << result;
std::string resultText = oss.str();
```

**避免浮点精度问题**：

```cpp
// ❌ 不精确
std::to_string(3.14159265358979323846);  // "3.141593"

// ✅ 精确
std::ostringstream oss;
oss.precision(17);  // double 最多17位
oss << 3.14159265358979323846;
// "3.1415926535897931"
```

### 7.3 异常安全

**保证异常安全**：

```cpp
char* HandleRequestImpl(const char* req) {
    json response;
    // ...

    try {
        // 可能抛出异常的代码
    } catch (...) {
        // 即使异常，也要返回有效 JSON
        response["isError"] = true;
        response["content"] = {{"type", "text"}, {"text", "Unknown error"}};
    }

    // 无论如何都会分配内存并返回
    std::string resultStr = response.dump();
    char* buffer = new char[resultStr.length() + 1];
    strcpy(buffer, resultStr.c_str());
    return buffer;
}
```

---

## 8️⃣ 测试与验证

### 8.1 工具测试

**测试 calculator**：

```bash
# 请求
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/call",
  "params": {
    "name": "calculator",
    "arguments": {
      "expression": "2 + 3 * 4"
    }
  }
}

# 响应
{
  "content": [
    {
      "type": "text",
      "text": "2 + 3 * 4 = 14"
    }
  ],
  "isError": false
}
```

**测试 factorial**：

```bash
# 请求
{
  "params": {
    "name": "factorial",
    "arguments": {"n": 5}
  }
}

# 响应
{
  "content": [{"type": "text", "text": "5! = 120"}],
  "isError": false
}
```

**测试错误处理**：

```bash
# 请求：除以零
{
  "params": {
    "name": "divide",
    "arguments": {"a": 10, "b": 0}
  }
}

# 响应
{
  "content": [{"type": "text", "text": "Error: Division by zero"}],
  "isError": true
}
```

### 8.2 单元测试

```cpp
#include <gtest/gtest.h>
#include "ExpressionParser.h"

TEST(ExpressionParserTest, BasicArithmetic) {
    EXPECT_DOUBLE_EQ(ExpressionParser::evaluate("2+3"), 5.0);
    EXPECT_DOUBLE_EQ(ExpressionParser::evaluate("10-4"), 6.0);
    EXPECT_DOUBLE_EQ(ExpressionParser::evaluate("3*7"), 21.0);
    EXPECT_DOUBLE_EQ(ExpressionParser::evaluate("15/3"), 5.0);
}

TEST(ExpressionParserTest, OperatorPrecedence) {
    EXPECT_DOUBLE_EQ(ExpressionParser::evaluate("2+3*4"), 14.0);
    EXPECT_DOUBLE_EQ(ExpressionParser::evaluate("(2+3)*4"), 20.0);
    EXPECT_DOUBLE_EQ(ExpressionParser::evaluate("2^3^2"), 512.0);  // 右结合
}

TEST(ExpressionParserTest, Functions) {
    EXPECT_NEAR(ExpressionParser::evaluate("sin(0)"), 0.0, 1e-10);
    EXPECT_NEAR(ExpressionParser::evaluate("sqrt(16)"), 4.0, 1e-10);
    EXPECT_NEAR(ExpressionParser::evaluate("abs(-5)"), 5.0, 1e-10);
}

TEST(ExpressionParserTest, Errors) {
    EXPECT_THROW(ExpressionParser::evaluate("2/0"), std::runtime_error);
    EXPECT_THROW(ExpressionParser::evaluate("2++3"), std::runtime_error);
    EXPECT_THROW(ExpressionParser::evaluate("(2+3"), std::runtime_error);
}
```

---

## 9️⃣ 扩展性

### 9.1 添加新工具

```cpp
// 1. 在 methods 数组中添加
static PluginTool methods[] = {
    // ... 现有工具 ...
    {
        "gcd",
        "Greatest common divisor of two integers",
        "{\"type\":\"object\",\"properties\":{\"a\":{\"type\":\"integer\"},\"b\":{\"type\":\"integer\"}},\"required\":[\"a\",\"b\"]}"
    }
};

// 2. 在 HandleRequestImpl 中处理
else if (toolName == "gcd") {
    int a = args["a"].get<int>();
    int b = args["b"].get<int>();

    // 欧几里得算法
    while (b != 0) {
        int temp = b;
        b = a % b;
        a = temp;
    }

    resultText = "gcd(" + std::to_string(a) + ", " + std::to_string(b) + ") = " + std::to_string(a);
}
```

### 9.2 添加数学常数

```cpp
// 在 parseNumber 中添加常数支持
static double parseNumber(const std::string& expr, size_t& pos) {
    // 检查常数
    if (expr.substr(pos, 2) == "pi") {
        pos += 2;
        return 3.14159265358979323846;
    }
    if (expr.substr(pos, 1) == "e") {
        pos += 1;
        return 2.71828182845904523536;
    }

    // 原有数字解析逻辑...
}

// 使用
evaluate("2*pi*3.5");  // 2 * π * 3.5 = 21.99115
```

### 9.3 添加多参数函数

```cpp
static double parseFunction(const std::string& expr, size_t& pos) {
    std::string funcName = /* 读取函数名 */;

    // 解析参数列表
    std::vector<double> args;
    while (/* 未到右括号 */) {
        args.push_back(parseExpression(expr, pos));

        if (expr[pos] == ',') {
            pos++;  // 跳过逗号
        }
    }

    // 多参数函数
    if (funcName == "max") {
        return *std::max_element(args.begin(), args.end());
    }
    if (funcName == "min") {
        return *std::min_element(args.begin(), args.end());
    }
    if (funcName == "avg") {
        return std::accumulate(args.begin(), args.end(), 0.0) / args.size();
    }

    // ...
}

// 使用
evaluate("max(1, 5, 3, 9, 2)");  // 9
```

---

## 🔟 参考资料

### 10.1 相关代码

- [PluginAPI.h](../../include/PluginAPI.h) - 插件接口定义
- [PluginsLoader.cpp](../../src/loader/PluginsLoader.cpp) - 插件加载器
- [main.cpp](../../src/main.cpp) - 插件调用示例

### 10.2 外部资源

- [MCP Tools 规范](https://modelcontextprotocol.io/docs/concepts/tools)
- [JSON Schema 规范](https://json-schema.org/)
- [递归下降解析器](https://en.wikipedia.org/wiki/Recursive_descent_parser)

---

## 📚 技术八股文

### Q1: 递归下降解析器的原理？

**答**：

**定义**：
递归下降解析器是一种**自顶向下**的语法分析方法，每个**非终结符**对应一个**解析函数**。

**文法示例**：

```
Expression → Term (('+' | '-') Term)*
Term       → Power (('*' | '/' | '%') Power)*
Power      → Factor ('^' Power)?
Factor     → Number | '(' Expression ')' | Function | '-' Factor
Number     → [0-9]+ ('.' [0-9]+)?
Function   → Name '(' Expression ')'
```

**对应的解析函数**：

```cpp
double parseExpression(...)  // Expression
double parseTerm(...)        // Term
double parsePower(...)       // Power
double parseFactor(...)      // Factor
double parseNumber(...)      // Number
double parseFunction(...)    // Function
```

**为什么叫"递归下降"？**

1. **递归**：解析函数之间相互调用（如 `parseExpression` 调用 `parseTerm`）
2. **下降**：从高级结构（Expression）向低级结构（Number）分析

**优势**：

- ✅ 实现简单，易于理解
- ✅ 错误报告清晰
- ✅ 易于扩展新语法

**劣势**：

- ❌ 不支持左递归文法（会无限递归）
- ❌ 性能不如表驱动解析器
- ❌ 处理复杂文法时代码冗长

**左递归问题**：

```
// ❌ 左递归文法
Expression → Expression '+' Term | Term

// 对应代码会无限递归：
double parseExpression(...) {
    double result = parseExpression(...);  // ← 无限递归！
    // ...
}

// ✅ 消除左递归
Expression → Term ('+' Term)*

// 对应代码：
double parseExpression(...) {
    double result = parseTerm(...);  // ← 先解析右侧
    while (/* '+' */) {
        result += parseTerm(...);     // ← 循环处理
    }
}
```

---

### Q2: 运算符优先级如何实现？

**答**：

**核心思想**：**优先级越高，解析函数调用越深**。

**优先级表**：

```
Level 1 (低): +, -            parseExpression
Level 2:      *, /, %         parseTerm
Level 3:      ^               parsePower
Level 4 (高): 负号, 函数, 括号 parseFactor
```

**调用链**：

```
parseExpression
  ↓ 调用
parseTerm
  ↓ 调用
parsePower
  ↓ 调用
parseFactor
  ↓ 调用
parseNumber / parseFunction
```

**示例**：`2 + 3 * 4`

```
parseExpression(pos=0):
  result = parseTerm(0)  // ← 先处理乘除
    = parsePower(0)
      = parseFactor(0)
        = parseNumber(0)  → 2
  result = 2

  遇到 '+'，进入循环
  term = parseTerm(2)    // ← 处理 "3 * 4"
    = parsePower(2)
      = parseFactor(2)
        = parseNumber(2)  → 3
    result = 3

    遇到 '*'，进入循环
    factor = parsePower(4)
      = parseFactor(4)
        = parseNumber(4)  → 4
    result = 3 * 4 = 12

  result = 2 + 12 = 14
```

**关键**：

- `parseTerm` 在 `parseExpression` **内部先执行**
- 所以 `3 * 4` 先算出 12
- 然后 `2 + 12` 得到 14

**结合性**：

**左结合（+, -, \*, /）**：

```cpp
// 2 - 3 - 4 = (2 - 3) - 4
double result = parseTerm(...);
while (/* '-' */) {
    result -= parseTerm(...);  // ← 立即计算
}
```

**右结合（^）**：

```cpp
// 2 ^ 3 ^ 4 = 2 ^ (3 ^ 4)
double base = parseFactor(...);
if (/* '^' */) {
    return std::pow(base, parsePower(...));  // ← 递归调用自己
}
```

---

### Q3: 为什么使用 new char[] 而不是返回 std::string？

**答**：

**ABI 兼容性问题**：

**问题场景**：

```cpp
// 插件 (DLL/SO)
extern "C" std::string GetResult() {
    return "Hello";  // ❌ 危险！
}

// 主程序
auto result = plugin->GetResult();  // ⚠️ ABI 不兼容
```

**为什么不兼容？**

1. **std::string 内部结构不稳定**：
   - 不同编译器实现不同
   - 不同标准库版本不同
   - 甚至不同编译选项都不同

   ```cpp
   // GCC libstdc++
   class string {
       char* _M_dataplus;
       size_t _M_string_length;
       union {
           char _M_local_buf[16];  // SSO
           size_t _M_allocated_capacity;
       };
   };

   // MSVC STL
   class string {
       char* _Myptr;
       size_t _Mysize;
       size_t _Myres;  // 不同的布局！
   };
   ```

2. **内存分配器不同**：
   - 插件用 DLL 的 heap
   - 主程序用自己的 heap
   - **跨 heap 释放 = 崩溃**

3. **符号修饰不同**：
   - C++ 名称修饰（name mangling）
   - `extern "C"` 可以避免，但 `std::string` 仍是 C++ 类型

**C 字符串的优势**：

```cpp
// ✅ ABI 稳定
extern "C" char* GetResult() {
    std::string result = "Hello";
    char* buffer = new char[result.size() + 1];
    strcpy(buffer, result.c_str());
    return buffer;  // C 指针，任何编译器都兼容
}

// 主程序
char* result = plugin->GetResult();
// 使用 result...
delete[] result;  // 需要主程序释放
```

**对比**：

| 方案                  | ABI稳定   | 内存安全    | 使用方便            |
| --------------------- | --------- | ----------- | ------------------- |
| `std::string`         | ❌ 不稳定 | ✅ 自动管理 | ✅ 方便             |
| `char*`               | ✅ 稳定   | ❌ 手动释放 | ⚠️ 需小心           |
| `const char*`（静态） | ✅ 稳定   | ✅ 无需释放 | ⚠️ 不能返回动态数据 |

**内存管理约定**：

```cpp
// 约定：谁分配，谁释放
// 方案1：插件分配，主程序释放
extern "C" char* GetResult() {
    return new char[100];  // 插件分配
}
// 主程序
char* result = plugin->GetResult();
delete[] result;  // 主程序释放

// 方案2：主程序提供buffer
extern "C" void GetResult(char* buffer, size_t size) {
    strncpy(buffer, "Hello", size);
}
// 主程序
char buffer[100];
plugin->GetResult(buffer, sizeof(buffer));
// 无需释放

// 方案3：使用回调
typedef void (*Callback)(const char* result, void* userdata);
extern "C" void GetResult(Callback cb, void* userdata) {
    std::string result = "Hello";
    cb(result.c_str(), userdata);  // 临时传递
}
```

---

### Q4: 浮点数精度问题如何处理？

**答**：

**double 的精度限制**：

- **有效数字**：约15-17位十进制
- **表示范围**：±1.7e±308
- **最小间隔**：~2.2e-16（相对误差）

**常见问题**：

**问题1：精度丢失**

```cpp
double a = 0.1 + 0.2;
// a = 0.30000000000000004 (不是精确的 0.3)

// 比较时使用 epsilon
const double EPSILON = 1e-9;
if (std::abs(a - 0.3) < EPSILON) {
    // 认为相等
}
```

**问题2：大数吃小数**

```cpp
double big = 1e20;
double small = 1.0;
double result = big + small;
// result == 1e20 (small 被吃掉了！)
```

**问题3：除以零**

```cpp
double a = 1.0 / 0.0;  // INF (无穷大)
double b = 0.0 / 0.0;  // NaN (Not a Number)

// 检测
if (std::isinf(a)) { /* ... */ }
if (std::isnan(b)) { /* ... */ }
```

**Calculator 中的处理**：

**1. 检测除零**：

```cpp
if (b == 0) throw std::runtime_error("Division by zero");
```

**2. 高精度输出**：

```cpp
std::ostringstream oss;
oss.precision(15);  // 保留15位有效数字
oss << result;
```

**3. 检测 NaN/INF**：

```cpp
double result = ExpressionParser::evaluate(expr);

if (std::isnan(result)) {
    throw std::runtime_error("Result is NaN");
}
if (std::isinf(result)) {
    throw std::runtime_error("Result is infinity");
}
```

**4. 使用高精度库（可选）**：

```cpp
// 使用 GMP（GNU Multiple Precision）
#include <gmpxx.h>

mpf_class a("0.1", 256);  // 256位精度
mpf_class b("0.2", 256);
mpf_class c = a + b;      // 精确的 0.3
```

---

### Q5: 如何设计线程安全的插件？

**答**：

**当前 Calculator 是否线程安全？**

```cpp
// ✅ 线程安全
char* HandleRequestImpl(const char* req) {
    // 所有变量都是局部的
    json response;
    std::string toolName;
    double result = 0;

    // 无全局状态
    // 无静态变量
    // 无共享资源

    return buffer;  // 每次分配新内存
}
```

**当前实现是线程安全的**，因为：

1. 无全局变量
2. 无静态可变状态
3. 每个请求独立处理

**如果需要维护状态？**

```cpp
// ❌ 不线程安全
static int call_count = 0;  // 全局计数器

char* HandleRequestImpl(const char* req) {
    call_count++;  // ← 竞态条件！

    // 两个线程可能同时读写 call_count
    // 导致计数错误
}

// ✅ 线程安全版本1：互斥锁
static std::mutex call_mutex;
static int call_count = 0;

char* HandleRequestImpl(const char* req) {
    std::lock_guard<std::mutex> lock(call_mutex);
    call_count++;
}

// ✅ 线程安全版本2：原子变量
static std::atomic<int> call_count{0};

char* HandleRequestImpl(const char* req) {
    call_count.fetch_add(1, std::memory_order_relaxed);
}

// ✅ 线程安全版本3：线程局部存储
thread_local int call_count = 0;

char* HandleRequestImpl(const char* req) {
    call_count++;  // 每个线程独立计数
}
```

**设计建议**：

1. **尽量无状态**：最简单、最安全
2. **只读状态**：可以共享
3. **可变状态**：必须加锁或原子操作
4. **线程局部**：适合线程独立数据

---

## 📝 总结

Calculator 插件是一个**完整的 MCP 插件示例**：

1. ✅ **完整的 PluginAPI 实现**：8个接口函数
2. ✅ **8个工具**：从简单加法到复杂表达式解析
3. ✅ **递归下降解析器**：支持运算符、括号、函数
4. ✅ **错误处理**：所有边界情况都考虑到
5. ✅ **内存安全**：正确的 C 字符串管理
6. ✅ **线程安全**：无共享状态

**关键技术点**：

- 递归下降解析器实现
- 运算符优先级和结合性
- C/C++ ABI 兼容性（`extern "C"` + `char*`）
- 浮点数精度处理
- 异常安全和错误传播

**学习价值**：

- 理解插件系统设计
- 掌握表达式解析技术
- 学习跨语言接口设计
- 了解内存管理最佳实践

**下一个模块**：进入 RAG 核心组件阶段！
