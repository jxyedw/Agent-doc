---
title: "Codex"
tags: [entity, software, openai]
created: 2026-06-10
updated: 2026-06-10
aliases: [OpenAI Codex, Codex CLI, Codex Cloud]
type: entity
sources:
  - openai-codex-agent-loop.md
  - openai-codex-app-server.md
  - openai-internal-data-agent.md
---

# Codex

> OpenAI 的编码智能体产品系列，开源在 [github.com/openai/codex](https://github.com/openai/codex)。包括 Codex CLI、Codex Cloud、Codex VS Code Extension、Codex macOS App 等多个产品形态。

## 产品线

- **Codex CLI** — 跨平台本地软件智能体，通过 Responses API 协调模型、工具和提示，在本地计算机上安全运行
- **Codex Cloud** — 云端 Codex 智能体，在容器环境中运行
- **Codex VS Code Extension** — IDE 集成，使用 App Server 协议通信
- **Codex macOS App** — 原生桌面应用，2026 年发布

## 核心技术

- **Agent Loop** — 输入 → 推理 → 工具调用 → 循环 → 响应的核心流程，基于 Responses API 构建
- **App Server** — 双向 JSON-RPC over stdio (JSONL) 协议，支持流式进程、工具使用、审批和差异
- **提示缓存** — 精确前缀匹配策略，将缓存命中的采样开销从 O(n²) 降为 O(n)
- **Compaction** — 手动 /compact 命令与自动 /responses/compact 端点
- **Dialog 原语** — Item（有 started/delta/completed 生命周期）、Turn（工作单元）、Thread（持久化会话）
- **ZDR（零数据保留）** — 支持无状态请求，不依赖 previous_response_id

## 集成模式

- **MCP Server** — 简单工具调用场景
- **App Server** — 完整运行框架（推荐首选）
- **Codex Exec** — CI/一次性任务
- **Codex SDK** — 编程控制（TypeScript）

## 支持语言

Go、Python、TypeScript、Swift、Kotlin

## OpenAI 内部数据智能体

OpenAI 使用 Codex 构建了内部 AI 数据智能体，用于分析 600+ PB 的企业数据：

- **Codex 增强上下文** — Codex 爬取代码库以理解表格的代码级定义，包括值唯一性、更新频率、粒度级别等，远超单纯 SQL/元数据能提供的信息
- **核心启示（Lesson #3: Meaning Lives in Code）** — 数据的真正含义存在于产生它的代码中，而非模式或查询历史
- **多接入方式** — 数据智能体可通过 Codex CLI via MCP 调用

## 核心作者

- [[Michael Bolin]] — 技术团队成员，深入解析 Codex 智能体循环作者
- [[Celia Chen]] — 技术团队成员，App Server 作者

## 相关来源

- [[wiki/sources/openai-codex-agent-loop|深入解析 Codex 智能体循环]] — Agent Loop 深度技术剖析
- [[wiki/sources/openai-codex-app-server|解锁 Codex 运行框架：App Server]] — App Server 架构与协议
- [[wiki/sources/openai-agents-sdk-evolution|Agents SDK 的全新演进]] — SDK 与 Codex 共用运行框架

## 相关概念

- [[概念/Agent运行框架（Harness）|Agent 运行框架（Harness）]] — Codex 运行框架是 Harness 的关键实现
- [[概念/Agent架构设计模式|Agent 架构设计模式]] — Agent 设计模式全景
