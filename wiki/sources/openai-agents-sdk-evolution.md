---
title: "Agents SDK 的全新演进"
tags: [source, openai, agent-architecture]
author: "OpenAI"
url: "https://openai.com/zh-Hans-CN/index/the-next-evolution-of-the-agents-sdk/"
created: 2026-06-10
updated: 2026-06-10
type: source
---

# Agents SDK 的全新演进

> **作者**: OpenAI
> **来源**: [OpenAI Blog](https://openai.com/zh-Hans-CN/index/the-next-evolution-of-the-agents-sdk/)

## 核心主张 Core Thesis

新版 Agents SDK 引入了原生沙箱执行环境和模型原生运行框架（model-native harness），旨在为开发者提供一套标准化、易上手的底层架构，帮助构建安全、可扩展的长周期智能体。

## 关键要点 Key Takeaways

### 架构创新
- **原生沙箱执行环境** — SandboxAgent + Manifest 抽象层，支持挂载本地文件、定义输出目录
- **模型原生运行框架** — 专为 OpenAI 模型量身定制，与模型的"自然运行模式"对齐，提升复杂任务的可靠性和性能
- **运行框架与算力解耦** — 通过快照（Snapshotting）与重构（Rehydration）实现持久化执行，沙箱容器宕机不影响任务状态

### 标准原语集成
- **MCP** — 工具使用标准化协议
- **Skills（技能）** — 渐进式功能披露
- **AGENTS.md** — 自定义指令
- **Shell** — 代码执行
- **Apply Patch** — 文件编辑

### 沙箱提供商生态
- Blaxel、Cloudflare、Daytona、E2B、Modal、Runloop、Vercel 等第三方平台
- 内置 Manifest 抽象层确保环境在不同服务商之间具备可移植性

### 存储提供商
- AWS S3、Google Cloud Storage、Azure Blob Storage、Cloudflare R2

### 定价与规划
- 标准 API 计费（Token 使用量 + 工具调用次数）
- 已上线 Python 版本，TypeScript 支持已列入发布计划
- 未来：更多沙箱提供商、更多集成方案

## 引用的实体与概念 Entities & Concepts

- [[概念/Agent运行框架（Harness）|Agent 运行框架（Harness）]] — 本文核心主题，SDK 运行框架设计
- [[wiki/entities/Codex|Codex]] — 类 Codex 文件系统工具已被集成到 SDK 运行框架
- [[概念/Agent架构设计模式|Agent 架构设计模式]] — SDK 支持多种 Agent 模式

## 矛盾与疑问 Contradictions & Questions

- SDK 运行框架与 Anthropic Managed Agents 的大脑/手解耦方案在架构上有何本质差异？
- 标准 API 计费是否包含沙箱资源消耗？沙箱提供商是否额外收费？

## 值得进一步探索 Further Exploration

- TypeScript 版本发布后的 API 兼容性
- 沙箱提供商之间的性能对比
- 与 Codex 运行框架的深度集成关系
