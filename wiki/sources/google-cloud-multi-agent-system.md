---
title: "Multi-agent AI system in Google Cloud"
tags: [source, google-cloud, multi-agent, architecture, adk]
author: "Google Cloud Architecture Center (Kumar Dhanagopal)"
url: "https://cloud.google.com/architecture/multi-agent-ai-system"
created: 2026-06-13
updated: 2026-06-13
type: source
---

# Multi-agent AI system in Google Cloud

> **核心主题**：Google Cloud 上的多 Agent AI 系统架构——涵盖组件栈、Agent 编排模式、A2A 协议、安全设计、可靠性、成本优化和运维实践。
> **目标读者**：Agent 架构师、系统设计者、云基础设施决策者。

## 架构组件

| 组件 | 技术选型 | 作用 |
|------|---------|------|
| **Frontend** | Cloud Run (serverless) | 用户界面托管，弹性伸缩 |
| **Coordinator Agent + Subagents** | ADK 构建 | 任务分解与分发 |
| **Agent Runtime** | Cloud Run / GKE / Agent Runtime | Agent 执行环境 |
| **ADK (Agent Development Kit)** | Google ADK | 开发、测试、部署 Agent |
| **AI Models** | Gemini on Enterprise Agent Platform | 推理引擎 |
| **Model Armor** | Google Model Armor | 输入/输出检查与消毒 |
| **MCP Clients/Servers/Tools** | Model Context Protocol | 标准化工具访问 |

## Agentic Flow 模式

本文描述了三种核心编排模式：

### 1. Sequential（顺序执行）
```
task-A → task-A.1 subagent
```
任务按预定义链式顺序执行，子 Agent 逐步接力。

### 2. Iterative Refinement（迭代优化）
```
task-B → quality evaluator → prompt enhancer → loop
```
生成→评估→增强循环，逐轮改进输出质量。适用于写作、代码生成等需要迭代的场景。

### 3. Human-in-the-loop（人工介入路径）
在预定义检查点暂停执行，等待人工审批或干预。适用于高风险操作、权限敏感任务。

## A2A Protocol（Agent-to-Agent）

> **核心定位**：Agent 间互操作的开放协议，无论底层语言或运行时。

### 关键特性
- **Open Protocol** — 不绑定任何特定框架或厂商
- **HTTPS mandatory in production** — 生产环境强制 HTTPS
- **TLS 1.2+** — 传输安全最低要求
- **Authentication via OAuth2 / OpenID Connect** — 标准化认证
- **Agent Card** — 每个 Agent 发布自身需求/能力的声明文件

### Agent Card 内容
- Agent 标识信息（名称、描述、版本）
- 认证方式
- 输入/输出 schema
- 调用端点 URL

## 三个典型案例

所有案例均采用 Sequential 编排模式：

### 1. 金融顾问
```
data retriever → financial analyzer → stock recommender → trade executor
```
数据收集 → 分析 → 推荐 → 执行，四步流水线。

### 2. 研究助手
```
planner → researcher (with evaluator loop) → report composer
```
研究规划 → 多轮调研（含质量评估循环）→ 报告撰写。

### 3. 供应链优化
```
warehouse manager + shipment tracker + supplier communicator
```
仓库管理、物流追踪、供应商沟通三个专业 Agent 协同工作。

## 安全设计（全栈纵深防御）

| 安全维度 | 具体措施 |
|---------|---------|
| **Human Oversight** | HITL 监控、覆盖（override）、暂停机制 |
| **IAM** | 基于最小权限原则，每个 Agent 独立身份 |
| **Monitoring** | 追踪推理过程、工具选择、执行路径 |
| **Model Armor** | Prompt 注入防护、敏感数据检测、有害内容过滤 |
| **Data Encryption** | CMEK（客户管理加密密钥）支持 |
| **VPC Service Controls** | 防止数据泄露 |
| **A2A Security** | HTTPS + TLS + OAuth2 |
| **Cloud Run Hardening** | 禁用默认 URL、使用 Load Balancer、Binary Authorization、IAP |

## 可靠性设计

- **Fault Tolerance** — 去中心化架构，主动模拟故障测试
- **Error Handling** — 日志记录 + 异常处理 + 重试机制
- **Capacity Planning** — 高流量场景使用 Provisioned Throughput
- **Cloud Run Regional Resilience** — 多可用区部署，区域级容灾

## 成本优化策略

1. **建立基线指标** — QPS、TPS 监控基线
2. **模型渐进策略** — 从成本最优模型起步，逐步升级
3. **Prompt 精简** — 短而直接的 prompt，减少 Token 消耗
4. **上下文缓存** — 复用重复内容
5. **Batch Prediction** — 批量推理降成本
6. **Cloud Run 折扣** — 承诺使用折扣（Committed Use Discounts）

## 运维与可观测性

| 能力 | 工具/方法 |
|------|---------|
| **Agent Logs** | Cloud Logging |
| **Continuous Evaluation** | Gen AI Evaluation Service + ADK 评估方法 |
| **Distributed Tracing** | Cloud Trace |
| **Centralized Tool Storage** | MCP Toolbox for Databases |
| **Generative Media MCP** | MCP Servers for Imagen, Veo |
| **Security MCP** | MCP servers for Google security products |

## 性能优化

- **Prompt Optimizer** — Vertex AI 内置的 prompt 优化工具
- **Cheapest Model First** — 从最便宜模型开始，逐步迭代验证
- **Context Caching** — 重复内容缓存减少延迟与成本

## 部署示例（Code Samples）

Google Cloud 提供了以下场景的完整代码示例：

- Course Creator（课程创作者）
- Financial Advisor（金融顾问）
- Research Assistant（研究助手）
- Insurance Agent（保险 Agent）
- Search Optimizer（搜索优化）
- Data Analyzer（数据分析）
- Web Marketing Agent（网络营销）
- Airbnb Planner（旅行规划，含 A2A + MCP）

## 关联的概念与实体

- [[概念/Agent架构设计模式|Agent 架构设计模式]] — Sequential/Iterative Refinement 是本文 Agentic Flow 的模式支撑
- [[概念/多Agent编排模式|多 Agent 编排模式]] — A2A 协议与本文的三种编排模式形成完整拼图
- [[Google ADK]] — 开发 Agent 的核心框架，本文的 Agent 构建基础
- [[概念/Agent可观测性|Agent 可观测性]] — Cloud Logging + Cloud Trace 构成 Agent 观测体系
- [[概念/上下文工程|上下文工程]] — Context Caching 和 Prompt Optimizer 是性能优化的关键手段
