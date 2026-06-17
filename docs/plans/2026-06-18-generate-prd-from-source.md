# 从源码生成 PRD 文档计划

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**目标：** 通过 AI 逐模块分析 OpenClaw 项目源代码，整理出完整的产品需求说明文档（PRD），保存到 `develop/prd/` 目录下。

**架构：** 按照核心运行时、包库、插件系统、通道集成、技能系统、UI/应用、文档等的分层顺序，逐一分析每个模块的源码结构、职责、接口和交互关系，提炼为结构化的 PRD 章节。每个模块产出独立的编号 Markdown 文件。

**输出目录：** `develop/prd/`（所有 PRD 文档存放于此）

**输出格式：** 每个文件的顶级标题使用 `#`，包含概述、功能需求、架构要点、接口契约、配置项等标准 PRD 内容。

---

### Task 1: 初始化 PRD 目录和总纲

**文件：**

- Create: `develop/prd/01-overview.md`

**Step 1: 创建目录和总纲文件**

创建 `develop/prd/` 目录，写入 `01-overview.md`，内容包含：

- 项目名称、定位（单用户本地 AI 助手）
- 一句话描述
- 核心价值主张
- 目标用户群体
- 整体产品架构总览图（文字描述）
- 后续文档索引表（列出 02-14 各章节标题）

**Step 2: Commit**

```bash
git add develop/prd/01-overview.md
git commit -m "prd: add overview document"
```

---

### Task 2: 分析核心模块 - 网关与会话管理

**文件：**

- Create: `develop/prd/02-gateway-session.md`

**分析范围：**

- `src/gateway/` — 网关核心，负责消息路由、会话管理
- `src/sessions/` — 会话状态管理
- `src/routing/` — 路由逻辑
- `packages/gateway-protocol/` — 网关协议定义

**Step 1: 逐文件阅读上述目录的入口文件、主类型定义和核心逻辑**

重点提炼：

- 网关职责与消息流转路径
- 会话生命周期管理
- 路由规则与决策机制
- 协议定义（消息格式、枚举、接口）
- 关键配置项

**Step 2: 写入 PRD 文档到 `develop/prd/02-gateway-session.md`**

**Step 3: Commit**

```bash
git add develop/prd/02-gateway-session.md
git commit -m "prd: add gateway and session management"
```

---

### Task 3: 分析核心模块 - 代理引擎与 LLM 编排

**文件：**

- Create: `develop/prd/03-agent-llm.md`

**分析范围：**

- `src/agents/` — 代理引擎核心
- `src/llm/` — LLM 调用与编排
- `packages/agent-core/` — 代理核心抽象
- `packages/llm-core/` — LLM 核心抽象
- `packages/llm-runtime/` — LLM 运行时

**Step 1: 逐文件阅读上述目录**

重点提炼：

- 代理生命周期（创建、运行、终止）
- LLM 调用流程（请求构建、重试、超时、流式响应）
- 工具调用机制
- 多模型编排逻辑
- 代理上下文管理

**Step 2: 写入 PRD 文档到 `develop/prd/03-agent-llm.md`**

**Step 3: Commit**

```bash
git add develop/prd/03-agent-llm.md
git commit -m "prd: add agent engine and LLM orchestration"
```

---

### Task 4: 分析核心模块 - 配置系统与 CLI

**文件：**

- Create: `develop/prd/04-config-cli.md`

**分析范围：**

- `src/config/` — 配置加载、验证、管理
- `src/cli/` — 命令行界面
- `src/bootstrap/` — 启动引导流程
- `src/daemon/` — 守护进程管理

**Step 1: 逐文件阅读**

重点提炼：

- 配置文件的格式、位置、加载顺序
- 配置项分类（核心、提供商、通道、技能）
- CLI 命令树和交互模式
- 启动流程（初始化、检查、启动服务）
- 配置验证与迁移机制

**Step 2: 写入 PRD 文档**

**Step 3: Commit**

```bash
git add develop/prd/04-config-cli.md
git commit -m "prd: add config and CLI"
```

---

### Task 5: 分析核心模块 - 安全、认证与密钥管理

**文件：**

- Create: `develop/prd/05-security-auth.md`

**分析范围：**

- `src/security/` — 安全策略
- `src/secrets/` — 密钥管理
- `src/pairing/` — 设备配对
- `security/` — 安全文档

**Step 1: 逐文件阅读**

**Step 2: 写入 PRD 文档**

**Step 3: Commit**

```bash
git add develop/prd/05-security-auth.md
git commit -m "prd: add security and auth"
```

---

### Task 6: 分析核心模块 - 记忆系统与上下文引擎

**文件：**

- Create: `develop/prd/06-memory-context.md`

**分析范围：**

- `src/memory/` — 记忆存储与检索
- `src/context-engine/` — 上下文管理引擎
- `src/memory-host-sdk/` — 记忆宿主 SDK
- `packages/memory-host-sdk/` — 记忆宿主 SDK 包

**Step 1: 逐文件阅读**

**Step 2: 写入 PRD 文档**

**Step 3: Commit**

```bash
git add develop/prd/06-memory-context.md
git commit -m "prd: add memory and context engine"
```

---

### Task 7: 分析核心模块 - MCP 服务器与工具系统

**文件：**

- Create: `develop/prd/07-mcp-tools.md`

**分析范围：**

- `src/mcp/` — MCP 服务器实现
- `src/tools/` — 工具系统
- `packages/tool-call-repair/` — 工具调用修复

**Step 1: 逐文件阅读**

**Step 2: 写入 PRD 文档**

**Step 3: Commit**

```bash
git add develop/prd/07-mcp-tools.md
git commit -m "prd: add MCP and tool system"
```

---

### Task 8: 分析提供商集成（Provider Adapters）

**文件：**

- Create: `develop/prd/08-provider-integrations.md`

**分析范围：**

- `src/provider-runtime/` — 提供商运行时
- `src/model-catalog/` — 模型目录
- `packages/model-catalog-core/` — 模型目录核心
- 代表性 extensions（如 `extensions/openai/`、`extensions/anthropic/`、`extensions/deepseek/` 等）

**Step 1: 阅读提供商运行时框架和至少 3 个主流提供商扩展**

**Step 2: 写入 PRD 文档**

**Step 3: Commit**

```bash
git add develop/prd/08-provider-integrations.md
git commit -m "prd: add provider integrations"
```

---

### Task 9: 分析通道集成（Channel Adapters）

**文件：**

- Create: `develop/prd/09-channel-integrations.md`

**分析范围：**

- `src/channels/` — 通道框架
- 代表性通道扩展（如 `extensions/telegram/`、`extensions/discord/`、`extensions/wechat/`、`extensions/whatsapp/` 等）

**Step 1: 阅读通道框架和至少 4 个主流通道扩展**

**Step 2: 写入 PRD 文档**

**Step 3: Commit**

```bash
git add develop/prd/09-channel-integrations.md
git commit -m "prd: add channel integrations"
```

---

### Task 10: 分析插件系统与 SDK

**文件：**

- Create: `develop/prd/10-plugin-system.md`

**分析范围：**

- `src/plugins/` — 插件加载器
- `src/plugin-sdk/` — 插件 SDK
- `packages/plugin-sdk/` — 插件 SDK 包
- `packages/plugin-package-contract/` — 插件包合约

**Step 1: 逐文件阅读**

**Step 2: 写入 PRD 文档**

**Step 3: Commit**

```bash
git add develop/prd/10-plugin-system.md
git commit -m "prd: add plugin system and SDK"
```

---

### Task 11: 分析技能系统（Skills）

**文件：**

- Create: `develop/prd/11-skills.md`

**分析范围：**

- `src/skills/` — 技能框架
- `skills/` 目录下的技能包结构

**Step 1: 阅读技能框架和几个代表性技能包**

**Step 2: 写入 PRD 文档**

**Step 3: Commit**

```bash
git add develop/prd/11-skills.md
git commit -m "prd: add skills system"
```

---

### Task 12: 分析 Web UI 和原生应用

**文件：**

- Create: `develop/prd/12-ui-apps.md`

**分析范围：**

- `ui/` — Web 控制面板
- `apps/ios/` — iOS 应用
- `apps/android/` — Android 应用
- `apps/macos/` — macOS 应用

**Step 1: 阅读 UI 和应用代码结构**

**Step 2: 写入 PRD 文档**

**Step 3: Commit**

```bash
git add develop/prd/12-ui-apps.md
git commit -m "prd: add UI and native apps"
```

---

### Task 13: 分析媒体处理能力

**文件：**

- Create: `develop/prd/13-media-capabilities.md`

**分析范围：**

- `src/media/` — 媒体核心
- `src/media-generation/` — 媒体生成
- `src/media-understanding/` — 媒体理解
- `src/tts/` — 语音合成
- `src/realtime-transcription/` — 实时转录
- `packages/media-core/` — 媒体核心包
- `packages/media-generation-core/` — 媒体生成核心
- `packages/speech-core/` — 语音核心

**Step 1: 逐文件阅读**

**Step 2: 写入 PRD 文档**

**Step 3: Commit**

```bash
git add develop/prd/13-media-capabilities.md
git commit -m "prd: add media capabilities"
```

---

### Task 14: 分析扩展能力集（杂项扩展）

**文件：**

- Create: `develop/prd/14-other-extensions.md`

**分析范围：**

- 剩余未被前面章节覆盖的重要扩展（如 `extensions/browser/`、`extensions/document-extract/`、`extensions/llm-task/` 等）
- `extensions/acpx/` — ACP 扩展
- `extensions/active-memory/` — 主动记忆
- `extensions/diagnostics-otel/`、`extensions/diagnostics-prometheus/` — 可观测性

**Step 1: 阅读剩余重要扩展**

**Step 2: 写入 PRD 文档**

**Step 3: Commit**

```bash
git add develop/prd/14-other-extensions.md
git commit -m "prd: add other extensions"
```

---

### Task 15: 生成 PRD 索引/目录页

**文件：**

- Create: `develop/prd/README.md`

**Step 1: 编写 PRD 目录页**

汇总所有 14 个 PRD 文件，生成带链接的目录页，包含：

- 每个文件章节的简要摘要
- 文件间的依赖关系指引
- 建议阅读顺序

**Step 2: Commit**

```bash
git add develop/prd/README.md
git commit -m "prd: add README index"
```

---

## 执行顺序

1. 按 Task 1 → Task 2 → ... → Task 15 顺序执行。
2. 每个 Task 需要前一个 Task 已完成（因为后续章节可能引用前面章节的内容）。
3. 每个 Task 内部：阅读源码 → 提炼要点 → 写入 PRD → Commit。

## 注意事项

- 每个 PRD 文件是独立的，但应互相引用保持一致。
- 分析时优先关注**入口文件、类型定义、核心接口**，不需要逐行阅读所有代码。
- PRD 内容应包括：功能概述、用户故事、架构要点、关键接口、配置项、依赖关系。
- 避免在 PRD 中写入实现细节，保持产品需求层面。
