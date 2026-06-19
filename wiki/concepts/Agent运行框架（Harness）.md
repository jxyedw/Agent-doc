---
title: "Agent 运行框架（Harness）"
tags: [concept, agent, architecture, harness, runtime, status/seedling]
aliases: [Agent Harness, Agent Runtime, Agent Sandbox, Agent 运行时]
created: 2026-06-10
updated: 2026-06-10
type: concept
sources:
  - openai-agents-sdk-evolution.md
  - anthropic-managed-agents.md
  - openai-codex-app-server.md
  - anthropic-effective-harnesses.md
---

# Agent 运行框架（Harness）

## 1. 什么是 Harness

Harness（运行框架）是 Agent 的**基础设施层**，负责协调模型推理、工具执行、上下文管理和会话持久化。它不是 Agent 的行为逻辑（做什么），也不是 Agent 的循环模式（怎么做），而是 Agent **在哪跑、怎么安全地跑、跑坏了怎么恢复**。

如果将 Agent 比作人类工作者：

| 层次 | 类比 | 说明 |
|------|------|------|
| **Agent 设计模式** | 工作方法 | 用 ReAct 还是 Orchestrator-Workers |
| **Agent Loop** | 行为流程 | 推理 → 工具 → 观察的循环 |
| **Harness** | 操作系统 | 提供进程、文件系统、IO、持久化等基础设施 |

Harness 的核心价值在于**抽象**。它把模型调用、工具执行、状态持久化等复杂机制封装成标准接口，让上层 Agent 逻辑与底层基础设施解耦。正如操作系统通过 `read()` 抽象了磁盘的物理差异，Harness 通过 Session/Sandbox/Loop 抽象了运行环境的差异性。

### Harness 的演进

Harness 的演进经历了三个阶段：

1. **单体集成（Pet）**：Session、Harness、Sandbox 全部在一个容器中运行，共享环境。优点是文件编辑是直接的 syscall，无需跨服务边界。缺点是容器成为 "pet"——一旦失败，会话丢失，无法恢复。
2. **大脑/手解耦（Cattle）**：Harness 离开容器，通过标准接口调用沙箱。容器变成 "cattle"，失败后可重新初始化（来自 Anthropic Managed Agents 架构）。
3. **元运行框架（Meta-harness）**：不预设具体的 Harness 实现，只定义通用接口（Session、Sandbox、Loop），允许不同 Harness 插拔切换。

---

## 2. Harness 的核心组件

Anthropic 和 OpenAI 的 Harness 设计虽然实现不同，但抽象出了三个高度一致的通用组件：

```
┌─────────────────────────────────────────┐
│              Meta-harness               │
│  ┌─────────┐  ┌─────────┐  ┌─────────┐  │
│  │ Session │  │  Loop   │  │ Sandbox │  │
│  │（会话） │  │（循环） │  │（沙箱） │  │
│  └────┬────┘  └────┬────┘  └────┬────┘  │
│       │             │            │        │
│  持久化事件日志  协调推理与工具  隔离执行环境│
└─────────────────────────────────────────┘
```

### 2.1 Session（会话）

Session 是一个**追加式事件日志**（append-only log），持久化记录 Agent 运行过程中的所有交互事件。

**关键特性**：
- 追加写入，不可篡改：事件一旦写入即不可修改，保证审计追踪的完整性
- 外部化存储：Session 独立于 Harness 和 Sandbox 存在，三者可独立失效和恢复
- 位置切片查询：`getEvents(id, offset, limit)` 接口支持按位置读取事件流片段，而不需要全量加载
- 与 Context Window 分离：Session 是持久化存储层，Agent 的 context window 是临时推理工作区

**Anthropic Managed Agents 的 Session 设计**：
- `emitEvent(id, event)`：写入新事件，保持持久记录
- `getSession(id)`：恢复完整事件日志
- `getEvents(position)`：支持位置感知的切片查询，可灵活选取事件流来恢复上下文
- 获取的事件可在 Harness 中转换（如组织 prompt 以达到高缓存命中率、做 context engineering）

**Codex App Server 的 Session（Thread）设计**：
- Thread 是用户与 Agent 之间正在进行的会话持久容器
- 支持创建、恢复、派生和归档
- 线程历史持久化，客户端可重新连接并呈现一致的时间线

**OpenAI Agents SDK 的快照机制**：
- Snapshotting/rehydration：将运行状态定期快照
- 容器失效时从最后一个检查点恢复
- 结合持久化存储（AWS S3、Google Cloud Storage、Azure Blob Storage、Cloudflare R2）

### 2.2 Sandbox（沙箱）

Sandbox 是**隔离的执行环境**，Agent 在其中运行代码、编辑文件、安装依赖和调用命令。

**关键特性**：
- 环境隔离：Agent 生成的代码在沙箱中执行，不与 Harness 共享环境
- 可移植性：通过 Manifest 抽象层定义工作空间（OpenAI SDK），或通过 `execute(name, input) → string` 接口统一抽象（Anthropic）
- 按需供应：仅在需要时初始化沙箱容器（供应商：Blaxel、Cloudflare、Daytona、E2B、Modal、Runloop、Vercel）
- 安全边界：凭据从沙箱中隔离（详见第 7 节）

**Sandbox 的标准操作**：
```python
# Anthropic 的抽象：execute(name, input) → string
execute("bash", "python3 test.py")    # 执行命令
execute("read", "/workspace/data")    # 读取文件
execute("write", "content", "/path")  # 写入文件

# OpenAI Agents SDK 的 Manifest 抽象
manifest = Manifest(entries={
    "data": LocalDir(src="/local/data"),
    "output": OutputDir(path="/results"),
    "repo": S3Bucket(bucket="my-bucket", prefix="repo/"),
})
```

**沙箱提供商生态**：
| 提供商 | 特点 |
|--------|------|
| Blaxel | Kubernetes 原生沙箱 |
| Cloudflare | 边缘沙箱，全球分布 |
| Daytona | 开发环境即服务 |
| E2B | 专注 AI Agent 沙箱 |
| Modal | 无服务器 GPU 沙箱 |
| Runloop | 调试友好的沙箱 |
| Vercel | Serverless 执行环境 |

### 2.3 Loop（循环）

Loop 是**协调模型推理与工具调用的核心循环**，是 Agent 运行框架的引擎。

**标准循环流程**：
```
┌──────────┐    ┌──────────┐    ┌──────────┐
│  推理    │ →  │  工具    │ →  │  观察    │
│ (模型)   │    │ (执行)   │    │ (返回)   │
└──────────┘    └──────────┘    └──────────┘
     ↑                              │
     └──────────────────────────────┘
```

**OpenAI Agents SDK 的 Runner.run()**：
```python
result = await Runner.run(
    agent,
    input="Compare FY2025 and FY2024 metrics.",
    run_config=RunConfig(
        sandbox=SandboxRunConfig(client=UnixLocalSandboxClient()),
    ),
)
```

**Anthropic Managed Agents 的 Loop**：
- Harness 调用 Claude → Claude 决定使用工具 → Harness 路由到对应沙箱 → 结果返回 Claude
- 循环过程中持续写入 Session（`emitEvent`）
- 支持上下文管理：compaction、context trimming、context engineering

**Codex 的核心 Agent Loop**：
- 协调用户、模型和工具之间的交互
- 在 `codex-rs/core` 模块中实现
- 通过 App Server 的 JSON-RPC 协议暴露

**长周期 Loop 的特殊设计**（来自 Anthropic Effective Harnesses for Long-Running Agents）：

核心挑战是跨上下文窗口的连续性——"Imagine a software project staffed by engineers working in shifts, where each new engineer arrives with no memory of what came before."

Anthropic 提出了双阶段 Agent 设计：

| 阶段 | 职责 | Prompt 设计 |
|------|------|-------------|
| **Initializer Agent**（首次运行） | 搭建初始环境：创建 `init.sh`、`feature_list.json`、`claude-progress.txt`，建立 git repo | "搭建所有功能的基础架构" |
| **Coding Agent**（每次会话） | 增量开发：读取当前状态，选取一个 feature，实现并通过测试 | "只做增量，留下干净状态" |

**典型 Coding Agent 启动流程**：
```
1. pwd → 确认当前工作目录
2. git log --oneline -20 → 查看最近提交
3. Read claude-progress.txt → 恢复上下文
4. Read feature_list.json → 选择最高优先级未完成的 feature
5. 启动开发服务器 → 基础功能冒烟测试
6. 开始实现新的 feature
7. 会话结束时：git commit + 更新 progress.txt
```

**Feature List 设计示例**（JSON 格式，避免模型误修改）：
```json
{
    "category": "functional",
    "description": "New chat button creates a fresh conversation",
    "steps": [
        "Navigate to main interface",
        "Click the 'New Chat' button",
        "Verify a new conversation is created",
        "Check that chat area shows welcome state",
        "Verify conversation appears in sidebar"
    ],
    "passes": false
}
```

**失败模式与解决方案**：

| 问题 | Initializer Agent 的处理 | Coding Agent 的处理 |
|------|------------------------|---------------------|
| 过早宣布完成任务 | 创建结构化 Feature List，列出所有功能 | 每会话开始读取 Feature List，仅选择一个 feature |
| 留下有 bug 或未文档化的状态 | 初始化 git repo 和 progress.txt | 开始：读取 progress 和 git log 并做测试；结束：git commit + progress 更新 |
| 未充分测试就标记完成 | 创建 Feature List | 所有 feature 必须经过端到端自验证测试 |
| 花费时间搞清楚怎么跑应用 | 写 `init.sh` 脚本 | 开始先读 `init.sh` |

---

## 3. OpenAI Agents SDK Harness

OpenAI Agents SDK 的 Harness 是一个 **model-native harness**，即专为 OpenAI 模型优化的运行框架。

### 3.1 设计理念

"这套架构专为 OpenAI 模型量身打造"，通过让执行方式与前沿模型的最佳性能模式对齐，使智能体在执行复杂任务时，尤其是那些需要跨多种工具协作或长周期的任务，表现出更卓越的可靠性。

现有的系统在从原型开发到生产环境过程中面临各种权衡：

| 方案 | 优势 | 局限 |
|------|------|------|
| 模型无关框架 | 灵活 | 无法充分释放前沿模型性能 |
| 模型厂商 SDK | 与模型契合度高 | 对 Harness 内部可见性不足 |
| 托管型 Agent API | 简化部署 | 限制运行环境和敏感数据访问 |

Agents SDK 的 model-native harness 试图在这三者间取得平衡。

### 3.2 原生沙箱执行（Native Sandbox Execution）

SDK 原生支持沙箱执行，Agent 可以在受控的计算机环境中运行，配备任务所需的全部文件、工具和依赖项。

**SandboxAgent 示例**：
```python
agent = SandboxAgent(
    name="Dataroom Analyst",
    model="gpt-5.4",
    instructions="Answer using only files in data/.",
    default_manifest=Manifest(entries={
        "data": LocalDir(src=Path("datasheet_repo")),
    }),
)

result = await Runner.run(
    agent,
    "Compare FY2025 revenue with FY2024.",
    run_config=RunConfig(
        sandbox=SandboxRunConfig(client=UnixLocalSandboxClient()),
    ),
)
```

**Manifest 抽象层**：
- 定义 Agent 的工作空间（挂载本地文件、定义输出目录）
- 支持从多种存储服务导入数据：AWS S3、Google Cloud Storage、Azure Blob Storage、Cloudflare R2
- 提供标准化的跨环境可移植性，助力智能体从本地原型平滑过渡到生产部署

### 3.3 标准原语集成

Agents SDK 集成了前沿 Agent 系统常用的原语（primitive）：

| 原语 | 说明 | 用途 |
|------|------|------|
| **MCP** | Model Context Protocol | 标准化工具接口 |
| **Skills** | 渐进式功能披露（agentskills.io） | 按需暴露 Agent 能力 |
| **AGENTS.md** | 自定义指令系统 | 项目级 Agent 行为约束 |
| **Shell** | 代码执行工具 | 在沙箱中运行命令 |
| **Apply Patch** | 文件编辑工具 | 精确的文件修改 |

这种标准原语集成让开发者从繁琐的核心架构维护中解脱出来，专注于决定 Agent 实用性的领域特定逻辑。

### 3.4 运行框架与算力解耦（Decoupling Harness from Compute）

核心架构设计：**Harness 与 Sandbox 分离**。

优势：

1. **安全性**：凭据等敏感信息不会泄露到执行模型生成代码的环境中
2. **持久化**：通过快照（snapshotting）与重构（rehydration）机制，即使沙箱容器宕机，也能在新容器中恢复 Agent 状态并从最后一个检查点继续运行
3. **可扩展性**：Agent 可灵活调用一个或多个沙箱，仅在必要时激活环境，子 Agent 路由至隔离环境，跨容器并行执行

```
# 解耦架构的概念模型
# Harness（运行框架）负责：
#   - 调用模型 API
#   - 路由工具调用
#   - 管理会话状态
#   - 协调沙箱资源
#
# Sandbox（沙箱）负责：
#   - 提供隔离执行环境
#   - 执行代码和文件操作
#   - 报告执行结果
#
# 两者通过 Manifest + 存储层通信
```

---

## 4. Anthropic Managed Agents 架构

Anthropic 的 Managed Agents 提供了一个 **meta-harness**——不预设具体 Harness，只定义通用接口。

### 4.1 Pets vs Cattle

从单体容器开始，Anthropic 面临了经典的基础设施问题：

| 特征 | Pet（宠物） | Cattle（牲畜） |
|------|------------|---------------|
| 标识 | 实名制，可辨识 | 无标签，可替换 |
| 失效处理 | 需要抢救修复 | 直接替换新的 |
| 可恢复性 | 努力恢复 | 无需恢复，重新初始化 |
| 运维负担 | 高，需要人工介入 | 低，自动替换 |

**Pets 模式的三大问题**：
1. **容器失败 = 会话丢失**：Session 与容器耦合，容错性差
2. **调试困难**：容器持有用户数据，工程师无法打开 shell 调试
3. **假设资源同地**：Harness 假定所有资源在容器内 ⇒ 客户需要打通 VPC 或自建运行环境

### 4.2 三个虚拟化组件 (Session / Harness / Sandbox)

Managed Agents 虚拟化了 Agent 的三个核心组件，效仿操作系统通过虚拟化硬件实现"programs as yet unthought of"：

```
┌────────────────────────────────────────────────────┐
│                 Managed Agents                     │
│                                                     │
│  ┌──────────────────┐    ┌────────────────────┐    │
│  │    Session       │    │     Harness        │    │
│  │  (事件日志)      │◄──►│  (Agent Loop)      │    │
│  │  getEvents()     │    │  wake(sessionId)   │    │
│  │  emitEvent()     │    │  getSession(id)    │    │
│  └──────────────────┘    └────────┬───────────┘    │
│                                    │                │
│                           execute(name, input)      │
│                                    │                │
│                           ┌────────▼───────────┐    │
│                           │     Sandbox         │    │
│                           │  (执行环境)         │    │
│                           │  provision(res)     │    │
│                           └────────────────────┘    │
└────────────────────────────────────────────────────┘
```

每个组件都是可交换的实现，"接口的形状（shape）是固定的，但背后运行的什么可以自由替换"。

### 4.3 大脑/手解耦（Decoupling the brain from the hands）

这是 Managed Agents 的核心架构决策：**"Brain"（Claude + Harness）与 "Hands"（Sandbox + Tools）以及 "Session"（事件日志）解耦**。

**Harness 离开容器**：
- Harness 不再在容器内运行，而是通过工具调用沙箱
- `execute(name, input) → string`：标准化调用接口 —— 名称和输入进入，字符串返回
- 容器变成 cattle：`provision({resources})` 即可初始化新容器
- 容器失败 → Harness 捕获为工具调用错误 → Claude 可决定重试 → 新容器自动初始化

**Harness 也变成 cattle**：
- Session 日志在 Harness 外部，Harness 崩溃不丢失状态
- `wake(sessionId)`：重启 Harness，从 session 日志恢复
- `getSession(id)`：重获完整事件日志
- `emitEvent(id, event)`：持续写入持久化记录

**性能收益**：
- 容器不再需要预先启动（仅当工具调用需要沙箱时才初始化）
- p50 TTFT（首次生成 Token 时间）降低约 **60%**
- p95 TTFT 降低超过 **90%**
- 无沙箱需求的会话无需等待容器初始化，推理立即开始

### 4.4 安全边界（Security Boundary）

在耦合设计中，Agent 生成的代码与凭据在同一个容器中运行——一次成功的 prompt injection 只需让模型读取自己的环境变量，攻击者即可获得 token 并创建不受限制的新会话。

**结构化修复**：凭据从沙箱中隔离，Harnss 也不接触凭据。

**两种凭据管理模式**：

| 模式 | 实现方式 | 示例 |
|------|---------|------|
| **Bundle（与资源绑定）** | 初始化时注入凭据，Agent 不接触原始 token | Git token：克隆 repo 后注入 git remote；`push/pull` 从沙箱内工作 |
| **Vault + Proxy（保险库+代理）** | 凭据存储在安全 vault，通过代理调用 | MCP OAuth token：vault 存储 → proxy 获取并传递 → 外部服务调用 |

**关键原则**：Harness 从不接触凭据。所有凭据要么绑定在资源中，要么存储在安全 vault 中，通过专用代理访问。

### 4.5 Session vs Context Window

Session 是外部化的上下文对象，独立于 Claude 的 context window：

| 维度 | Session | Context Window |
|------|---------|---------------|
| 存储 | 持久化，外部化 | 临时，模型内部 |
| 容量 | 理论上无限 | 有限（Claude 约 200K tokens） |
| 操作 | 追加写入，不可篡改 | 可压缩、裁剪、重排 |
| 查询 | `getEvents()` 位置切片查询 | 全量上下文 |
| 恢复 | `getSession(id)` 完整恢复 | compaction 有损恢复；不可逆决策 |

**`getEvents()` 接口的灵活性**：
- 从上次读取位置继续读取
- 回退若干事件查看前因
- 在特定动作前重读上下文
- 获取的事件可在 Harness 中转换（组织 prompt 以达到高缓存命中率、做 context engineering）

**分离关注点（Separation of Concerns）**：
- Session 保证：持久化存储 + 可查询接口
- Harness 处理：如何转换事件、如何组织 prompt、如何实现缓存策略
- 两者通过接口分离，因为无法预测未来模型需要哪种特定的 context engineering

### 4.6 Many Brains, Many Hands

解耦架构支持多种扩展模式：

**Many Brains（多大脑）**：
- 启动多个无状态 Harness
- 每个 Harness 按需连接受控制
- 推理可在容器就绪前开始

**Many Hands（多手）**：
- 一个 Brain 可连接多个 Sandbox
- Claude 需要推理选择将工作发送到哪个执行环境——这比在单一 shell 中操作更困难
- Hand 通过 `execute(name, input) → string` 接口统一抽象
- Harness 不关心 Sandbox 是容器、手机还是游戏模拟器
- Brains 之间可以传递 Hands

**多 Brain 多 Hand 的效果**：
```
Brain A ──┬── execute() → Sandbox X (容器)
          └── execute() → Sandbox Y (MCP 服务器)
          
Brain B ──┬── execute() → Sandbox Z (手机)
          └── execute() → Sandbox X (复用容器)

# Brains 可以传递 hands：Brain A 把 Sandbox X 交给 Brain B
```

### 4.7 Meta-harness 设计哲学

> "Managed Agents is a meta-harness in the same spirit, unopinionated about the *specific* harness that Claude will need in the future. Rather, it is a system with general interfaces that allow many different harnesses."

Meta-harness 的设计原则：
- 只对接口的形状有意见（Session、Sandbox、Loop），不预设具体实现
- 不同 Harness（如 Claude Code、特定任务 Harness）可以在同一架构中共存
- 只假设 Claude 需要：操作状态（Session）和执行计算（Sandbox）
- 对"大脑"和"手"的数量和位置不做假设

---

## 5. Codex App Server 协议

OpenAI Codex 的 Harness 通过 **App Server** 协议对外暴露。这是一个 **双向 JSON-RPC over stdio (JSONL)** 的通信协议，最初是 TUI 中的实用协议，后来演变为标准集成接口。

### 5.1 协议架构

```
┌──────────────┐    JSON-RPC (JSONL)    ┌──────────────────┐
│              │ ◄─────────────────────► │                  │
│   Client     │    双向 stdio 通道      │   App Server     │
│  (IDE/Web)   │                         │  (Codex Harness) │
│              │    → 请求/响应           │                  │
│              │    → 服务器通知          │  ┌────────────┐  │
│              │    → 服务器请求(审批)     │  │  Codex 核心 │  │
│              │                         │  │ (agent loop)│  │
└──────────────┘                         │  └────────────┘  │
                                         └──────────────────┘
```

**App Server 进程组件**：
1. **stdio 读取器**：读取客户端的 JSON-RPC 请求行（JSONL）
2. **Codex 消息处理器**：将 JSON-RPC 请求转换为 Codex 核心操作
3. **线程管理器**：管理多个 Thread 的生命周期
4. **核心线程**：每个 Thread 一个 Codex 核心会话

**协议特征**：
- 使用 JSON-RPC "lite" 变体（保留请求/响应/通知结构，省略 `"jsonrpc": "2.0"` 标头）
- 采用 JSONL（每行一个 JSON）格式 over stdio
- 完全双向：服务器可以主动发起请求（如审批暂停轮次，等待客户端响应）
- 向后兼容设计：旧版客户端可与新版服务器安全通信

### 5.2 三个核心原语（Item / Turn / Thread）

| 原语 | 说明 | 生命周期 |
|------|------|---------|
| **Item** | 输入/输出的基本单位 | `item/started` → `item/*/delta`（可选，流式）→ `item/completed` |
| **Turn** | 用户输入触发的 Agent 工作单位 | 包含多个 Item，从用户输入到 Agent 输出 |
| **Thread** | 持久化会话容器 | 可创建、恢复、派生、归档 |

**Item 类型示例**：
- 用户消息（`user_message`）
- Agent 消息（`assistant_message`）——支持 delta 流式输出
- 工具执行（`tool_execution`）
- 审批请求（`approval_request`）
- 文件差异（`file_diff`）

**对话原语交互示例**：
```
Client                         App Server
  │                                │
  │── initialize ────────────────► │  握手建立
  │◄── initialize.result ──────── │
  │                                │
  │── create_thread ────────────► │  创建线程
  │── create_turn ──────────────► │  创建轮次
  │◄── thread/started ────────── │
  │◄── turn/started ──────────── │
  │◄── item/started (tool) ───── │  工具开始执行
  │◄── item/delta (output) ───── │  流式输出中间结果
  │◄── item/completed ────────── │  工具完成
  │                                │
  │◄── server request ────────── │  ← 服务器请求审批
  │── approve/deny ────────────► │  → 客户端响应
  │                                │
  │◄── item/started (msg) ────── │  Agent 消息
  │◄── item/delta (text) ──────── │  流式消息片段
  │◄── item/completed ────────── │  消息完成
  │◄── turn/completed ────────── │  轮次结束
```

### 5.3 Initialize 握手

客户端与 App Server 建立连接时，必须先通过 `initialize` 握手，确保协议版本、功能标志和默认值对齐：

```json
{
  "method": "initialize",
  "id": 0,
  "params": {
    "clientInfo": {
      "name": "codex_vscode",
      "title": "Codex VS Code Extension",
      "version": "0.1.0"
    }
  }
}
```

服务器返回确认：
```json
{
  "id": 0,
  "result": {
    "userAgent": "codex_vscode/0.94.0-alpha.7 (Mac OS 26.2.0; arm64) vscode/2.4.22 (codex_vscode; 0.1.0)"
  }
}
```

### 5.4 集成模式对比

Codex 支持多种集成方式，各有不同的适用场景：

| 模式 | 适用场景 | 优势 | 局限 |
|------|---------|------|------|
| **MCP Server** | 现有 MCP 工作流 | 简单接入，零改造 | 缺乏丰富会话语义（如差异更新、流式进度难以清晰映射） |
| **App Server** | 完整运行框架嵌入 | 完整功能 + 稳定协议 + 向后兼容 | 需构建 JSON-RPC 绑定 |
| **Codex Exec** | CI / 自动化 | 轻量、可脚本化、非交互式、结构输出 | 仅限一次性任务 |
| **Codex SDK**（TypeScript） | 编程控制 | 原生库接口 | 语言覆盖有限，仅 TypeScript |

**类型定义的生成**，以便在多种语言中构建客户端绑定：
```bash
# TypeScript 定义直接从 Rust 协议生成
codex app-server generate-ts

# 其他语言的 JSON Schema 生成
codex app-server generate-json-schema
```

### 5.5 多客户端支持

Codex App Server 支持多种客户端界面：

| 客户端模式 | 部署形式 | 关键特征 |
|-----------|---------|---------|
| **本地应用和 IDE**（VS Code、macOS 应用） | 捆绑二进制，stdio 子进程通信 | 固定已验证版本；解耦发布周期（旧客户端 + 新服务器） |
| **Codex Web** | 容器中运行，HTTP + SSE | 浏览器端轻量化；服务器保留所有状态；标签页关闭不影响任务继续 |
| **TUI/Codex CLI** | 重构为 App Server 客户端 | 可连接远程 Codex 服务器；笔记本休眠时智能体继续运行 |

---

## 6. 安全架构

Harness 的安全架构围绕一个核心设计原则：**谁接触什么**（Least Privilege）。

### 6.1 沙箱隔离

Sandbox 与 Harness 分离是安全架构的基础：

```
    ┌──────────┐          ┌──────────┐
    │ Harness  │          │ Sandbox  │
    │          │          │          │
    │ API Key  │  execute │ 代码执行 │
    │ 模型调用 ├─────────►│ 文件操作 │
    │ Session  │  调用     │ 依赖安装 │
    │ 凭据管理 │  ←───────│ 无凭据   │
    └──────────┘  result  └──────────┘
```

### 6.2 凭据管理模式对比

| 模式 | 实现 | 安全等级 | 适用场景 |
|------|------|---------|---------|
| **Bundle（与资源绑定）** | Git token → sandbox init 时注入 remote | 中 | Git 操作（push/pull） |
| **Vault + Proxy（保险库+代理）** | OAuth token 存储在 vault，通过专用代理调用 | 高 | MCP 工具、外部 API 调用 |
| **环境变量注入** | 将凭据设为容器环境变量 | 低（不推荐） | 遗留系统 |

**关键原则**：Harness 从不接触凭据。无论是 Bundle 还是 Vault 模式，Harness 都只是发起调用，凭据的传递和管理由底层的资源注入层或代理层负责。

### 6.3 Prompt Injection 防护

通过 Harness 与 Sandbox 解耦来防护：

| 攻击向量 | 防护机制 |
|---------|---------|
| Prompt injection 让模型读取环境变量 | Sandbox 中没有凭据环境变量 |
| Prompt injection 让模型外传数据 | Sandbox 无网络出口或受控网络 |
| 容器被攻破后获得凭据 | 凭据不在容器中 |
| 凭据被用于创建新会话 | 凭据不可通过 Sandbox 访问 |

### 6.4 审批机制（Human-in-the-Loop）

**Codex 的审批模式**：
```
服务器发起审批请求 → 暂停该轮次 → 客户端回复"允许/拒绝" → 恢复轮次
```

审批的事件模型：
```json
{
  "method": "item/started",
  "params": {
    "type": "approval_request",
    "payload": {
      "action": "write_file",
      "path": "/workspace/src/main.py",
      "content_preview": "..."
    }
  }
}
```

**OpenAI Agents SDK 的 Guardrails 集成**：
- 采用**乐观执行**模式——主 Agent 继续生成输出，Guardrails 并发运行
- 风险等级自动评估（低/中/高），高风险工具触发人工审批

**Anthropic 的安全控制**：
- MCP 代理的权限策略
- 沙箱层面设置工具调用权限
- Harness 可以定义策略规则决定哪些操作需人工确认

---

## 7. 与知识库的联系

- [[概念/Agent架构设计模式|Agent 架构设计模式]] — Agent Loop 是 Harness 的核心子组件；Harness 为 ReAct、Orchestrator-Workers 等模式提供运行环境；Agent Loop 的运行框架决定架构模式的落地质量
- [[概念/Agent长任务方法论|Agent 长任务方法论]] — 长周期模式依赖 Harness 的 Session 管理实现跨会话续接；信息分层模型中的持久化层与 Harness 的 Session 组件对应；双阶段 Agent 模式是长任务方法论的具体工程实现
- [[概念/Agent-Memory体系|Agent-Memory 体系]] — Session 持久化是 Agent 短期记忆的基础存储机制；Context Window 管理与 AI 记忆系统的上下文窗口管理衔接；Harness 层决定记忆如何被注入推理循环
- [[概念/Agent可观测性|Agent 可观测性]] — Harness 是 trace、日志、监控的中心收集点；OpenAI Tracing、Managed Agents 的事件流都由 Harness 层暴露；Session 的 append-only log 天然支持审计和回放
- [[概念/RAG|RAG（检索增强生成）]] — Knowledge Bases 作为 Sandbox 的外部数据源；Harness 层决定如何将检索结果注入 Context Window（时机、格式、缓存策略）
- [[概念/信息分层模型|信息分层模型]] — Session 对应信息分层模型中的持久化层；Compact 是 Harness Loop 的 context management 职责之一；信息流治理需要 Harness 层提供标准化的读写接口
- [[概念/语义层|语义层]] — Sandbox 中的数据访问需要语义层提供结构化数据接口；Harness 的工具编排层与语义层配合实现结构化数据接入
