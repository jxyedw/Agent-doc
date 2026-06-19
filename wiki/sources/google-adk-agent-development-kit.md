---
title: "Agent Development Kit (ADK)"
tags: [source, google, adk, framework, multi-agent]
author: "Google"
url: "https://adk.dev/get-started/about/"
created: 2026-06-06
updated: 2026-06-07
type: source
---

# Agent Development Kit (ADK)

> **核心主题**：Google ADK 框架概览——核心原语（Agent/Tool/Callbacks/Memory/Runner），多 Agent 系统设计，以及内置评估和流式支持。
> **目标读者**：Agent 框架选型者、多 Agent 系统开发者。

## 核心原语

| 原语 | 作用 |
|------|------|
| **Agent** | 基本工作单元（LlmAgent 用于推理，Workflow Agent 用于确定性控制） |
| **Tool** | 赋予 Agent 行动能力（FunctionTool, AgentTool, 内置工具） |
| **Callbacks** | 在 Agent 执行各阶段插入自定义逻辑 |
| **Session & State** | 单次会话上下文（Session）+ Agent 工作记忆（State） |
| **Memory** | 跨会话长期记忆 |
| **Artifact** | 文件/二进制数据管理 |
| **Runner** | 执行流引擎，协调 Agent 交互 |

## 三种 Workflow Agent

| Agent 类型 | 语义 | 等价概念 |
|-----------|------|---------|
| **SequentialAgent** | 顺序执行 | Pipeline |
| **ParallelAgent** | 并发执行 | Fan-out |
| **LoopAgent** | 循环直到条件满足 | While-loop |

## 关键能力

- **多 Agent 层级编排** — Agent 可包含子 Agent，支持 LLM 驱动的移交和工具调用
- **丰富工具生态** — 函数工具、AgentTool、代码执行、搜索、数据库
- **内置评估** — 多轮评估数据集，CLI/UI 运行
- **原生流式支持** — 双向文本/音频流
- **可扩展性** — BaseLlm 接口支持多模型
- **Artifact 管理** — 版本化的文件管理

## 关联的概念

- [[概念/Agent架构设计模式|Agent 架构设计模式]] — ADK 中的 Workflow Agent 是架构模式的框架化实现
- [[概念/Agent-Memory体系|Agent-Memory 体系]] — ADK 的 Session/Memory 管理系统
- [[概念/Agent可观测性|Agent 可观测性]] — ADK 的 Trace 和 Debugging UI
- [[概念/Agent长任务方法论|Agent 长任务方法论]] — LoopAgent = Compact+Task Ledger 循环的框架化
- [[概念/AI产品化三元框架|AI 产品化三元框架]] — ADK 的 Guardrails 和 Callbacks 支撑"责任"维度
