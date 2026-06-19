---
title: "How We Built Our Multi-Agent Research System"
tags: [source, anthropic, multi-agent, research, production]
created: 2026-06-13
updated: 2026-06-13
type: source
---

# How We Built Our Multi-Agent Research System

> **作者**: Jeremy Hadfield, Barry Zhang, Kenneth Lien, Florian Scholz, Jeremy Fox, Daniel Ford / **Anthropic**
> **核心主题**: Anthropic 内部如何构建多 Agent 系统来执行大规模 Research 任务，涵盖架构设计、Agent 编排、Prompt 工程原则、评估方法及生产化可靠性。

## 为什么选择多 Agent 做 Research

- **开放性问题的特性**: 步骤无法预先确定，需要动态规划和探索
- **压缩（Compression）**: 子 Agent 并行从海量语料中提炼见解，实现信息压缩
- **核心论断**: "Once intelligence reaches a threshold, multi-agent systems become a vital way to scale performance" — 一旦智能达到某个阈值，多 Agent 系统就成为扩展性能的关键手段
- **人类社会类比**: 个体在 10 万年间并没有变得更聪明，但集体智能却呈指数级增长

## 定量数据（关键）

| 指标 | 数据 |
|---|---|
| 多 Agent 系统 vs. 单 Agent | 多 Agent（Opus 4 Lead + Sonnet 4 Subagents）在内部 Research Eval 上**高出单 Agent Opus 4 达 90.2%** |
| BrowseComp 性能方差解释 | **三个因素解释 95% 的方差**: Token 用量（80%）、Tool Call 次数、模型选择 |
| Token 消耗对比 | 多 Agent 系统约为 Chat 的 **15x**，单 Agent 约为 Chat 的 **4x** |
| 模型升级 vs. Token 预算 | 升级到 Sonnet 4 带来的性能增益 > 在 Sonnet 3.7 上翻倍 Token 预算 |
| 并行 Tool Call | 复杂查询的 Research 时间**最多减少 90%** |
| Tool 测试 Agent 优化 | 改善 Tool 人体工程学后**任务完成时间减少 40%** |

## 架构设计：Orchestrator-Worker 模式

- **Lead Agent（编排者）**: 负责规划、创建子 Agent（Subagent）、综合汇总结果
- **Subagents（工作者）**: 并行执行 Web 搜索，使用交错思考（Interleaved Thinking）评估 Tool 返回结果
- **CitationAgent**: 专门处理文档以定位引用位置
- **Memory 持久化**: Lead 将执行计划保存到 Memory 中，突破 200K Token 上下文窗口限制
- **输出到文件系统（Appendix）**: Subagent 将工作结果写回到文件系统，传递轻量引用而非完整内容 —— 最大程度减少"传话游戏（Game of Telephone）"，防止信息丢失，降低 Token 开销

## 8 条 Prompt 工程原则

### 1. Think Like Your Agents（像你的 Agent 一样思考）
- 构建模拟（Simulation），逐步观察 Agent 执行过程
- 理解 Agent 在每个步骤看到的上下文，发现 Prompt 中的盲点

### 2. Teach the Orchestrator How to Delegate（教会编排者如何委派）
- 委派时需提供：**目标（Objective）**、**输出格式（Output Format）**、**可用工具/数据源（Tools/Sources）**、**任务边界（Task Boundaries）**
- 清晰的委派指令是 Subagent 正确执行的前提

### 3. Scale Effort to Query Complexity（按查询复杂度扩展算力）
- 在 Prompt 中嵌入**扩展规则（Scaling Rules）**：
  - 简单查询：1 个 Agent，3-10 次 Tool Call
  - 复杂查询：10+ 个 Subagent 并行工作
- 让 Agent 自行判断任务复杂度并分配相应资源

### 4. Tool Design and Selection Are Critical（工具设计与选择至关重要）
- 每个 Tool 应有**明确的目的**
- 提供**清晰的描述（Description）**
- 写入**显式的启发式规则（Explicit Heuristics）**—— 什么情况下使用、什么情况下不用
- Tool 选型直接影响 Agent 的行为质量

### 5. Let Agents Improve Themselves（让 Agent 自我改进）
- Claude 4 系列模型是**优秀的 Prompt 工程师**
- 可以让 Agent 自行编写和优化 Tool 描述、Prompt 指令
- 这一能力极大地加速了迭代过程

### 6. Start Wide, Then Narrow Down（先宽后窄）
- 先用**短而宽泛的查询（Short, Broad Queries）** 进行初步探索
- 然后逐步**缩小范围（Narrow Down）**，深入具体方向
- 避免了过早聚焦导致遗漏关键信息

### 7. Guide the Thinking Process（引导思考过程）
- 扩展思考（Extended Thinking）作为**可控的草稿板（Controllable Scratchpad）**
- 利用思考过程引导 Agent 的分析推理路径，而非完全自由发挥

### 8. Parallel Tool Calling Transforms Speed and Performance（并行 Tool Call 带来速度和性能的质变）
- 同时启动 **3-5 个 Subagent** 进行并行探索
- 每个 Subagent 内部**再并行使用 3+ 个 Tool**
- 这是实现 90% 时间缩减的核心手段

## 评估方法论

### 分阶段评估
- **立即开始评估**：即使只有 20 个样本（Small Sample），早期变更的影响非常显著（30% → 80%）
- 早期快速迭代的收益最高

### LLM-as-Judge
- **方案**：单次 LLM 调用 + 单条 Prompt，打分 0.0-1.0 加上 Pass/Fail
- **稳定性**：这是最一致的评估方式
- **五项评分维度**：
  1. **Factual Accuracy**（事实准确性）
  2. **Citation Accuracy**（引用准确性）
  3. **Completeness**（完整性）
  4. **Source Quality**（来源质量）
  5. **Tool Efficiency**（工具效率）

### 人工评估的重要性
- **自动化评估无法捕捉的问题**：幻觉答案、系统故障、来源选择偏差
- 必须配合人工审查来发现这些深层问题

### 端到端评估
- 对于会变更状态的 Agent，必须进行**端到端状态评估（End-State Evaluation）**

## 生产化可靠性

- **Agent 是有状态的，错误会累积**：必须具备恢复能力（Resume Capability）
- **错误处理策略**：AI 自适应 + 重试逻辑 + 定期检查点（Checkpoint）三者结合
- **Rainbow Deployment（彩虹部署）**：逐步迁移流量，避免中断正在运行的 Agent
- **同步执行瓶颈**：Lead Agent 需要等待 Subagent 完成，同步等待是主要的性能瓶颈
- **全链路生产追踪（Full Production Tracing）**：用于调试 Agent 决策模式和行为路径

## 关联的概念

- [[Anthropic]]
- [[概念/Agent架构设计模式]]
- [[概念/多Agent编排模式]]
- [[概念/上下文工程]]
- [[概念/Agent可观测性]]
- [[概念/长任务方法论]]
