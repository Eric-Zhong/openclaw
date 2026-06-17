# 代理引擎与 LLM 编排

## 概述

代理引擎（Agent Engine）是 OpenClaw 的核心智能层，负责管理 AI 代理的生命周期——从创建、运行到终止的全流程。它接收来自网关的路由消息，调用 LLM（大语言模型）进行处理，解析和执行工具调用，并将结果返回给用户。LLM 编排层则封装了与各种模型提供商的通信逻辑，支持同步、流式响应、重试和超时等机制。

## 功能需求

### 1. 代理生命周期管理

- **需求描述：** 管理 AI 代理的创建、运行、暂停、恢复、终止全生命周期
- **用户故事：** 用户从通道发送消息，网关路由到指定代理，代理引擎创建或恢复会话，启动 LLM 调用，处理响应
- **功能要点：**
  - 代理创建：支持根据配置创建新代理实例
  - 代理运行：消息驱动的运行循环，从消息输入到响应输出
  - 会话管理：代理与会话一一对应，支持多会话并行运行
  - 代理终止：正常完成、超时、主动取消、阻塞等多种终止原因
  - 会话分叉（fork）支持

### 2. LLM 调用与编排

- **需求描述：** 封装对多种 LLM 提供商的调用逻辑
- **用户故事：** 代理引擎根据配置选择合适的模型、构建请求、调用 API、处理响应
- **功能要点：**
  - 请求构建：将代理上下文和用户输入转换为 LLM API 请求
  - 流式响应：支持 SSE 流式输出，实时向用户展示生成内容
  - 同步/异步调用：两种模式支持不同场景
  - 重试机制：网络错误、速率限制等情况下自动重试
  - 超时控制：软超时和硬超时两级控制
  - 多提供商适配：统一接口适配 50+ 模型提供商

### 3. 工具调用系统

- **需求描述：** 让 AI 代理能够调用预定义的工具（函数）
- **用户故事：** 用户要求 AI 搜索网页，AI 将工具调用请求返回给引擎，引擎执行搜索工具并返回结果
- **功能要点：**
  - 工具注册：向代理暴露可用工具列表
  - 工具选择：AI 自主选择需要调用的工具和参数
  - 工具执行：引擎执行工具并收集结果
  - 工具结果注入：将工具执行结果注入到下一次 LLM 请求中
  - 工具策略：沙箱策略、文件策略、提供商策略、发送者策略、群组策略、子代理策略
  - 工具调用前钩子：提供自定义处理逻辑的钩子

### 4. 代理作用域管理

- **需求描述：** 管理代理的配置作用域，包括模型选择、工作空间、技能过滤等
- **功能要点：**
  - 模型选择：从显式配置到自动回退的级联模型解析
  - 工作空间：每个代理有自己的工作目录
  - 上下文限制：管理代理的上下文窗口大小
  - 技能过滤：配置代理可用的技能集
  - 子代理模型选择：子代理可以覆盖或继承模型回退策略

### 5. 多会话并行

- **需求描述：** 支持同一代理与多个用户/会话同时交互
- **用户故事：** 代理在忙碌处理一个对话时，可以排队或并行处理新到来的消息
- **功能要点：**
  - 会话级别状态隔离
  - 会话键机制保证唯一性
  - 并发限制可配置

## 架构要点

### 分层架构

```
┌────────────────────────────────────────────┐
│         网关层（消息路由）                   │
└────────────────┬───────────────────────────┘
                 │
┌────────────────▼───────────────────────────┐
│         代理会话层                          │
│   AgentSession / AgentSessionRuntime       │
│   - 会话创建/切换/分叉                     │
│   - 消息发送与管理                         │
└────────────────┬───────────────────────────┘
                 │
┌────────────────▼───────────────────────────┐
│         代理命令层                          │
│   agent-command.ts                         │
│   - 会话选择                               │
│   - 模型选择                               │
│   - 交付发送                               │
└────────────────┬───────────────────────────┘
                 │
┌────────────────▼───────────────────────────┐
│         核心代理层                          │
│   packages/agent-core/src/agent.ts         │
│   - 代理抽象类/接口                        │
│   - 工具调用编排                           │
│   - 运行循环                               │
└────────────────┬───────────────────────────┘
                 │
┌────────────────▼───────────────────────────┐
│         LLM 调用层                         │
│   src/llm/providers/*.ts                  │
│   - 请求构建                               │
│   - API 调用                               │
│   - 流式解析                              │
│   - 重试/超时                             │
└────────────────┬───────────────────────────┘
                 │
┌────────────────▼───────────────────────────┐
│         提供商适配器                        │
│   Anthropic / OpenAI / Google / ...        │
└───────────────────────────────────────────┘
```

### 代理运行终结状态

代理运行可能以以下原因终止：

| 原因           | 说明                     |
| -------------- | ------------------------ |
| `completed`    | 正常完成                 |
| `hard_timeout` | 硬超时（超时后强制终止） |
| `timed_out`    | 软超时                   |
| `cancelled`    | 用户主动取消             |
| `aborted`      | 系统主动中止             |
| `blocked`      | 被阻塞（如等待审批）     |
| `failed`       | 执行失败                 |

### 模型选择级联

1. 代理显式配置的模型
2. 自动回退探测的可用模型
3. 提供商默认模型
4. 全局默认模型

## 关键接口

### 代理核心接口

```
Agent (packages/agent-core)
  - 继承 CoreAgent 抽象类
  - 注入 AgentCoreRuntimeDeps (completeSimple, streamSimple)
  - 管理工具注册、调用和结果注入
  - 运行循环：消息 → LLM 请求 → 响应/工具调用 → LLM 请求...
```

### 代理作用域接口

```
resolveSessionAgentId(sessionKey)    → agentId
resolveAgentConfig(agentId)          → ResolvedAgentConfig
resolveAgentWorkspaceDir(agentId)    → 目录路径
resolveAgentContextLimits(agentId)   → 上下文限制
resolveAgentExecutionContract(agentId) → 执行合约
resolveAgentSkillsFilter(agentId)    → 技能过滤器
resolveEffectiveModelPrimary(agentId) → 主模型
resolveEffectiveModelFallbacks(agentId) → 模型回退列表
```

### 运行终止结果

```
AgentRunTerminalReason = "completed" | "hard_timeout" | "timed_out"
  | "cancelled" | "aborted" | "blocked" | "failed"

buildAgentRunTerminalOutcome(reason, diagnostics?)
mergeAgentRunTerminalOutcome(outer, inner)
```

### 工具系统接口

```
AnyAgentTool = {
  name: string
  description: string
  schema: JSON Schema
  handler: (args) => Promise<ToolResult>
}

AgentToolPolicy:
  - sandboxPolicy: 文件沙箱
  - configPolicy: 配置策略
  - providerPolicy: 提供商策略
  - senderPolicy: 发送者策略
  - groupPolicy: 群组策略
  - subagentPolicy: 子代理策略
```

## 配置项

### 代理配置

| 配置项                       | 类型       | 说明               |
| ---------------------------- | ---------- | ------------------ |
| `agents.<id>.model`          | `string`   | 使用的模型名称     |
| `agents.<id>.provider`       | `string`   | 模型提供商         |
| `agents.<id>.systemPrompt`   | `string`   | 系统提示词         |
| `agents.<id>.contextLimit`   | `number`   | 上下文窗口大小限制 |
| `agents.<id>.timeout`        | `number`   | 运行超时时间       |
| `agents.<id>.tools`          | `string[]` | 允许的工具列表     |
| `agents.<id>.skills`         | `string[]` | 启用的技能过滤器   |
| `agents.<id>.workspace`      | `string`   | 工作空间路径       |
| `agents.<id>.modelFallbacks` | `string[]` | 模型回退列表       |

### 会话配置

| 配置项                         | 类型     | 说明                    |
| ------------------------------ | -------- | ----------------------- |
| `sessions.<key>.model`         | `string` | 会话级别模型覆盖        |
| `sessions.<key>.sendPolicy`    | `string` | 发送策略（auto/manual） |
| `sessions.<key>.thinkingLevel` | `string` | 思考级别                |

## 依赖关系

- **核心包：** `packages/agent-core/`（代理抽象）、`packages/llm-core/`（LLM 抽象）、`packages/llm-runtime/`（LLM 运行时实现）
- **内部依赖：** `src/gateway/`（消息路由输入）、`src/sessions/`（会话状态）、`src/tools/`（工具实现）、`src/skills/`（技能框架）
- **外部依赖：** 各模型提供商的 API（OpenAI、Anthropic、Google 等）

---

_本文档由 AI 分析 OpenClaw 源码自动生成，仅供参考。_
