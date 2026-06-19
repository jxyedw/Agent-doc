---
title: "OpenAI"
tags: [entity, organization, ai-research]
created: 2026-06-11
updated: 2026-06-11
aliases: [OpenAI Inc., OpenAI公司]
type: entity
sources:
  - openai-internal-data-agent.md
  - openai-prompt-injection-defense.md
---

# OpenAI

> OpenAI 是一家 AI 研究公司，致力于构建安全、有益的通用人工智能。旗下核心产品包括 GPT 系列模型、Codex 编码智能体、Agents SDK 等。本知识库聚焦其 Agent 基础设施与工程实践。

## 相关产品与项目

- **GPT-5 系列** — 旗舰模型，最新为 GPT-5.2，支撑内部数据智能体
- **Codex** — 编码智能体产品系列（[[Codex]] 有独立页面）
- **Agents SDK** — 原生沙箱执行与模型原生运行框架
- **Responses API** — 统一 agent loop 的 API 接口
- **Evals API** — 模型与 Agent 评估框架
- **Embeddings API** — 向量嵌入生成 API

## 关键贡献

### 内部数据智能体 (Internal Data Agent)

OpenAI 构建了内部定制 AI 数据智能体，用于自身大规模数据分析：

- **规模**: 服务 3,500+ 内部用户，覆盖 70,000+ 数据集、600+ PB 数据
- **技术栈**: GPT-5.2 + Codex + Evals API + Embeddings API
- **接入方式**: Slack 智能体、Web 界面、IDE 集成、Codex CLI via MCP、内部 ChatGPT via MCP
- **核心能力**: 端到端分析（理解问题→探索数据→运行查询→汇总结果）+ 闭环自学习

**六层上下文体系**（重要方法论贡献）:
1. 表格使用情况 — 元数据、表格沿袭、历史查询
2. 人工注释 — 领域专家撰写的表/列描述
3. Codex 增强 — 通过代码库爬取理解表格真实含义
4. 机构知识 — Slack/Google Docs/Notion 的企业背景信息
5. 记忆 — 保存更正信息和细微差别
6. 运行时上下文 — 实时查询验证

**三大经验教训**:
1. Less is More — 精简工具集减少混淆
2. Guide the Goal, Not the Path — 高阶指引优于细致指令
3. Meaning Lives in Code — 数据的真正含义在产生它的代码中

### 提示注入防御

OpenAI 在提示注入防御方面的开创性工作：

- **三方博弈模型**：将 AI Agent 视为客服代表，处于雇主/Agent/外部对手的博弈中
- **Source-Sink 分析**：识别"源"（不可信外部内容）和"汇"（危险操作），阻断静默危险操作
- **Safe URL 缓解策略**：检测 Agent 向第三方传输信息的意图，请求用户确认或直接阻断
- **核心洞察**：提示注入正从指令覆盖演变为社会工程学攻击，防御需从输入过滤转向系统设计

### 其他贡献

- [[wiki/sources/openai-agents-sdk-evolution|Agents SDK 的全新演进]] — 原生沙箱执行
- [[wiki/sources/openai-practical-guide-building-agents|A Practical Guide to Building AI Agents]] — Agent 三要素 + Guardrails
- [[wiki/sources/openai-codex-agent-loop|深入解析 Codex 智能体循环]] — Agent Loop 技术剖析

## 相关来源

- [[wiki/sources/openai-internal-data-agent|Inside OpenAI's In-House Data Agent — 内部数据智能体]]
- [[wiki/sources/openai-prompt-injection-defense|优化 AI 智能体设计：提升对提示注入的免疫力]] — 三方博弈模型与 Source-Sink 防御

## 相关概念

- [[概念/Agent安全蓝图（Agent Safety Blueprint）|Agent 安全蓝图]] — OpenAI 的提示注入防御方法
- [[概念/Agent-Memory体系|Agent-Memory 体系]] — 五层记忆系统与 OpenAI 的记忆实践
- [[概念/上下文工程|上下文工程]] — 六层上下文体系是上下文工程的最佳实践案例
- [[概念/RAG|RAG]] — 数据智能体的上下文检索使用 RAG
- [[概念/Agent可观测性|Agent 可观测性]] — Evals API 作为评估体系
- [[概念/Agent长任务方法论|Agent 长任务方法论]] — 自学习循环与长任务治理
