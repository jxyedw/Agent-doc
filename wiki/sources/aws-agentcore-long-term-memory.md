---
title: "Building Smarter AI Agents — AgentCore Long-Term Memory Deep Dive"
tags: [source, aws, bedrock, memory, agentcore, long-term-memory]
author: "Akarsha Sehwag, Jiarong Jiang, Jay Lopez-Braus, Dani Mitchell, Peng Shi (AWS)"
url: "https://aws.amazon.com/blogs/machine-learning/building-smarter-ai-agents-agentcore-long-term-memory-deep-dive/"
created: 2026-06-11
updated: 2026-06-11
type: source
---

# Building Smarter AI Agents — AgentCore Long-Term Memory Deep Dive

> **核心主题**：Amazon Bedrock AgentCore 长期记忆体系的完整解读——语义记忆、用户偏好、摘要记忆三大策略及其生产级实现。
> **目标读者**：Agent 记忆系统架构师、AWS Bedrock 开发者、需要为 Agent 配置跨会话记忆的工程团队。

## 三大内置记忆策略

AgentCore 提供**三种记忆策略**，分别解决不同的记忆需求：

### 1. Semantic Memory（语义记忆）

提取**事实和知识类信息**，以键值对形式存储。

```
提取：用户 → 对话 → LLM 提取事实 → 向量存储
检索：用户 → 查询 → 语义相似度搜索 → 返回相关事实
```

典型示例：
- "客户的公司在 California 有 500 名员工"
- "项目截止日期为 2026-12-31"
- "用户偏好使用 PostgreSQL 而不是 MySQL"

### 2. User Preferences（用户偏好记忆）

捕获用户的**显式和隐式偏好**，并且按类别归类。

```yaml
记忆条目:
  content: "Prefers Python"
  categories: ["programming", "code-style"]
  来源: 用户显式声明
  置信度: high
```

| 类型 | 示例 | 来源 |
|------|------|------|
| **显式偏好** | "我更喜欢用 Python 写脚本" | 用户直接声明 |
| **隐式偏好** | 用户反复用 REST API 而非 GraphQL | 行为模式推断 |
| **类别标记** | `categories: ["programming", "code-style"]` | 自动归类 |

### 3. Summary Memory（摘要记忆）

用结构化 XML 格式维护**持续更新的对话叙事**，带话题标签。

```xml
<summary>
  <topic name="project-setup">
    <detail>用户正在搭建一个新的微服务项目</detail>
    <detail>选择了 Express.js + TypeScript 技术栈</detail>
    <timestamp>2026-01-15T10:30:00Z</timestamp>
  </topic>
  <topic name="deployment">
    <detail>计划使用 AWS ECS 部署</detail>
    <detail>需要配置 CI/CD pipeline</detail>
    <timestamp>2026-01-15T11:00:00Z</timestamp>
  </topic>
</summary>
```

Summary Memory 类比人类笔记——不断追加新的信息而非替换，保持完整叙事线索。

## 记忆合并管线（Memory Consolidation Pipeline）

AgentCore 的**核心决策框架**——每次对话后触发的三阶段处理流程：

```
新对话 → 1. 检索（Retrieval） → 2. 智能处理 → 3. 向量存储更新 → 完成
```

### Stage 1: 检索（Retrieval）

- 从同一 Namespace + 同一 Memory Strategy 中检索**语义上最相似的已有记忆**
- 为新记忆提供上下文背景，帮助判断"这是新的事实还是已有事实的更新？"

### Stage 2: 智能处理（Intelligent Processing）

LLM 驱动的合并决策，输出以下操作之一：

| 操作 | 含义 | 场景 |
|------|------|------|
| **ADD** | 新增记忆条目 | 全新的信息，与已有记忆不冲突 |
| **UPDATE** | 更新已有记忆 | 已有信息的修正或补充（信任最新信息） |
| **NO-OP** | 无操作 | 冗余信息、与已有记忆完全一致 |

**冲突解决策略**：当新旧信息冲突时，**优先信任最新讯息**（Recency Wins）。

### Stage 3: 向量存储更新（Vector Store Update）

- 将新记忆存入向量数据库
- 将旧版本标记为 **INVALID**（而非删除）
- 建立不可篡改的**审计追踪**（immutable audit trail）

> **INVALID 标记策略**是生产级设计的亮点——不删除数据，保留完整历史，同时确保检索时只返回有效记忆。

## 边缘情况处理

| 边缘情况 | 处理策略 |
|---------|---------|
| **乱序事件（Out-of-order Events）** | 基于时间戳排序，信任最新版本 |
| **信息冲突（Conflicting Information）** | 优先采用 Recency，保留旧版本为 INVALID |
| **记忆写入失败** | 指数退避重试（Exponential Backoff） |
| **并发更新** | 基于 Namespace + Strategy 的锁机制 |
| **记忆膨胀** | 通过合并决策（UPDATE/NO-OP）控制条目数量 |

## 自定义策略（Custom Strategies）

AgentCore 支持从"零定制"到"完全控制"的粒度：

| 策略类型 | 控制粒度 | 适用场景 |
|---------|---------|---------|
| **内置策略 + 覆写** | 使用内置提取/合并逻辑，可覆写 Prompt | 大部分场景，开箱即用 |
| **自管理策略（Self-Managed）** | 完全自定义提取、处理、存储逻辑 | 需要特殊记忆格式或业务逻辑 |
| **批量 API 直接摄入** | 跳过运行时管线，直接写入记忆库 | 离线数据迁移、初始化记忆库 |

## 性能评测

### LoCoMo 基准（长期对话理解）

| 方法 | 准确率 | 压缩率 |
|------|:-----:|:------:|
| **RAG Baseline** | 77.73% | — |
| **Semantic Memory** | 70.58% | **89%** 压缩 |

> Semantic Memory 以 11% 的精度代价换来了 89% 的数据压缩率——在 Token 成本敏感的部署场景中非常有价值。

### LongMemEval-S 基准

| 方法 | 准确率 | 压缩率 |
|------|:-----:|:------:|
| **RAG Baseline** | 75.2% | — |
| **Semantic Memory** | 73.60% | **94%** 压缩 |

### PrefEval（偏好记忆评估）

| 方法 | 准确率 | 压缩率 |
|------|:-----:|:------:|
| **RAG Baseline** | 51.0% | — |
| **Preference Memory** | **79.0%** | **68%** 压缩 |

> **关键发现**：在偏好记忆场景下，AgentCore 的 Preference Memory 不仅**大幅超越 RAG Baseline（+28%）**，同时还能压缩 68% 的数据量——这是"又好又省"的典型例证。

### PolyBench-QA（摘要记忆评估）

| 方法 | 准确率 | 压缩率 |
|------|:-----:|:------:|
| **Summarization Memory** | **83.02%** | **95%** 压缩 |

### 整体性能汇总

| 基准 | 最佳策略 | 准确率 | 相对 RAG | 压缩率 |
|------|---------|:-----:|:--------:|:------:|
| LoCoMo | Semantic Memory | 70.58% | -7.15% | 89% |
| LongMemEval-S | Semantic Memory | 73.60% | -1.60% | 94% |
| PrefEval | Preference Memory | **79.00%** | **+28.00%** | 68% |
| PolyBench-QA | Summarization Memory | **83.02%** | N/A | **95%** |

**经验法则**：
- 记忆策略在**事实提取类任务**上以少量精度（1-7%）换取了**极高的压缩率（89-95%）**
- 在**偏好场景**上，专用策略（Preference Memory）**同时提升精度和压缩率**
- 89-95% 的压缩率是规模化部署的关键——意味着可以用 1/10 的 Token 成本维持大部分记忆能力

## 生产部署实战

### 延迟基准

| 阶段 | 典型延迟 |
|------|---------|
| **记忆提取**（每轮对话） | 20-40 秒（LLM 调用） |
| **语义检索** | ~200ms |
| **多策略并行处理** | 多个提取任务可并行执行，减少总延迟 |

> 建议将记忆提取设计为**异步后处理**，不影响用户交互的实时响应。

### Namespace 设计最佳实践

```
customer-support/user/john-doe
customer-support/user/jane-smith
customer-support/agent/agent-001
```

命名空间层级设计原则：

| 层级 | 示例 | 说明 |
|------|------|------|
| L1: Domain | `customer-support` | 业务域，隔离开不同系统的记忆 |
| L2: Role | `user`, `agent` | 角色，区分不同用户类型 |
| L3: Identifier | `john-doe` | 个体标识，每个用户的独立命名空间 |

> [[概念/Agent-Memory体系|Agent-Memory 体系]] 中的 Namespace 设计与信息分层模型的隔离策略一脉相承。

## 四大记忆类型完成框架

AgentCore 的四种记忆策略共同构成了完整的 Agent 记忆体系：

| 记忆类型 | 解决问题 | 对应策略 | 类比 |
|---------|---------|---------|------|
| **Summarization（摘要）** | 上下文长度限制 | Summary Memory | 笔记 |
| **Semantic（语义）** | 事实知识存储 | Semantic Memory | 数据库 |
| **Preference（偏好）** | 个性化定制 | User Preferences | 用户画像 |
| **Episodic（情节）** | 从经验学习 | Episodic Memory（独立功能） | 经验手册 |

> 这一步补齐了 [[概念/Agent-Memory体系|Agent-Memory 体系]] 的完整拼图——从评测框架到 AWS 的生产级实现。

## 最佳实践

| 实践 | 说明 |
|------|------|
| **选择合适的记忆策略** | 事实类用 Semantic，个性类用 Preference，长上下文用 Summary |
| **Namespace 分层设计** | 按 Domain/ Role/ Identifier 层级组织，实现多租户隔离 |
| **监控合并模式** | 关注 ADD/UPDATE/NO-OP 的比例，异常模式可能表示记忆配置问题 |
| **异步处理记忆** | 提取阶段有 20-40s 延迟，应异步执行避免阻塞用户交互 |
| **多策略搭配** | 同一 Agent 可同时启用多个记忆策略，互补而非互斥 |
| **向量库容量规划** | 89-95% 压缩率下仍需预估长期存储的容量增长 |

## 关联的概念

- [[概念/Agent-Memory体系|Agent-Memory 体系]] — 记忆评测、基准与系统实现全景，本文为其 AWS 生产级实现补充
- [[概念/RAG|RAG（检索增强生成）]] — Baseline 对比方法，记忆策略在压缩率上显著优于 RAG
- [[概念/Agent架构设计模式|Agent 架构设计模式]] — Bedrock Agent 整体架构，Memory 是运行时能力的重要组成部分
- [[概念/信息分层模型|信息分层模型]] — Namespace 分层设计与信息分层思想一致
- [[概念/Compact|Compact（上下文压缩）]] — Summary Memory 的摘要压缩是 Compact 的具体实现形式
- [[Amazon Bedrock AgentCore]] — AWS Agent 运行时平台，长期记忆是核心能力之一

## 关联的实体

- [[Anthropic]] — 同行 Agent 记忆方案对比（Claude 的长上下文 vs 显式记忆管理）
- [[Codex]] — OpenAI Codex 的 Compaction 机制与 Summary Memory 的对比
