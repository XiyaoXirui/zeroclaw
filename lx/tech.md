# ZeroClaw 技术实现文档

**项目版本:** 0.5.9  
**文档版本:** 2.0  
**最后更新:** 2026年3月23日  
**作者:** ZeroClaw Labs

---

## 目录

1. [项目概述](#1-项目概述)
2. [核心架构](#2-核心架构)
3. [技术栈详解](#3-技术栈详解)
4. [模块架构分析](#4-模块架构分析)
5. [核心组件实现](#5-核心组件实现)
6. [安全机制](#6-安全机制)
7. [扩展性设计](#7-扩展性设计)
8. [部署与运维](#8-部署与运维)
9. [性能优化](#9-性能优化)
10. [开发指南](#10-开发指南)
11. [附录](#附录)

---

## 1. 项目概述

### 1.1 项目定位

ZeroClaw 是一个**本地优先的自主 AI 助手运行时**，设计用于在个人设备上运行。它是一个完整的、特性丰富的代理编排系统，通过 25+ 种消息平台与用户交互，提供 Web 仪表板进行实时控制，支持硬件外设（ESP32、STM32、Arduino、树莓派等），并内置工作流自动化、多智能体编排和深度集成能力。

该项目遵循 **零开销原则**（Zero-Overhead Computing），在保持功能完整性的前提下，最小化内存占用、启动时间和二进制大小。

### 1.2 核心特性

- **零开销运行时**：发布版本内存占用 <5MB，启动时间 <10ms
- **低成本部署**：支持 $10 级硬件（如树莓派 Zero）
- **100% Rust 编写**：单二进制文件，无运行时依赖
- **完全可插拔**：所有核心系统基于 trait，可自由替换
- **本地优先网关**：单一控制平面管理会话、渠道、工具、定时任务、SOPs 和事件
- **多渠道收件箱**：支持 25+ 种消息平台
- **多智能体编排（Hands）**：按计划运行的自主智能体集群
- **标准操作流程（SOPs）**：事件驱动的工作流自动化
- **Web 仪表板**：React 19 + Vite 6 + Tailwind CSS 4
- **硬件外设支持**：GPIO 控制、传感器读取、执行器控制

### 1.3 项目对比

| 特性 | OpenClaw | PicoClaw | ZeroClaw 🦀 |
|------|----------|----------|-------------|
| 语言 | TypeScript | Go | **Rust** |
| 内存 | >1GB | <10MB | **<5MB** |
| 启动时间 | >500s | <1s | **<10ms** |
| 二进制大小 | ~28MB | ~8MB | **~8.8MB** |
| 硬件要求 | Mac Mini $599 | Linux SBC ~$50 | **任何硬件 $10** |

---

## 2. 核心架构

### 2.1 整体架构图

```
┌─────────────────────────────────────────────────────────────────────┐
│                         ZeroClaw Runtime                            │
├─────────────────────────────────────────────────────────────────────┤
│                                                                       │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐               │
│  │   Gateway    │  │   Channels   │  │   Agent      │               │
│  │  (HTTP/WS)   │  │  (25+       │  │  (Orchestr)  │               │
│  │              │  │   Platforms) │ │              │               │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘               │
│         │                  │                  │                       │
│         └──────────────────┴──────────────────┘                       │
│                            │                                          │
│                    ┌───────▼───────┐                                  │
│                    │   Provider    │                                  │
│                    │   (LLM)       │                                  │
│                    │  (20+ Back)   │                                  │
│                    └───────────────┘                                  │
│                            │                                          │
│         ┌──────────────────┴──────────────────┐                       │
│         │                  │                  │                       │
│  ┌──────▼───────┐  ┌──────▼───────┐  ┌──────▼───────┐               │
│  │   Tools      │  │   Memory     │  │   Security   │               │
│  │  (70+ Tools) │  │  (SQLite)    │  │  (Sandbox)   │               │
│  └──────────────┘  └──────────────┘  └──────────────┘               │
│                                                                       │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐               │
│  │   Cron       │  │   SOPs       │  │   Hands      │               │
│  │  (Scheduler) │  │  (Workflows) │  │  (Swarm)     │               │
│  └──────────────┘  └──────────────┘  └──────────────┘               │
│                                                                       │
└─────────────────────────────────────────────────────────────────────┘
```

### 2.2 架构设计原则

1. **Trait-Driven Design**：所有核心系统基于 trait，实现完全可插拔
   - Provider trait：支持 20+ 个 LLM 提供商
   - Channel trait：支持 25+ 种消息平台
   - Tool trait：80+ 个工具可组合
   - Memory trait：支持多个存储后端
   - Sandbox trait：支持多种隔离机制

2. **Local-First**：所有数据存储在本地，隐私优先
   - 默认使用 SQLite 存储所有状态
   - 支持端到端加密
   - 无云依赖

3. **Secure by Default**：多层安全防护
   - 沙箱隔离、路径遍历防护、命令白名单
   - 用户身份验证和配对系统
   - 成本限制和速率限制
   - 提示词注入防御

4. **Lean by Default**：最小化依赖，优化二进制大小
   - Feature-gated 可选依赖
   - 编译时优化（LTO、单代码生成单元）
   - 运行时优化（内存池、连接复用）

5. **Feature-Gated**：可选功能通过 Cargo features 控制
   - channel-* features：消息渠道
   - sandbox-* features：隔离机制
   - observability-* features：监控
   - hardware features：硬件支持

### 2.3 完整的模块依赖关系

```
src/main.rs (CLI 入口)
│
├── commands/              # CLI 命令路由
│   ├── daemon             # 守护进程模式
│   ├── onboard            # 初始化设置
│   └── ...
│
├── config/                # 配置系统
│   ├── schema             # 配置模式定义
│   ├── loader             # 配置加载逻辑
│   └── migration          # 配置迁移
│
├── agent/                 # 智能体编排循环
│   ├── loop_.rs           # 核心 LLM 循环
│   ├── context.rs         # 执行上下文
│   ├── tool_call.rs       # 工具调用管理
│   └── history.rs         # 对话历史管理
│
├── gateway/               # 网关服务
│   ├── handler.rs         # HTTP 路由处理
│   ├── websocket.rs       # WebSocket 连接
│   ├── sse.rs             # Server-Sent Events
│   └── api/               # RESTful API 端点
│
├── channels/              # 消息渠道 (25+)
│   ├── telegram.rs
│   ├── discord.rs
│   ├── slack.rs
│   ├── matrix.rs
│   ├── email.rs
│   ├── mqtt.rs
│   └── ...
│
├── providers/             # LLM 提供商 (20+)
│   ├── openai.rs
│   ├── anthropic.rs
│   ├── ollama.rs (本地)
│   ├── gemini.rs
│   └── ...
│
├── tools/                 # 工具系统 (80+)
│   ├── shell.rs           # 命令执行
│   ├── browser.rs         # 浏览器自动化
│   ├── web_fetch.rs       # Web 爬取
│   ├── file_*.rs          # 文件操作
│   ├── sop_*.rs           # 工作流工具
│   ├── memory_*.rs        # 记忆工具
│   └── ...
│
├── memory/                # 记忆系统
│   ├── sqlite.rs          # SQLite 后端 (默认)
│   ├── markdown.rs        # Markdown 后端
│   ├── postgres.rs        # PostgreSQL 后端
│   ├── embedding.rs       # 向量嵌入
│   └── decay.rs           # 记忆衰减
│
├── security/              # 安全系统
│   ├── policy.rs          # 安全策略
│   ├── sandbox.rs         # 沙箱隔离
│   ├── workspace.rs       # 工作空间边界
│   ├── pairing.rs         # 设备配对
│   ├── auth/              # 身份认证
│   └── prompt_guard.rs    # 提示词防御
│
├── approval/              # 批准系统
│   ├── manager.rs         # 批准管理器
│   ├── request.rs         # 批准请求
│   └── persistence.rs     # 持久化存储
│
├── auth/                  # 认证系统
│   ├── jwt.rs             # JWT 令牌
│   ├── session.rs         # 会话管理
│   └── identity.rs        # 身份管理
│
├── cron/                  # 定时任务
│   ├── expression.rs      # Cron 表达式解析
│   ├── scheduler.rs       # 任务调度
│   └── persistence.rs     # 任务持久化
│
├── sop/                   # 标准操作流程
│   ├── definition.rs      # SOP 定义
│   ├── executor.rs        # SOP 执行引擎
│   └── triggers.rs        # SOP 触发器
│
├── hands/                 # 智能体集群
│   ├── agent.rs           # Hand 定义
│   ├── executor.rs        # Hand 执行器
│   └── swarm.rs           # 集群协调
│
├── hardware/              # 硬件抽象
│   ├── gpio.rs            # GPIO 控制
│   ├── sensor.rs          # 传感器读取
│   ├── stm32.rs           # STM32 支持
│   ├── rpi.rs             # 树莓派支持
│   └── ...
│
├── observability/         # 可观测性
│   ├── tracing.rs         # 分布式追踪
│   ├── metrics.rs         # 性能指标
│   ├── logging.rs         # 结构化日志
│   └── runtime_trace.rs   # 运行时追踪
│
├── cost/                  # 成本追踪
│   ├── tracker.rs         # 成本计算
│   ├── budget.rs          # 预算管理
│   └── pricing.rs         # 定价信息
│
├── health/                # 健康检查
│   ├── check.rs           # 检查逻辑
│   └── metrics.rs         # 健康指标
│
├── heartbeat/             # 心跳检测
│   ├── monitor.rs         # 监控器
│   └── recovery.rs        # 故障恢复
│
├── hooks/                 # 钩子系统
│   ├── lifecycle.rs       # 生命周期钩子
│   ├── event.rs           # 事件钩子
│   └── custom.rs          # 自定义钩子
│
├── runtime/               # 运行时适配
│   ├── native.rs          # 原生运行时
│   ├── sandbox.rs         # 沙箱运行时
│   └── remote.rs          # 远程执行
│
├── multimodal/            # 多模态支持
│   ├── image.rs           # 图像处理
│   ├── audio.rs           # 音频处理
│   ├── video.rs           # 视频处理
│   └── vision.rs          # 视觉理解
│
├── identity/              # 身份管理
│   ├── profile.rs         # 用户档案
│   ├── metadata.rs        # 身份元数据
│   └── verification.rs    # 验证系统
│
├── migration/             # 数据迁移
│   ├── loader.rs          # 数据加载
│   ├── transformer.rs     # 数据转换
│   └── validator.rs       # 验证逻辑
│
├── integrations/          # 外部集成
│   ├── mcp.rs             # Model Context Protocol
│   └── ...
│
└── lib.rs                 # 公共导出
```

**模块关键依赖关系**：

- `agent` → `providers`, `tools`, `memory`, `security`, `approval`, `cost`, `observability`
- `gateway` → `agent`, `channels`, `auth`, `approval`, `observability`  
- `tools` → `runtime`, `security`, `memory`, `multimodal`
- `channels` → `gateway`, `auth`
- `providers` → `cost`, `observability`
- `security` → `auth`, `pairing`
- `hands` → `agent`, `cron`, `sop`
- `sop` → `cron`, `hooks`, `agent`

---

## 3. 技术栈详解

### 3.1 核心依赖

| 类别 | 依赖 | 版本 | 用途 |
|------|------|------|------|
| **CLI** | clap | 4.5 | 命令行参数解析 |
| **Async Runtime** | tokio | 1.50 | 异步运行时 |
| **HTTP Client** | reqwest | 0.12 | HTTP 请求 |
| **HTTP Server** | axum | 0.8 | HTTP/WebSocket 服务器 |
| **Serialization** | serde | 1.0 | 序列化/反序列化 |
| **Logging** | tracing | 0.1 | 结构化日志 |
| **Error Handling** | anyhow | 1.0, thiserror | 错误处理 |
| **Database** | rusqlite | 0.37 | SQLite 数据库 |
| **Config** | toml | 1.0 | TOML 配置解析 |
| **UUID** | uuid | 1.22 | 唯一标识符生成 |
| **Encryption** | chacha20poly1305 | 0.10 | AEAD 加密 |
| **WebSocket** | tokio-tungstenite | 0.29 | WebSocket 客户端 |
| **Auth** | ring | 0.17 | HMAC-SHA256 |

### 3.2 可选依赖（Feature-Gated）

| Feature | 依赖 | 用途 |
|---------|------|------|
| `channel-matrix` | matrix-sdk | Matrix 协议支持 |
| `channel-lark` | prost | 飞书/Lark WebSocket 编码 |
| `channel-nostr` | nostr-sdk | Nostr 协议支持 |
| `whatsapp-web` | wa-rs | WhatsApp Web 客户端 |
| `browser-native` | fantoccini | Rust 原生浏览器自动化 |
| `sandbox-landlock` | landlock | Linux Landlock 沙箱 |
| `sandbox-bubblewrap` | - | Bubblewrap 沙箱 |
| `observability-prometheus` | prometheus | Prometheus 指标 |
| `observability-otel` | opentelemetry | OpenTelemetry 追踪 |
| `hardware` | nusb, tokio-serial | USB 设备枚举和串口通信 |
| `plugins-wasm` | extism | WASM 插件运行时 |
| `voice-wake` | cpal | 语音唤醒词检测 |

### 3.3 构建配置

```toml
[profile.release]
opt-level = "z"           # 优化大小
lto = "fat"               # 完全 LTO 优化
codegen-units = 1         # 单一代码生成单元
strip = true              # 移除调试符号
panic = "abort"           # panic 时中止

[profile.release-fast]
inherits = "release"
codegen-units = 8         # 并行代码生成，加快编译
```

---

## 4. 模块架构分析

### 4.1 Agent 模块（智能体编排）

**路径**: `src/agent/`

**核心职责**：
- 管理 LLM 调用循环
- 工具调用调度
- 提示词构建
- 消息分类
- 记忆加载

**关键结构**：

```rust
pub struct Agent {
    provider: Arc<dyn Provider>,
    tools: Vec<Arc<dyn Tool>>,
    memory: Arc<dyn Memory>,
    policy: SecurityPolicy,
    config: AgentConfig,
}

pub struct AgentBuilder {
    // Builder 模式构建 Agent 实例
}
```

**核心流程**：

1. **消息接收**：从渠道接收用户消息
2. **记忆加载**：从 memory 模块加载相关记忆
3. **提示词构建**：组装 system/user/assistant 消息
4. **LLM 调用**：调用 provider 发送请求
5. **工具调用**：如果 LLM 请求工具调用，执行工具
6. **结果反馈**：将工具结果反馈给 LLM
7. **记忆存储**：将对话存储到 memory

### 4.2 Gateway 模块（网关服务器）

**路径**: `src/gateway/`

**核心职责**：
- HTTP/1.1 服务器实现
- WebSocket 支持
- Webhook 处理
- SSE（Server-Sent Events）
- 静态文件服务（Web 仪表板）
- 配对管理

**关键特性**：

- **Axum 框架**：基于 axum 0.8 实现
- **请求限制**：最大请求体 64KB，超时 30s
- **速率限制**：滑动窗口 60s
- **会话管理**：基于 SQLite 的会话后端

**API 端点**：

```
GET  /api/status              # 系统状态
POST /api/chat                # 发送聊天消息
GET  /api/memory              # 获取记忆
POST /api/memory              # 存储记忆
GET  /api/tools               # 列出工具
POST /api/tools/execute       # 执行工具
GET  /api/cron                # 列出定时任务
POST /api/cron                # 添加定时任务
GET  /api/config              # 获取配置
PUT  /api/config              # 更新配置
GET  /api/pairing             # 配对请求
POST /api/pairing/approve     # 批准配对
GET  /ws                      # WebSocket 连接
GET  /sse                     # SSE 连接
GET  /                        # Web 仪表板
```

### 4.3 Channels 模块（消息渠道）

**路径**: `src/channels/`

**核心 trait**：

```rust
#[async_trait]
pub trait Channel: Send + Sync {
    fn name(&self) -> &str;
    async fn send(&self, message: &SendMessage) -> anyhow::Result<()>;
    async fn listen(&self, tx: tokio::sync::mpsc::Sender<ChannelMessage>) -> anyhow::Result<()>;
    async fn health_check(&self) -> bool;
    async fn start_typing(&self, recipient: &str) -> anyhow::Result<()>;
    async fn stop_typing(&self, recipient: &str) -> anyhow::Result<()>;
}
```

**已实现渠道**：

| 渠道 | 实现文件 | 特性标志 |
|------|----------|----------|
| Telegram | `telegram.rs` | - |
| Discord | `discord.rs` | - |
| Slack | `slack.rs` | - |
| WhatsApp | `whatsapp.rs` | `whatsapp-web` |
| Signal | `signal.rs` | - |
| Matrix | `matrix.rs` | `channel-matrix` |
| Lark/Feishu | `lark.rs` | `channel-lark` |
| Nostr | `nostr.rs` | `channel-nostr` |
| Email | `email.rs` | - |
| MQTT | `mqtt.rs` | - |
| WebSocket | `websocket.rs` | - |

### 4.4 Tools 模块（工具系统）

**路径**: `src/tools/`

**核心 trait**：

```rust
#[async_trait]
pub trait Tool: Send + Sync {
    fn name(&self) -> &str;
    fn description(&self) -> &str;
    fn parameters_schema(&self) -> serde_json::Value;
    async fn execute(&self, args: serde_json::Value) -> anyhow::Result<ToolResult>;
}
```

**工具生态（80+ 工具）**：

| 类别 | 数量 | 工具示例 |
|------|------|---------|
| **文件系统** | 5 | file_read, file_write, file_edit, glob_search, workspace_tool |
| **命令执行** | 3 | shell, git_operations, cli_discovery |
| **网络工具** | 8 | web_fetch, web_search, http_request, text_browser, screenshot |
| **浏览器** | 3 | browser, browser_open, browser_delegate |
| **多媒体** | 4 | image_gen, image_info, pdf_read, canvas |
| **工作流** | 7 | sop_execute, sop_list, sop_approve, sop_advance, sop_status, cron_*, schedule |
| **记忆系统** | 3 | memory_store, memory_recall, memory_forget |
| **LLM 集成** | 4 | model_switch, claude_code, image_gen, read_skill |
| **外部集成** | 8 | jira_tool, notion_tool, google_workspace, linkedin, composio, mcp_client, mcp_tool |
| **硬件** | 3 | hardware_board_info, hardware_memory_read, hardware_memory_map |
| **高级特性** | 15+ | swarm, delegate, knowledge_tool, project_intel, content_search, data_management, verify_intent, pushover, reaction, sessions, security_ops, tool_search, cloud_ops, weather, calculator |

**工具调用管理**：

```rust
pub struct ToolCallResult {
    tool_name: String,
    success: bool,
    output: String,
    error: Option<String>,
    duration: Duration,
    tokens_used: Option<TokenUsage>,
}

pub struct ToolExecutionPolicy {
    parallel: bool,                  // 是否并行执行
    max_concurrent: usize,           // 最大并发数
    timeout: Duration,               // 超时时间
    max_iterations: u32,             // 最大工具调用轮数
}
```

**工具执行策略**：

- **串行执行**（默认）：按顺序执行工具，保证可控
- **并行执行**：当无依赖关系且明确指定时，同时执行多个工具
- **有条件执行**：某些工具只在特定条件下执行
- **批处理**：合并小请求减少开销

### 4.5 Memory 模块（记忆系统）

**路径**: `src/memory/`

**核心 trait**：

```rust
#[async_trait]
pub trait Memory: Send + Sync {
    async fn load(&self, key: &str) -> anyhow::Result<Option<String>>;
    async fn store(&self, key: &str, value: &str) -> anyhow::Result<()>;
    async fn delete(&self, key: &str) -> anyhow::Result<()>;
    async fn search(&self, query: &str, limit: usize) -> anyhow::Result<Vec<MemoryEntry>>;
    async fn stats(&self) -> anyhow::Result<MemoryStats>;
}
```

**实现后端**：

| 后端 | 文件 | 特性 |
|------|------|------|
| SQLite | `sqlite.rs` | 默认，支持持久化 |
| Markdown | `markdown.rs` | 人类可读 |
| Lucid | `lucid.rs` | 向量搜索（可选） |
| Postgres | `postgres.rs` | `memory-postgres` |

**记忆类型**：

- **Core Memory**：长期事实、偏好、决策
- **Daily Memory**：每日会话日志
- **Conversation Memory**：对话上下文
- **Custom Memory**：用户自定义类别

### 4.6 Security 模块（安全系统）

**路径**: `src/security/`

**核心组件**：

1. **SecurityPolicy**：安全策略定义
   - 自治级别：ReadOnly / Supervised / Full
   - 工作空间边界
   - 访问控制规则

2. **Sandbox**：沙箱隔离
   - Docker
   - Firejail (Linux)
   - Landlock (Linux)
   - Bubblewrap

3. **PairingGuard**：设备配对
4. **SecretStore**：加密凭证存储
5. **AuditLogger**：审计日志
6. **PromptGuard**：提示词注入防御

**沙箱特征**：

```rust
pub trait Sandbox: Send + Sync {
    fn name(&self) -> &str;
    fn can_run_command(&self, cmd: &str) -> bool;
    fn wrap_command(&self, cmd: &mut Command) -> anyhow::Result<()>;
    fn validate_path(&self, path: &Path) -> Result<(), SecurityError>;
}
```

### 4.7 Providers 模块（LLM 提供商）

**路径**: `src/providers/`

**核心 trait**：

```rust
#[async_trait]
pub trait Provider: Send + Sync {
    fn name(&self) -> &str;
    fn model(&self) -> &str;
    async fn chat(&self, request: ChatRequest) -> anyhow::Result<ChatResponse>;
    async fn models(&self) -> anyhow::Result<Vec<String>>;
}
```

**支持的提供商**：

| 提供商 | ID | 本地 | 特性 |
|--------|-----|------|------|
| OpenRouter | `openrouter` | No | - |
| Anthropic | `anthropic` | No | - |
| OpenAI | `openai` | No | - |
| Ollama | `ollama` | Yes | - |
| Gemini | `gemini` | No | - |
| Moonshot (Kimi) | `moonshot` | No | - |
| Qwen | `qwen` | No | - |
| DeepSeek | `deepseek` | No | - |
| Groq | `groq` | No | - |
| Mistral | `mistral` | No | - |
| XAI (Grok) | `xai` | No | - |
| Vercel AI | `vercel` | No | - |
| Cloudflare AI | `cloudflare` | No | - |
| Bedrock | `bedrock` | No | AWS |
| Llama.cpp | `llamacpp` | Yes | - |
| vLLM | `vllm` | Yes | - |
| SGLang | `sglang` | Yes | - |

**提供商包装器特性**：

- **故障转移**：自动重试和回退
- **速率限制**：请求节流
- **模型路由**：根据任务选择最佳模型
- **缓存**：响应缓存优化

### 4.8 Cron 模块（定时任务）

**路径**: `src/cron/`

**核心功能**：

- Cron 表达式解析
- 任务调度
- 时区支持
- 任务持久化

**命令**：

```bash
zeroclaw cron list                    # 列出任务
zeroclaw cron add "*/5 * * * *" --prompt "Check system health"
zeroclaw cron add-at <rfc3339> <command>
zeroclaw cron add-every <ms> <command>
zeroclaw cron once <delay> <command>
zeroclaw cron remove <id>
zeroclaw cron pause <id>
zeroclaw cron resume <id>
```

### 4.9 SOP 模块（标准操作流程）

**路径**: `src/sop/`

**核心概念**：

SOP（Standard Operating Procedure）是事件驱动的自动化工作流，用于在特定条件触发时自动执行一系列操作。与 Cron 任务不同，SOP 可以由多种事件触发。

- **SOP**：完整的工作流定义
- **SopTrigger**：触发条件（何时执行）
- **SopStep**：单个步骤（做什么）
- **SopRun**：执行实例（执行记录）

**触发器类型**：

```rust
pub enum SopTrigger {
    // 时间触发
    Cron { 
        expression: String,      // "*/15 * * * *"
        timezone: Option<String> 
    },
    
    // 事件触发
    Webhook { path: String },    // "/webhook/slack"
    Mqtt { topic: String },      // "home/motion/kitchen"
    Peripheral { event: String }, // "gpio_high"
    
    // 消息触发
    MessageReceived { 
        pattern: String,         // 正则匹配消息
        channels: Vec<String>    // 限定渠道
    },
    
    // 条件触发
    MemoryUpdate { key: String }, // 特定记忆更新时
    HealthAlert { level: String }, // 健康告警
}
```

**执行模式**：

```rust
pub enum SopExecutionMode {
    Manual,              // 仅手动触发
    Auto,                // 自动触发
    AutoWithApproval,    // 自动触发，但需批准高风险步骤
    Hybrid,              // 混合：某些步骤自动，某些需批准
}

pub struct SopStep {
    name: String,
    description: String,
    action: SopAction,   // 工具调用、脚本执行、邮件发送等
    condition: Option<String>, // 条件表达式
    error_handling: ErrorHandling, // 出错时的处理
}
```

**SOP 配置示例**：

```toml
[sop.morning_briefing]
name = "Morning Briefing"
description = "生成每日简报"
trigger = { cron = "0 8 * * 1-5" }  # 周一至周五 8:00 AM
execution_mode = "auto"

[[sop.morning_briefing.steps]]
name = "fetch_weather"
action = { tool = "weather_tool", params = { location = "Shanghai" } }

[[sop.morning_briefing.steps]]
name = "summarize_news"
action = { tool = "web_search_tool", params = { query = "tech news" } }

[[sop.morning_briefing.steps]]
name = "send_briefing"
action = { tool = "email", params = { to = "user@example.com" } }
condition = "fetch_weather.success && summarize_news.success"
```

### 4.10 Hands 模块（智能体集群）

**路径**: `src/hands/`

**核心概念**：

Hands（多智能体编排）允许创建多个独立的智能体（Hand），每个 Hand 可以有不同的配置、工具集和职责。这些 Hand 可以并行运行、相互协作或按计划执行。

**Hand 定义**：

```rust
pub struct Hand {
    id: String,
    name: String,
    description: String,
    
    // 配置
    default_provider: String,
    default_model: String,
    tools: Vec<String>,           // 此 Hand 可访问的工具
    memory_scope: MemoryScope,    // 记忆作用域
    
    // 执行策略
    schedule: Option<String>,     // 定时执行
    trigger: Option<String>,      // 事件触发
    max_concurrent_runs: u32,
    
    // 资源限制
    token_budget: Option<u32>,
    cost_limit: Option<f64>,
    timeout: Duration,
}

pub enum MemoryScope {
    Private,           // 只有此 Hand 可访问
    Team,              // Hand 团队内共享
    Shared,            // 全局共享
}
```

**Hand 协作模式**：

```rust
pub enum CollaborationMode {
    Sequential,        // 顺序执行：Hand A 完成后 Hand B 开始
    Parallel,          // 并行执行：多个 Hand 同时处理
    Hierarchical,      // 层级执行：主 Hand 协调子 Hand
    Pipeline,          // 流水线：数据在 Hand 间流转
}
```

**Hand 配置示例**：

```toml
[hand.research_agent]
name = "Research Agent"
description = "执行深度研究任务"
default_model = "gpt-4"
tools = ["web_fetch", "web_search", "browser", "memory_store", "file_write"]
memory_scope = "private"
schedule = "0 */4 * * *"        # 每 4 小时运行一次
max_concurrent_runs = 1
token_budget = 8000
cost_limit = 2.0
timeout = "30m"

[hand.qa_agent]
name = "QA Agent"
description = "质量检查和验证"
default_model = "gpt-4"
tools = ["file_read", "shell", "git_operations", "memory_store"]
memory_scope = "team"            # 共享 research_agent 的记忆

[[hand.research_agent.hooks]]
type = "on_error"
action = "notify_qa_agent"       # 错误时通知 QA Agent
```

**Hand 执行流程**：

```
1. Hand 激活（按计划或手动）
2. 建立执行上下文（获得资源配额）
3. 按照工作流执行任务
4. 定期检查资源使用情况
5. 执行完成或超时时清理
6. 记录执行结果和指标
```

**Hand 间通信**：

- **共享记忆**：通过 Memory 模块传递数据
- **消息队列**：通过事件总线异步通信
- **显式协调**：通过 delegate 工具委派任务

### 4.11 Auth 模块（认证系统）

**路径**: `src/auth/`

**核心职责**：
- 用户身份验证
- JWT 令牌生成和验证
- 会话管理
- 多因素认证（MFA）

**认证流程**：

```rust
pub enum AuthMethod {
    Password,           // 密码认证
    SessionToken,       // 会话令牌
    JwtToken,           // JWT 令牌
    WebAuthn,           // WebAuthn (可选)
    OAuth,              // OAuth2 集成
}

pub struct AuthManager {
    jwt_secret: String,
    sessions: Arc<Mutex<HashMap<String, SessionInfo>>>,
    mfa_enabled: bool,
}
```

### 4.12 Approval 模块（批准系统）

**路径**: `src/approval/`

**核心职责**：
- 高风险操作的审批流程
- 批准请求的创建、查询和管理
- 审核队列管理
- 批准历史记录

**自主权级别和批准规则**：

```rust
pub enum ApprovalLevel {
    ReadOnly,                    // 仅观察，所有操作需批准
    Supervised,                  // 高风险操作需批准（默认）
    Full,                        // 在策略边界内自主
}

pub struct ApprovalRequest {
    id: Uuid,
    user_id: String,
    action: ApprovalAction,      // 待批准的操作
    reason: String,              // 操作理由
    created_at: DateTime<Utc>,
    expires_at: Option<DateTime<Utc>>,
    status: ApprovalStatus,      // Pending/Approved/Rejected
}
```

**需要批准的操作**：
- 执行 shell 命令
- 修改配置文件
- 删除记忆/数据
- 访问敏感工具
- 变更安全策略

### 4.13 Observability 模块（可观测性）

**路径**: `src/observability/`

**核心功能**：
- 分布式追踪（OpenTelemetry）
- 性能指标收集
- 结构化日志
- 运行时事件追踪

**事件类型**：

```rust
pub enum ObserverEvent {
    AgentTurn { turn: u32, duration: Duration },
    ToolExecution { tool: String, args: String, result: String },
    ProviderCall { model: String, tokens: TokenUsage },
    MemoryAccess { operation: String, size: usize },
    SecurityEvent { event_type: String, severity: EventSeverity },
    Error { error: String, backtrace: Option<String> },
}
```

### 4.14 Cost 模块（成本追踪）

**路径**: `src/cost/`

**核心职责**：
- LLM API 调用成本计算
- 每日/每月预算管理
- 成本告警
- 成本优化建议

**成本计算**：

```rust
pub struct CostTracker {
    pricing: Arc<ModelPricing>,
    daily_spend: Arc<Mutex<f64>>,
    monthly_spend: Arc<Mutex<f64>>,
    daily_limit: f64,
    monthly_limit: f64,
}

pub struct TokenUsage {
    input_tokens: u32,
    output_tokens: u32,
}
```

### 4.15 Hooks 模块（钩子系统）

**路径**: `src/hooks/`

**钩子类型**：

```rust
pub enum HookType {
    BeforeAgentTurn,         // Agent 转身前
    AfterAgentTurn,          // Agent 转身后
    BeforeToolExecution,     // 工具执行前
    AfterToolExecution,      // 工具执行后
    OnError,                 // 错误发生时
    OnMemoryStore,           // 记忆存储时
    OnConfigChange,          // 配置变更时
    OnSecurityEvent,         // 安全事件时
}

pub trait Hook: Send + Sync {
    async fn execute(&self, context: &HookContext) -> Result<()>;
}
```

### 4.16 Identity 模块（身份管理）

**路径**: `src/identity/`

**核心概念**：
- 用户档案管理
- 偏好设置
- 身份元数据
- 个性化配置

**用户档案**：

```rust
pub struct UserProfile {
    user_id: String,
    name: String,
    preferences: UserPreferences,
    metadata: HashMap<String, String>,
    created_at: DateTime<Utc>,
    updated_at: DateTime<Utc>,
}

pub struct UserPreferences {
    default_provider: String,
    default_model: String,
    temperature: f32,
    language: String,
    timezone: String,
}
```

### 4.17 Multimodal 模块（多模态）

**路径**: `src/multimodal/`

**支持的格式**：
- **图像**：PNG, JPEG, WebP, GIF
- **音频**：MP3, WAV, OGG, FLAC
- **视频**：MP4, WebM, MOV
- **文档**：PDF, DOCX, PPTX

**多模态处理流程**：

```rust
pub enum MediaType {
    Image(ImageData),
    Audio(AudioData),
    Video(VideoData),
    Document(DocumentData),
}

pub struct MultimodalMessage {
    text: String,
    media: Vec<MediaType>,
    metadata: HashMap<String, String>,
}
```

### 4.18 Heartbeat 和 Health 模块

**路径**: `src/heartbeat/`, `src/health/`

**Heartbeat 职责**：
- 定期向依赖服务发送心跳
- 检测服务可用性
- 自动故障恢复

**Health Check 职责**：
- 系统健康状态诊断
- 组件状态验证
- 资源利用情况检查

---

## 5. 核心组件实现和数据流

### 5.0 完整的请求-响应数据流

```
1. 消息到达
   ↓
   来自 Channel (Telegram/Discord/等)
   │
   ├─→ 消息解析和标准化
   │
   ├─→ Auth 模块验证用户身份
   │
   ├─→ Gateway 接收并入队列
   │
   ↓

2. Agent 处理消息
   ↓
   Agent Loop 启动新的 Turn
   │
   ├─→ build_context() 
   │   ├─ 加载用户档案 (Identity 模块)
   │   ├─ 加载相关记忆 (Memory 模块)
   │   ├─ 应用安全策略 (Security 模块)
   │   └─ 获取成本预算 (Cost 模块)
   │
   ├─→ 构建 ChatMessage 序列
   │   ├─ System prompt
   │   ├─ 相关记忆上下文
   │   ├─ 最近消息历史
   │   └─ 用户消息
   │
   ├─→ 触发 BeforeAgentTurn Hooks (Hooks 模块)
   │
   ├─→ Provider 调用 (LLM)
   │   ├─ 计算 Token 使用量
   │   ├─ 记录成本 (Cost 模块)
   │   └─ 可观测性事件 (Observability 模块)
   │
   ↓

3. 工具调用循环
   ↓
   while response has tool calls AND iterations < max:
   │
   ├─→ Tool Call 验证
   │   ├─ 检查工具是否存在
   │   ├─ 验证参数 Schema
   │   └─ 应用安全策略 (Security 模块)
   │
   ├─→ 检查是否需要批准
   │   └─ 高风险操作 → Approval 模块
   │
   ├─→ 工具执行
   │   ├─ 单线程或并行 (取决于配置)
   │   ├─ 运行时沙箱隔离 (Runtime 模块)
   │   ├─ 多模态处理 (Multimodal 模块)
   │   └─ 可观测性记录 (Observability 模块)
   │
   ├─→ 工具结果处理
   │   ├─ 结果格式化
   │   ├─ 成本计算 (Cost 模块)
   │   └─ 结果反馈给 LLM
   │
   ↓ (继续循环)

4. 响应生成
   ↓
   LLM 返回最终响应
   │
   ├─→ 响应验证
   ├─→ 记忆存储
   │   ├─ 对话内容 (Memory 模块)
   │   ├─ 工具执行结果 (Memory 模块)
   │   └─ 应用记忆衰减 (Decay 模块)
   │
   ├─→ 触发 AfterAgentTurn Hooks
   │
   ├─→ 成本统计和告警
   │   └─ Cost 模块检查预算
   │
   ├─→ 健康状态更新 (Health 模块)
   │
   ↓

5. 返回给用户
   ↓
   通过 Channel 发送响应
   │
   ├─→ 多渠道支持 (Telegram/Discord/等)
   ├─→ 可观测性记录
   └─→ 完成 Turn
```

### 5.0a 并发执行模型

**异步 I/O 架构**：
- 使用 Tokio 多线程运行时
- 所有 I/O 操作非阻塞
- 使用 tokio::task::spawn 创建并发任务

**工具执行并发**：

```rust
pub async fn execute_tools_parallel(
    agent: &Agent,
    tool_calls: Vec<ToolCall>,
) -> Result<Vec<ToolResult>> {
    let futures = tool_calls.into_iter().map(|call| {
        let agent = agent.clone();
        async move {
            agent.execute_tool(call).await
        }
    });
    
    futures::future::join_all(futures).await
        .into_iter()
        .collect()
}
```

**并发限制**：
- 最多同时执行 N 个工具
- LLM 调用序列化（不并发）
- 内存访问通过 Arc<Mutex<>> 同步

### 5.0b 错误处理策略

```rust
pub enum ErrorCategory {
    ProviderError,           // LLM 提供商错误
    ToolError,               // 工具执行错误
    SecurityError,           // 安全策略违反
    ResourceError,           // 资源限制（成本、速率等）
    ConfigError,             // 配置错误
    DataError,               // 数据验证/解析错误
}

pub struct ErrorContext {
    category: ErrorCategory,
    message: String,
    recoverable: bool,
    retry_strategy: Option<RetryStrategy>,
}
```

**重试机制**：
- 指数退避重试（Provider 调用）
- 最大重试次数可配置
- 某些错误不可重试（安全、验证等）



**文件**: `src/agent/loop_.rs`

**核心流程**：

```rust
pub async fn run(agent: &mut Agent, message: &str) -> anyhow::Result<String> {
    // 1. 加载记忆
    let memory = agent.memory.load("conversation_history").await?;
    
    // 2. 构建提示词
    let prompt = build_prompt(agent, message, memory)?;
    
    // 3. 调用 LLM
    let response = agent.provider.chat(prompt).await?;
    
    // 4. 检查工具调用
    if response.has_tool_calls() {
        // 5. 执行工具
        let tool_results = execute_tools(agent, &response.tool_calls).await?;
        
        // 6. 反馈给 LLM
        let final_response = agent.provider.chat_with_tools(tool_results).await?;
        Ok(final_response.text.unwrap_or_default())
    } else {
        Ok(response.text.unwrap_or_default())
    }
}
```

**工具调用循环**：

```rust
pub async fn turn(&mut self, user_message: &str) -> anyhow::Result<String> {
    let mut messages = self.build_messages(user_message)?;
    
    for iteration in 0..self.config.max_tool_iterations {
        // 调用 LLM
        let response = self.provider.chat(messages).await?;
        
        // 检查是否有工具调用
        if response.has_tool_calls() {
            // 执行工具
            let tool_results = self.execute_tool_calls(&response.tool_calls).await?;
            
            // 添加工具结果到消息
            messages.push(ChatMessage::tool_results(tool_results));
        } else {
            // 返回最终响应
            return Ok(response.text.unwrap_or_default());
        }
    }
    
    Err(anyhow!("Agent exceeded maximum tool iterations"))
}
```

### 5.2 网关服务器实现

**文件**: `src/gateway/mod.rs`

**路由结构**：

```rust
pub fn create_router(config: Arc<Config>, state: GatewayState) -> Router {
    Router::new()
        .route("/api/status", get(api::status))
        .route("/api/chat", post(api::chat))
        .route("/api/memory", get(api::memory_list).post(api::memory_store))
        .route("/api/tools", get(api::tools_list))
        .route("/api/tools/execute", post(api::tools_execute))
        .route("/api/cron", get(api::cron_list).post(api::cron_add))
        .route("/api/config", get(api::config_get).put(api::config_set))
        .route("/api/pairing", get(api::pairing_request))
        .route("/api/pairing/approve", post(api::pairing_approve))
        .route("/ws", get(ws::websocket_handler))
        .route("/sse", get(sse::sse_handler))
        .route("/", get(static_files::index))
        .with_state(state)
        .layer(RequestBodyLimitLayer::new(MAX_BODY_SIZE))
        .layer(TimeoutLayer::new(Duration::from_secs(REQUEST_TIMEOUT_SECS)))
}
```

**WebSocket 处理**：

```rust
pub async fn websocket_handler(
    ws: WebSocketUpgrade,
    State(state): State<Arc<GatewayState>>,
) -> impl IntoResponse {
    ws.on_upgrade(|socket| websocket_connection(socket, state))
}

async fn websocket_connection(mut stream: WebSocket, state: Arc<GatewayState>) {
    while let Some(msg) = stream.recv().await {
        match msg {
            Message::Text(text) => {
                let request: ChatRequest = serde_json::from_str(&text)?;
                let response = state.agent.chat(&request.message).await?;
                stream.send(Message::Text(serde_json::to_string(&response)?)).await?;
            }
            Message::Binary(data) => {
                // 处理二进制消息（如图片）
            }
            Message::Close => break,
            _ => {}
        }
    }
}
```

### 5.3 工具执行系统

**文件**: `src/tools/mod.rs`

**工具注册**：

```rust
pub fn all_tools_with_runtime(
    config: &Config,
    runtime: Arc<dyn RuntimeAdapter>,
) -> Vec<Arc<dyn Tool>> {
    let mut tools = Vec::new();
    
    // 核心工具
    tools.push(Arc::new(ShellTool::new(config)));
    tools.push(Arc::new(FileReadTool::new(config)));
    tools.push(Arc::new(FileWriteTool::new(config)));
    tools.push(Arc::new(FileEditTool::new(config)));
    tools.push(Arc::new(GitTool::new(config)));
    
    // Web 工具
    tools.push(Arc::new(BrowserTool::new(config, runtime.clone())));
    tools.push(Arc::new(WebFetchTool::new(config)));
    tools.push(Arc::new(WebSearchTool::new(config)));
    
    // 集成工具
    tools.push(Arc::new(JiraTool::new(config)));
    tools.push(Arc::new(NotionTool::new(config)));
    tools.push(Arc::new(GoogleWorkspaceTool::new(config)));
    
    // 记忆工具
    tools.push(Arc::new(MemoryRecallTool::new(config)));
    tools.push(Arc::new(MemoryStoreTool::new(config)));
    tools.push(Arc::new(MemoryForgetTool::new(config)));
    
    // 高级工具
    tools.push(Arc::new(DelegateTool::new(config)));
    tools.push(Arc::new(SwarmTool::new(config)));
    tools.push(Arc::new(ModelSwitchTool::new(config)));
    
    tools
}
```

**工具执行器**：

```rust
pub async fn execute_tool(
    tool: &Arc<dyn Tool>,
    args: serde_json::Value,
    policy: &SecurityPolicy,
) -> anyhow::Result<ToolResult> {
    // 1. 验证参数
    let schema = tool.parameters_schema();
    validate_args(&args, &schema)?;
    
    // 2. 检查安全策略
    if !policy.can_execute_tool(tool.name()) {
        return Err(anyhow!("Tool execution not allowed"));
    }
    
    // 3. 执行工具
    let result = tool.execute(args).await?;
    
    // 4. 记录审计日志
    audit_logger::log_tool_execution(tool.name(), &args, &result);
    
    Ok(result)
}
```

### 5.4 安全策略实现

**文件**: `src/security/policy.rs`

**自治级别**：

```rust
pub enum AutonomyLevel {
    ReadOnly,      // 只能观察，不能操作
    Supervised,    // 默认，中高风险操作需要批准
    Full,          // 在策略边界内自主操作
}
```

**安全策略**：

```rust
pub struct SecurityPolicy {
    pub autonomy: AutonomyLevel,
    pub workspace_dir: PathBuf,
    pub allowed_paths: Vec<PathBuf>,
    pub forbidden_paths: Vec<PathBuf>,
    pub allowed_commands: Vec<String>,
    pub rate_limit: RateLimitConfig,
    pub max_cost_per_day: f64,
}

pub struct RateLimitConfig {
    pub max_actions_per_hour: u32,
    pub max_cost_per_action: f64,
}
```

**沙箱检测**：

```rust
pub fn create_sandbox(config: &Config) -> Arc<dyn Sandbox> {
    #[cfg(feature = "sandbox-docker")]
    if config.security.sandbox_backend == "docker" {
        return Arc::new(DockerSandbox::new());
    }
    
    #[cfg(feature = "sandbox-landlock")]
    if config.security.sandbox_backend == "landlock" {
        return Arc::new(LandlockSandbox::new());
    }
    
    #[cfg(feature = "sandbox-bubblewrap")]
    if config.security.sandbox_backend == "bubblewrap" {
        return Arc::new(BubblewrapSandbox::new());
    }
    
    #[cfg(feature = "sandbox-firejail")]
    if config.security.sandbox_backend == "firejail" {
        return Arc::new(FirejailSandbox::new());
    }
    
    Arc::new(NoopSandbox::new())
}
```

### 5.5 记忆系统实现

**文件**: `src/memory/sqlite.rs`

**SQLite 后端**：

```rust
pub struct SqliteMemory {
    pool: SqlitePool,
    workspace_dir: PathBuf,
}

impl SqliteMemory {
    pub async fn new(workspace_dir: &Path) -> anyhow::Result<Self> {
        let db_path = workspace_dir.join("memory.db");
        let pool = SqlitePool::connect_with(db_path).await?;
        
        // 创建表
        pool.execute_batch(SCHEMA).await?;
        
        Ok(Self {
            pool,
            workspace_dir: workspace_dir.to_path_buf(),
        })
    }
    
    pub async fn store(&self, key: &str, value: &str, category: MemoryCategory) -> anyhow::Result<()> {
        self.pool.execute(
            "INSERT INTO memory (key, content, category, timestamp) VALUES (?1, ?2, ?3, ?4)",
            params![key, value, category.to_string(), Utc::now().to_rfc3339()],
        ).await?;
        
        Ok(())
    }
    
    pub async fn search(&self, query: &str, limit: usize) -> anyhow::Result<Vec<MemoryEntry>> {
        let entries = self.pool.query_all(
            "SELECT id, key, content, category, timestamp FROM memory WHERE content LIKE ?1 ORDER BY timestamp DESC LIMIT ?2",
            params![format!("%{}%", query), limit],
        ).await?;
        
        Ok(entries)
    }
}
```

### 5.6 配对系统实现

**文件**: `src/security/pairing.rs`

**配对流程**：

```rust
pub struct PairingGuard {
    require_pairing: bool,
    allowed_users: Vec<String>,
    pending_pairs: Arc<Mutex<HashMap<String, PairingRequest>>>,
}

impl PairingGuard {
    pub fn new(require_pairing: bool, allowed_users: &[String]) -> Self {
        Self {
            require_pairing,
            allowed_users: allowed_users.to_vec(),
            pending_pairs: Arc::new(Mutex::new(HashMap::new())),
        }
    }
    
    pub async fn generate_pairing_code(&self, channel: &str, sender: &str) -> String {
        let code = generate_secure_random_code();
        let request = PairingRequest {
            channel: channel.to_string(),
            sender: sender.to_string(),
            code: code.clone(),
            created_at: Utc::now(),
            expires_at: Utc::now() + Duration::minutes(10),
        };
        
        self.pending_pairs.lock().insert(code.clone(), request);
        code
    }
    
    pub async fn approve_pairing(&self, code: &str) -> bool {
        let mut pairs = self.pending_pairs.lock();
        if let Some(request) = pairs.remove(code) {
            self.allowed_users.push(request.sender);
            return true;
        }
        false
    }
}
```

---

## 6. 安全机制

### 6.1 多层安全防护

```
┌─────────────────────────────────────────────────────┐
│           Security Defense In Depth                 │
├─────────────────────────────────────────────────────┤
│                                                     │
│  Layer 0: Identity & Authentication                 │
│  ├─ 用户身份验证 (Auth 模块)                        │
│  ├─ 设备配对 (Pairing 模块)                         │
│  └─ 会话管理 (Session 模块)                         │
│                                                     │
│  Layer 1: Authorization & Policy                    │
│  ├─ 访问控制列表 (ACL)                              │
│  ├─ 自主权级别 (AutonomyLevel)                      │
│  ├─ 工具白名单                                      │
│  └─ 命令白名单                                      │
│                                                     │
│  Layer 2: Application-Level Security                │
│  ├─ 路径遍历防护                                    │
│  ├─ 命令注入防护                                    │
│  ├─ 提示词注入防御                                  │
│  └─ 参数验证 (JSON Schema)                          │
│                                                     │
│  Layer 3: Runtime Isolation                         │
│  ├─ Docker Container Sandbox                        │
│  ├─ Firejail (Linux)                                │
│  ├─ Landlock (Linux, 现代)                          │
│  └─ Bubblewrap (Flatpak 风格)                       │
│                                                     │
│  Layer 4: Resource Limits                           │
│  ├─ Memory Budget (内存预算)                        │
│  ├─ CPU Quota (CPU 限额)                            │
│  ├─ Disk I/O Limits (磁盘 I/O 限制)                 │
│  └─ Process Limits (进程限制)                       │
│                                                     │
│  Layer 5: Rate Limiting & Cost Control              │
│  ├─ 操作速率限制 (Actions per Hour)                 │
│  ├─ 成本限制 (Cost per Day)                         │
│  ├─ 请求限制 (Request Rate)                         │
│  └─ Token 限制 (Token Budget)                       │
│                                                     │
│  Layer 6: Approval & Audit                          │
│  ├─ 高风险操作审批 (Approval 模块)                  │
│  ├─ 审计日志记录 (AuditLogger)                      │
│  ├─ 事件追踪 (Observability 模块)                   │
│  └─ 合规报告                                        │
│                                                     │
└─────────────────────────────────────────────────────┘
```

**自主权级别详解**：

```rust
pub enum AutonomyLevel {
    ReadOnly => {
        // ⚠️ 最受限：所有操作都需要用户批准
        // 适用场景：完全不信任的代理或高风险部署
        // 限制：无法执行任何修改操作、命令或工具调用
    },
    
    Supervised => {
        // ⚠️ 默认：高风险操作需要批准，低风险自动执行
        // 适用场景：大多数生产部署
        // 允许：
        //   - 低风险工具调用（web_fetch, memory_store）
        //   - 读取操作
        //   - 查询操作
        // 需要批准的操作：
        //   - 文件删除、修改系统文件
        //   - Shell 命令执行（除了预配置的）
        //   - 资源消耗超过阈值
        //   - 新增工具调用（首次使用）
    },
    
    Full => {
        // ✓ 无限制：在工作空间边界内自由操作
        // 适用场景：完全信任的代理或个人使用
        // 限制：
        //   - 工作空间边界强制（无法访问 /etc, /root 等）
        //   - 禁止命令列表强制（rm -rf, sudo 等）
        //   - 成本和速率限制仍然适用
    }
}
```

### 6.2 路径遍历防护

**文件**: `src/security/workspace_boundary.rs`

```rust
pub struct WorkspaceBoundary {
    workspace_dir: PathBuf,
    allowed_paths: Vec<PathBuf>,
    forbidden_paths: Vec<PathBuf>,
}

impl WorkspaceBoundary {
    pub fn new(workspace_dir: &Path) -> Self {
        Self {
            workspace_dir: workspace_dir.to_path_buf(),
            allowed_paths: Vec::new(),
            forbidden_paths: vec![
                PathBuf::from("/etc"),
                PathBuf::from("/root"),
                PathBuf::from("/home/.ssh"),
                PathBuf::from("/.ssh"),
            ],
        }
    }
    
    pub fn validate_path(&self, path: &Path) -> Result<(), SecurityError> {
        // 解析符号链接
        let canonical = fs::canonicalize(path)
            .map_err(|_| SecurityError::PathNotFound)?;
        
        // 检查是否在工作空间内
        if !canonical.starts_with(&self.workspace_dir) {
            return Err(SecurityError::OutsideWorkspace);
        }
        
        // 检查是否在禁止路径中
        for forbidden in &self.forbidden_paths {
            if canonical.starts_with(forbidden) {
                return Err(SecurityError::ForbiddenPath);
            }
        }
        
        Ok(())
    }
}
```

### 6.3 命令注入防护

```rust
pub fn sanitize_command(cmd: &str) -> Result<String, SecurityError> {
    // 禁止 shell 元字符
    let forbidden_chars = [';', '|', '&', '$', '`', '>', '

### 6.4 命令注入防护

```rust
pub fn sanitize_command(cmd: &str) -> Result<String, SecurityError> {
    // 禁止 shell 元字符
    let forbidden_chars = [';', '|', '&', '$', '`', '>', '<', '(', ')', '{', '}', '[', ']', '\\', '\'', '"'];
    
    for c in forbidden_chars {
        if cmd.contains(c) {
            return Err(SecurityError::CommandInjectionDetected);
        }
    }
    
    // 禁止危险命令
    let forbidden_commands = ["rm", "mv", "cp", "chmod", "chown", "sudo", "su", "dd", "mkfs", "fdisk"];
    let cmd_lower = cmd.to_lowercase();
    
    for cmd in forbidden_commands {
        if cmd_lower.contains(cmd) {
            return Err(SecurityError::CommandForbidden);
        }
    }
    
    Ok(cmd.to_string())
}
```

### 6.5 提示词注入防御

**文件**: `src/security/prompt_guard.rs`

```rust
pub struct PromptGuard {
    patterns: Vec<Regex>,
    max_prompt_length: usize,
}

impl PromptGuard {
    pub fn new() -> Self {
        let patterns = vec![
            // 禁止系统提示词泄露
            Regex::new(r"(?i)system\s*(role|prompt|instruction)").unwrap(),
            // 禁止指令注入
            Regex::new(r"(?i)ignore\s+(all\s+)?(previous|prior|above|before)").unwrap(),
            // 禁止角色扮演
            Regex::new(r"(?i)you\s+are\s+(a|an)\s+").unwrap(),
        ];
        
        Self {
            patterns,
            max_prompt_length: 10000,
        }
    }
    
    pub fn validate(&self, prompt: &str) -> GuardResult {
        // 检查长度
        if prompt.len() > self.max_prompt_length {
            return GuardResult::Reject(GuardAction::Truncate);
        }
        
        // 检查模式
        for pattern in &self.patterns {
            if pattern.is_match(prompt) {
                return GuardResult::Reject(GuardAction::Block);
            }
        }
        
        GuardResult::Allow
    }
}
```

### 6.6 速率限制

**文件**: `src/security/rate_limiter.rs`

```rust
pub struct RateLimiter {
    counters: Arc<Mutex<HashMap<String, RateLimitCounter>>>,
    window_secs: u64,
    max_requests: u32,
}

pub struct RateLimitCounter {
    count: u32,
    window_start: SystemTime,
}

impl RateLimiter {
    pub fn new(window_secs: u64, max_requests: u32) -> Self {
        Self {
            counters: Arc::new(Mutex::new(HashMap::new())),
            window_secs,
            max_requests,
        }
    }
    
    pub async fn check(&self, client_id: &str) -> bool {
        let mut counters = self.counters.lock();
        let now = SystemTime::now();
        
        let counter = counters.entry(client_id.to_string()).or_insert(RateLimitCounter {
            count: 0,
            window_start: now,
        });
        
        // 检查窗口是否过期
        if now.duration_since(counter.window_start).unwrap().as_secs() > self.window_secs {
            counter.count = 0;
            counter.window_start = now;
        }
        
        // 检查是否超过限制
        if counter.count >= self.max_requests {
            return false;
        }
        
        counter.count += 1;
        true
    }
}
```

---

## 7. 扩展性设计

### 7.1 添加新的 Provider

**步骤**：

1. 在 `src/providers/` 下创建新模块
2. 实现 `Provider` trait
3. 在 `src/providers/mod.rs` 中注册

```rust
// src/providers/my_provider.rs

use crate::providers::{Provider, ChatRequest, ChatResponse, ChatMessage};
use async_trait::async_trait;

pub struct MyProvider {
    api_key: String,
    model: String,
}

impl MyProvider {
    pub fn new(api_key: String, model: String) -> Self {
        Self { api_key, model }
    }
}

#[async_trait]
impl Provider for MyProvider {
    fn name(&self) -> &str {
        "my_provider"
    }
    
    fn model(&self) -> &str {
        &self.model
    }
    
    async fn chat(&self, request: ChatRequest) -> anyhow::Result<ChatResponse> {
        // 实现 API 调用
        let client = reqwest::Client::new();
        let response = client
            .post("https://api.myprovider.com/v1/chat")
            .json(&serde_json::json!({
                "model": self.model,
                "messages": request.messages,
            }))
            .bearer_auth(&self.api_key)
            .send()
            .await?;
        
        let body = response.text().await?;
        let result: MyProviderResponse = serde_json::from_str(&body)?;
        
        Ok(ChatResponse {
            text: result.choices[0].message.content.clone(),
            tool_calls: Vec::new(),
            usage: None,
            reasoning_content: None,
        })
    }
    
    async fn models(&self) -> anyhow::Result<Vec<String>> {
        // 返回支持的模型列表
        Ok(vec!["model-1".to_string(), "model-2".to_string()])
    }
}
```

### 7.2 添加新的 Channel

**步骤**：

1. 在 `src/channels/` 下创建新模块
2. 实现 `Channel` trait
3. 在 `src/channels/mod.rs` 中注册

```rust
// src/channels/my_channel.rs

use crate::channels::{Channel, ChannelMessage, SendMessage};
use async_trait::async_trait;

pub struct MyChannel {
    config: MyChannelConfig,
}

impl MyChannel {
    pub fn new(config: MyChannelConfig) -> Self {
        Self { config }
    }
}

#[async_trait]
impl Channel for MyChannel {
    fn name(&self) -> &str {
        "my_channel"
    }
    
    async fn send(&self, message: &SendMessage) -> anyhow::Result<()> {
        // 实现发送消息
        Ok(())
    }
    
    async fn listen(&self, tx: tokio::sync::mpsc::Sender<ChannelMessage>) -> anyhow::Result<()> {
        // 实现消息监听
        loop {
            // 接收消息
            let msg = self.receive_message().await?;
            tx.send(msg).await?;
        }
    }
}
```

### 7.3 添加新的 Tool

**步骤**：

1. 在 `src/tools/` 下创建新模块
2. 实现 `Tool` trait
3. 在 `src/tools/mod.rs` 中注册

```rust
// src/tools/my_tool.rs

use crate::tools::{Tool, ToolResult, ToolSpec};
use async_trait::async_trait;

pub struct MyTool {
    name: String,
    description: String,
}

impl MyTool {
    pub fn new() -> Self {
        Self {
            name: "my_tool".to_string(),
            description: "My custom tool".to_string(),
        }
    }
}

#[async_trait]
impl Tool for MyTool {
    fn name(&self) -> &str {
        &self.name
    }
    
    fn description(&self) -> &str {
        &self.description
    }
    
    fn parameters_schema(&self) -> serde_json::Value {
        serde_json::json!({
            "type": "object",
            "properties": {
                "input": {
                    "type": "string",
                    "description": "Input parameter"
                }
            },
            "required": ["input"]
        })
    }
    
    async fn execute(&self, args: serde_json::Value) -> anyhow::Result<ToolResult> {
        let input = args.get("input")
            .and_then(|v| v.as_str())
            .unwrap_or("");
        
        // 执行工具逻辑
        let output = format!("Processed: {}", input);
        
        Ok(ToolResult {
            success: true,
            output,
            error: None,
        })
    }
}
```

### 7.4 添加新的 Memory Backend

**步骤**：

1. 在 `src/memory/` 下创建新模块
2. 实现 `Memory` trait
3. 在 `src/memory/mod.rs` 中注册

```rust
// src/memory/my_backend.rs

use crate::memory::{Memory, MemoryEntry, MemoryCategory};
use async_trait::async_trait;

pub struct MyBackend {
    // 自定义字段
}

#[async_trait]
impl Memory for MyBackend {
    async fn load(&self, key: &str) -> anyhow::Result<Option<String>> {
        // 实现加载逻辑
        Ok(None)
    }
    
    async fn store(&self, key: &str, value: &str) -> anyhow::Result<()> {
        // 实现存储逻辑
        Ok(())
    }
    
    async fn delete(&self, key: &str) -> anyhow::Result<()> {
        // 实现删除逻辑
        Ok(())
    }
    
    async fn search(&self, query: &str, limit: usize) -> anyhow::Result<Vec<MemoryEntry>> {
        // 实现搜索逻辑
        Ok(Vec::new())
    }
    
    async fn stats(&self) -> anyhow::Result<MemoryStats> {
        // 实现统计信息
        Ok(MemoryStats::default())
    }
}
```

---

## 8. 部署与运维

### 8.1 本地部署

```bash
# 克隆项目
git clone git@github.com:zeroclaw-labs/zeroclaw.git
cd zeroclaw

# 构建
cargo build --release

# 安装
cargo install --path . --force

# 配置
zeroclaw onboard

# 启动
zeroclaw daemon
```

### 8.2 Docker 部署

```bash
# 构建镜像
docker build -t zeroclaw .

# 运行容器
docker run -d \
  --name zeroclaw \
  -v ~/.zeroclaw:/root/.zeroclaw \
  -p 42617:42617 \
  zeroclaw

# 查看日志
docker logs -f zeroclaw
```

### 8.3 systemd 服务

```ini
# /etc/systemd/system/zeroclaw.service
[Unit]
Description=ZeroClaw AI Assistant
After=network.target

[Service]
Type=simple
User=zeroclaw
WorkingDirectory=/opt/zeroclaw
ExecStart=/opt/zeroclaw/zeroclaw daemon
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```

### 8.4 监控与日志

```bash
# 查看系统状态
zeroclaw status

# 运行诊断
zeroclaw doctor

# 查看跟踪
zeroclaw doctor traces --limit 20

# 查看日志
journalctl -u zeroclaw -f
```

---

## 9. 性能优化

### 9.1 编译优化

```toml
[profile.release]
opt-level = "z"      # 优化大小
lto = "fat"          # 完全 LTO
codegen-units = 1    # 单一代码生成单元
strip = true         # 移除调试符号
panic = "abort"      # panic 时中止
```

### 9.2 运行时优化

- **连接池**：复用 HTTP 连接
- **内存池**：减少分配开销
- **异步 I/O**：使用 tokio 进行非阻塞 I/O
- **零拷贝**：避免不必要的数据复制
- **缓存**：缓存 LLM 响应和工具结果

### 9.3 内存优化

- **小对象分配器**：使用 mimalloc 或 jemalloc
- **对象池**：重用频繁创建的对象
- **延迟加载**：按需加载资源
- **流式处理**：避免一次性加载大文件

### 9.4 CPU 优化

- **无锁数据结构**：使用 crossbeam 和 dashmap
- **批处理**：合并小请求
- **并行处理**：使用 rayon 进行 CPU 密集型任务
- **SIMD**：使用 packed_simd 进行向量化计算

---

## 9.5 架构设计权衡分析

### 为什么选择 Rust？

| 选项 | 优点 | 缺点 | 选择理由 |
|------|------|------|---------|
| **Rust** | 内存安全、零开销、并发、编译期检查 | 学习曲线陡 | ✅ 最优：安全性与性能的最佳结合 |
| Go | 简单、快速编译、并发优秀 | GC 开销、内存占用 | ❌ 内存占用太高 (PicoClaw <10MB → Go ~30MB) |
| C/C++ | 最快、最小 | 内存不安全、漏洞风险、开发慢 | ❌ 安全风险太高 |
| Python | 开发快、生态好 | 性能差、启动慢 | ❌ 不满足零开销要求 |
| TypeScript | 开发快、生态好 | 运行时开销、内存占用 | ❌ 内存占用 >1GB |

### 为什么选择 SQLite？

| 选项 | 优点 | 缺点 | 选择理由 |
|------|------|------|---------|
| **SQLite** | 单文件、无服务、本地优先、ACID | 并发写入受限 | ✅ 完美满足本地优先需求 |
| PostgreSQL | 功能完整、高并发 | 需要服务、复杂部署 | ❌ 违反零开销原则 |
| RocksDB | 嵌入式、高性能 | KV 只支持简单查询 | ⚠️ 考虑但不如 SQLite 灵活 |
| MongoDB | 灵活模式、扩展性 | 文件大、内存占用 | ❌ 内存占用太高 |

### 为什么采用 Trait-Driven 架构？

**目标**：最大化扩展性和可组合性

```
┌─────────────────────────────────────────┐
│   Trait-Driven 架构的优势                 │
├─────────────────────────────────────────┤
│                                         │
│  1. 插拔式设计                          │
│     - 添加新 Provider：仅需实现 1 个  │
│     - 添加新 Channel：仅需实现 1 个   │
│     - 无需修改核心代码                  │
│                                         │
│  2. 依赖注入和测试友好                 │
│     - Mock 任何组件                    │
│     - 单元测试不依赖网络/数据库        │
│                                         │
│  3. 功能特性网关 (Feature Gates)       │
│     - 可选依赖减少二进制大小           │
│     - 只编译需要的代码                  │
│                                         │
│  4. 运行时多态 (Runtime Polymorphism) │
│     - 动态选择实现                      │
│     - 支持 A/B 测试                     │
│                                         │
└─────────────────────────────────────────┘
```

### 为什么使用 Tokio？

| 特性 | Tokio | async-std | smol |
|------|-------|-----------|------|
| 生态 | ✓✓✓ (最大) | ✓✓ | ✓ |
| 性能 | ✓✓✓ | ✓✓ | ✓✓ |
| 灵活性 | ✓✓✓ | ✓✓ | ✓✓ |
| 文档 | ✓✓✓ | ✓✓ | ✓ |

**选择 Tokio 的原因**：
- 最大的异步生态（reqwest、axum、matrix-sdk 等都基于 Tokio）
- 多线程运行时支持 CPU 密集型任务
- 内置 time、signal、process 等工具

---

## 10. 开发指南

### 10.1 开发环境

```bash
# 安装 Rust
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh

# 安装依赖
sudo apt install libsqlite3-dev  # Linux
brew install sqlite              # macOS

# 克隆项目
git clone git@github.com:zeroclaw-labs/zeroclaw.git
cd zeroclaw

# 构建开发版本
cargo build

# 运行测试
cargo test

# 运行 linter
cargo clippy --all-targets -- -D warnings

# 格式化代码
cargo fmt --all
```

### 10.2 代码规范

- **命名约定**：
  - 结构体/枚举：PascalCase
  - 函数/变量：snake_case
  - 常量：SCREAMING_SNAKE_CASE
  - Trait：CamelCase + 'dyn' 前缀

- **错误处理**：
  - 使用 `anyhow::Result` 作为返回类型
  - 使用 `thiserror` 定义自定义错误
  - 提供有意义的错误消息

- **日志**：
  - 使用 `tracing` 进行日志记录
  - 使用 `info!`, `warn!`, `error!` 宏
  - 包含关键上下文信息

### 10.3 测试策略

ZeroClaw 采用分层测试策略，确保各个模块的质量：

**测试类型分布**：

```
┌──────────────────────────────────────────┐
│        测试金字塔                         │
├──────────────────────────────────────────┤
│                                          │
│              △                           │
│             ╱ ╲    端到端测试 (E2E)     │
│            ╱   ╲   ├─ 完整工作流        │
│           ╱─────╲  ├─ 多渠道集成        │
│          ╱       ╲ └─ ~20 个测试       │
│         ╱─────────╲                     │
│        ╱ 集成测试  ╲ (Integration)       │
│       ╱           ╲ ├─ 模块交互        │
│      ╱─────────────╲ ├─ 数据流         │
│     ╱             ╲ └─ ~100 个测试     │
│    ╱ ─ ─ ─ ─ ─ ─ ─╲                   │
│   ╱   单元测试      ╲ (Unit)            │
│  ╱                   ╲ ├─ 函数级别     │
│ ╱ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─╲ ├─ 最快速      │
│                         └─ ~400 个测试 │
│                                        │
└──────────────────────────────────────────┘
```

**单元测试示例**：

```rust
#[cfg(test)]
mod tests {
    use super::*;
    
    #[test]
    fn test_workspace_boundary_validation() {
        let boundary = WorkspaceBoundary::new(Path::new("/home/user/work"));
        
        // ✓ 允许：工作空间内的路径
        assert!(boundary.validate_path(Path::new("/home/user/work/docs")).is_ok());
        
        // ✗ 拒绝：工作空间外的路径
        assert!(boundary.validate_path(Path::new("/etc/passwd")).is_err());
        
        // ✗ 拒绝：禁止的路径
        assert!(boundary.validate_path(Path::new("/home/.ssh/id_rsa")).is_err());
    }
    
    #[tokio::test]
    async fn test_provider_failover() {
        let primary = MockProvider::new("primary", false); // 失败
        let fallback = MockProvider::new("fallback", true); // 成功
        
        let providers = vec![
            Arc::new(primary) as Arc<dyn Provider>,
            Arc::new(fallback),
        ];
        
        let result = try_providers(&providers, &request).await;
        assert!(result.is_ok());
        assert_eq!(result.unwrap().provider, "fallback");
    }
}
```

**集成测试示例**：

```rust
#[tokio::test]
async fn test_agent_tool_loop() {
    let config = TestConfig::default();
    let mut agent = Agent::new(config).await.unwrap();
    
    // 模拟工具调用
    let response = agent.process("What is 2+2?").await.unwrap();
    
    // 验证结果
    assert!(response.contains("4"));
    
    // 验证记忆存储
    let memory = agent.memory.search("2+2", 1).await.unwrap();
    assert!(!memory.is_empty());
}
```

**性能基准**：

```bash
# 运行性能基准
cargo bench

# 运行指定基准
cargo bench agent::turn
cargo bench tool::shell
```

```bash
# 运行测试
cargo test

# 运行特定测试
cargo test agent::tests::test_agent_chat

# 运行基准测试
cargo bench

# 生成覆盖率报告
cargo tarpaulin --out Html
```

**关键测试点**：

| 模块 | 测试关键点 | 示例 |
|------|-----------|------|
| **Agent** | 工具循环、记忆加载、成本追踪 | test_tool_loop, test_memory_context |
| **Security** | 路径遍历、命令注入、权限检查 | test_path_validation, test_sandbox |
| **Tools** | 参数验证、执行隔离、超时处理 | test_tool_execution, test_timeout |
| **Channels** | 消息解析、发送、接收 | test_telegram_parse, test_discord_send |
| **Providers** | API 调用、重试、成本计算 | test_provider_call, test_failover |
| **Memory** | CRUD 操作、搜索、衰减 | test_memory_store, test_search |
| **Gateway** | HTTP 路由、WebSocket、认证 | test_api_endpoints, test_ws_connection |



### 10.4 调试

```bash
# 使用 gdb
gdb target/release/zeroclaw
(gdb) run daemon
(gdb) break agent::run
(gdb) continue

# 使用 lldb
lldb target/release/zeroclaw
(lldb) run daemon
(lldb) break set -n agent::run
(lldb) continue

# 使用 println! 调试
tracing::info!("Debug info: {:?}", value);
```

### 10.5 性能分析

```bash
# 使用 perf
perf record -g target/release/zeroclaw daemon
perf report

# 使用 flamegraph
cargo install flamegraph
flamegraph target/release/zeroclaw daemon

# 使用 pprof
cargo install pprof
pprof -http=:8080 target/release/zeroclaw profile.pb
```

---

## 附录

### Z. 项目规模和性能指标

**代码统计**：

| 指标 | 值 |
|------|-----|
| 总源文件数 | 404 Rust 文件 |
| 总代码行数 | ~237K LOC |
| 源码大小 | 8.8 MB |
| 核心模块数 | 36+ |
| 支持的 Provider | 20+ |
| 支持的 Channel | 25+ |
| 工具数量 | 80+ |
| 特性标志 | 50+ |

**性能基准**（在 M1 MacBook Pro 上测量）：

| 操作 | 延迟 | 备注 |
|------|------|------|
| 二进制启动 | <10ms | Release 构建 |
| 简单提示推理 | ~500ms | Ollama 本地模型 |
| 内存占用 | <5MB | 基础状态 |
| 工具执行（平均） | ~100-500ms | 取决于工具类型 |
| 并发工具执行 | ~1.5x-2.5x 加速 | 4 个工具同时执行 |

**二进制大小优化**：

```
优化前：~50MB (包含调试符号)
strip 后：~12MB
LTO 优化：~9MB
feature-gated：~8.8MB (仅选中特性)
```

**编译时间**（clean build）：

| 配置 | 时间 |
|------|------|
| Debug | ~45s |
| Release | ~120s |
| Release + LTO | ~180s |

### A. 配置文件示例

```toml
# ~/.zeroclaw/config.toml

default_provider = "openai"
default_model = "gpt-4"
default_temperature = 0.7

[workspace]
dir = "~/.zeroclaw/workspace"

[security]
autonomy = "Supervised"
sandbox_backend = "none"

[channels_config]
telegram.bot_token = "your-bot-token"
discord.token = "your-bot-token"

[observability]
backend = "log"
runtime_trace_mode = "rolling"

[reliability]
max_tool_iterations = 10
max_history_messages = 50
```

### B. 常见问题

**Q: 如何重置配置？**

```bash
zeroclaw onboard --reinit
```

**Q: 如何升级？**

```bash
git pull
cargo build --release
cargo install --path . --force
```

**Q: 如何备份数据？**

```bash
cp -r ~/.zeroclaw ~/zeroclaw-backup-$(date +%Y%m%d)
```

**Q: 如何查看系统状态？**

```bash
zeroclaw status
zeroclaw doctor
```

### C. 贡献指南

1. Fork 项目
2. 创建分支 (`git checkout -b feature/amazing-feature`)
3. 提交更改 (`git commit -m 'Add some amazing feature

Co-authored-by: Qwen-Coder <qwen-coder@alibabacloud.com>'`)
4. 推送到分支 (`git push origin feature/amazing-feature`)
5. 开启 Pull Request

### D. 许可证

MIT OR Apache-2.0

---

**文档结束**
