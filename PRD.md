# 📄 产品需求文档（PRD）：Android DDNS 服务 + Cloudflare Workers 代理架构（增强版）

## 一、产品背景与目标


构建一个安全、轻量、可扩展、易运维的 Android DDNS 客户端，通过 Cloudflare Workers 实现 DNS 更新代理，避免在终端暴露 API Token。系统支持公网 IP 变更检测、Webhook 通知（Telegram/PostgreSQL）、并预留管理后台接口。强调安全、异常处理、监控告警、权限与测试，确保生产级稳定性。

---

## 二、系统架构概览

Android App → Cloudflare Workers Proxy → Cloudflare DNS API → Webhook 通知模块 → PostgreSQL / Telegram / 日志系统

---

## 三、功能模块详解

### 1. Android 客户端


#### 功能点：
- 获取当前公网 IP（支持多端点冗余，自动切换，异常重试）
- 缓存上次 IP，仅在变更时触发更新
- 构造请求：包含 IP + var（设备标识，唯一且可吊销，支持生命周期管理）
- 发起 HTTPS 请求至 Cloudflare Workers，所有请求带签名与时间戳，防重放攻击
- 显示更新结果（成功/失败/跳过/异常），详细错误提示
- 异常处理：网络异常、端点不可用时自动重试，失败时本地记录并上报


#### 技术选型：
- Kotlin + Retrofit + Coroutine
- EncryptedSharedPreferences 存储 var
- WorkManager 定时任务（默认 15 分钟，可配置）
- 支持单元测试与端到端测试


#### 公网 IP 获取端点：
- https://api.ipify.org
- https://ipinfo.io/ip
- https://ipv4.icanhazip.com
- https://checkip.amazonaws.com

#### 其他：
- 日志采集与异常上报接口预留

---

### 2. Cloudflare Workers 代理服务


#### 功能点：
- 接收 Android 请求，解析 IP 与 var
- 校验 var 合法性（对接 KV 或 JWT 校验，支持注册/吊销/过期）
- 校验请求签名与时间戳，防止重放攻击
- 比对 IP 是否变化（KV 缓存）
- 使用内部 API Token 更新 DNS 记录，失败自动重试，支持回滚
- 触发 Webhook 通知（Telegram/PostgreSQL），异步队列处理，失败重试
- 写入日志（KV 或外部数据库），支持日志采集与监控
- 监控与告警：接口异常、频率超限、更新失败等自动告警


#### 示例逻辑结构：
```ts
if (!isValidVar(var)) return 403;
if (!isValidSignature(request)) return 403;
if (!isValidTimestamp(request)) return 403;
if (!isValidIP(ip)) return 400;
if (isRateLimited(var, ip)) return 429;
if (ip === lastIp) return 200 ("No Change");
try {
  updateDNS(ip);
  queueWebhook(ip, var);
  logUpdate(ip, var, "success");
  return 200 ("Updated");
} catch (e) {
  logUpdate(ip, var, "fail", e);
  alertOps(e);
  return 500 ("Update Failed");
}
```


#### 安全策略：
- 所有请求必须为 HTTPS
- API Token 存储于 Workers 环境变量
- 限制请求频率（如每小时最多一次，支持多维度限流）
- 校验 IP 格式合法性（IPv4/IPv6）
- 请求签名与时间戳校验，防止重放
- var 支持注册、吊销、过期，后台可管理
- 权限管理：后台操作需鉴权，日志审计

---

### 3. Cloudflare DNS 更新逻辑


#### API Endpoint：
PUT /zones/:zone_id/dns_records/:record_id

#### 请求体示例：
```json
{
  "type": "A",
  "name": "device.example.com",
  "content": "123.123.123.123",
  "ttl": 120,
  "proxied": false
}
```

#### 失败处理：
- DNS更新失败时自动重试，重试上限后告警并记录日志
- 支持回滚与补偿机制

---

### 4. Webhook 通知模块


#### 支持方式：
- Telegram Bot API：发送更新通知
- PostgreSQL 插入记录（IP、时间、设备标识）
- 可扩展至 Slack、Email、Webhook URL 等

#### 通知机制：
- Webhook异步队列，失败自动重试，超时/失败告警
- 支持通知模板与多语言

#### 示例 Telegram 消息：
✅ DNS Updated  
Device: device-001  
New IP: 123.123.123.123  
Time: 2025-09-16 17:36

---

### 5. 管理后台（预留）


#### 功能点：
- 配置 var → 域名映射关系，支持注册/吊销/过期
- 查看更新日志（IP、时间、状态、失败原因）
- 设置限流策略（频率、IP白名单、黑名单）
- 管理 Webhook 地址与通知方式
- 权限管理与操作审计
- 支持API文档自动生成与第三方集成

#### 技术建议：
- Cloudflare Pages + Workers 构建前后端
- 或接入现有管理系统（支持 REST API）

---


## 四、非功能性需求

| 项目       | 要求                                         |
|------------|----------------------------------------------|
| 安全性     | 不在终端暴露 API Token；所有通信 HTTPS；请求签名与时间戳校验；权限与审计 |
| 性能       | DNS 更新响应时间 < 3 秒；IP 检测 < 1 秒       |
| 可扩展性   | 支持多种通知方式与后端集成                   |
| 可维护性   | 模块化设计，支持热更新 Workers 脚本          |
| 兼容性     | Android 8.0+；支持 IPv4/IPv6 网络环境         |
| 高可用性   | Workers 多区域部署，自动故障转移             |
| 运维监控   | 日志采集、异常告警、健康检查                 |
| 可测试性   | 单元测试、集成测试、端到端测试覆盖           |

---


## 五、开发计划建议

| 阶段     | 内容                                      |
|----------|-------------------------------------------|
| 第 1 周  | Android 客户端开发（IP 检测 + 请求构造 + 异常处理 + 单元测试） |
| 第 2 周  | Cloudflare Workers 编写与部署（安全校验、限流、日志、监控） |
| 第 3 周  | DNS 更新逻辑 + Webhook 通知集成（失败重试、异步队列、告警） |
| 第 4 周  | 测试 + 日志记录 + 管理后台原型 + 权限与审计 + 端到端测试 |
| 持续     | 代码审查、自动化测试、灰度发布、文档完善、运维监控 |
```

