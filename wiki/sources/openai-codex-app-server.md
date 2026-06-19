---
title: "解锁 Codex 运行框架：我们如何构建 App Server"
tags: [source, openai, codex, agent-architecture, protocol]
author: "Celia Chen (OpenAI)"
url: "https://openai.com/zh-Hans-CN/index/unlocking-the-codex-harness/"
created: 2026-06-10
updated: 2026-06-10
type: source
---

# 解锁 Codex 运行框架：我们如何构建 App Server

> **作者**: Celia Chen (OpenAI)
> **来源**: [OpenAI Engineering Blog](https://openai.com/zh-Hans-CN/index/unlocking-the-codex-harness/)

## 核心主张 Core Thesis

Codex App Server 是将 Codex 运行框架提供给外部客户端的关键接口。通过双向 JSON-RPC over stdio (JSONL) 协议，App Server 支持多种集成模式（IDE、Web、桌面应用），使开发者能够在自己的产品中嵌入完整的 Codex 智能体体验。

## 关键要点 Key Takeaways

### App Server 协议
- **传输协议** — 双向 JSON-RPC over stdio (JSONL)，完全双向通信
- **核心架构** — stdio 读取器 → Codex 消息处理器 → 线程管理器 → 核心线程

### 三个核心对话原语
1. **Item（项目）** — 输入/输出的基本单位，有明确生命周期：
   - `item/started` — 项目开始
   - `item/*/delta` — 流式增量内容（可选）
   - `item/completed` — 项目完成（含最终负载）
2. **Turn（轮次）** — 用户输入触发的智能体工作单元，包含多个 Item
3. **Thread（线程）** — 持久化会话容器，可以创建、恢复、派生、归档

### 审批流程
- 服务器发起请求 → 暂停轮次（Turn）→ 客户端响应「允许/拒绝」→ 恢复轮次
- 审批请求也作为 Item 发送给客户端

### 四种集成模式
| 模式 | 场景 | 传输方式 |
|------|------|---------|
| **App Server** | 完整运行框架（推荐首选） | JSON-RPC over stdio |
| **MCP Server** | 简单工具调用 | stdio MCP |
| **Codex Exec** | CI/一次性任务 | CLI 非交互模式 |
| **Codex SDK** | 编程控制 | TypeScript 库 |

### 客户端部署模式
- **本地应用/IDE** — 捆绑二进制文件，以 stdio 子进程启动
- **Codex Web** — 容器环境 + HTTP/SSE，支持断线重连
- **TUI/CLI** — 计划从原生 Rust 重构为 App Server 子进程

### 支持语言
Go、Python、TypeScript、Swift、Kotlin（通过 JSON Schema 生成绑定）

## 引用的实体与 Concepts & Concepts

- [[概念/Agent运行框架（Harness）|Agent 运行框架（Harness）]] — App Server 是 Codex Harness 的客户端接口
- [[wiki/entities/Codex|Codex]] — App Server 是 Codex 产品线的核心组件
- [[概念/Agent架构设计模式|Agent 架构设计模式]] — App Server 的多模式集成体现了 Agent 架构设计

## 矛盾与疑问 Contradictions & Questions

- App Server 与 MCP Server 的边界：简单工具调用用 MCP，完整运行框架用 App Server。这是否意味着未来会出现一个统一协议？
- TUI 重构为 App Server 子进程后，是否会带来额外的延迟开销？

## 值得进一步探索 Further Exploration

- App Server 与 Anthropic Managed Agents 的架构对比
- JSON Schema 绑定生成在不同语言中的实际使用体验
- 审批流程在多人协作场景中的扩展方案
