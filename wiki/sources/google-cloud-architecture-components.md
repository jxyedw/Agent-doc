---
title: "Choose Your Agentic AI Architecture Components"
tags: [source, google-cloud, architecture, components, infrastructure]
author: "Google Cloud Architecture Center (Samantha He et al.)"
url: "https://docs.cloud.google.com/architecture/choose-agentic-ai-architecture-components"
created: 2026-06-08
updated: 2026-06-10
type: source
---

# Choose Your Agentic AI Architecture Components

> **核心主题**：Google Cloud Architecture Center 的 Agent 架构组件选型指南——覆盖前端框架、Agent 开发框架、工具、记忆系统、AI 模型、模型运行时和 Agent 运行时 7 大组件。
> **目标读者**：Agent 架构师、基础设施决策者。

## 架构组件全景

```
前端框架 → Agent 开发框架 → Agent 工具 → Agent 记忆 → AI 模型 → 模型运行时 → Agent 运行时
```

### 1. 前端框架
- 原型/内部工具：Mesop、Gradio（同步请求-响应模式）
- 生产级：Streamlit、React、Flutter AI Toolkit（需流式支持）
- **AG-UI 协议**：开源协议，前后端通信标准化

### 2. Agent 开发框架
- **推荐 ADK**（Google）：开源、模块化、支持 Gemini
- **备选 Genkit**：更底层的 AI 框架，精细控制
- 支持 Python/Java/Go 多语言

### 3. Agent 工具
- **Built-in tools**：快速起步
- **MCP**（Model Context Protocol）：标准化工具接入
- **API 管理平台**（Apigee）：企业级 API 治理
- **Custom Function Tools**：自定义集成
- **Tool Bloat** 问题：工具过多导致准确率下降，需渐进式披露策略

### 4. Agent 记忆
- **短期记忆**：Session（会话线程）+ State（会话内数据）
  - 内存存储（开发）/ 外部存储 Redis/Firestore（生产）
- **长期记忆**：跨会话持续知识
  - Memory Bank（Google Cloud 推荐）

### 5. AI 模型
- **推荐 Gemini Pro** 作为核心推理引擎
- **Thinking Budget**：控制模型思考深度
- **Model Routing**：简单任务走小模型，复杂任务走大模型

### 6. 模型运行时
| 运行环境 | 适用场景 |
|---------|---------|
| Vertex AI | 全托管，企业级安全 |
| Cloud Run | Serverless，弹性伸缩 |
| GKE | 最大控制权，专用硬件 |

### 7. Agent 运行时
| 运行环境 | 适用场景 |
|---------|---------|
| Vertex AI Agent Engine | Python Agent 全托管 |
| Cloud Run | 容器化，事件驱动 |
| GKE | 复杂有状态需求 |

## 关联的概念

- [[概念/Agent架构设计模式|Agent 架构设计模式]] — 组件选型与模式选择紧密相关
- [[概念/Agent-Memory体系|Agent-Memory 体系]] — 短期/长期记忆的 Google Cloud 实现方案
- [[概念/Agent可观测性|Agent 可观测性]] — Cloud Observability 集成
- [[概念/RAG|RAG（检索增强生成）]] — Azure AI Search 作为 Context Layer 核心
- [[概念/语义层|语义层]] — Agent 工具需语义层支撑
- [[概念/AI产品化三元框架|AI 产品化三元框架]] — Component 选型影响产品的"权限"和"责任"能力
