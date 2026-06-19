---
title: "Code execution with MCP: building more efficient AI agents"
tags: [source, anthropic, mcp, code-execution]
created: 2026-06-13
updated: 2026-06-13
aliases: [Anthropic Code Execution MCP, MCP Code Execution]
type: source
---

# Code execution with MCP: building more efficient AI agents

- **作者**: Adam Jones, Conor Kelly
- **来源**: Anthropic 官方博客
- **类型**: 工程技术文章
- **关联实体**: [[Anthropic]]
- **关联概念**: [[概念/上下文工程]], [[概念/Agent-Skills]], [[MCP 代码执行模式]], [[概念/Agent运行框架（Harness）]]

---

## 核心问题

MCP 的 adoption 虽然迅猛（已有数千个 server，覆盖所有主流语言的 SDK），但 **直接使用 MCP tool-calling 模式**存在两个严重的性能瓶颈：

1. **Tool 定义撑爆上下文窗口** — 所有工具的完整 schema 必须在请求开始时一次性加载到上下文中。一个 5-server 的简单配置，可能消耗 **55K-100K+ tokens** 后才开始真正处理用户请求。
2. **中间 tool 结果消耗额外 tokens** — 每次 MCP 工具调用的返回结果都需要通过模型做下一步决策，导致大量 token 浪费在中间数据上。

> 核心洞察：**"Many of the problems here — context management, tool composition, state persistence — have known solutions from software engineering."**

---

## 解决方案：Code Execution with MCP

将 MCP 服务器**呈现为代码 API**，而非直接的工具调用。Agent 编写代码来与 MCP 服务器交互，而不是让模型逐个调用 MCP tools。

### 实现方式

将 MCP 工具映射为文件系统：

```
servers/
├── google-drive/
│   ├── getDocument.ts
│   └── index.ts
└── salesforce/
    ├── updateRecord.ts
    └── index.ts
```

Agent 通过**浏览文件系统**按需读取工具定义，而不是一次性加载所有 schema。

---

## 性能数据

| 指标 | 直接 Tool Calling | Code Execution | 改善幅度 |
|------|-------------------|----------------|---------|
| 首轮 token 消耗 | 150,000 tokens | 2,000 tokens | **98.7% 减少** |

这是一个数量级级别的优化，几乎消除了 tool definition 对上下文窗口的占用。

---

## 四大核心优势

### 1. Progressive Disclosure（渐进式暴露）

模型不再需要一次性看到所有工具定义，而是按需获取：

- 通过 `search_tools` 工具提供三级粒度控制：
  - **Level 1** — 仅工具名称
  - **Level 2** — 名称 + 描述
  - **Level 3** — 完整 schema 定义
- Agent 可以先浏览服务器目录，发现某个操作后，再读取对应文件的完整实现

### 2. Context-Efficient Tool Results（上下文高效的结果处理）

- 在执行环境中**先过滤、转换数据**，再将精简后的结果返回给模型
- **示例**：10,000 行的电子表格 → 在代码执行环境里完成筛选、聚合 → 模型只看到 5 行结果
- **控制流下沉**：循环、条件分支、错误处理全部在代码中完成，无需占用模型 token
- **实战案例**：检查 deployment 状态的 `while` 循环 — Agent 写一个轮询脚本，在环境里跑完整个状态检查流程，只在最终状态变更时才通知模型

### 3. Privacy-Preserving Operations（隐私保护）

- 中间结果**默认留在执行环境中**，不流入模型上下文
- MCP client 可以在数据进入模型前做 tokenization：
  - `user@email.com` → `EMAIL_1`
  - `+1-555-1234` → `PHONE_1`
- 只有当需要将数据通过**另一个 MCP 工具**发送出去时，才做 de-tokenize
- 数据在 workflow 中流转，**但从未进入模型的上下文窗口** — 这是对隐私敏感场景（医疗、金融）的关键能力

### 4. State Persistence and Skills（状态持久化与技能复用）

- Agent 将中间结果写入文件，实现**断点续跑**（resume capability）
- 可以将执行过的代码持久化为**可复用的函数**：
  - 示例：`saveSheetAsCsv` — 一次性实现的工具级函数，后续会话可直接复用
- 结合 SKILL.md 可以创建**结构化技能库**
- 关联 [[概念/Agent-Skills]]

---

## 决策框架：何时选择哪种模式

| 场景 | 推荐模式 | 理由 |
|------|---------|------|
| 工具数量少（≤3）、调用链简单 | 直接 Tool Calling | 实现简单，无需额外基础设施 |
| 工具数量多（5+）、需要组合使用 | Code Execution | 节省 98.7% 的初始 token |
| 涉及敏感数据（PII、医疗、金融） | Code Execution | 中间结果不进入模型上下文 |
| 需要复杂控制流（循环、重试、条件判断） | Code Execution | 控制流在代码中完成，不消耗 token |
| 快速原型、内部工具 | 直接 Tool Calling | 开发速度优先 |
| 生产部署、需要隐私合规 | Code Execution | 隐私保护和 token 效率双赢 |

---

## 注意事项与 Caveat

**Code Execution 并非银弹**，它引入了直接 Tool Calling 所没有的额外开销：

- **安全沙箱（Secure Sandboxing）** — 代码执行需要隔离环境，防止恶意代码破坏宿主系统
- **资源限制（Resource Limits）** — 需要控制 CPU、内存、执行时间等配额
- **监控（Monitoring）** — 需要日志、审计、异常检测机制
- **运维复杂度** — 相比直接调用的"零基础设施"模式，Code Execution 需要维护执行环境

---

## 关联页面

- [[Anthropic]] — 文章出处
- [[概念/上下文工程]] — 核心问题（上下文窗口优化）
- [[概念/Agent-Skills]] — 技能复用与持久化
- [[MCP 代码执行模式]] — 本文描述的核心新模式
- [[概念/Agent运行框架（Harness）]] — 代码执行环境的运行框架
