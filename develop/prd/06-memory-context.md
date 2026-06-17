# 记忆系统与上下文引擎

## 概述

记忆系统和上下文引擎是 OpenClaw 的"长时记忆"和"工作记忆"层。上下文引擎（Context Engine）管理每次对话的上下文窗口——决定哪些消息进入 LLM 上下文、何时压缩溢出内容。记忆系统（Memory System）提供长期记忆功能——通过向量嵌入和全文搜索实现语义记忆检索，通过"做梦"（Dreaming）机制实现知识的自动整理和提升。

## 功能需求

### 1. 上下文管理引擎

- **需求描述：** 管理 AI 对话的上下文窗口，决定哪些消息送入 LLM 以及如何压缩过期内容
- **用户故事：** 代理与用户进行了长时间对话，上下文窗口即将溢出，上下文引擎自动压缩历史记录
- **功能要点：**
  - 上下文摄入（Ingest）：将新消息纳入上下文管理
  - 上下文组装（Assemble）：构建送入 LLM 的消息序列
  - 上下文压缩（Compact）：当上下文溢出时压缩历史记录
  - 上下文引导（Bootstrap）：初始化新会话的上下文状态
  - 上下文维护（Maintain）：可选地在回合之间重写转录
  - 可插拔引擎架构：支持注册自定义上下文引擎实现

### 2. 记忆搜索与检索

- **需求描述：** 提供语义化的长期记忆搜索能力
- **用户故事：** 用户询问"上周我们讨论的那个项目方案"，AI 从记忆中检索相关片段
- **功能要点：**
  - 混合搜索：全文搜索（FTS）与向量搜索结合
  - 记忆文件管理：MEMORY.md + memory/ 目录下的多文件
  - Markdown 分块：基于 token 预算的重叠分块
  - 排名和评分：综合 vectorScore 和 textScore
  - 引用标注：搜索结果附带原始来源引用

### 3. 记忆做梦系统（Dreaming）

- **需求描述：** 自动整理、关联和提升记忆内容
- **用户故事：** 系统在空闲时（深夜）自动整理对话记录，提取关键信息写入长期记忆
- **功能要点：**
  - 三阶段做梦周期：
    - **Light（浅睡）**：每 6 小时，快速处理当日会话
    - **Deep（深睡）**：每天 3:00 AM，全面处理各类数据源
    - **REM（快速眼动）**：每周日 5:00 AM，深度模式发现
  - 数据源：daily、sessions、memory、logs、recall
  - 资源配置：每阶段有不同的速度、思考和预算设置
  - 短期提升（Short-term Promotion）：核心业务逻辑，决定哪些短期记忆被提升为长期记忆
  - 叙事记录（Narrative Recording）：将做梦结果写入叙事日志

### 4. 嵌入管理

- **需求描述：** 管理向量嵌入的生成和存储
- **功能要点：**
  - 内置嵌入提供者注册机制
  - 嵌入操作管理（创建、更新、删除）
  - 嵌入策略控制（何时、何内容需要嵌入）
  - 嵌入批处理优化
  - 嵌入可用性探测

### 5. 插件化的上下文引擎注册表

- **需求描述：** 允许第三方插件注册自定义上下文引擎实现
- **用户故事：** 开发者编写了针对特定场景优化的上下文管理算法，注册后在代理配置中即可启用
- **功能要点：**
  - 进程级全局注册表（Symbol.for 实现跨模块共享）
  - 引擎工厂注册：`registerContextEngine(id, factory)`
  - 引擎解析：基于 slot 配置选择合适的引擎实例
  - 隔离机制（Quarantine）：失败的引擎自动隔离，降级到默认引擎
  - 兼容层：Proxy 包装处理新旧参数差异

## 架构要点

### 上下文引擎架构

```
ContextEngine 接口（可插拔）
  ├── ingest()        → 摄入消息
  ├── assemble()      → 组装上下文（返回 messages + 预估 token 数）
  ├── compact()       → 压缩溢出上下文
  ├── bootstrap()     → 初始化会话（可选）
  ├── maintain()      → 回合间维护（可选）
  ├── afterTurn()     → 回合后处理（可选）
  └── dispose()       → 资源清理（可选）

注册表机制：
  registerContextEngine(id, factory) → 引擎注册
  resolveContextEngine(config?)      → 引擎解析（支持 slot 覆盖）
  └─ 默认：内置 legacy 引擎
```

### 记忆系统架构

```
┌──────────────────────────────────────────────┐
│               Agent 运行时                     │
│  ↓ 工具调用 (memory_search / memory_get)       │
├──────────────────────────────────────────────┤
│           记忆搜索管理器                       │
│  MemorySearchManager                          │
│  ├─ search(query) → 混合搜索                  │
│  ├─ readFile()    → 读取记忆文件              │
│  └─ status()      → 后端状态                 │
├──────────────────────────────────────────────┤
│           后端存储层                           │
│  ├─ builtin: SQLite (FTS5 + 向量嵌入)        │
│  │   ├─ 记忆文件 (MEMORY.md + memory/*.md)    │
│  │   ├─ FTS 全文索引                          │
│  │   └─ 向量嵌入存储                          │
│  └─ QMD: 外部墨干搜索后端                     │
│      ├─ 命令执行                              │
│      └─ 自定义集合                            │
├──────────────────────────────────────────────┤
│           做梦系统（Cron 调度）                │
│  ├─ Light 阶段 (6h)：快速回顾                 │
│  ├─ Deep 阶段 (每日)：全面整理                 │
│  └─ REM 阶段 (每周)：深度发现                 │
└──────────────────────────────────────────────┘
```

### 数据流

```
回合开始：
  Engine.assemble() → 获取上下文 → LLM 调用 → 响应
                  ↓
回合结束：
  Engine.ingest() → 摄入新消息
  Engine.afterTurn() → 回合后处理（可选）
                  ↓
上下文溢出：
  Engine.compact() → 压缩历史 → 继续对话

长期记忆（独立流程）：
  Cron 触发 → 做梦调度 → 数据源收集 → LLM 合成
  → 短期提升 → 写入记忆文件
```

## 关键接口

### ContextEngine

```
interface ContextEngine {
  info: ContextEngineInfo
  ingest(params): Promise<IngestResult>
  assemble(params): Promise<AssembleResult>
  compact(params): Promise<CompactResult>
  bootstrap?(params): Promise<BootstrapResult>
  maintain?(params): Promise<void>
  afterTurn?(params): Promise<void>
  dispose?(): Promise<void>
}
```

### AssembleResult

```
{
  messages: Message[]
  estimatedTokens: number
  promptAuthority?: "engine" | "runtime"
  systemPromptAddition?: string
  contextProjection?: ContextEngineProjection
}
```

### 记忆搜索

```
MemorySearchManager.search(query, opts?) → MemorySearchResult[]
MemorySearchResult = {
  path, startLine, endLine,
  score, vectorScore?, textScore?,
  snippet, source, citation?
}
```

## 配置项

### 上下文引擎配置

| 配置项                        | 类型     | 说明                                    |
| ----------------------------- | -------- | --------------------------------------- |
| `plugins.slots.contextEngine` | `string` | 上下文引擎 slot 配置（默认 `"legacy"`） |
| `session.contextLimit`        | `number` | 上下文窗口大小限制                      |
| `session.compaction.target`   | `number` | 压缩目标 token 数                       |

### 记忆配置

| 配置项                       | 类型                            | 说明                                    |
| ---------------------------- | ------------------------------- | --------------------------------------- |
| `memory.backend`             | `"builtin" \| "qmd"`            | 记忆后端类型                            |
| `memory.citations`           | `"auto" \| "always" \| "never"` | 引用标注模式                            |
| `memory.embeddings.provider` | `string`                        | 嵌入提供者                              |
| `memory.embeddings.model`    | `string`                        | 嵌入模型                                |
| `dreaming.light.interval`    | `number`                        | Light 阶段间隔（秒，默认 6 小时）       |
| `dreaming.deep.schedule`     | `string`                        | Deep 阶段 Cron 表达式（默认每天 3:00）  |
| `dreaming.rem.schedule`      | `string`                        | REM 阶段 Cron 表达式（默认每周日 5:00） |

## 依赖关系

- **内部依赖：** `src/context-engine/`（引擎框架）、`packages/memory-host-sdk/`（记忆 SDK）、`extensions/memory-core/`（记忆插件实现）
- **外部依赖：** SQLite（记忆存储后端）、向量数据库（可选，如 LanceDB）
- **插件扩展：** `extensions/memory-lancedb/`（LanceDB 集成）、`extensions/memory-wiki/`（Wiki 知识库）、`extensions/active-memory/`（活跃记忆）

---

_本文档由 AI 分析 OpenClaw 源码自动生成，仅供参考。_
