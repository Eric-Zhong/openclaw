# 网关与会话管理

## 概述

网关（Gateway）是 OpenClaw 的网络入口层，负责接收来自各类通道（Telegram、Discord、微信等）和 UI 客户端（Web、CLI、原生应用）的消息，进行路由调度与会话管理。它作为控制平面连接用户接入层与代理引擎层。

## 功能需求

### 1. HTTP/S 服务

- **需求描述：** 提供统一的 HTTP/S 服务器，路由所有传入流量
- **用户故事：** 用户通过任意通道发送消息，网关正确接收并分发到对应代理
- **功能要点：**
  - 支持 HTTP 和 HTTPS 两种模式
  - 支持 WebSocket 升级以用于实时通信
  - 处理 control UI 的静态资源和 API 请求
  - 处理插件 HTTP 请求和 WebSocket 升级
  - 支持 hooks 的 Webhook 回调

### 2. 消息路由

- **需求描述：** 根据通道、账户、对端信息将消息路由到正确的代理会话
- **用户故事：** 用户在 Telegram 群组中与机器人对话，消息被路由到该群组绑定的代理会话
- **功能要点：**
  - 支持基于通道的路由绑定
  - 支持基于账户的路由绑定
  - 支持基于对端（peer）的路由绑定
  - 支持基于 Discord 成员角色 ID 的路由
  - 支持群组/团队作用域的路由
  - 支持通配符匹配和默认路由回退
  - DM 范围策略支持：`main`、`per-peer`、`per-channel-peer`、`per-account-channel-peer`

### 3. 会话管理

- **需求描述：** 管理代理与用户间的会话生命周期
- **用户故事：** 用户与 AI 的每次对话被组织为一个会话，支持创建、发送、中止、删除等操作
- **功能要点：**
  - 会话 ID 采用 UUID 格式
  - 会话键格式：`agent:{agentId}:{scopeKey}`
  - 支持创建、发送消息、更新偏好、中止、删除、压缩会话
  - 会话生命周期事件的发布-订阅机制
  - 支持会话级别模型覆盖和发送策略

### 4. 协议定义

- **需求描述：** 定义网关客户端与服务器通信的协议格式
- **功能要点：**
  - 使用 TypeBox（TypeScript 运行时类型系统）定义 Schema
  - 涵盖代理管理、会话管理、通道控制、配置操作、密钥管理、任务调度等
  - 支持 JSON Schema 验证器自动生成
  - 跨包共享相同的类型定义

### 5. 认证与授权

- **需求描述：** 控制谁可以连接到网关
- **用户故事：** 用户配置密码或 token 后，客户端需要通过认证才能连接
- **功能要点：**
  - 支持无认证模式（none）
  - 支持 Token 认证
  - 支持密码认证
  - 支持 Trusted Proxy 认证
  - 支持设备配对自动批准
  - 认证速率限制

### 6. MCP 回环服务器

- **需求描述：** 提供 JSON-RPC 2.0 接口，供本地 MCP 客户端访问网关作用域工具
- **用户故事：** MCP 客户端通过 localhost HTTP 接口调用网关暴露的工具
- **功能要点：**
  - 在 127.0.0.1 启动 bearer-token 保护的 HTTP 服务器
  - 支持 JSON-RPC 2.0 协议
  - 工具作用域解析和缓存（30s TTL）
  - 安全：仅接受安全的 HTTP method

### 7. 发送策略与审批

- **需求描述：** 控制消息何时发送以及对敏感操作的审批流程
- **功能要点：**
  - 支持发送策略（自动、手动等）
  - 执行审批管理器处理安全敏感操作
  - 支持 iOS 推送通知审批

## 架构要点

### 分层结构

```
用户输入（通道/Web UI/CLI）
        │
        ▼
┌──────────────────────┐
│   HTTP Server        │  （server-http.ts）
│   WebSocket Server   │
│   MCP Loopback       │
└──────┬───────────────┘
       │
┌──────▼───────────────┐
│   路由解析器          │  （resolve-route.ts）
│   → 绑定额匹配       │  （bindings.ts, binding-scope.ts）
│   → 会话键构建       │  （session-key.ts）
│   → 账户解析         │  （account-lookup.ts）
└──────┬───────────────┘
       │
┌──────▼───────────────┐
│   会话管理器          │  （src/sessions/）
│   → 会话生命周期      │
│   → 聊天类型推导      │
│   → 模型/级别覆盖     │
└──────┬───────────────┘
       │
       ▼
   代理引擎层
```

### 关键设计决策

1. **无状态网关 + 有状态代理：** 网关本身尽量保持无状态，会话状态由代理引擎管理
2. **协议驱动设计：** 所有跨进程通信使用 TypeBox Schema 定义，保证类型安全
3. **可插拔认证：** 认证模式可配置，支持从无需认证到多层次安全保障
4. **级联路由匹配：** 从精确匹配（peer）到宽松匹配（账户、通道、默认）的级联策略

## 接口契约

### 网关协议方法（部分）

| 方法               | 参数                    | 结果                   | 说明           |
| ------------------ | ----------------------- | ---------------------- | -------------- |
| `sessions.create`  | `SessionsCreateParams`  | `SessionsCreateResult` | 创建新会话     |
| `sessions.send`    | `SessionsSendParams`    | -                      | 发送消息到会话 |
| `sessions.list`    | `SessionsListParams`    | `SessionsListResult`   | 列举会话       |
| `sessions.patch`   | `SessionsPatchParams`   | -                      | 更新会话偏好   |
| `sessions.abort`   | `SessionsAbortParams`   | -                      | 中止会话运行   |
| `sessions.delete`  | `SessionsDeleteParams`  | -                      | 删除会话       |
| `sessions.compact` | `SessionsCompactParams` | -                      | 压缩会话记录   |
| `agents.create`    | `AgentsCreateParams`    | `AgentsCreateResult`   | 创建代理       |
| `agents.list`      | `AgentsListParams`      | `AgentsListResult`     | 列举代理       |
| `channels.start`   | `ChannelsStartParams`   | -                      | 启动通道       |
| `channels.stop`    | `ChannelsStopParams`    | -                      | 停止通道       |

### 路由接口

```
ResolvedAgentRoute = {
  agentId: string
  channel: string
  accountId: string
  sessionKey: string
  mainSessionKey: string
  lastRoutePolicy: "main" | "session"
  matchedBy: binding.peer | ...
}
```

### 会话键格式

```
agent:{agentId}:{scopeKey}
```

其中 scopeKey 根据 DM 范围策略构建，支持主键、对等键、通道-对等键、账户-通道-对等键等多种形式。

## 配置项

### 网关配置

| 配置项          | 类型                                                 | 默认值        | 说明                            |
| --------------- | ---------------------------------------------------- | ------------- | ------------------------------- |
| `auth.mode`     | `"none" \| "token" \| "password" \| "trusted-proxy"` | `"none"`      | 网关认证模式                    |
| `auth.token`    | `string`                                             | -             | 访问令牌（token 模式下使用）    |
| `auth.password` | `string`                                             | -             | 访问密码（password 模式下使用） |
| `port`          | `number`                                             | `9090`        | HTTP 监听端口                   |
| `host`          | `string`                                             | `"127.0.0.1"` | 监听地址                        |

### 路由绑定配置

绑定在 `openclaw.json` 的 `routes` 段中定义，支持：

- 通道绑定（channel）
- 账户绑定（accountId）
- 对端绑定（peer kind + peer id）
- 群组/团队作用域约束（guildId, teamId, roles）

## 依赖关系

- **内部依赖：** `src/agents/`（代理作用域）、`src/channels/`（聊天类型）、`src/config/`（配置类型）、`src/security/` 和 `src/secrets/`（认证）
- **包依赖：** `packages/gateway-protocol/`（协议类型）、`packages/normalization-core/`（字符串规范化）
- **外部依赖：** TypeBox（协议 Schema 定义）

---

_本文档由 AI 分析 OpenClaw 源码自动生成，仅供参考。_
