# ServiceRegistry 服务注册中心详解 Part 2: ConsulServiceRegistry详解

> 本文档详细讲解ConsulServiceRegistry的完整实现，包括HTTP通信、JSON处理、健康检查等

---

## 📦 ConsulServiceRegistry 类

### 3.2.1 类的职责和定位

**职责**：通过Consul HTTP API实现服务注册与发现

**Consul架构**：

```
ConsulServiceRegistry ──HTTP──→ Consul Agent ──Raft──→ Consul Cluster
                      ←─JSON─
```

---

### 3.2.2 成员变量详解

**成员变量清单** ([service_registry.h:66-75](file:///Users/panyihang/Downloads/Projects/-agent-communication/include/agent_rpc/service_registry.h#L66-L75)):

| 变量名                | 类型                                 | 作用                                           |
| --------------------- | ------------------------------------ | ---------------------------------------------- |
| consul*address*       | string                               | Consul地址（如"localhost:8500"）               |
| health*check_running* | atomic<bool>                         | 健康检查线程是否运行                           |
| health*check_thread*  | thread                               | 健康检查线程                                   |
| services*mutex*       | mutex                                | 保护registered*services*和discovered*services* |
| registered*services*  | map<string, ServiceEndpoint>         | 已注册的服务                                   |
| discovered*services*  | map<string, vector<ServiceEndpoint>> | 已发现的服务缓存                               |
| watchers\_            | map<string, function>                | 服务监听器                                     |
| watchers*mutex*       | mutex                                | 保护watchers\_                                 |

---

### 3.2.3 构造/析构

**构造函数** ([service_registry.cpp:12-14](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/service_registry.cpp#L12-L14)):

```cpp
12: ConsulServiceRegistry::ConsulServiceRegistry() {
13:     curl_global_init(CURL_GLOBAL_DEFAULT);
        // [初始化] libcurl全局环境
14: }
```

**析构函数** ([service_registry.cpp:16-19](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/service_registry.cpp#L16-L19)):

```cpp
16: ConsulServiceRegistry::~ConsulServiceRegistry() {
17:     stopHealthCheck();
        // [停止] 健康检查线程

18:     curl_global_cleanup();
        // [清理] libcurl
19: }
```

---

### 3.2.4 核心方法详解

#### 方法1: registerService()

**实现逐行分析** ([service_registry.cpp:27-60](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/service_registry.cpp#L27-L60)):

```cpp
27: bool ConsulServiceRegistry::registerService(const ServiceEndpoint& endpoint) {

    // ==== [步骤1] 生成service_id ====

28:     std::string service_id = getServiceId(endpoint);
        // [格式] "UserService-192.168.1.100-8080"

    // ==== [步骤2] 构造JSON ====

30:     Json::Value service_json;
31:     service_json["ID"] = service_id;
32:     service_json["Name"] = endpoint.service_name;
33:     service_json["Address"] = endpoint.host;
34:     service_json["Port"] = endpoint.port;
35:     service_json["Tags"] = Json::Value(Json::arrayValue);
36:     service_json["Meta"] = Json::Value(Json::objectValue);

38:     for (const auto& pair : endpoint.metadata) {
39:         service_json["Meta"][pair.first] = pair.second;
            // [元数据] 转换为JSON对象
40:     }\n
42:     Json::StreamWriterBuilder builder;
43:     std::string json_string = Json::writeString(builder, service_json);
        // [序列化] JSON对象→字符串

    // ==== [步骤3] HTTP请求 ====

45:     std::string url = "http://" + consul_address_ + "/v1/agent/service/register";
46:     std::string response = makeHttpRequest("PUT", url, json_string);

48:     if (response.empty()) {
49:         LOG_ERROR("Failed to register service: " + service_id);
50:         return false;
51:     }

    // ==== [步骤4] 缓存 ====

54:     std::lock_guard<std::mutex> lock(services_mutex_);
55:     registered_services_[service_id] = endpoint;
        // [记录] 保存已注册服务

58:     LOG_INFO("Service registered: " + service_id);
59:     return true;
60: }
```

**JSON示例**：

```json
{
  "ID": "UserService-192.168.1.100-8080",
  "Name": "UserService",
  "Address": "192.168.1.100",
  "Port": 8080,
  "Tags": [],
  "Meta": {
    "version": "2.0.0",
    "zone": "us-west-1a"
  }
}
```

---

#### 方法2: discoverServices()

**实现分析** ([service_registry.cpp:75-92](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/service_registry.cpp#L75-L92)):

```cpp
75: std::vector<ServiceEndpoint> ConsulServiceRegistry::discoverServices(
76:     const std::string& service_name) {

    // ==== [步骤1] HTTP请求 ====

76:     std::string url = "http://" + consul_address_ + "/v1/health/service/" + service_name;
        // [Consul API] /v1/health/service/{name} 返回健康的服务

77:     std::string response = makeHttpRequest("GET", url);

79:     if (response.empty()) {
80:         LOG_ERROR("Failed to discover services: " + service_name);
81:         return {};
82:     }

    // ==== [步骤2] 解析JSON ====

84:     std::vector<ServiceEndpoint> services = parseServiceList(response);
        // [解析] JSON数组 → vector<ServiceEndpoint>

    // ==== [步骤3] 缓存 ====

87:     std::lock_guard<std::mutex> lock(services_mutex_);
88:     discovered_services_[service_name] = services;
        // [缓存] 避免频繁HTTP请求

91:     return services;
92: }
```

**Consul响应示例**：

```json
[
  {
    "Service": {
      "ID": "UserService-192.168.1.100-8080",
      "Service": "UserService",
      "Address": "192.168.1.100",
      "Port": 8080,
      "Meta": { "zone": "us-west-1a" }
    },
    "Checks": [{ "Status": "passing" }]
  }
]
```

---

#### 方法3: updateHeartbeat()

**实现** ([service_registry.cpp:111-116](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/service_registry.cpp#L111-L116)):

```cpp
111: bool ConsulServiceRegistry::updateHeartbeat(const std::string& service_id) {
112:     std::string url = "http://" + consul_address_ +
113:                       "/v1/agent/check/pass/service:" + service_id;
         // [Consul API] 标记检查通过

114:     std::string response = makeHttpRequest("PUT", url);

115:     return !response.empty();
116: }
```

**心跳机制**：

```
服务实例 ──30秒──→ updateHeartbeat("UserService-...")
                              ↓
                   Consul更新检查状态为"passing"
                              ↓
                   超过TTL未心跳 → 状态变为"critical"
```

---

#### 方法4: healthCheckLoop()

**实现** ([service_registry.cpp:148-159](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/service_registry.cpp#L148-L159)):

```cpp
148: void ConsulServiceRegistry::healthCheckLoop() {
149:     while (health_check_running_) {
150:         {
151:             std::lock_guard<std::mutex> lock(services_mutex_);
152:             for (const auto& pair : registered_services_) {
153:                 updateHeartbeat(pair.first);
                    // [心跳] 为每个已注册服务发送心跳
154:             }
155:         }

157:         std::this_thread::sleep_for(std::chrono::seconds(30));
            // [间隔] 30秒一次
158:     }
159: }
```

**启动/停止** ([service_registry.cpp:124-142](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/service_registry.cpp#L124-L142)):

```cpp
124: void ConsulServiceRegistry::startHealthCheck() {
125:     if (health_check_running_) {
126:         return;
127:     }

129:     health_check_running_ = true;
130:     health_check_thread_ = std::thread([this]() {
131:         healthCheckLoop();
132:     });
133: }

135: void ConsulServiceRegistry::stopHealthCheck() {
136:     if (health_check_running_) {
137:         health_check_running_ = false;
138:         if (health_check_thread_.joinable()) {
139:             health_check_thread_.join();
140:         }
141:     }
142: }
```

---

### 3.2.5 HTTP通信实现

#### makeHttpRequest()

**实现逐行分析** ([service_registry.cpp:161-195](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/service_registry.cpp#L161-L195)):

```cpp
161: std::string ConsulServiceRegistry::makeHttpRequest(
162:     const std::string& method,
163:     const std::string& url,
164:     const std::string& body) {

165:     CURL* curl = curl_easy_init();
166:     if (!curl) {
167:         return "";
168:     }

169:     std::string response_data;

    // ==== [配置curl] ====

171:     curl_easy_setopt(curl, CURLOPT_URL, url.c_str());
        // [URL] 设置请求地址

172:     curl_easy_setopt(curl, CURLOPT_WRITEFUNCTION, [](void* contents, size_t size, size_t nmemb, std::string* data) {
173:         data->append((char*)contents, size * nmemb);
174:         return size * nmemb;
175:     });
        // [回调] 接收响应数据

176:     curl_easy_setopt(curl, CURLOPT_WRITEDATA, &response_data);
        // [数据] 存储到response_data

177:     curl_easy_setopt(curl, CURLOPT_TIMEOUT, 10L);
        // [超时] 10秒

    // ==== [PUT方法特殊处理] ====

179:     if (method == "PUT") {
180:         curl_easy_setopt(curl, CURLOPT_CUSTOMREQUEST, "PUT");
181:         if (!body.empty()) {
182:             curl_easy_setopt(curl, CURLOPT_POSTFIELDS, body.c_str());
                // [Body] 发送JSON数据
183:         }
184:     }

    // ==== [执行请求] ====

186:     CURLcode res = curl_easy_perform(curl);
187:     curl_easy_cleanup(curl);

189:     if (res != CURLE_OK) {
190:         LOG_ERROR("HTTP request failed: " + std::string(curl_easy_strerror(res)));
191:         return "";
192:     }

194:     return response_data;
195: }
```

**lambda回调函数**：

```cpp
[](void* contents, size_t size, size_t nmemb, std::string* data) {
    data->append((char*)contents, size * nmemb);
    return size * nmemb;
}
```

- libcurl每次接收到数据就调用此函数
- `contents`: 数据指针
- `size * nmemb`: 数据大小
- `data`: 用户指针（response_data）

---

### 3.2.6 JSON解析实现

#### parseServiceList()

**实现** ([service_registry.cpp:197-223](file:///Users/panyihang/Downloads/Projects/-agent-communication/src/service_registry.cpp#L197-L223)):

```cpp
197: std::vector<ServiceEndpoint> ConsulServiceRegistry::parseServiceList(
198:     const std::string& json_response) {

199:     std::vector<ServiceEndpoint> services;

    // ==== [解析JSON] ====

200:     Json::Value root;
201:     Json::Reader reader;
202:     if (!reader.parse(json_response, root)) {
203:         LOG_ERROR("Failed to parse service list JSON");
204:         return services;
205:     }

    // ==== [遍历数组] ====

207:     for (const auto& service : root) {
208:         ServiceEndpoint endpoint;
209:         endpoint.host = service["Service"]["Address"].asString();
210:         endpoint.port = service["Service"]["Port"].asInt();
211:         endpoint.service_name = service["Service"]["Service"].asString();
212:         endpoint.is_healthy = service["Checks"][0]["Status"].asString() == "passing";
            // [健康检查] 从Checks数组获取

        // ==== [解析元数据] ====

214:         const auto& meta = service["Service"]["Meta"];
215:         for (const auto& key : meta.getMemberNames()) {
216:             endpoint.metadata[key] = meta[key].asString();
217:         }

219:         services.push_back(endpoint);
220:     }

222:     return services;
223: }
```

---

## 第5部分：使用示例

### 示例1：完整服务注册流程

```cpp
#include "agent_rpc/service_registry.h"

int main() {
    // 1. 创建注册中心
    auto registry = std::make_shared<ConsulServiceRegistry>();
    registry->initialize("localhost:8500");

    // 2. 准备服务端点
    ServiceEndpoint endpoint;
    endpoint.host = "192.168.1.100";
    endpoint.port = 8080;
    endpoint.service_name = "UserService";
    endpoint.version = "2.0.0";
    endpoint.metadata["zone"] = "us-west-1a";
    endpoint.metadata["weight"] = "100";

    // 3. 注册服务
    if (registry->registerService(endpoint)) {
        std::cout << "Service registered successfully" << std::endl;
    }

    // 4. 启动健康检查
    registry->startHealthCheck();

    // 5. 运行服务...
    runServer();

    // 6. 退出前注销
    std::string service_id = registry->getServiceId(endpoint);
    registry->unregisterService(service_id);

    return 0;
}
```

---

### 示例2：服务发现与负载均衡

```cpp
// 客户端代码
auto registry = std::make_shared<ConsulServiceRegistry>();
registry->initialize("localhost:8500");

// 发现服务
auto endpoints = registry->discoverServices("UserService");
std::cout << "Found " << endpoints.size() << " instances" << std::endl;

// 配合负载均衡
auto lb = LoadBalancerFactory::createLoadBalancer(
    LoadBalanceStrategy::ROUND_ROBIN
);

// 选择实例
auto selected = lb->selectEndpoint(endpoints);
std::cout << "Selected: " << selected.host << ":" << selected.port << std::endl;

// 发起RPC调用
auto response = callRpc(selected);
```

---

### 示例3：监听服务变化

```cpp
registry->watchServices("UserService", [&lb](const auto& endpoints) {
    LOG_INFO("Service list updated, count: " + std::to_string(endpoints.size()));

    // 自动更新负载均衡器
    lb->updateEndpoints(endpoints);

    // 记录每个实例
    for (const auto& ep : endpoints) {
        LOG_INFO("  - " + ep.host + ":" + std::to_string(ep.port) +
                 " (healthy: " + (ep.is_healthy ? "yes" : "no") + ")");
    }
});
```

---

## 设计亮点

### 亮点1：HTTP客户端复用libcurl

**好处**：

- 成熟稳定的HTTP库
- 支持多种协议
- 跨平台

### 亮点2：JSON处理

**使用jsoncpp**：

- 简单的API
- 支持序列化和反序列化

### 亮点3：自动健康检查线程

**工作流程**：

```
注册服务 → startHealthCheck() → 后台线程每30秒发送心跳
```

**好处**：

- 无需手动维护心跳
- 自动保持服务在线状态

---

## 下一部分

继续阅读：[Part 3: MemoryServiceRegistry与总结](./06_ServiceRegistry_Part3_Summary.md)

本部分详细分析了ConsulServiceRegistry的完整实现。下一部分将讲解MemoryServiceRegistry和模块总结。
