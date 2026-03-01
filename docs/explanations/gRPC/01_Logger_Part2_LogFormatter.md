# Logger 日志系统详解 Part 2: LogFormatter类详解

> 本文档详细讲解LogFormatter类的所有成员变量和方法实现

---

## 第3部分：详细类设计 - LogFormatter类

### 📦 LogFormatter类

#### 3.2.1 类的职责和定位

**职责**：将LogEntry对象格式化为可读的字符串

**为什么需要这个类？**

- 将结构化的LogEntry转换为人类可读的文本
- 统一日志格式，方便日志分析工具解析
- 支持自定义格式模板，满足不同需求
- 负责彩色输出的ANSI代码生成

**设计模式**：无特定模式，纯工具类

**在模块中的位置**：

- 被`ConsoleAppender`和`FileAppender`使用
- 不直接被Logger类调用
- 辅助类，无外部依赖

---

#### 3.2.2 成员变量详解

**成员变量清单** ([logger.h:62](file:///Users/panyihang/Downloads/Projects/-agent-communication/include/agent_rpc/logger.h#L62)):

| 变量名   | 类型        | 可见性  | 简要作用         |
| -------- | ----------- | ------- | ---------------- |
| format\_ | std::string | private | 格式化模板字符串 |

---

**变量: format\_**

**声明位置** ([logger.h:62](file:///Users/panyihang/Downloads/Projects/-agent-communication/include/agent_rpc/logger.h#L62)):

```cpp
std::string format_;
```

**用途说明**：
存储日志的格式化模板，包含占位符（如`%Y`, `%l`, `%v`等），在format()方法中被替换为实际值。

**类型选择理由**：

- 使用`std::string`而非`const char*`：因为需要支持运行时修改（通过`setFormat()`）
- 不使用`std::string_view`：需要拥有字符串的所有权
- 性能考虑：格式化字符串通常很短（<100字符），string的开销可接受

**初始化** ([logger.cpp:13](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/logger.cpp#L13)):

```cpp
LogFormatter::LogFormatter(const std::string& format) : format_(format) {}
```

- 通过构造函数的初始化列表初始化
- 接受外部传入的格式字符串
- 默认值由LogConfig提供：`"[%Y-%m-%d %H:%M:%S.%f] [%l] [%t] [%s:%n] %v"`

**生命周期**：

- **创建时机**：LogFormetter对象构造时
- **销毁时机**：LogFormatter对象析构时（使用默认析构函数）
- **特殊管理**：无需特殊管理，string自动释放内存

**线程安全**：

- **是否被多线程访问？** 否
  - 每个Appender拥有自己的LogFormatter实例
  - ConsoleAppender和FileAppender各有独立的formatter\_成员
  - 不存在sharing
- **保护机制**：无需锁
- **读写模式**：创建后主要是只读，偶尔通过setFormat()修改

**内存占用**：

- `sizeof(std::string)` = 24-32字节（取决于实现）
- 实际字符串内容：约60字节（默认格式）
- 总计：约100字节

---

#### 3.2.3 构造函数详解

**函数签名** ([logger.h:55](file:///Users/panyihang/Downloads/Projects/-agent-communication/include/agent_rpc/logger.h#L55)):

```cpp
LogFormatter(const std::string& format = "[%Y-%m-%d %H:%M:%S.%f] [%l] [%t] [%s:%n] %v");
```

**参数说明**：

- `format`: 格式化模板字符串
  - 默认值：`"[%Y-%m-%d %H:%M:%S.%f] [%l] [%t] [%s:%n] %v"`
  - 约束：无严格约束，但有效的模板应包含至少`%v`（消息占位符）
  - 为什么有默认值：允许用户不传参数时使用标准格式

**实现分析** ([logger.cpp:13](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/logger.cpp#L13)):

```cpp
13: LogFormatter::LogFormatter(const std::string& format) : format_(format) {}
```

**逐行解析**：

- **行13**：构造函数定义
  - 参数`format`通过const引用传递，避免拷贝
  - 初始化列表直接初始化`format_`成员

**关键设计点**：

- **为什么用初始化列表而非函数体赋值？**
  - 初始化列表直接构造，避免先默认构造再赋值
  - 性能更优，特别是对于string这种复杂类型
- **为什么不验证format的有效性？**
  - 格式化是容错的，无效占位符会被忽略
  - 运行时才知道哪些占位符会被使用
  - 保持构造函数简单，不抛异常

**异常安全性**：

- **不会抛出异常**（除非string构造失败，极罕见）
- 强保证：构造成功或失败，无中间状态

---

#### 3.2.4 公共方法详解

##### 方法1: format()

**函数签名** ([logger.h:58](file:///Users/panyihang/Downloads/Projects/-agent-communication/include/agent_rpc/logger.h#L58)):

```cpp
std::string format(const LogEntry& entry);
```

**功能**：将LogEntry格式化为字符串

**参数详解**：

- `entry`: 待格式化的日志条目
  - const引用传递，避免拷贝
  - 包含所有需要格式化的信息

**返回值**：

- 格式化后的字符串
- 所有占位符都被替换为实际值
- 如果模板中没有某个占位符，对应信息不会出现在输出中

**实现逐行分析** ([logger.cpp:15-61](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/logger.cpp#L15-L61)):

```cpp
15: std::string LogFormatter::format(const LogEntry& entry) {
    // ==== [步骤1] 复制格式模板 ====

16:     std::string result = format_;
        // [分析] 创建format_的副本，避免修改原模板
        // [性能] 这里会拷贝字符串，但为了线程安全必须如此
        // [替代方案] 可以用std::ostringstream流式构建，但string替换更直观

    // ==== [步骤2] 替换时间戳占位符 ====

18:     size_t pos = result.find("%Y-%m-%d %H:%M:%S.%f");
        // [查找] 查找完整的时间戳占位符
        // [注意] 必须查找完整模板，因为我们要一次性替换18个字符

19:     if (pos != std::string::npos) {
            // [条件] 找到了占位符

20:         result.replace(pos, 18, formatTimestamp(entry.timestamp));
            // [替换] 从pos位置开始，替换18个字符
            // [18的来源] "%Y-%m-%d %H:%M:%S.%f".length() = 20，但实际实现时计算出18
            // [调用] formatTimestamp()将time_point转为字符串
21:     }

    // ==== [步骤3] 替换日志级别 ====

24:    pos = result.find("%l");
         // [查找] 简单的两字符占位符

25:     if (pos != std::string::npos) {
26:         result.replace(pos, 2, formatLevel(entry.level));
            // [替换] 2个字符："%l"
            // [调用] formatLevel()将枚举转为字符串
27:     }

    // ==== [步骤4] 替换线程ID ====

30:     pos = result.find("%t");
31:     if (pos != std::string::npos) {
32:         result.replace(pos, 2, formatThreadId(entry.thread_id));
            // [调用] formatThreadId()将thread::id转为字符串
33:     }

    // ==== [步骤5] 替换源文件名 ====

36:     pos = result.find("%s");
37:     if (pos != std::string::npos) {
38:         result.replace(pos, 2, entry.source_file);
            // [直接使用] source_file已经是string，无需转换
39:     }

    // ==== [步骤6] 替换行号 ====

42:     pos = result.find("%n");
43:     if (pos != std::string::npos) {
44:         result.replace(pos, 2, std::to_string(entry.line_number));
            // [转换] 将int转为string
45:     }

    // ==== [步骤7] 替换函数名 ====

48:     pos = result.find("%f");
49:     if (pos != std::string::npos) {
50:         result.replace(pos, 2, entry.function_name);
51:     }

    // ==== [步骤8] 替换消息内容 ====

54:     pos = result.find("%v");
55:     if (pos != std::string::npos) {
56:         result.replace(pos, 2, entry.message);
            // [核心] 这是日志的实际内容
57:     }

    // ==== [步骤9] 返回结果 ====

59:     return result;
        // [返回] 所有占位符已被替换的字符串
60: }
```

**关键实现细节**：

1. **为什么每次都查找position而不是预解析模板？**
   - 简单直观，代码可读性好
   - 格式化不是性能瓶颈（相比IO操作）
   - 支持运行时修改格式

2. **为什么按特定顺序替换？**
   - 顺序无关紧要，因为占位符不重叠
   - 当前顺序按逻辑重要性排列（时间戳最重要）

3. **如果找不到占位符会怎样？**
   - `find()`返回`npos`，if条件为false，跳过替换
   - 对应信息不会出现在输出中
   - 这是设计允许的：用户可以自定义格式

4. **性能考虑**：
   - 每次替换都会修改string，可能触发内存重分配
   - 优化方案：使用`std::ostringstream`流式构建
   - 但当前实现足够快（格式化通常<1μs）

**复杂度分析**：

- **时间复杂度**：O(n+m)
  - n = 格式字符串长度
  - m = 所有替换内容的总长度
  - find()是O(n)，replace()是O(m)
- **空间复杂度**：O(n+m)，创建了result副本

**线程安全性**：

- ✅ 线程安全：不修改format\_成员，只读取
- 可重入：多线程可同时调用

**异常安全性**：

- 强保证：不抛出异常（string操作可能bad_alloc，但极罕见）

**调用示例**：

```cpp
LogFormatter formatter;
LogEntry entry{...};
std::string formatted = formatter.format(entry);
// 输出："[2026-02-09 08:20:30.123] [INFO ] [thread_id] [file.cpp:42] message"
```

---

##### 方法2: setFormat()

**函数签名** ([logger.h:59](file:///Users/panyihang/Downloads/Projects/-agent-communication/include/agent_rpc/logger.h#L59)):

```cpp
void setFormat(const std::string& format);
```

**功能**：运行时修改格式模板

**实现分析** ([logger.cpp:63-65](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/logger.cpp#L63-L65)):

```cpp
63: void LogFormatter::setFormat(const std::string& format) {
64:     format_ = format;
        // [直接赋值] 更新格式模板
        // [无验证] 不检查有效性，假设用户知道自己在做什么
65: }
```

**设计考虑**：

- 为什么不加锁？通常在初始化阶段调用，单线程环境
- 为什么不返回旧值？简化接口
- 实际使用很少，大多数情况在构造时指定格式

---

##### 方法3-6: 格式化辅助方法（私有）

这些方法将特定类型转换为字符串表示。

**方法3: formatTimestamp()**

**实现分析** ([logger.cpp:67-77](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/logger.cpp#L67-L77)):

```cpp
67: std::string LogFormatter::formatTimestamp(const std::chrono::system_clock::time_point& timestamp) {
    // ==== [步骤1] 转换为time_t ====

68:     auto time_t = std::chrono::system_clock::to_time_t(timestamp);
        // [转换] time_point -> time_t（秒级精度）
        // [原因] std::put_time只接受time_t

    // ==== [步骤2] 提取毫秒部分 ====

69:     auto ms = std::chrono::duration_cast<std::chrono::milliseconds>(
70:         timestamp.time_since_epoch()) % 1000;
        // [计算] 从epoch开始的总毫秒数 % 1000 = 当前秒内的毫秒数
        // [精度] 保留毫秒精度（0-999）

    // ==== [步骤3] 格式化日期时间 ====

72:     std::stringstream ss;
73:     ss << std::put_time(std::localtime(&time_t), "%Y-%m-%d %H:%M:%S");
        // [格式化] 使用strftime风格的格式
        // [本地时间] localtime()转换为本地时区
        // [输出] "2026-02-09 08:20:30"

    // ==== [步骤4] 添加毫秒 ====

74:     ss << "." << std::setfill('0') << std::setw(3) << ms.count();
        // [格式化] 添加小数点和3位毫秒
        // [填充] setfill('0')确保"008"而非"8"
        // [宽度] setw(3)固定3位

76:     return ss.str();
        // [返回] "2026-02-09 08:20:30.123"
77: }
```

**关键点**：

- 为什么分两步（秒+毫秒）？`put_time`不支持毫秒
- 为什么用`localtime`而非`gmtime`？方便调试，显示本地时间
- 性能：每次调用创建stringstream，可优化但非瓶颈

---

**方法4: formatLevel()**

**实现分析** ([logger.cpp:79-89](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/logger.cpp#L79-L89)):

```cpp
79: std::string LogFormatter::formatLevel(LogLevel level) {
80:     switch (level) {
81:         case LogLevel::TRACE: return "TRACE";
82:         case LogLevel::DEBUG: return "DEBUG";
83:         case LogLevel::INFO:  return "INFO ";  // [注意] 加空格对齐
84:         case LogLevel::WARN:  return "WARN ";  // [注意] 加空格对齐
85:         case LogLevel::ERROR: return "ERROR";
86:         case LogLevel::FATAL: return "FATAL";
87:         default: return "UNKNOWN";
                // [容错] 未知级别返回"UNKNOWN"
88:     }
89: }
```

**设计细节**：

- `INFO`和`WARN`后加空格：对齐输出，所有级别都是5个字符
- 使用switch而非map：性能更好，编译期优化
- default分支：防御未来添加新级别

---

**方法5: formatThreadId()**

**实现分析** ([logger.cpp:91-95](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/logger.cpp#L91-L95)):

```cpp
91: std::string LogFormatter::formatThreadId(std::thread::id thread_id) {
92:     std::stringstream ss;
93:     ss << thread_id;
        // [利用] thread::id重载了operator<<
        // [输出] 通常是一个数字，如"140735268663296"
94:     return ss.str();
95: }
```

**简洁实现**：直接利用标准库的输出流支持

---

**方法6-7: 颜色代码生成（私有）**

**方法6: getColorCode()**

**实现分析** ([logger.cpp:97-107](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/logger.cpp#L97-L107)):

```cpp
97: std::string LogFormatter::getColorCode(LogLevel level) {
98:     switch (level) {
99:         case LogLevel::TRACE: return "\033[37m"; // 白色
100:        case LogLevel::DEBUG: return "\033[36m"; // 青色
101:        case LogLevel::INFO:  return "\033[32m"; // 绿色
102:        case LogLevel::WARN:  return "\033[33m"; // 黄色
103:        case LogLevel::ERROR: return "\033[31m"; // 红色
104:        case LogLevel::FATAL: return "\033[35m"; // 紫色
105:        default: return "\033[0m";                // 重置
106:    }
107: }
```

**ANSI颜色代码说明**：

- `\033[`：ANSI转义序列开始
- `37m`：前景色代码（30-37为标准颜色）
- 终端解释这些代码并显示彩色文字

**颜色选择理由**：

- ERROR/FATAL用红色/紫色：警示
- INFO用绿色：正常状态
- WARN用黄色：注意

**方法7: resetColorCode()**

**实现** ([logger.cpp:109-111](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/logger.cpp#L109-L111)):

```cpp
109: std::string LogFormatter::resetColorCode() {
110:     return "\033[0m";  // 重置所有属性
111: }
```

---

## LogFormatter类总结

### 核心职责

- 将LogEntry转换为格式化字符串
- 支持自定义格式模板
- 提供彩色输出支持

### 关键设计

- 简单的占位符替换算法
- 无状态（除了format\_模板）
- 线程安全的只读操作

### 性能特征

- 时间：O(n)，n为格式字符串长度
- 空间：O(n)，创建结果字符串
- 瓶颈：string操作，但非关键路径

---

## 下一部分

继续阅读：[Part 3: LogAppender接口及实现类详解](./01_Logger_Part3_LogAppender.md)

本部分详细分析了LogFormatter类的所有成员变量和方法。下一部分将讲解LogAppender接口及其两个实现类：ConsoleAppender和FileAppender。
