---
title: "Choose a Design Pattern for Your Agentic AI System"
tags: [source, google-cloud, design-pattern, architecture, multi-agent]
author: "Google Cloud Architecture Center (Samantha He et al.)"
url: "https://docs.cloud.google.com/architecture/choose-design-pattern-agentic-ai-system"
created: 2026-06-08
updated: 2026-06-10
type: source
---

# Choose a Design Pattern for Your Agentic AI System

> **核心主题**：Google Cloud Architecture Center 的 Agent 设计模式选择指南——涵盖单 Agent、多 Agent 的 10+ 种模式，按工作负载特征提供选择矩阵。
> **目标读者**：Agent 架构师、技术决策者。

## 设计流程三步法

1. **定义需求**：任务特征、延迟/性能、成本、人工介入需求
2. **审查模式**：了解所有可用模式
3. **选择模式**：基于工作负载特征匹配

## 模式全景

### 单 Agent 系统
最基础的模式——一个 AI 模型 + 一组工具 + 系统提示词。优先选择，复杂度不够再升级。

### 多 Agent 模式（9 种）

| 模式 | 核心机制 | 模型编排 | 最佳场景 |
|------|---------|---------|---------|
| **Sequential（顺序）** | 预定义线性顺序，前一个输出是后一个输入 | 否（硬编码） | 数据处理流水线 |
| **Parallel（并行）** | 多个子 Agent 同时独立执行，结果汇总 | 否（硬编码） | 多源数据收集、多角度评估 |
| **Loop（循环）** | 重复执行直到满足终止条件 | 否（硬编码） | 监控轮询、持续检查 |
| **Review & Critique（审查批评）** | 生成 Agent + 批评 Agent 评估 | 否（硬编码） | 代码审查、内容安全审核 |
| **Iterative Refinement（迭代优化）** | 循环中逐步改进输出 | 否（硬编码） | 写作、复杂生成 |
| **Coordinator（协调器）** | 中央 Agent 动态路由到专业 Agent | **是** | 客服分流 |
| **Hierarchical Task Decomposition（层级分解）** | 多层分解复杂任务 | **是** | 复杂研究项目 |
| **Swarm（群体）** | 全对全通信，协作迭代 | 无中央协调 | 创意设计、多角度辩论 |
| **Custom Logic（自定义逻辑）** | 代码实现的条件分支和混合模式 | 混合 | 复杂业务流程 |

> 注：Review & Critique ≈ Evaluator-Optimizer；Coordinator ≈ Manager 模式；Iterative Refinement 是 Loop 的子模式

### 交叉模式

| 模式 | 说明 | 适用场景 |
|------|------|---------|
| **ReAct** | Thought → Action → Observation 循环 | 动态规划任务 |
| **Human-in-the-loop** | 预定义检查点等待人工介入 | 高风险操作、敏感文档 |
| **Custom Logic** | 代码实现的混合模式 | 不满足标准模式的特殊场景 |

## 模式选择矩阵

| 工作负载特征 | 推荐模式 |
|-------------|---------|
| 刚性、预定义顺序流程 | Sequential |
| 可并行执行的独立子任务 | Parallel |
| 需要迭代改进的生成任务 | Iterative Refinement / Loop |
| 多步骤+外部工具的结构化任务 | 单 Agent（起步） |
| 需要动态路由到专业 Agent | Coordinator |
| 模糊、开放、需多层分解 | Hierarchical Task Decomposition |
| 需多角度辩论创意 | Swarm |
| 需独立验证步骤 | Review & Critique |
| 需动态规划和适应 | ReAct |
| 高安全/合规需求 | Human-in-the-loop |
| 混合模式/特殊流程 | Custom Logic |

## 关联的概念

- [[概念/Agent架构设计模式|Agent 架构设计模式]] — 本文是模式目录的核心补充，9 种多 Agent 模式 + 选择矩阵
- [[概念/Agent长任务方法论|Agent 长任务方法论]] — Sequential/Iterative Refinement 模式对应长任务治理策略
- [[概念/AI产品化三元框架|AI 产品化三元框架]] — Human-in-the-loop 对应"责任"维度
- [[概念/Agent可观测性|Agent 可观测性]] — Review & Critique 模式需要可观测性支撑
