---
title: "Scaling Managed Agents: Decoupling the brain from the hands"
tags: [source, anthropic, agent-architecture, infrastructure]
author: "Lance Martin, Gabe Cemaj, Michael Cohen (Anthropic)"
url: "https://www.anthropic.com/engineering/managed-agents"
created: 2026-06-10
updated: 2026-06-10
type: source
---

# Scaling Managed Agents: Decoupling the brain from the hands

> **作者**: Lance Martin, Gabe Cemaj, Michael Cohen (Anthropic)
> **来源**: [Anthropic Engineering Blog](https://www.anthropic.com/engineering/managed-agents)

## 核心主张 Core Thesis

通过将 Agent 的"大脑"（Claude + Harness）与"双手"（Sandbox + Tools）解耦，并引入 Meta-Harness 设计模式，可以实现 Agent 系统的安全、可扩展和可持久化运行。核心类比：不要让 Agent 成为你无法失去的"宠物"（Pet），而应使其成为可替换的"牲口"（Cattle）。

## 关键要点 Key Takeaways

### Pets vs Cattle 类比
- **单容器模式（Pet）** — Session/Harness/Sandbox 耦合在一起；容器失败则会话丢失；难以调试；难以连接外部 VPC
- **解耦模式（Cattle）** — 三个虚拟化组件独立运行，均可替换和水平扩展

### 三个虚拟化组件
1. **Session** — append-only 事件日志，持久化存储所有交互记录
2. **Harness** — 智能体循环（Agent Loop），调用模型并路由工具调用到相应基础设施
3. **Sandbox** — 执行环境，运行代码和编辑文件

### 大脑/手解耦（Brain/Hands Decoupling）
- Harness 不再驻留在容器中，通过 `execute(name, input) → string` 调用容器
- 容器成为 Cattle：失败后可用标准配方 `provision({resources})` 重新初始化
- Harness 也变成 Cattle：通过 `wake(sessionId)` → `getSession(id)` 恢复事件日志 → 从最后事件继续运行
- Security Boundary：凭据从 Sandbox 中隔离（Git Token 注入 + MCP OAuth Proxy）
- 性能提升：p50 TTFT 降低约 60%，p95 降低超过 90%

### Session 不是 Claude 的 Context Window
- Session 作为外部持久化上下文对象存储所有事件
- 接口 `getEvents()` 允许大脑按位置切片查询事件流
- 事件可在 Harness 中转换后再传入 Claude 的 Context Window（如缓存优化、上下文工程）

### Many Brains, Many Hands
- **Many Brains** — 容器按需启动（只在调用 `execute()` 时），推理无需等待容器就绪
- **Many Hands** — 每个手是 `execute(name, input) → string` 接口，支持任何自定义工具、MCP Server、内部工具
- 手不绑定任何大脑，大脑可以互相传递手

### Meta-Harness
- 对具体 Harness 不做假设，只对 Claude 周围的接口做规范
- 认为未来 Claude 需要：操作状态的能力（Session）+ 执行计算的能力（Sandbox）+ 多大脑多手扩展的能力

## 引用的实体与概念 Entities & Concepts

- [[概念/Agent运行框架（Harness）|Agent 运行框架（Harness）]] — 本文核心主题，Meta-Harness 设计
- [[wiki/entities/Anthropic|Anthropic]] — Managed Agents 是 Anthropic 平台的核心产品
- [[概念/Compact|Compact（上下文压缩）]] — 与 Session 持久化互补的上下文管理策略
- [[概念/Agent架构设计模式|Agent 架构设计模式]] — Harness 设计模式属于 Architecture 范畴

## 矛盾与疑问 Contradictions & Questions

- OpenAI Agents SDK 也实现了运行框架与算力解耦的快照/重构机制，两者实现路径有何异同？
- Meta-Harness 在复杂生产环境中的实际运维经验（如大规模下的 Session 存储爆炸问题）？

## 值得进一步探索 Further Exploration

- Managed Agents 与 Claude Code 的具体集成方式
- Meta-Harness 设计对第三方 Agent 框架的借鉴意义
- `getEvents()` 接口在大规模会话中的性能表现
