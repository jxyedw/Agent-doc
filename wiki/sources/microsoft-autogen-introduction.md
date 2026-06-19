---
title: "Introduction — AutoGen"
tags: [source, microsoft, autogen, framework, multi-agent]
author: "Microsoft"
url: "https://microsoft.github.io/autogen/stable/user-guide/agentchat-user-guide/tutorial/index.html"
created: 2026-06-06
updated: 2026-06-07
type: source
---

# Introduction — AutoGen

> **核心主题**：Microsoft AutoGen（AgentChat）框架的教程概览，覆盖 Models、Messages、Agents、Teams、Human-in-the-Loop 等核心概念。
> **目标读者**：多 Agent 框架选型者、AutoGen 用户。

## 核心概念

| 概念 | 说明 |
|------|------|
| **Models** | LLM 模型客户端配置 |
| **Messages** | 消息类型（用户/助手/工具） |
| **Agents** | AssistantAgent 等基础 Agent |
| **Teams** | Agent 团队编排（如 RoundRobinGroupChat） |
| **Human-in-the-Loop** | 人工反馈机制 |
| **Custom Agents** | 自定义 Agent 创建 |
| **Managing State** | 持久化会话状态 |

## 特点

- 以 **AgentChat** 作为高级 API，简化多 Agent 交互
- **RoundRobinGroupChat** 是核心 Team 模式
- 强调 Human-in-the-Loop 作为一等公民
- 支持状态持久化（save/load）

## 关联的概念

- [[概念/Agent架构设计模式|Agent 架构设计模式]] — AutoGen 的 Teams 是去中心化模式的框架实现
- [[概念/Agent长任务方法论|Agent 长任务方法论]] — RoundRobinGroupChat 对应团队协作模式
- [[概念/AI产品化三元框架|AI 产品化三元框架]] — Human-in-the-Loop 是"责任"维度的实现
