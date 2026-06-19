---
title: "Building your Agent on Azure"
tags: [source, azure, microsoft, enterprise, multitenancy, architecture]
author: "Microsoft (PatrickFarley)"
url: "https://learn.microsoft.com/en-us/startups/build/ai/agents/build-agent"
created: 2026-06-10
updated: 2026-06-10
type: source
---

# Building your Agent on Azure

> **核心主题**：Azure 企业级 Agent 平台架构指南——从原型到生产需解决的四大设计领域：多租户、应用层、编排层、上下文层。
> **目标读者**：企业 Agent 平台架构师、SaaS 创业者、Azure 用户。

## 四大核心设计领域

### 1. Multitenancy（多租户）
企业级 Agent 平台的基石——如何安全高效地服务多个客户。

- **逻辑隔离** vs **物理隔离**：初创公司建议混合模型
- **身份与访问控制**：Microsoft Entra ID + Managed Identities
- **数据隔离**：per-tenant 向量命名空间/索引
- **可观测性**：Azure Monitor + Application Insights 按租户跟踪

### 2. Application Layer（应用层）
用户与 Agent 交互的界面层，充当网关和体验层。

- **多通道交付**：Teams Copilots、Web/Mobile App、API endpoints
- **状态管理**：Cosmos DB / Redis 持久化会话状态
- **遥测与体验洞察**：跟踪意图成功率、完成时间

### 3. Orchestration Layer（编排层）
Agent 的"大脑"——协调推理、工具和工作流。

- 五大职责：意图解析 → 上下文组装 → 工具调用 → 响应合成 → 观察学习
- Azure 实现：Azure Functions + Durable Functions + Service Bus
- **推理与工具分离**：实现安全隔离和可观测性

### 4. Context Layer（上下文层）
Agent 获取知识的层——RAG + 记忆系统。

- **知识接地**（Knowledge Grounding）：Azure AI Search 实现 RAG
- **记忆系统**：短期记忆（Redis）+ 长期记忆（向量存储）
- **分层记忆架构**：Knowledge → Long-term Memory → Short-term Memory

## 关联的概念

- [[概念/AI产品化三元框架|AI 产品化三元框架]] — Multitenancy 对应"权限"维度，Observability 对应"责任"维度
- [[概念/Agent可观测性|Agent 可观测性]] — Azure Monitor + Application Insights 的企业级实现
- [[概念/RAG|RAG（检索增强生成）]] — Azure AI Search 作为 Context Layer 核心
- [[概念/Agent-Memory体系|Agent-Memory 体系]] — 短期/长期记忆的企业级实现方案
- [[概念/Agent架构设计模式|Agent 架构设计模式]] — Orchestration Layer 对应编排模式
- [[概念/语义层|语义层]] — Data Tools 和知识接地的基础
