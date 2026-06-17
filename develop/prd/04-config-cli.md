# 配置系统与 CLI

## 概述

配置系统和 CLI（命令行界面）是 OpenClaw 的管理控制层。配置系统负责加载、验证、迁移和写入用户配置（`openclaw.json`），支持环境变量解析、多配置源合并和热重载。CLI 提供完整的命令行工具集，用于管理网关、代理、通道、插件和系统运行。

## 功能需求

### 1. 配置加载与解析

- **需求描述：** 从文件系统加载用户配置并解析为标准格式
- **用户故事：** 用户编辑 `openclaw.json` 后，系统自动加载并应用新配置
- **功能要点：**
  - 支持 `openclaw.json` 标准格式（JSON5 解析）
  - 支持 `.env` 环境变量文件加载
  - 支持 `$include` 指令引用其他配置文件
  - 支持 `${ENV_VAR}` 环境变量引用
  - 支持插件安装记录迁移
  - 原子写入：配置写入时进行回滚保护

### 2. 配置验证

- **需求描述：** 验证配置的完整性和安全性
- **用户故事：** 用户配置了无效的通道或代理，系统给出明确的错误提示
- **功能要点：**
  - 使用 Zod Schema 进行类型验证
  - 秘密引用策略检查
  - 通道配置合法性验证
  - 头像策略验证
  - Tailscale 绑定/授权检查
  - 代理目录冲突检测
  - 插件元数据联合验证（AJV + Zod）

### 3. 配置具体化（Materialization）

- **需求描述：** 为配置项填充默认值，形成运行时配置
- **功能要点：**
  - 按顺序应用消息、日志、会话、代理、Cron、上下文修剪、压缩、模型、Talk、路径等默认值
  - 三种具体化模式：`"load"`（全部默认值）、`"missing"`（有限默认值）、`"snapshot"`（无压缩/修剪默认值）
  - 路径规范化

### 4. CLI 命令树

- **需求描述：** 提供完整的命令行界面管理 OpenClaw
- **用户故事：** 用户通过终端执行 `openclaw onboard` 完成初始设置
- **功能要点：**
  - 核心命令：`crestodian`（节点管理）、`setup`、`onboard`、`configure`、`config`、`backup`、`migrate`、`doctor`、`dashboard`、`reset`、`uninstall`、`message`、`mcp`、`transcripts`、`agent`、`agents`、`status`、`health`、`sessions`、`commitments`、`tasks`
  - 子 CLI 命令：`acp`、`gateway`、`daemon`、`logs`、`system`、`models`、`infer`、`capability`、`approvals`、`exec-policy`、`nodes`、`devices`、`node`、`sandbox`、`tui`、`terminal`、`chat`、`cron`、`dns`、`docs`、`proxy`、`hooks`、`webhooks`、`qr`、`clawbot`、`pairing`、`plugins`、`channels`、`directory`、`security`、`secrets`、`skills`、`update`、`completion`
  - 使用 Commander 框架构建命令树
  - 延迟加载命令模块以优化启动性能
  - 快速路径优化（`--version`、预计算命令帮助等）

### 5. 守护进程管理

- **需求描述：** 管理网关的后台服务生命周期
- **用户故事：** 用户执行 `openclaw daemon install` 将网关注册为系统服务并自动启动
- **功能要点：**
  - macOS：LaunchAgent（launchd plist）
  - Linux：systemd user service
  - Windows：Scheduled Task（schtasks）
  - 服务操作：install、uninstall、start、stop、restart、status
  - 未来配置守卫：防止使用较高版本配置进行服务修改
  - Node 运行时自动检测（支持 nvm、fnm、volta、asdf 等版本管理器）

### 6. 启动引导

- **需求描述：** 管理子进程的 Node 运行时环境
- **功能要点：**
  - 自动解析 `NODE_EXTRA_CA_CERTS` 环境变量
  - 检测版本管理器托管的 Node 运行时
  - 构建子进程 TLS 环境变量

## 架构要点

### 配置生命周期

```
用户编辑 openclaw.json / .env
        │
        ▼
  ├── 读取原始文件（JSON5 解析）
  ├── 解析 $include 指令
  ├── 解析 ${ENV} 变量引用
  ├── 插件安装记录迁移
  ├── 验证（Zod + AJV + 自定义检查）
  ├── 具体化默认值（按优先级顺序）
  └── 返回 RuntimeConfig
```

### CLI 架构

```
entry.ts (Node 入口)
  └─ run-main.ts (CLI 编排)
       ├─ 环境设置（dotenv、PATH、运行时守卫）
       ├─ 快速路径（版本/帮助）
       ├─ Crestodian 引导
       ├─ Commander 程序构建
       ├─ 核心命令注册
       ├─ 子 CLI 命令注册
       └─ 插件 CLI 命令延迟注册
            └─ program.parseAsync()
```

### 配置类型层次

- **`OpenClawConfigInput`** → 用户配置原始输入形状
- **`SourceConfig`** → 包含指令/环境变量解析后的配置
- **`ResolvedSourceConfig`** → 包含/环境变量完全解析后的配置
- **`RuntimeConfig`** → 默认值具体化后的运行时配置
- **`ConfigFileSnapshot`** → 完整配置快照（含环境变量、插件元数据）

### 守护进程架构（跨平台）

```
GatewayService 接口
  ├─ stage, install, uninstall, stop, restart
  ├─ isLoaded, readCommand, readRuntime
  │
  ├── macOS:   LaunchAgent (launchd plist)
  ├── Linux:   systemd user service
  └── Windows: Scheduled Task (schtasks XML)
```

## 关键接口

### 配置系统

```
loadConfig(deps?)                        → RuntimeConfig | null
loadConfigLocal(configIO)                → RuntimeConfig
validateConfigObjectRaw(raw)             → 验证结果
validateConfigObjectWithPlugins(raw)     → 完整验证
materializeRuntimeConfig(cfg, mode, opts?) → RuntimeConfig
writeConfigFile(cfg, options)            → void
```

### CLI 命令注册

```
registerCoreCli(program)    → 注册核心命令
registerSubCli(program)     → 注册子 CLI 命令
registerPluginsCli(program) → 延迟注册插件命令
```

### 守护进程

```
resolveGatewayService()                   → GatewayService
readGatewayServiceState(service)          → GatewayServiceState
startGatewayService(service, args)        → GatewayServiceStartResult
runDaemonInstall() / runDaemonStart() / ...
```

## 配置项

`OpenClawConfig` 支持的顶层配置节（28+ 个）：

| 配置节        | 说明         |
| ------------- | ------------ |
| `auth`        | 认证配置     |
| `agents`      | 代理定义     |
| `tools`       | 工具配置     |
| `models`      | 模型配置     |
| `plugins`     | 插件配置     |
| `channels`    | 通道配置     |
| `gateway`     | 网关配置     |
| `secrets`     | 密钥配置     |
| `skills`      | 技能配置     |
| `memory`      | 记忆配置     |
| `mcp`         | MCP 配置     |
| `cron`        | 定时任务     |
| `hooks`       | Webhook 钩子 |
| `session`     | 会话配置     |
| `transcripts` | 转录配置     |
| `cli`         | CLI 配置     |
| `ui`          | Web UI 配置  |
| `tui`         | 终端 UI 配置 |
| `security`    | 安全审计配置 |
| `logging`     | 日志配置     |
| `diagnostics` | 诊断配置     |
| `update`      | 更新配置     |
| `acp`         | ACP 协议配置 |
| `bindings`    | 路由绑定     |
| `browser`     | 浏览器配置   |
| `media`       | 媒体配置     |

## 依赖关系

- **内部依赖：** `src/config/`（核心引擎）、`src/cli/`（CLI 框架）、`src/daemon/`（服务管理）、`src/bootstrap/`（环境引导）
- **外部依赖：** Commander（CLI 框架）、Zod（配置 Schema 验证）、JSON5（配置解析）、AJV（JSON Schema 验证）

---

_本文档由 AI 分析 OpenClaw 源码自动生成，仅供参考。_
