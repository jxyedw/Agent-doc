---
title: "Wiki 总览"
tags: [overview, navigation]
created: 2026-06-06
updated: 2026-06-13
type: overview
---

# Wiki 总览

> 这是整个知识库的高层综合。随着知识累积，这个页面会不断演化，成为你"第二大脑"的仪表盘。
> This is the high-level synthesis of the entire wiki. It evolves over time.

## 当前焦点 Current Focus

<!-- 你最近在关注什么主题？ -->
当前知识库已进入**第二波知识扩充**，从 Agent 基础方法论扩展到 Agent 全生命周期——记忆系统、工程实践、产品战略。

### 新摄入的四个知识块（第一批 Clippings）

| # | 主题 | 核心贡献 | 来源 |
|---|------|---------|------|
| 1 | **Agent-Memory 体系** | 记忆评测基准、评估框架、记忆系统实现（MUSE/LOCOMO/Mem0/RMM） | 场景智能技术团队 |
| 2 | **AI 产品化三元框架** | 上下文×权限×责任；8 条 AI 产品路径 | 苏奕嘉（元一OPCS） |
| 3 | **Agent 工程落地实践** | SupervisorAgent + ReAct 模式、四层幻觉控制、工具超时隔离 | 溪石（得物技术） |
| 4 | **Data Agent 落地五步法** | 选战场→搭班子→建语义层→选技术栈→预期管理 | 苏奕嘉（元一OPCS） |

### 最新摄入：Agent 基础架构文献（6 篇）

| # | 来源 | 核心贡献 | 厂商 |
|---|------|---------|------|
| 1 | Building Effective AI Agents | 5 种 Workflow 模式（Chaining/Routing/Parallel/Orchestrator/Evaluator）+ Agent 三原则 | Anthropic |
| 2 | A Practical Guide to Building AI Agents | Manager/Decentralized 编排 + Guardrails 体系 | OpenAI |
| 3 | Agent Development Kit (ADK) | 多 Agent 层级编排 + Workflow Agent 原语 | Google |
| 4 | How Amazon Bedrock Agents Works | 企业级 Agent 三阶段运行时 + Trace 机制 | AWS |
| 5 | AutoGen Introduction | RoundRobinGroupChat + Human-in-the-Loop | Microsoft |
| 6 | ReAct 论文 | Thought→Action→Observation 核心框架 | Yao et al. |

这些文献共同构成了 [[概念/Agent架构设计模式|Agent 架构设计模式]] 的理论基础，是所有 Agent 开发的**必读基础设施**。

### 补充摄入：企业级架构与模式选型（3 篇）

| # | 来源 | 核心贡献 | 厂商 |
|---|------|---------|------|
| 1 | Building your Agent on Azure | 四大设计领域（多租户/应用层/编排层/上下文层） | Microsoft Azure |
| 2 | Choose a Design Pattern for Your Agentic AI System | 10+ 种设计模式全景 + 选择矩阵 | Google Cloud |
| 3 | Choose Your Agentic AI Architecture Components | 7 大组件选型指南（前端/框架/工具/记忆/模型/运行时） | Google Cloud |

> 注：同目录下的 OpenAI `A practical guide to building agents` 已存在于知识库中，跳过。

### 最新摄入：Agent 运行框架（Harness）专题（5 篇）

| # | 来源 | 核心贡献 | 厂商 |
|---|------|---------|------|
| 1 | Agents SDK 的全新演进 | 原生沙箱执行、模型原生运行框架、运行框架与算力解耦 | OpenAI |
| 2 | Effective harnesses for long-running agents | 双代理方案（Initializer + Coding Agent）、Feature List JSON | Anthropic |
| 3 | Scaling Managed Agents | Pets vs Cattle、大脑/手解耦、Session/Harness/Sandbox 三组件 | Anthropic |
| 4 | 深入解析 Codex 智能体循环 | Agent Loop 流程、提示缓存策略（O(n²) → O(n)）、Compaction | OpenAI |
| 5 | 解锁 Codex 运行框架：App Server | 双向 JSON-RPC over stdio、Item/Turn/Thread 原语、四种集成模式 | OpenAI |

这些文献共同构成了 [[概念/Agent运行框架（Harness）|Agent 运行框架（Harness）]] 的知识基础，是 Agent 基础设施的核心主题。

### 两大方法论的关系

| 维度 | [[LLM Wiki Pattern]] | [[概念/Agent长任务方法论\|Agent 长任务方法论]] |
|---|---|---|
| 焦点 | **知识组织**的结构化积累 | **任务执行**的信息流治理 |
| 核心机制 | raw → wiki pages → index ↔ log | current context → Compact → ledger → evidence chain |
| 解决 | 知识碎片化、检索困难 | 长任务失控、假完成 |
| 互补 | 提供"知识仓库" | 提供"任务流水线" |

### 最新摄入：Amazon Bedrock AgentCore 记忆体系（2 篇）

| # | 来源 | 核心贡献 | 厂商 |
|---|------|---------|------|
| 1 | **Episodic Memory** | 两阶段 episode 提取、跨 episode 反思、Episodes-as-ICL 与 Reflections-as-Guidance 双检索；τ2-bench 验证 Retail Pass@1 +11.4%，Airline Pass@3 +19.0% | AWS |
| 2 | **Long-Term Memory Deep Dive** | 三大内置策略（Semantic/Preference/Summary）、Consolidation Pipeline（ADD/UPDATE/NO-OP + INVALID 标记）、89-95% 压缩率；PrefEval Preference Memory 79% vs RAG 51% | AWS |

这两篇文章与 [[概念/Agent-Memory体系|Agent-Memory 体系]] 概念页面深度互补——前者提供了评测视角，这两篇提供了 AWS 的生产级实现视角。

### 最新摄入：Context、Memory 与 Knowledge 专题（批量 8 篇）

| # | 来源 | 核心贡献 | 厂商 |
|---|------|---------|------|
| 1 | **Effective Context Engineering** | 上下文工程 vs 提示工程；注意力预算与上下文腐烂；Compaction/结构化笔记/子 Agent 三种长周期技术 | Anthropic |
| 2 | **Agent Skills** | SKILL.md 开放标准；渐进式披露三层级；代码执行集成 | Anthropic |
| 3 | **AgentCore Episodic Memory** | 两阶段 Episode 提取（Turn 级+Episode 级）；跨 Episode 反思模块；τ2-bench Pass^1 +11.4% | AWS |
| 4 | **AgentCore Long-Term Memory Deep Dive** | 三大记忆策略（Semantic/Preference/Summary）+ 整合管线；89-95% 压缩率 | AWS |
| 5 | **CORPGEN** | 数字员工框架；层级规划+隔离子 Agent+分层记忆+经验学习；3.5x 完成率提升 | Microsoft |
| 6 | **PlugMem** | 任务无关插件式记忆模块；知识记忆图；效用 vs 上下文消耗评估指标 | Microsoft |
| 7 | **ADK State and Memory** | ADK 短期状态与长期记忆体系；SQL/Vertex AI 存储选项 | Google |
| 8 | **OpenAI 内部数据智能体** | 六层 Context 体系；3,500+ 用户实战；三条经验教训 | OpenAI |

这批文章共同深化了知识库的三大主题：
- **记忆系统**：从学术评测扩展到生产级实现（Bedrock AgentCore/PlugMem/ADK/CORPGEN）
- **上下文工程**：全新概念——从提示工程到上下文策划的范式演进
- **Agent 技能与编排**：Agent Skills 标准化 + CORPGEN 数字员工模式

### 最新摄入：Tools 与 MCP 专题（批量 3 篇）

| # | 来源 | 核心贡献 | 厂商 |
|---|------|---------|------|
| 1 | **Code Execution with MCP** | MCP 代码执行模式：98.7% token 缩减、渐进式披露、隐私保护、状态持久化 | Anthropic |
| 2 | **Introducing Advanced Tool Use** | Tool Search Tool（85% 上下文节省 + 精度 +25%）、Programmatic Tool Calling（37% 缩减）、Tool Use Examples（72%→90%） | Anthropic |
| 3 | **Writing Effective Tools** | 工具设计方法论：三轮迭代（原型→评估→Agent优化）+ 七大设计原则 | Anthropic |

这批文章建立了知识库的**第四个主题象限——工具与 MCP**：
- **工具设计法则**：系统化方法论指导 Agent 工具开发
- **MCP 代码执行模式**：改变 Agent 与工具交互的范式

### 最新摄入：Multi-Agent 与编排专题（批量 3 篇）

| # | 来源 | 核心贡献 | 厂商 |
|---|------|---------|------|
| 1 | **AI Agent Orchestration Patterns** | 五种编排模式全景（顺序/并发/群聊/交接/Magentic）+ 选择矩阵 + 实现考量 | Microsoft Azure |
| 2 | **Multi-Agent Research System** | Anthropic Research 系统实战：Orchestrator-Worker 架构 +90.2% 提升、8 条提示原则、生产可靠性挑战 | Anthropic |
| 3 | **Multi-Agent AI System in Google Cloud** | Google Cloud 多 Agent 参考架构：ADK/A2A/MCP/Model Armor + 安全/可靠性/成本/性能设计 | Google Cloud |

这批文章建立了知识库的**第五个主题象限——多 Agent 编排**：
- **五种编排模式**：从顺序管线到 Magentic 动态规划的完整模式目录
- **理论+实战**：Azure 模式体系 + Anthropic 生产实战 + Google Cloud 基础设施参考

### 最新摄入：Safety、权限与 Human-in-the-loop 专题（批量 3 篇）

| # | 来源 | 核心贡献 | 厂商 |
|---|------|---------|------|
| 1 | **Agent Factory Safety Blueprint** | 安全 Agent 五大特质、Entra Agent ID、跨提示注入分类器、PyRIT 红队、Purview/Defender 集成 | Microsoft Azure |
| 2 | **Claude Code Sandboxing** | 文件系统+网络双重沙箱隔离、84% 权限提示缩减、凭据永不进入沙箱 | Anthropic |
| 3 | **优化 AI 智能体设计：提升对提示注入的免疫力** | 三方博弈模型、Source-Sink 分析、Safe URL 缓解策略 | OpenAI |

这批文章建立了知识库的**第六个主题象限——Agent 安全**：
- **三层安全架构**：身份与权限 → 沙箱与隔离 → 对抗防御
- **三家厂商的不同打法**：Azure 企业平台级、Anthropic OS 级沙箱、OpenAI 社会工程学防御

### 最新摄入：Evals、Observability 与生产运行专题（批量 4 篇）

| # | 来源 | 核心贡献 | 厂商 |
|---|------|---------|------|
| 1 | **AgentOps: Operationalize Agentic AI** | AgentOps 四大支柱（治理/构建/评估/可观测）、多账户参考架构、四级评估体系、CI/CD 管线 | AWS |
| 2 | **Build Trustworthy Agents with Observability** | AgentCore Observability 实现指南：Runtime 零配置/非 Runtime 配置、OpenTelemetry、CloudWatch 仪表盘 | AWS |
| 3 | **Building Multi-Tenant Agents** | 多租户架构：Silo/Pool/Bridge 三种模式、10 大设计考量、Agent Identity/Trust/Discovery | AWS |
| 4 | **Demystifying Evals for AI Agents** | 系统化评估方法论：三种评分器、四种 Agent 类型专项评估、pass@k/pass^k、8 步路线图 | Anthropic |

这批文章建立了知识库的**第七个主题象限——Agent 评估与运营**：
- **Agent 评估**：从编码 Agent 到研究 Agent 的全面评测方法论
- **AgentOps**：将 Agent 视为软件的运营体系（>=DevOps for Agent）
- **多租户架构**：Silo/Pool/Bridge 模式与生产级隔离方案
- **可观测性**：OpenTelemetry 驱动的全链路追踪


## 核心实体 Key Entities

- [[wiki/entities/Vannevar-Bush|Vannevar Bush]] — Memex 之父，LLM Wiki 的精神先驱
- [[wiki/entities/驰海|驰海]] — RAG 全链路技术详解作者
- [[wiki/entities/天猫品牌行业架构团队|天猫品牌行业架构团队]] — 淘天集团 AI Agent 架构团队
- [[wiki/entities/苏奕嘉|苏奕嘉]] — Data Agent 领域作者，AI 产品化战略家
- [[wiki/entities/亿问 Data Agent|亿问 Data Agent]] — 一体化 Data Agent 产品
- [[wiki/entities/场景智能技术团队|场景智能技术团队]] — 淘天集团 Agent 记忆评测团队
- [[wiki/entities/溪石|溪石]] — 得物技术作者，Agent 工程实践者
- [[wiki/entities/得物技术|得物技术]] — 得物（毒）技术品牌
- [[wiki/entities/Anthropic|Anthropic]] — AI 安全研究公司，Managed Agents 与 Claude Agent SDK 开发者
- [[wiki/entities/Codex|Codex]] — OpenAI 编码智能体产品系列
- [[wiki/entities/Amazon-Bedrock-AgentCore|Amazon Bedrock AgentCore]] — AWS 全托管 Agent 记忆服务
- [[wiki/entities/OpenAI|OpenAI]] — AI 研究公司，GPT 系列与内部数据智能体
- [[wiki/entities/Microsoft-Research|Microsoft Research]] — CORPGEN 与 PlugMem 开发者

## 核心概念 Core Concepts

- [[LLM Wiki Pattern]] — 本文库的方法论基石
- [[Memex]] — 个人知识管理的原始愿景
- [[概念/Agent长任务方法论|Agent 长任务方法论]] — AI Agent 长任务治理体系
- [[概念/信息分层模型|信息分层模型]] — 核心理论框架
- [[概念/Task-Ledger|Task Ledger（任务台账）]] — 恢复长任务的主入口
- [[概念/Evidence-Chain|Evidence Chain（证据链）]] — 完成判断的硬标准
- [[概念/Compact|Compact（上下文压缩）]] — 跨会话续接的关键
- [[概念/RAG|RAG（检索增强生成）]] — RAG 全链路技术体系
- [[概念/Meta-Chunking|Meta-Chunking（智能语义切分）]] — 文档切分核心技术
- [[概念/HyDE|HyDE & Doc2Query]] — 非对称检索增强技术
- [[概念/Graph-RAG|Graph RAG（图增强检索）]] — 知识图谱多跳推理
- [[概念/Ragas|Ragas（RAG 评估框架）]] — 自动化评测体系
- [[概念/语义层|语义层（Semantic Layer）]] — 数据到业务语言的翻译层
- [[概念/本体论|本体论（Business Ontology）]] — 业务世界的对象化表达
- [[概念/本体化语义层|本体化语义层（Ontology-based Semantic Layer）]] — AI 数据基建新地基
- [[概念/Data-Agent进化路径|Data Agent 进化路径（三级火箭）]] — 从 NL2LF 到 Palantir
- [[概念/Agent-Memory体系|Agent-Memory 体系]] — 长期记忆评测与系统实现
- [[概念/Agent架构设计模式|Agent 架构设计模式]] — Workflow/Agent 模式全景与厂商对比
- [[概念/AI产品化三元框架|AI 产品化三元框架]] — 上下文 × 权限 × 责任
- [[概念/Agent可观测性|Agent 可观测性]] — Agent 运行日志与审计
- [[概念/Agent运行框架（Harness）|Agent 运行框架（Harness）]] — Agent 智能体循环核心基础设施
- [[概念/上下文工程（Context Engineering）|上下文工程（Context Engineering）]] — 从提示工程到上下文策划的范式演进
- [[概念/Agent-Skills（Agent技能）|Agent Skills（Agent 技能）]] — 渐进式披露的模块化技能系统
- [[概念/数字员工（Digital Employee Pattern）|数字员工模式（Digital Employee Pattern）]] — 多任务并发 Agent 架构
- [[概念/MCP 代码执行模式（Code Execution with MCP）|MCP 代码执行模式]] — 将 MCP 工具以代码 API 呈现，实现高效上下文利用
- [[概念/多Agent编排模式（Multi-Agent Orchestration Patterns）|多Agent编排模式]] — 五种核心协调模式与实现指南
- [[概念/Agent安全蓝图（Agent Safety Blueprint）|Agent 安全蓝图]] — 身份/沙箱/对抗防御三层安全架构
- [[概念/Agent评估（Agent Evaluation）|Agent 评估（Agent Evaluation）]] — 三种评分器、四类 Agent 评估方法与 8 步路线图

## 知识地图 Knowledge Map

<!-- 这里可以放 Dataview 查询，动态列出所有页面 -->

```dataview
TABLE type, file.tags, created, updated
FROM "wiki"
SORT updated DESC
```

## 状态 Status

- **已处理来源**: 48
- **实体页面**: 13
- **概念页面**: 29
- **上次 Lint**: 未执行
