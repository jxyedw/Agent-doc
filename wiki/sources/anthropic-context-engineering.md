---
title: "Effective Context Engineering for AI Agents"
tags: [source, anthropic, context-engineering, prompt-engineering, agent]
author: "Anthropic Applied AI team (Prithvi Rajasekaran, Ethan Dixon, Carly Ryan, Jeremy Hadfield, with Rafi Ayub, Hannah Moran, Cal Rueb, Connor Jennings)"
created: 2026-06-11
updated: 2026-06-11
type: source
---

# Effective Context Engineering for AI Agents

> **核心主题**：Anthropic Applied AI 团队系统阐述 Context Engineering 的概念——作为 Prompt Engineering 的自然演进，核心在于每次推理时策划和维持最优的 token 集合，而非单纯编写提示词。本文提出三大长周期上下文管理技术，以及引导、检索、渐进披露等工程策略。
> **目标读者**：Agent 开发者、Prompt Engineer、LLM 应用架构师。

## Context Engineering 的定位

**核心论点**：Context Engineering 是 Prompt Engineering 的自然演进。Prompt Engineering 关注如何撰写和组织 LLM 指令，而 Context Engineering 关注**策划和维护每一次推理时传入 LLM 的全部 token**——包括系统指令、工具定义、MCP 配置、外部数据、消息历史。关键区别在于 Context Engineering 是**迭代式**的，每次推理都需要重新策划。

```mermaid
flowchart LR
    subgraph "Prompt Engineering"
        A[撰写指令]
        B[组织结构]
    end
    subgraph "Context Engineering"
        C[策划全部 Tokens]
        D[维护上下文质量]
        E[迭代优化每次推理]
    end
    Prompt --> Context
```

## 为什么 Context Engineering 至关重要

### Context Rot（上下文腐烂）

随着 token 数量增长，模型准确回忆信息的能力下降——这是 Needle-in-a-Haystack 实验反复证实的现象。不是模型"变笨了"，而是注意力机制在大量 token 中被稀释。

### Attention Budget（注意力预算）

类似人类工作记忆的有限容量，LLM 也有有限的注意力资源。Transformer 架构中，n 个 token 产生 n² 对 pairwise 关系，注意力被"拉薄"。

### Position Encoding 的退化

位置编码插值（Position Encoding Interpolation）虽然可以处理更长的序列，但存在性能退化——位置信息越远越模糊，远端 token 的定位和召回质量下降。

### 核心原则

> **"Context must be treated as a finite resource with diminishing marginal returns."**
> **"Find the smallest set of high-signal tokens that maximize the likelihood of your desired outcome."**

## 有效 Context 的解剖

**目标**：找到最小的高信号 token 集合，最大化期望输出。

### 系统提示（System Prompts）——"正确高度"

系统提示需要在**脆弱的硬编码逻辑**和**模糊的通用指导**之间找到平衡：

| 太具体（脆弱） | Goldilocks Zone | 太模糊 |
|------|------|------|
| 硬编码每条规则 | 具体到能引导，灵活到能启发式 | "做正确的事情" |
| 无法适应新场景 | 可根据情况判断 | 缺乏实质性指导 |
| 频繁失效需修改 | 基于失败模式增补 | 不提供有用约束 |

**最佳实践**：
- 使用 XML 标签或 Markdown 标题划分段落
- 从最小集开始，观察失败模式后逐步补充
- 不让单一 prompt 负所有责任——结合 tools、MCP 外部数据来分担

### Tools（工具定义）

**关键原则**："If a human engineer can't definitively say which tool to use, an AI agent can't do better."

这意味着——如果工具定义不够清晰，人类都无法判断调用哪个工具，那么 AI 模型更做不到。

**常见失败模式**：过度膨胀的工具集（bloated tool sets）。工具之间应当：
- **自包含**：每个工具功能边界清晰
- **最小重叠**：避免两个工具可处理同一场景
- **参数明确**：输入参数的范围和用途一目了然

### Examples（示例）

与其堆砌大量边缘用例，不如精选**多样化且规范化**的典型示例。质量远胜数量。

## Context Retrieval 与 Agentic Search

### Just-in-Time Context（即时上下文策略）

Agent 维护轻量级标识符（文件路径、查询语句、Web 链接），在运行时通过工具动态加载数据，而非将全部上下文一次性放入。

### Claude Code 的工程实践

- 编写**精准的目标查询**（targeted queries）而非模糊搜索
- 存储搜索结果以备后续使用（避免重复查询）
- 使用 `head`/`tail` 分析大量数据，而不加载完整对象
- **CLAUDE.md** 文件在启动时放入上下文
- **glob/grep** 工具用于即时检索（just-in-time retrieval）

### Progressive Disclosure（渐进披露）

Agent 层层递进地建立理解——先获取概要，再深入细节，最后综合结论。这种策略避免了在早期阶段加载不必要的上下文。

### Hybrid Strategy（混合策略）

部分数据预先检索（upfront），加上自主探索（autonomous exploration）的裁量权。Agent 自行决定何时需要更多数据、如何获取。

## 长周期任务（Long-Horizon Tasks）的三个上下文管理技术

### 1. Compaction（压缩）

当对话接近上下文窗口上限时，**将已有对话压缩为摘要**，然后重新启动新会话。

**保留的内容**：
- 架构决策（architectural decisions）
- 未解决的 Bug（unresolved bugs）
- 实现细节（implementation details）

**丢弃的内容**：
- 冗余的工具输出（redundant tool outputs）
- 重复的消息/中间结果

**低垂果实**：清除工具调用结果（Tool Result Clearing）——最近已作为上下文管理功能推出。

**调优策略**：
1. 先最大化召回（maximize recall）——确保压缩不丢失关键信息
2. 再优化精度（improve precision）——减少不必要的上下文

### 2. Structured Note-Taking（结构化笔记 / Agentic Memory）

Agent 定期将笔记持久化到上下文窗口外部，在后续推理中再次加载。

**实践方式**：
- 类似 Claude Code 的 to-do list 和 NOTES.md 文件
- Agent 主动维护外部笔记

**Claude Playing Pokemon 示例**：
- 跨越数千步游戏进程维护精确的统计数据（tallies）
- 追踪游戏目标（objectives）
- 绘制地图（maps）
- 记录已解锁的能力和成就（achievements）
- 经过上下文重置（context reset）后，Agent 读取自己的笔记继续执行数小时的游戏序列

**Memory Tool**：Sonnet 4.5 发布时推出的 Memory 工具已在 Claude Developer Platform 上进入公开测试版。

### 3. Sub-Agent Architectures（子 Agent 架构）

**核心思路**：专门化的子 Agent 各自维护干净的上下文窗口，聚焦特定任务。

```
主 Agent（协调器）
├── 规划高层次目标
├── 维护全局计划
│
├── 子 Agent A（搜索）
│   ├── 探索大量数据（数万 token）
│   └── 返回压缩摘要（1,000-2,000 token）
│
├── 子 Agent B（验证）
│   ├── 验证结果
│   └── 报告发现
│
└── 子 Agent C（实施）
    ├── 执行具体操作
    └── 回传结果
```

**关键优势**：
- **关注点分离**：子 Agent 探索，主导 Agent 综合
- **上下文隔离**：子 Agent 的上下文膨胀不影响主导 Agent
- **控制信息密度**：子 Agent 返回 1,000-2,000 token 的高密度摘要

Anthropic 的实验表明，多 Agent 研究系统对比单 Agent 在长周期复杂任务上有显著提升。

## 关键引语与核心洞察

| 引语 | 核心含义 |
|------|---------|
| "Context must be treated as a finite resource with diminishing marginal returns" | 上下文是有限的，超出某个点后增益递减 |
| "Find the smallest set of high-signal tokens that maximize the likelihood of your desired outcome" | 最大信号/最小 token 比 |
| "Smarter models require less prescriptive engineering" | 更智能的模型需要的工程约束更少——工具和方法应随之调整 |
| "If a human engineer can't definitively say which tool to use, an AI agent can't do better" | 工具边界必须清晰到人类可判断 |

## 关联的实体与概念

- [[Anthropic]] — 本文的发布方，Claude 模型和 Claude Code 的开发者
- [[上下文工程]] — Context Engineering 作为系统方法论的定位
- [[概念/Agent运行框架（Harness）|Agent 运行框架（Harness）]] — Harness 中的 Context Management 是 Context Engineering 的关键实现层，包括 compaction、context trimming、工具调用结果清理
- [[概念/Agent长任务方法论|Agent 长任务方法论]] — Compaction、Agentic Memory、Sub-Agent 架构与长任务治理深度融合
- [[概念/Agent-Memory体系|Agent-Memory 体系]] — Structured Note-Taking 是 Agent Memory 体系的工作记忆层；Memory Tool 是显式记忆接口
- [[概念/Compact|Compact]] — Compaction 的技术实现参照 Compact 模式
- [[概念/Agent架构设计模式|Agent 架构设计模式]] — Sub-Agent 架构是 Orchestrator-Workers 模式的进化形态

## 本文对现有知识库的补充

本文的独特价值在于系统性地将关注点从"如何写 prompt"转移到"如何策划整个上下文生命周期"，与 [[wiki/sources/anthropic-building-effective-agents|Building Effective AI Agents]] 从 Workflow 角度、[[wiki/sources/anthropic-effective-harnesses|Effective Harnesses for Long-Running Agents]] 从双 Agent 角度形成三篇互补的 Anthropic Agent 方法论文献。
