---
title: "上下文工程（Context Engineering）"
tags: [concept, context-engineering, agent, prompt-engineering, anthropic, status/evergreen]
aliases: [Context Engineering, 上下文工程, 上下文优化]
created: 2026-06-11
updated: 2026-06-11
type: concept
sources:
  - anthropic-context-engineering.md
---

# 上下文工程（Context Engineering）

## 定义

上下文工程（Context Engineering）是提示工程（Prompt Engineering）的自然演进——**不仅仅是编写提示词，而是持续策划和维护 LLM 推理时的最优 token 集合**。上下文包含系统指令、工具定义、MCP、外部数据、消息历史等所有进入上下文窗口的内容。

> "找到**最小**的一组**高信号 token**，以最大化期望结果的概率。"

与提示工程的区别：

| 维度 | 提示工程 | 上下文工程 |
|------|---------|-----------|
| 焦点 | 如何写好提示词/系统指令 | 如何策划整个上下文状态 |
| 时机 | 一次性编写 | 每次推理迭代式优化 |
| 范围 | System Prompt | System Prompt + Tools + MCP + 外部数据 + 消息历史 |
| 适用 | 一次性分类/生成任务 | 多轮推理的长周期 Agent |

## 为什么上下文工程至关重要

### 注意力预算是有限资源

LLM 基于 Transformer 架构，每个 token 需要与其他所有 token 建立注意力关系——n 个 token 产生 n² 对关系。随着上下文增长，模型的"注意力预算"被摊薄。

### 上下文腐烂（Context Rot）

[Needle-in-a-haystack 研究](https://research.trychroma.com/context-rot) 发现：随着上下文窗口 token 数增加，模型准确回忆信息的能力 **下降**。这一现象在所有模型中普遍存在，只是退化曲线不同。

> "上下文必须被视为一种具有边际收益递减的有限资源。"

### 位置编码插值的局限

模型在短序列为主的训练数据分布上形成注意力模式，位置编码插值（如 `position encoding interpolation`）虽能扩展上下文窗口，但会降低 token 位置理解的精度。

## 有效上下文的构成

### 系统提示词（System Prompt）的 "最佳高度"

在两种失败模式之间找到平衡：

| 极端 | 问题 | 正确做法 |
|------|------|---------|
| **脆弱的硬编码逻辑** | 复杂 if-else 规则 → 脆弱、维护成本高 | 足够具体以引导行为，又足够灵活以给模型启发式空间 |
| **模糊的高层指引** | 过于空泛、假设共享上下文 | 清晰直接，用 XML 标签/Markdown 标题分隔段落 |

最佳实践：
- 从最小提示开始，用最强模型测试，根据失败模式逐步补充
- 使用 `<background_information>`、`<instructions>`、`## Tool guidance` 等分区
- 收集多样化的典型示例（few-shot），而非罗列边缘情况清单

### 工具设计

> "如果人类工程师都说不清应该在什么情况下使用哪个工具，那么 AI Agent 更不可能做好。"

- 工具应自包含、健壮、意图清晰
- 输入参数描述应明确、无歧义
- 维护**最小可行工具集**——膨胀的工具集是常见失败模式
- 工具返回信息应 token 高效

### 上下文检索与 Agentic Search

**即时（Just-in-Time）上下文策略**：Agent 持有轻量级标识符（文件路径、查询语句、网页链接），在运行时通过工具动态加载数据。

- **Claude Code 模式**：写精确查询 → 存储结果 → 用 `head`/`tail` 分析大文件 → 避免将完整数据对象加载到上下文
- **渐进式披露（Progressive Disclosure）**：Agent 一层层构建理解，每一步的上下文决定下一步
- **混合策略**：部分数据预检索（速度快）+ 自主探索（灵活度高）
- **元数据信号**：文件夹层次、命名约定、时间戳都是帮助 Agent 理解信息的重要线索

## 长周期任务的三种上下文技术

### 1. Compaction（上下文压缩）

将接近上下文窗口上限的对话摘要压缩后，重新初始化新的上下文窗口。

**核心要点**：
- 保留架构决策、未解 Bug、实现细节
- 丢弃冗余工具输出或消息
- **工具结果清除**是最安全、最轻量的 Compaction 形式（已作为 Claude Developer Platform 的功能发布）
- 调优策略：先最大化召回（确保不丢失关键信息），再提高精确度（消除多余内容）

**Claude Code 实现**：将消息历史传给模型进行摘要压缩 → 压缩后上下文 + 5 个最近访问的文件继续运行。

### 2. 结构化笔记（Structured Note-taking / Agentic Memory）

Agent 定期将笔记写入上下文窗口外的持久存储，在需要时拉回上下文。

**典型实现**：
- Claude Code 的 TODO list
- 自定义 Agent 维护的 `NOTES.md`
- Anthropic 发布的 Memory Tool（public beta）

**Claude 玩 Pokémon 示例**：
- 数千游戏步骤中维护精确计数——"过去 1,234 步在 Route 1 训练，Pikachu 升了 8 级，目标 10 级"
- 自主探索地图、记住成就、记录战斗策略
- 上下文重置后读取自身笔记继续多小时的训练序列或地下城探索

### 3. 子 Agent 架构（Sub-agent Architectures）

主 Agent 持有高层计划，专业子 Agent 处理聚焦任务（干净的上下文窗口）。

- 每个子 Agent 可能深入探索（数万 token），但只返回压缩的摘要（1,000-2,000 token）
- 子 Agent 的详细搜索上下文保持隔离，不污染主 Agent
- Anthropic 的多 Agent 研究系统在复杂研究任务上显著超越单 Agent 系统

### 三种技术的选择指南

| 技术 | 最佳场景 | 特点 |
|------|---------|------|
| **Compaction** | 需要大量来回对话的任务 | 保持会话流畅性 |
| **结构化笔记** | 有清晰里程碑的迭代开发 | 最小开销的持久化 |
| **子 Agent 架构** | 复杂研究和分析 | 并行探索产生深度洞察 |

## 与知识库的联系

- [[概念/Agent运行框架（Harness）|Agent 运行框架（Harness）]] — Context Engineering 是 Harness 的核心功能之一
- [[概念/Agent-Memory体系|Agent-Memory 体系]] — Agentic memory（结构化笔记）与记忆系统互补
- [[概念/Compact|Compact]] — 上下文压缩的具体实现技术
- [[概念/Agent长任务方法论|Agent 长任务方法论]] — 长周期任务的上下文治理
- [[概念/Agent架构设计模式|Agent 架构设计模式]] — 上下文检索是 Agent 架构的关键组件
- [[概念/信息分层模型|信息分层模型]] — 上下文工程的信息分层原则
- [[概念/MCP 代码执行模式（Code Execution with MCP）|MCP 代码执行模式]] — 代码执行实现上下文工程的即时策略和渐进式披露
- [[概念/工具设计法则（Tool Design Principles）|工具设计法则]] — 工具设计是上下文工程的核心实践
