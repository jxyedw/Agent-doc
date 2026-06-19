---
title: "AgentOps: Operationalize Agentic AI at Scale with Amazon Bedrock AgentCore"
tags: [source, aws, agentops, observability]
author: "AWS"
url: "https://aws.amazon.com/blogs/machine-learning/agentops-operationalize-agentic-ai-at-scale-with-amazon-bedrock-agentcore/"
created: 2026-06-13
updated: 2026-06-13
type: source
---

# AgentOps: Operationalize Agentic AI at Scale with Amazon Bedrock AgentCore

> **核心主题**：定义 AgentOps 方法论，将 DevOps 理念应用于 Agentic AI 的全生命周期管理，并通过 Amazon Bedrock AgentCore 提供端到端的实操架构。
> **目标读者**：AI 平台工程师、MLOps/AgentOps 工程师、云架构师、Agent 应用开发者。
> **核心主张**：Agent 需要像软件一样被构建、部署、评估和运维——AgentOps = DevOps for Agents。

---

## 关于本文

本文由 AWS 于 2026-06-02 发布，首次系统性地定义了 **AgentOps** 的概念框架与工程实践，并详细介绍 [[Amazon Bedrock AgentCore]] 如何落地这四大支柱。文章提供了从架构设计、CI/CD、安全治理到可观测性的完整蓝图，是构建生产级 Agent 系统的重要参考。

---

## 四大支柱（Four Pillars of AgentOps）

### 1. Governance & Security（治理与安全）

Agent 特有的安全挑战：模型的自由度与生产环境的安全要求存在根本张力。AgentCore 的解决方案：

- **Multi-Account 策略**：通过多账户隔离实现环境级安全边界
- **确定性控制（Deterministic Controls）**：
  - [[概念/Agent安全蓝图|Agent 安全蓝图]] — AgentCore Gateway 使用 **Cedar 策略语言**（AWS 自有授权语言）对工具调用进行确定性授权
  - AgentCore Identity 提供身份认证层
- **推理控制（Reasoning Controls）**：
  - Bedrock Guardrails 过滤 PII 与不当内容
  - HITL（Human-in-the-Loop）审核关键决策
- **数据治理**：模型访问控制（IAM/Gateway）、内存（Memory）的多资源访问策略与命名空间隔离

### 2. Build & Operations（构建与运维）

将 Agent 及其依赖（工具、内存、知识库）视为软件制品进行版本化管理和 CI/CD：

- **四大仓库**：infrastructure、agent、tool、application 各自独立 repo
- **Agent 制品生命周期**：容器化 → ECR → AgentCore Runtime → Agent Registry
- **Agent Registry**：集中式发现 + 审批工作流（draft → pending → approved）
- **不可变版本** + 端点别名（DEV / PREPROD / PROD）
- **Tool 生命周期**：Gateway Manifest → CI/CD → Gateway Targets

### 3. Evaluation（评估）

**四层评估体系**，从微观到宏观：

| 评估层级 | 评估对象 | 方法 |
|---|---|---|
| **Tool** | 单个工具调用 | 单元测试、LLM-as-Judge |
| **Conversation Turn** | 单轮对话 | 正确性、忠实度、相关性 |
| **Session Outcome** | 整轮会话 | 任务完成率、目标达成度 |
| **System** | 系统级 | 延迟、成本、吞吐量 |

**评估时机**：
- **On-Demand Eval**：开发阶段手动触发、CI/CD 门禁
- **Online Eval（Production Sampling）**：生产环境抽样 + CloudWatch 告警

**环境门禁演进**：Dev（On-Demand） → Pre-Prod（CI/CD Gate） → Production（Continuous Monitoring）

### 4. Observability（可观测性）

**四层遥测体系**：

| 遥测层级 | 数据来源 | 捕获内容 |
|---|---|---|
| **Agent / Framework** | Agent Runtime | 推理轨迹、工具调用、状态变更 |
| **Service** | 中间件 | 请求链路、服务依赖 |
| **Infrastructure** | 基础设施 | 容器指标、资源利用率 |
| **Application** | 业务层 | 用户交互、业务 KPI |

**实现方案**：
- OpenTelemetry + ADOT Collector 作为数据管道基座
- **Approach 1**: AgentCore Observability Dashboard（CloudWatch 原生）
- **Approach 2**: 第三方 OTEL 后端（LangFuse 等）
- 参见 [[概念/Agent可观测性|Agent 可观测性]] 了解更多对比

---

## AgentOps 生命周期与 DevOps 对照

文章将 AgentOps 生命周期映射到 DevOps 各阶段，每个阶段有独特的 AgentOps 考量：

| DevOps 阶段 | AgentOps 考量 |
|---|---|
| **Plan** | 能力边界定义、用户行为模拟、风险分析 |
| **Develop** | 提示词工程、工具接口定义、Memory 策略、知识库配置 |
| **Build** | Agent 制品构建（containerize → ECR）、版本化、不可变 Artifact |
| **Test** | 四层评估体系（Tool → Turn → Session → System）、环境门禁 |
| **Deploy** | Agent Registry 审批、端点别名切换（DEV→PREPROD→PROD） |
| **Maintain** | Online Eval、CloudWatch 告警、遥测数据持续分析、回滚 |
- 参见 [[概念/Agent架构设计模式|Agent 架构设计模式]] 中关于多环境部署的讨论

---

## 参考架构：多账户部署

文章提供了一套完整的多账户参考架构：

```
┌────────────────────────────────────────────────┐
│               Organization Root                  │
├────────────────────────────────────────────────┤
│  Shared Services Account                        │
│  ├─ AgentCore Gateway（工具网关 + Cedar 策略）    │
│  ├─ Agent Registry（Agent 注册与审批）            │
│  └─ Model Access（Bedrock 模型访问控制）          │
├────────────────────────────────────────────────┤
│  Data Accounts                                  │
│  └─ 知识库 / 向量数据库 / 业务系统                │
├────────────────────────────────────────────────┤
│  App Accounts (Dev / Pre-Prod / Prod)           │
│  ├─ AgentCore Runtime（运行 Agent）              │
│  ├─ ECR（Agent 容器镜像）                        │
│  └─ CloudWatch（日志、指标、告警）               │
└────────────────────────────────────────────────┘
```

- **Shared Services Account**：托管 Gateway、Registry 等共享服务
- **Data Accounts**：知识库与业务数据隔离
- **App Accounts**：三环境隔离（Dev / Pre-Prod / Prod），通过 SCP 实现安全边界

---

## 关键实践建议

### 开始步骤（Start Small）

> **不要一步到位**。推荐的渐进式引入路径：

1. **Pillar 1 — Governance**：先建立安全基线（多账户、IAM、Guardrails、Gateway）
2. **添加 CI/CD**：将 Agent 和工具制品化，建立 Registry
3. **引入 Eval Gate**：在 CI/CD 中嵌入四层评估
4. **接入 Observability**：最后打通端到端可观测性

### 架构决策要点

- AgentCore Gateway 的 **Cedar 策略**是确定性安全的关键——它弥补了大模型"概率输出"的不确定性
- **不可变版本 + 端点别名**模式让 Agent 部署具有与微服务同等的可靠性
- 评估体系的 **四层递进**设计确保了从单元到系统级别的全面覆盖

---

## 关联的概念

- [[概念/Agent可观测性|Agent 可观测性（Observability）]] — 本源的 Pillar 4，对比 AgentCore Observability 与第三方 OTEL 方案
- [[概念/Agent安全蓝图|Agent 安全蓝图]] — 本源的 Pillar 1，详解 Gateway、Cedar 策略、HITL、Guardrails
- [[概念/Agent架构设计模式|Agent 架构设计模式]] — 本源的参考架构模式，多账户部署、Registry 模式、环境别名模式
- [[概念/Agent长任务方法论|Agent 长任务方法论]] — Agent 需要生产级运维能力的根本原因

## 关联的实体

- [[Amazon Bedrock AgentCore]] — 本文核心平台，AgentOps 四大支柱的落地载体
