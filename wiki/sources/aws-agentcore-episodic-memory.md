---
title: "Build agents to learn from experiences — Amazon Bedrock AgentCore Episodic Memory"
tags: [source, aws, bedrock, memory, agentcore, episodic-memory]
author: "Jiarong Jiang, Akarsha Sehwag, Mani Khanuja, Peng Shi, Anil Gurrala, Ruo Cheng (AWS)"
url: "https://aws.amazon.com/blogs/machine-learning/build-agents-to-learn-from-experiences/"
created: 2026-06-11
updated: 2026-06-11
type: source
---

# Build agents to learn from experiences — Amazon Bedrock AgentCore Episodic Memory

> **核心主题**：Amazon Bedrock AgentCore 的**情节记忆（Episodic Memory）**——Agent 如何从过去的经验中学习，记录"how"（过程）而非"what"（事实）。
> **目标读者**：Agent 记忆系统开发者、AWS Bedrock 用户、需要 Agent 具备跨会话学习能力的架构师。

## 什么是 Episodic Memory（情节记忆）

Episodic Memory 与 Semantic Memory（语义记忆）的核心区别：

| 维度 | Episodic Memory（情节记忆） | Semantic Memory（语义记忆） |
|------|---------------------------|---------------------------|
| **记录内容** | "how"——目标、推理步骤、动作、结果、反思 | "what"——事实、知识、实体属性 |
| **粒度** | 完整 episode（会话段），包含上下文 | 结构化事实条目 |
| **用途** | 从过去相似情境中学习怎么做 | 回答事实性问题 |
| **类比** | 回忆"上次解决这个bug的步骤" | 知道"这个服务的API地址是什么" |

> Episodic Memory 是对 [[概念/Agent-Memory体系|Agent-Memory 体系]] 中"情节记忆"维度的 AWS 生产级实现，补齐了记忆四类框架中的"经验"这一环。

## Episode 提取模块（Episode Extraction Module）

两阶段提取策略——从原始对话中结构化提取 episode 信息：

### Stage 1：Turn-level（轮次级别）

| 字段 | 说明 |
|------|------|
| **Turn Situation** | 本轮对话所处的场景描述 |
| **Intent** | 本轮用户意图 |
| **Action** | Agent 执行的动作 |
| **Thought** | Agent 的推理过程 |
| **Assessment** | 对动作结果的自评估 |
| **Goal Assessment** | 本轮是否推進了整体目标 |

### Stage 2：Episode-level（片段级别）

| 字段 | 说明 |
|------|------|
| **Episode Situation** | 整个 episode 的高层场景描述 |
| **Episode Intent** | 用户在 episode 中的总体意图 |
| **Success Evaluation** | 是否成功完成任务 |
| **Evaluation Justification** | 评估的理由分析 |
| **Episode Insights** | 从该 episode 提炼的洞见 |

提取后的 episode 数据可定制输出格式，通过自定义 prompt 控制提取标准。

## 跨 Episode 反思模块（Cross-Episodic Reflection）

核心流程：**检索相似成功 episode → 分析模式 → 增强反思知识**

```
用户意图 → 语义检索 → 匹配过去相似成功 episode → 跨 episode 模式识别 → 生成/增强 Reflection Knowledge
```

### Reflection Memory Record 结构

| 字段 | 说明 |
|------|------|
| **Use Case** | 适用场景描述 |
| **Hints** | 关键洞察/提示 |
| **Confidence Scoring** | 置信度评分（0.1–1.0） |
| **Created/Updated Timestamps** | 创建和更新时间戳 |

Confidence Scoring 是 AWS 的**决策框架核心**——不是所有反思都具有同等可靠性，Agent 可以根据置信度决定是否采纳某个历史经验。

## 两种记忆检索方法

### Method 1: Episodes as ICL Exemplars（片段作为上下文示例）

通过 `retrieve_exemplars` 工具，将过去成功 episode 作为 **In-Context Learning（ICL）示例** 注入 prompt，告诉 Agent"类似情况之前是怎么做的"。

```python
# Tool: retrieve_exemplars
# Input: 用户当前会话上下文
# Output: 最相似的成功 episode 文本（作为 ICL 示例）
# 适用场景：需要严格遵循特定步骤的复杂工作流
```

### Method 2: Reflections as Guidance（反思作为指导）

通过 `retrieve_reflections` 工具，检索跨 episode 提炼的**反思知识**（hints 和 use case），而非原始 episode 文本。

```python
# Tool: retrieve_reflections
# Input: 用户当前会话上下文 + 语义相似度阈值
# Output: 匹配的 Reflection Memory Records（含 hints 和置信度）
# 适用场景：开放域任务、需要战略指导而非具体步骤
```

### 选择框架：用哪种检索方式？

| 决策条件 | 推荐方法 | 原因 |
|---------|---------|------|
| 任务有明确的规则型多步骤 | **Episodes as ICL** | 完整的行动序列作为 few-shot 示例最有效 |
| 开放域、需要战略指导 | **Reflections as Guidance** | 提炼后的 hints 比完整 episode 更有泛化性 |
| 工作流复杂且重复性高 | **Episodes as ICL** | 减少每次重新推理的开销 |
| 任务多样，每步不一定相同 | **Reflections as Guidance** | 高层次的洞察更通用 |

## 自定义覆写配置（Custom Override Configs）

AgentCore 提供了灵活的定制接口：

| 配置项 | 说明 |
|--------|------|
| **Custom Prompts** | 控制提取标准（extraction criteria）、合并规则（consolidation rules）、冲突解决（conflict resolution）、洞察生成（insight generation） |
| **Custom Model Selection** | 选择不同 LLM 处理记忆提取（可用更便宜的模型做提取，保留更强模型做推理） |
| **Namespaces** | 层级化命名空间组织 episodes 和 reflections（如 `customer-support/user/john-doe`） |

> Namespaces 设计是**生产级最佳实践**，实现多租户隔离和精细化管理。

## 性能评测：τ2-bench 基准

在零售（retail）和航空（airline）两个复杂域上评估：

### Retail 域结果

| 方法 | Pass@1 | Pass@3 |
|------|:------:|:------:|
| **Baseline（无记忆）** | 65.8% | 42.1% |
| **Cross-episode Reflection** | **77.2%** (+11.4%) | **55.7%** (+13.6%) |

### Airline 域结果

| 方法 | Pass@1 | Pass@3 |
|------|:------:|:------:|
| **Baseline（无记忆）** | 47.0% | 24.0% |
| **Episodes as ICL** | — | **43.0%** (+19.0%) |
| **Reflections as Guidance** | — | 41.0% (+17.0%) |

### 关键洞察

> **交叉反思在开放域任务中提升显著**（Retail +11.4% Pass@1），而**ICL 示例在复杂规则型工作流中更优**（Airline Episodes as ICL Pass@3 43.0% > Reflection 41.0%）。

**为什么 Retail 和 Airline 的最佳方法不同？**
- Retail 场景：商品推荐、订单处理等开放域任务，需要战略层面的指导 ⇒ **Reflection 更好**
- Airline 场景：航班改签、理赔流程等规则密集型任务，需要严格遵循操作序列 ⇒ **Episodes as ICL 更好**

## 最佳实践

| 实践 | 说明 |
|------|------|
| **何时使用 Episodic Memory** | 复杂多步任务、重复性工作流、需要从过去学习经验的场景 |
| **何时跳过** | 简单一次性问题（如问天气），记忆提取的开销不必要 |
| **Episodes 最佳场景** | 特定相似问题的精确步骤复现 |
| **Reflections 最佳场景** | 跨场景的通用战略指导 |
| **Namespace 设计** | 按 `domain/role/user` 层级隔离，避免记忆污染 |
| **模型选择策略** | 提取用轻量模型以降低成本，反思用更强模型以保证质量 |
| **Confidence 阈值** | 根据业务场景设定信心分阈值，低置信度反思可降级或丢弃 |

## 关联的概念

- [[概念/Agent-Memory体系|Agent-Memory 体系]] — 记忆评测、基准与系统实现全景，本文是其"情节记忆"维度的生产级实现
- [[概念/Agent架构设计模式|Agent 架构设计模式]] — Bedrock Agent 的整体架构，Episodic Memory 是运行时编排循环的补充
- [[Amazon Bedrock AgentCore]] — AWS 的 Agent 运行时平台，Episodic Memory 是其内置记忆能力之一

## 关联的实体

- [[Anthropic]] — 同行 Agent 记忆方案（Managed Agents 的 Session 管理）
- [[Codex]] — OpenAI 记忆方案对比（Codex 的 Compaction 机制 vs Episodic Memory）

## 附录：Episode 示例（航班延误场景）

```
Episode Situation: 用户查询已预订航班的延误情况，要求改签。
Episode Intent: 处理航班延误并提供替代方案
Success Evaluation: 成功
Evaluation Justification: 用户接受了推荐的替代航班

Episode Insights:
- 航班延误处理需要三步：先确认当前状态 → 提供可替代方案 → 告知乘客权利
- 当延误超过3小时，优先推荐最近可用的直飞航班
- 用户对餐饮券等补偿信息更关注时，优先提供补偿选项
```
