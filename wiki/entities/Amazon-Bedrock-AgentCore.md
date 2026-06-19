---
title: "Amazon Bedrock AgentCore"
tags: [entity, product, aws, memory, agent-platform]
created: 2026-06-11
updated: 2026-06-13
aliases: [AgentCore, Bedrock AgentCore, AWS AgentCore]
type: entity
sources:
  - aws-agentcore-episodic-memory.md
  - aws-agentcore-long-term-memory.md
  - aws-agentops-operationalize.md
  - aws-agentcore-observability.md
  - aws-multi-tenant-agents.md
---

# Amazon Bedrock AgentCore

> Amazon Bedrock AgentCore 是 AWS 的**全托管 Agentic AI 平台**，用于构建、部署和安全运营生产级 Agent。提供完整的 Agent 基础设施：记忆（Memory）、身份（Identity）、可观测性（Observability）、网关（Gateway）、策略（Policy）、评估（Evaluation）、注册中心（Registry）和运行时（Runtime）。

## 记忆服务体系

AgentCore Memory 提供四类记忆策略，构成完整的记忆框架：

| 记忆类型 | 用途 | 说明 |
|---------|------|------|
| **语义记忆 (Semantic Memory)** | 存储事实与知识 | 提取对话中的结构化事实，例如 "客户公司有 500 名员工，分布在西雅图、奥斯汀和波士顿" |
| **用户偏好 (User Preferences)** | 个性化 | 捕获显式和隐式偏好，带分类标签，例如偏好 Python 开发、类别: [编程, 代码风格] |
| **摘要记忆 (Summary Memory)** | 上下文管理 | 按主题创建会话运行叙事，使用结构化 XML 格式 |
| **情景记忆 (Episodic Memory)** | 经验学习 | 记录完整推理路径——目标、推理步骤、行动、结果、反思 |

### 长时记忆 Pipeline

1. **记忆提取 (Memory Extraction)** — 异步分析对话内容，按策略提取有意义信息
2. **记忆整合 (Memory Consolidation)** — LLM 驱动的智能合并：检索相似记忆 → LLM 决策 (ADD/UPDATE/NO-OP) → 向量存储更新（旧记忆标记为 INVALID 保留审计追踪）
3. **检索 (Retrieval)** — 语义搜索检索约 200ms

### 情景记忆 Pipeline

1. **Episode 提取模块** — 两阶段提取：
   - Turn 级抽取：情景、意图、行动、思考、评估、目标评估
   - Episode 级抽取：情景、意图、成功评估、评估理由、洞察
2. **反思模块 (Reflection Module)** — 跨 Episode 交叉反思：以用户意图为语义键检索历史成功 Episode → 分析跨 Episode 模式 → 增强/扩展反思知识
3. **自定义覆盖配置**：自定义提示词（提取标准、整合规则、冲突解决、洞察生成）、自定义模型选择、命名空间

## 性能数据

### 长时记忆基准测试

| 记忆类型 | 数据集 | 正确率 | 压缩率 |
|---------|--------|:-----:|:-----:|
| RAG 基线 | LoCoMo | 77.73% | 0% |
| RAG 基线 | LongMemEval-S | 75.2% | 0% |
| RAG 基线 | PrefEval | 51% | 0% |
| 语义记忆 | LoCoMo | 70.58% | **89%** |
| 语义记忆 | LongMemEval-S | 73.60% | **94%** |
| 偏好记忆 | PrefEval | **79%** | **68%** |
| 摘要记忆 | PolyBench-QA | **83.02%** | **95%** |

### 情景记忆基准测试（τ2-bench）

| 系统 | 领域 | Pass^1 | Pass^3 |
|------|------|:------:|:------:|
| 基线（无记忆） | 零售 | 65.8% | 42.1% |
| 跨 Episode 反思 | 零售 | **77.2%** (+11.4%) | **55.7%** (+13.6%) |
| 基线（无记忆） | 航空 | 47% | 24% |
| Episode 作为 ICL | 航空 | 55% | **43.0%** |

- 跨 Episode 反思更适合开放域任务；Episode 作为示例更适合结构化规则工作流
- 提取和整合操作在触发后 20-40 秒内完成
- 并行处理架构支持多种记忆策略独立运行

## 最佳实践

- 选择正确的记忆策略匹配用例
- 设计有意义的命名空间层级（例如 `customer-support/user/user123`）
- 监控整合模式以优化提取策略
- 为异步处理设计应用程序（短时记忆满足即时需求，长时记忆后台处理）
- 情景记忆适用于复杂多步任务和重复性工作流；简单一次性查询可跳过

## 相关作者

- **Jiarong Jiang** — Principal Applied Scientist，推动 RAG 与 Agent 记忆系统创新
- **Akarsha Sehwag** — Generative AI Data Scientist，AgentCore Memory 团队
- **Peng Shi** — Senior Applied Scientist，领导 Agent 记忆系统研究
- **Mani Khanuja** — Principal Generative AI Specialist SA
- **Anil Gurrala** — Senior Solutions Architect
- **Ruo Cheng** — Senior UX Designer
- **Jay Lopez-Braus** — Senior Technical Product Manager
- **Dani Mitchell** — Generative AI Specialist SA

- **Jiarong Jiang** — Principal Applied Scientist，推动 RAG 与 Agent 记忆系统创新
- **Akarsha Sehwag** — Generative AI Data Scientist，AgentCore Memory 团队
- **Peng Shi** — Senior Applied Scientist，领导 Agent 记忆系统研究
- **Mani Khanuja** — Principal Generative AI Specialist SA
- **Anil Gurrala** — Senior Solutions Architect
- **Ruo Cheng** — Senior UX Designer
- **Jay Lopez-Braus** — Senior Technical Product Manager
- **Dani Mitchell** — Generative AI Specialist SA

## 平台能力全景

除记忆服务外，AgentCore 提供完整的企业级 Agent 平台能力：

### AgentOps — Agent 运营体系

**四大支柱**：
1. **治理与安全（Governance & Security）** — 多账户策略、IAM 细粒度控制、AgentCore Identity（OAuth 2.0）、Bedrock Guardrails、Cedar 策略语言
2. **构建与运维（Build & Operations）** — 4 类仓库（基础设施/Agent/工具/应用）、独立 CI/CD 流水线、不可变版本 + 端点别名（DEV/PREPROD/PROD）
3. **评估（Evaluation）** — 四级评估：工具级/Turn 级/Session 级/系统级；On-demand + Online 两种模式
4. **可观测性（Observability）** — 四层遥测：Agent 框架/服务/基础设施/应用；OpenTelemetry 原生支持

**参考架构**：多账户部署（共享服务账户 → 数据账户 → 应用账户 dev/pre-prod/prod）

**Agent Registry**：集中式注册中心，支持 Agent/MCP Server/工具/Skill 的发现、版本管理和审批工作流（draft→pending→approved）

### AgentCore Observability — 可观测性

- **四种部署方式**：Runtime 托管（零配置自动埋点，仅需 4 行代码）或非 Runtime（EC2/EKS/Lambda 通过环境变量配置）
- **OpenTelemetry 原生集成**：W3C Trace Context 跨服务传播、OTLP 协议导出、ADOT Collector 处理
- **CloudWatch Dashboard**：GenAI Observability → Bedrock AgentCore 标签页，支持 Agent 级/会话级/Trace 级三视图
- **自定义属性**：通过 OpenTelemetry Baggage 添加 user.type、experiment.id、conversation.topic 等
- **最佳实践**：从简单开始逐步扩展、按开发阶段配置、命名规范、敏感数据过滤、定期审查

### 多租户架构

- **三种部署模式**：Silo（独立 Runtime/Gateway/Memory/数据，最强隔离）、Pool（共享资源+JWT 租户上下文+Bridge（混合，每层可独立选择隔离模式）
- **Runtime**：基于 session 隔离的 microVM，每次会话独立文件系统
- **身份令牌**：JWT 编码三层上下文（Security + Tenant + Request），Act-on-Behalf 模式（OAuth 2.0 RFC 8693 Token Exchange）
- **记忆隔离**：五级分层命名空间（Global→Strategy→Tenant→User→Session）
- **Gateway 策略**：AgentCore Policy 使用 Cedar 语言进行细粒度策略评估

## 相关来源

- [[wiki/sources/aws-agentcore-episodic-memory|Build agents to learn from experiences — AgentCore Episodic Memory]]
- [[wiki/sources/aws-agentcore-long-term-memory|Building Smarter AI Agents — AgentCore Long-term Memory Deep Dive]]

## 相关概念

- [[概念/Agent-Memory体系|Agent-Memory 体系]] — AgentCore Memory 是该体系的生产级核心实现
- [[概念/Agent架构设计模式|Agent 架构设计模式]] — Bedrock Agent 平台架构
- [[概念/RAG|RAG]] — AgentCore 使用 RAG 作为记忆检索的基础技术
- [[概念/Agent可观测性|Agent 可观测性]] — Bedrock Trace 机制提供记忆审计
