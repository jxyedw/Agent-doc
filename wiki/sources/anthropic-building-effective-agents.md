---
title: "Building Effective AI Agents"
tags: [source, anthropic, agent, workflow, architecture]
author: "Anthropic (Erik S. & Barry Zhang)"
url: "https://www.anthropic.com/engineering/building-effective-agents"
created: 2026-06-06
updated: 2026-06-07
type: source
---

# Building Effective AI Agents

> **核心主题**：Anthropic 对构建有效 AI Agent 的权威指南——Workflows vs Agents 的区分，5 种核心 Workflow 模式，以及 Agent 设计的三项原则。
> **目标读者**：所有 Agent 开发者、架构师。

## 核心区分：Workflows vs Agents

| | Workflows | Agents |
|---|---|---|
| 控制流 | 预定义代码路径 | LLM 动态自控 |
| 驱动者 | 开发者 | 模型 |
| 适用场景 | 定义明确的任务 | 开放、模糊的任务 |

**黄金法则**：找到最简单的方案，仅当数据证明有必要时才增加复杂度。

## 5 种核心 Workflow 模式

### 1. Prompt Chaining（提示链）
任务分解为顺序步骤，每步处理上一步输出。可加入程序化检查点（"gate"）。
- **适用**：可清晰拆分为固定子任务的任务
- **例子**：生成营销文案→翻译→检查

### 2. Routing（路由）
分类输入并导向专门的下游处理。
- **适用**：有明确分类的不同任务
- **例子**：客服分流（退货/技术/咨询）；简单问题走小模型，困难走大模型

### 3. Parallelization（并行化）
- **Sectioning（分块）**：任务拆为独立子任务并行执行
- **Voting（投票）**：同一任务多次执行取多样输出
- **适用**：多角度审查、内容安全检测

### 4. Orchestrator-Workers（编排器-工作者）
中央 LLM 动态分解任务、分发给工作者、合成结果。**子任务非预定义**。
- **适用**：不能预判子任务的复杂场景
- **例子**：编码 Agent 需改动多个文件

### 5. Evaluator-Optimizer（评估器-优化器）
一个 LLM 生成，另一个评估反馈，循环迭代。
- **适用**：有明确评估标准的迭代任务
- **例子**：文学翻译、复杂搜索

## Agent 设计三项原则

1. **保持简单**（Simplicity）
2. **优先透明**（Transparency）— 明确展示规划步骤
3. **精心设计 ACI**（Agent-Computer Interface）— 投入与 HCI 同等的精力做工具文档和测试

## 工具设计（ACI）

- 给模型足够的 token 来"思考"
- 格式靠近模型在互联网上见过的自然格式
- 避免格式"开销"（如行数计数、JSON 转义）
- **Poka-yoke**（防错）设计：修改参数使模型更难犯错
- 投入与 HCI 同等精力做 ACI（Agent-Computer Interface）

## 关联的概念

- [[概念/Agent架构设计模式|Agent 架构设计模式]] — 本文的核心模式全集
- [[概念/Agent长任务方法论|Agent 长任务方法论]] — Workflow 模式与长任务治理互补
- [[概念/AI产品化三元框架|AI 产品化三元框架]] — 何时该用 Agent 的决策补充
- [[概念/Agent可观测性|Agent 可观测性]] — 透明性原则的工程实现
