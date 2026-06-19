---
title: "Anthropic"
tags: [entity, organization, ai-safety]
created: 2026-06-10
updated: 2026-06-13
aliases: [Anthropic Inc.]
type: entity
sources:
  - anthropic-effective-harnesses.md
  - anthropic-managed-agents.md
  - anthropic-building-effective-agents.md
  - anthropic-context-engineering.md
  - anthropic-agent-skills.md
  - anthropic-code-execution-mcp.md
  - anthropic-advanced-tool-use.md
  - anthropic-writing-effective-tools.md
---

# Anthropic

> Anthropic 是一家 AI 安全与研究公司，致力于构建可靠、可解释、可控的 AI 系统。旗下核心产品包括 Claude 系列模型、Claude Agent SDK、Claude Managed Agents 及 Claude Code。

## 相关产品与项目

- **Claude** — 对话式 AI 助手系列（Opus/Sonnet/Haiku）
- **Claude Agent SDK** — 通用 Agent Harness，支持代码编写、工具使用、上下文管理
- **Claude Managed Agents** — 托管式长周期 Agent 服务，采用大脑/手解耦架构
- **Claude Code** — 编码 Agent 产品
- **Claude Developer Platform** — 高级工具使用平台（Tool Search Tool / PTC / Tool Use Examples）
- **MCP（Model Context Protocol）** — 2024年11月发布的开放标准，连接Agent与外部系统
- **Effective Harnesses** — 双代理（Initializer + Coding Agent）长周期任务方案

## 关键贡献

- **Building Effective AI Agents** — 提出 5 种 Workflow 模式和 Agent 设计三原则
- **Effective Harnesses for Long-Running Agents** — 解决跨上下文窗口的增量推进问题
- **Scaling Managed Agents** — Pets vs Cattle 类比，Session/Harness/Sandbox 三组件虚拟化，大脑/手解耦
- **Effective Context Engineering** — 提出上下文工程作为提示工程的演进，系统阐述注意力预算、上下文腐烂、Compaction、结构化笔记、子 Agent 架构
- **Agent Skills** — 发布 Agent Skills 开放标准（SKILL.md），渐进式披露设计原则，跨平台可移植性
- **Code Execution with MCP** — 提出 MCP 代码执行模式：将 MCP 服务器呈现为代码 API，实现 98.7% 的 token 缩减，支持渐进式披露、隐私保护和状态持久化
- **Advanced Tool Use** — 发布三大高级工具使用功能：Tool Search Tool（85% 上下文节省 + 精度提升达 25%）、Programmatic Tool Calling（37% token 节省 + 精度提升）、Tool Use Examples（72%→90% 精度）
- **Writing Effective Tools** — 系统化工具设计方法论：三轮迭代（原型→评估→Agent优化）+ 七大设计原则
- **Demystifying Evals for AI Agents** — 系统化 Agent 评估方法论：三种评分器类型、能力 vs 回归 Eval、四种 Agent 类型专项评估、非确定性指标（pass@k / pass^k）、8 步路线图
- **Multi-Agent Research System** — 构建 Claude Research 多 Agent 系统的实战经验：Orchestrator-Worker 架构、8 条提示工程原则、Agent 评估方法论、生产可靠性挑战（状态化、Rainbow 部署、同步瓶颈）
- **Claude Code Sandboxing** — 基于 OS 级原语的沙箱隔离：文件系统+网络双重隔离、凭据永不进入沙箱、84% 权限提示缩减、开源沙箱运行时

## 相关来源

- [[wiki/sources/anthropic-building-effective-agents|Building Effective AI Agents]] — Workflow 模式与 Agent 设计原则
- [[wiki/sources/anthropic-effective-harnesses|Effective harnesses for long-running agents]] — 长周期 Agent 双代理方案
- [[wiki/sources/anthropic-managed-agents|Scaling Managed Agents]] — Meta-Harness 与大脑/手解耦
- [[wiki/sources/anthropic-context-engineering|Effective Context Engineering for AI Agents]] — 上下文工程方法论
- [[wiki/sources/anthropic-agent-skills|Equipping Agents for the Real World with Agent Skills]] — Agent Skills 开放标准
- [[wiki/sources/anthropic-code-execution-mcp|Code Execution with MCP]] — MCP 代码执行模式：98.7% token 缩减
- [[wiki/sources/anthropic-advanced-tool-use|Introducing Advanced Tool Use]] — Tool Search / PTC / Examples 三大功能
- [[wiki/sources/anthropic-writing-effective-tools|Writing Effective Tools for AI Agents]] — 工具设计方法论与七大原则
- [[wiki/sources/anthropic-multi-agent-research-system|How We Built Our Multi-Agent Research System]] — 多 Agent 研究系统的架构与工程实践
- [[wiki/sources/anthropic-claude-code-sandboxing|Making Claude Code More Secure with Sandboxing]] — Claude Code 沙箱安全：84% 权限提示缩减
- [[wiki/sources/anthropic-demystifying-evals|Demystifying Evals for AI Agents]] — Agent 评估方法论：三种评分器、四类 Agent 评估、8 步路线图

## 相关概念

- [[概念/Agent运行框架（Harness）|Agent 运行框架（Harness）]] — Anthropic 是 Harness 设计的重要推动者
- [[概念/Agent架构设计模式|Agent 架构设计模式]] — Anthropic 提出的设计模式是行业标准
- [[概念/上下文工程|上下文工程]] — Anthropic 的核心方法论贡献
- [[概念/Agent-Skills|Agent Skills（技能）]] — Anthropic 提出的开放标准
- [[概念/MCP 代码执行模式（Code Execution with MCP）|MCP 代码执行模式]] — Anthropic 提出的高级工具使用范式
- [[概念/工具设计法则（Tool Design Principles）|工具设计法则]] — Anthropic 系统化的工具设计方法论
- [[概念/多Agent编排模式（Multi-Agent Orchestration Patterns）|多Agent编排模式]] — Anthropic 多 Agent 研究系统的架构参考
- [[概念/Agent安全蓝图（Agent Safety Blueprint）|Agent 安全蓝图]] — Claude Code 沙箱架构的安全实践
