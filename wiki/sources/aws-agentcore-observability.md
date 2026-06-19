---
title: "Build Trustworthy AI Agents with Amazon Bedrock AgentCore Observability"
tags: [source, aws, observability, opentelemetry]
author: "Ishan Singh, Gal Goldman, Madhu Samhitha Vangara, Vivek Singh, Yanyan Zhang, Amanda Lester"
url: "https://aws.amazon.com/blogs/aws/build-trustworthy-ai-agents-with-amazon-bedrock-agentcore-observability/"
created: 2026-06-13
updated: 2026-06-13
type: source
---

# Build Trustworthy AI Agents with Amazon Bedrock AgentCore Observability

> **核心主题**：Agent 可观测性必须从第一天起就是核心设计要素，而非事后补救。本文提供 Bedrock AgentCore 的两类可观测性集成方案（Runtime-hosted / Non-runtime hosted）、自定义属性、高级链路追踪以及 CloudWatch Dashboard 的最佳实践指南。
> **目标读者**：所有构建 Bedrock Agent 的开发者、架构师、运维人员。

## 核心论点

可观测性对 AI Agent 而言必须是**基础性、第一天的关注点**（not an afterthought）。缺乏可观测性的 Agent 是一个"黑箱"，企业无法信任其在生产环境中自主决策。

## 两种部署方案

| 方案 | 适用场景 | 配置方式 |
|------|---------|---------|
| **AgentCore Runtime-hosted** | 使用 Bedrock AgentCore 托管运行时的 Agent | 零配置，自动注入 OpenTelemetry 端点 |
| **Non-runtime hosted（EC2/EKS/Lambda）** | 自行托管运行时的 Agent（自定义基础设施） | 配置环境变量 + OpenTelemetry SDK |

### Runtime-hosted 集成

只需 4 行代码即可启用完整可观测性：

```python
from strands import BedrockAgentCoreApp
from strands.observability import enable_observability

app = BedrockAgentCoreApp(name="my_agent")
enable_observability(app)  # 自动注入 OpenTelemetry
```

### Non-runtime 集成

通过环境变量 + `opentelemetry-instrument` 命令完成：

```python
# .env 文件
OTEL_SERVICE_NAME="my-agent"
OTEL_EXPORTER_OTLP_ENDPOINT="https://...grpc..."
OTEL_RESOURCE_ATTRIBUTES="agent.name=my-agent,environment=production"
```

```bash
opentelemetry-instrument python strands_agent.py
```

## 自定义属性（Custom Attributes）

通过 OpenTelemetry Baggage 在 trace 中注入业务维度属性：

```python
from opentelemetry import baggage

# 设置自定义属性
baggage.set_baggage("user.type", "premium")
baggage.set_baggage("experiment.id", "exp-v2-ab-test")
baggage.set_baggage("conversation.topic", "customer-support")
```

支持的属性维度：
- `user.type` — 用户类型（premium, standard, trial）
- `experiment.id` — A/B 实验标识
- `conversation.topic` — 会话主题分类

## 高级链路追踪（Advanced Tracing）

- **自定义 Header**：在 Agent 请求中注入自定义 HTTP Header
- **Traceparent**：W3C Trace Context 标准的 `traceparent` Header，用于跨服务追踪
- **W3C Trace Context**：完整实现 W3C 分布式追踪标准，Agent 调用链可穿透多个微服务

## CloudWatch Dashboard

AWS 提供预构建的 **CloudWatch GenAI Observability → Bedrock AgentCore** 仪表盘，包含三个视图：

| 视图 | 用途 |
|------|------|
| **Main View** | 全局概览：全部 Agent 的调用量、错误率、延迟分布 |
| **Per-Agent View** | 单 Agent 颗粒度：每个 Agent 的 trace 统计、行为画像 |
| **Per-Session Trace View** | 单会话链路追踪：一次交互中的完整推理步进与工具调用链 |

### Dashboard 核心指标

| 指标类别 | 具体指标 |
|---------|---------|
| **调用量** | 总请求数、主动调用数、工具调用数 |
| **性能** | P50/P95/P99 延迟、Token 消耗（输入/输出） |
| **错误** | 错误率、异常类型分布、工具调用失败率 |
| **行为** | Agent 步进数分布、工具使用频率排名、推理 vs 执行时间比 |

## 最佳实践

### 1. 由简入繁，逐步扩展

从基础 trace 开始，逐步添加自定义属性和高级追踪——不要一开始就追求完整可观测性体系。

### 2. 按开发阶段配置

| 阶段 | 采样率 | 详细程度 |
|------|--------|---------|
| 开发/调试 | 100% 采样 | 最高详细度——所有 LLM 输入/输出 + 工具调用参数 |
| 测试/预发 | 自适应采样 | 关键路径全采样 + 边缘路径采样 |
| 生产环境 | 智能采样（head-based） | 低详细度——仅元数据 + 错误 Trace 全采样 |

### 3. 一致的命名规范

- 使用 `agent.` 前缀：`agent.name`, `agent.version`, `agent.environment`
- 使用 `business.` 前缀：`business.tenant`, `business.region`, `business.use_case`
- 避免命名冲突，方便后续 Dashboard 的聚合查询

### 4. 敏感数据过滤

- 在 OpenTelemetry 层配置属性过滤规则
- 自动遮蔽 PII（个人身份信息）、密钥、Token
- 生产环境必须配置数据脱敏策略

### 5. 定期审查可观测性数据

- 每周检查一次 Trace 采样率是否合理
- 每月回顾告警阈值是否需要调整
- 每次 Agent 版本迭代后检查新行为是否被完整追踪

## 前置条件

1. **CloudWatch Transaction Search** — 启用后可搜索和过滤 Trace 数据
2. **OpenTelemetry Library** — Agent 应用需集成 OpenTelemetry SDK

## 关联概念

- [[entities/Amazon-Bedrock-AgentCore|Amazon Bedrock AgentCore]] — AWS 全托管 Agent 平台，提供 Runtime 托管运行时的可观测性集成基础
- [[概念/Agent可观测性|Agent 可观测性]] — 本文是 AWS 视角的生产级 Agent 可观测性方案，与 Troubleshooter 的 AgentOps 体系互补
- [[概念/Agent安全蓝图（Agent Safety Blueprint）|Agent 安全蓝图]] — 可观测性与安全一体两面：看见 + 掌控

## 相关来源

- [[wiki/sources/aws-agentcore-episodic-memory|AgentCore Episodic Memory]] — AgentCore 情景记忆体系，与可观测性日志互补
- [[wiki/sources/aws-agentcore-long-term-memory|AgentCore Long-Term Memory Deep Dive]] — AgentCore 长时记忆三大策略
- [[wiki/sources/aws-bedrock-agents-how-it-works|How Amazon Bedrock Agents Works]] — Bedrock Agent 平台架构基础
