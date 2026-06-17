# 安全、认证与密钥管理

## 概述

OpenClaw 提供多层次的安全保障体系，包括安全审计框架、设备配对认证、密钥安全存储、外部内容安全防御和上下文可见性控制等。安全审计模块（`src/security/`）提供全面的配置审计和攻击面分析功能；密钥管理（`src/secrets/`）提供加密存储和变量解析；设备配对（`src/pairing/`）管理客户端与网关间的信任关系。

## 功能需求

### 1. 安全审计框架

- **需求描述：** 对系统配置和运行状态进行安全审计，发现潜在风险并提供修复建议
- **用户故事：** 运维人员执行 `openclaw security audit`，系统输出安全报告，列出发现的配置弱点和修复步骤
- **功能要点：**
  - 审计范围涵盖：网关配置、文件系统权限、插件信任、通道安全、密钥暴露、模型配置等
  - 严重级别分级：`info`（信息）、`warn`（警告）、`critical`（严重）
  - 发现项包含：检查 ID、严重级别、标题、详细描述和修复建议
  - 支持审计抑制规则（Suppression）
  - 支持深度模式（Deep Mode）下的扩展审计
  - 自动修复功能：支持 chmod/icacls 等操作
  - 插件信任审计：manifest 注册表比对、来源验证

### 2. 密钥管理

- **需求描述：** 安全存储和访问 API 密钥、Token 等敏感信息
- **用户故事：** 用户配置 OpenAI API Key，系统加密存储并在运行时安全使用
- **功能要点：**
  - 密钥加密存储，支持加密算法可配置
  - 密钥引用解析（如 `${env:OPENAI_API_KEY}`）
  - 密钥暴露检测（审计模块）
  - 安全的密钥比较工具（防时序攻击）

### 3. 设备配对与认证

- **需求描述：** 管理客户端设备与网关之间的认证关系
- **用户故事：** 用户手机上的 OpenClaw 客户端首次连接时需要与网关设备配对
- **功能要点：**
  - 设备配对流程（初始化 → 验证 → 确认）
  - 配对自动批准策略
  - Token 式设备身份标识

### 4. 外部内容安全

- **需求描述：** 防御提示注入攻击，保护 AI 代理不被恶意输入操纵
- **用户故事：** 恶意用户在聊天消息中嵌入提示注入语句，安全模块检测并包装该内容
- **功能要点：**
  - 检测 42 种可疑提示注入模式
  - 边界令牌包装（Boundary Token Wrapping）
  - 外部内容来源标记（区分用户输入、系统输入、外部数据）

### 5. 上下文可见性控制

- **需求描述：** 控制补充上下文在对话中的可见性范围
- **功能要点：**
  - 4 种可见性模式：`all`（全部可见）、`allowlist`（白名单）、`allowlist_quote`（白名单引用）、`blocked`（全部屏蔽）
  - 群组成员的访问决策逻辑
  - DM 策略共享逻辑

### 6. 执行安全策略

- **需求描述：** 控制沙箱工具的执行策略和文件系统访问权限
- **用户故事：** 管理员配置沙箱策略限制 AI 工具可以读写的文件范围
- **功能要点：**
  - 执行文件系统策略（exec filesystem policy）
  - 安装策略约束（install policy constraints）
  - 沙箱工具策略（sandbox tool policy）
  - 危险配置标志检测（dangerous config flags）
  - 默认 HTTP 工具拒绝列表

## 架构要点

### 安全审计架构

```
┌──────────────────────────────────────────────────┐
│              runSecurityAudit()                   │
│  ┌──────────────┬──────────────┬────────────────┐ │
│  │ 同步 Collectors │ 异步 Collectors │ 文件系统审计 │ │
│  │ (20+ 函数)    │ (代码安全、    │ (权限检查)   │ │
│  │              │  插件信任等)   │              │ │
│  ├──────────────┼──────────────┼────────────────┤ │
│  │ 网关配置     │ 深度代码安全  │ chmod/icacls  │ │
│  │ 通道安全     │ 插件注册表    │ 修复建议     │ │
│  │ 模型卫生     │             │              │ │
│  │ 密钥暴露     │             │              │ │
│  │ 危险标志     │             │              │ │
│  └──────────────┴──────────────┴────────────────┘ │
│                    │                              │
│                    ▼                              │
│            SecurityAuditReport                    │
│         { ts, summary, findings }                 │
└──────────────────────────────────────────────────┘
```

### 密钥管理数据流

```
用户配置 (openclaw.json)
   │  ${env:API_KEY} 引用
   ▼
配置 IO 层 ──→ 环境变量解析
   │
   ▼
密钥存储层 ──→ 加密存储（文件/SQLite）
   │
   ▼
运行时 ──→ 解密后安全传递给提供商适配器
```

### 外部内容安全检测流程

```
外部消息输入
   │
   ▼
正则匹配（42 种可疑模式）
   │
   ├── 命中 → 边界令牌包装 + 来源标记
   │
   └── 未命中 → 正常处理
```

## 关键接口

### 安全审计

```
runSecurityAudit(options: SecurityAuditOptions)     → SecurityAuditReport
applySecurityAuditSuppressions(findings, suppressions) → SecurityAuditFinding[]
SecurityAuditReport = { ts, summary, findings, suppressedFindings?, deep? }
SecurityAuditSummary = { critical: number, warn: number, info: number }
SecurityAuditFinding = { checkId, severity, title, detail, remediation? }
```

### 外部内容安全

```
detectInjectionPatterns(content)        → 命中模式列表
wrapWithBoundaryTokens(content, source) → 包装后的安全内容
evaluateSupplementalContextVisibility(params) → 可见性评估结果
```

### 密钥管理

```
resolveSecret(name)       → 解密后的密钥值
compareSecrets(a, b)      → 安全比较结果
```

## 配置项

### 安全配置

| 配置项                             | 类型                                                     | 说明                 |
| ---------------------------------- | -------------------------------------------------------- | -------------------- |
| `security.audit.suppressions`      | `Suppression[]`                                          | 审计抑制规则         |
| `security.externalContent.enabled` | `boolean`                                                | 外部内容安全检查开关 |
| `security.contextVisibility.mode`  | `"all" \| "allowlist" \| "allowlist_quote" \| "blocked"` | 上下文可见性模式     |

### 密钥配置

| 配置项                     | 类型      | 说明                             |
| -------------------------- | --------- | -------------------------------- |
| `secrets.<name>.value`     | `string`  | 密钥值（支持 `${env:...}` 引用） |
| `secrets.<name>.provider`  | `string`  | 关联的提供商                     |
| `secrets.<name>.encrypted` | `boolean` | 是否加密存储                     |

## 依赖关系

- **内部依赖：** `src/config/`（配置类型）、`src/gateway/`（网关认证检查）、`src/channels/`（通道安全）
- **外部依赖：** 文件系统 ACL 工具（chmod、icacls）

---

_本文档由 AI 分析 OpenClaw 源码自动生成，仅供参考。_
