---
title: "CORPGEN advances AI agents for real work — Digital Employees"
tags: [source, microsoft, agent, memory, multi-task, architecture]
author: "Microsoft Research (Office of the CTO + MAIDAP), contributors: Charlotte Siska, Manuel Raúl Meléndez Luján, Anthony Twum-Barimah, Mauricio Velazco"
url: "https://www.microsoft.com/en-us/research/articles/corpgen-advances-ai-agents-for-real-work/"
created: 2026-06-11
updated: 2026-06-11
type: source
---

# CORPGEN advances AI agents for real work — Digital Employees

> **核心主题**：Microsoft Research 提出的 CORPGEN 框架——Digital Employees（数字员工），解决真实工作场景中多任务并发管理的核心挑战。Multi-Horizon Task Environments (MHTE) 评测体系揭示了现有 Agent 在并发任务下的系统性退化，而 CORPGEN 通过分层规划、隔离子代理、分级记忆架构与经验学习四大机制实现 **3.5x 提升**。
> **目标读者**：Agent 架构师、多任务系统设计者、企业 Agent 平台开发者。

## 核心问题：Benchmark 与现实之间的鸿沟

现今的 Agent benchmark 一次只测一个任务（single task at a time），但真实职场需要同时管理数十个互相依赖的任务。**Multi-Horizon Task Environments (MHTEs)** 应运而生——新的评测场景要求 Agent 在一个 **5 小时 session** 内同时管理多个复杂任务，每个任务包含 **10-30 个依赖步骤**。

### MHTE 暴露的四个致命弱点

1. **Memory fills up** — 记忆空间被大量中间状态填满
2. **Cross-task interference** — 不同任务的信息互相污染
3. **Complex dependency webs** — 任务依赖形成复杂网络，而非简单序列
4. **Every action cycle requires reprioritization** — 每步都需要重新排序优先级

### 基线退化数据

| 并发任务数 | 完成率 |
|:---------:|:------:|
| 12 tasks | 16.7% |
| 46 tasks | **8.7%** |

所有系统在任务数从 12 升至 46 时，完成率从 16.7% 暴跌至 8.7%——这是针对 ALL systems 的系统性退化。

## CORPGEN 架构：Digital Employees

### 核心设计理念

CORPGEN 的 Agent 被设计为 **Digital Employees**——拥有持久身份（persistent identities）、角色专属 expertise、真实工作排程的 LLM 驱动 AI 智能体。通过 GUI 自动化（**UFO2**）操控 Microsoft Office 应用。

### 三阶段工作日

```
┌─────────────────────────────────────────────────────┐
│ Day Init (开工)                                      │
│ 加载记忆 + 制定当日计划                                │
├─────────────────────────────────────────────────────┤
│ Execution Cycles (执行循环)                           │
│ ReAct 循环，50+ 交叉任务交错执行                        │
├─────────────────────────────────────────────────────┤
│ Day End (收工)                                       │
│ 反思 → 整理 → 写入长期记忆                              │
└─────────────────────────────────────────────────────┘
```

### 四大并发任务执行机制

#### 1. Hierarchical Planning（分层规划）
```
Strategic Objectives (战略目标)
        ↓
  Tactical Plans (战术计划)
        ↓
Operational Actions (操作动作)
```

#### 2. Isolated Subagents（隔离子代理）
每个子代理运行在 **隔离上下文** 中，防止跨任务污染（cross-task contamination）。不同任务的信息不会相互干扰。

#### 3. Tiered Memory Architecture（分级记忆架构）

| 层级 | 说明 | 技术 |
|------|------|------|
| **Working Memory** | 当前任务的短期工作记忆 | Context window |
| **Structured Long-Term Memory** | 结构化长期记忆 | 持久化存储 |
| **Semantic Memory** | 语义记忆（概念性知识） | **Mem0** |

> Mem0 作为语义记忆层——与 [[概念/Agent-Memory体系|Agent-Memory 体系]] 中介绍的 Mem0 系统一致，基于提取→更新 pipeline，将交互历史转化为结构化的知识单元。CORPGEN 将其大规模引入多 Agent 并发场景。

#### 4. Adaptive Summarization（自适应摘要）
压缩常规观测日志，同时保留关键信息。避免"记忆被无关细节填充"的问题。

## Experiential Learning（经验学习）——最大增益来源

这是 CORPGEN 中 **带来最大效果提升** 的机制。

- 存储已完成任务的执行记录
- 在遇到结构相似的新任务时**复用**历史经验
- 效果：完成率从 **8.7% 提升至 15.2%**

| 配置 | 46 任务完成率 |
|------|:------------:|
| CORPGEN 无经验学习 | 8.7% |
| CORPGEN + 经验学习 | **15.2%** |

## 协作机制：Multi-Employee Async Communication

- 多 Agent 间通过 **Email 和 Teams** 进行异步通信
- **没有共享的内部状态**（NO shared internal state）——每个 Agent 保持独立
- 当通信链路故障时（如 Email 错误），Agent 自动**切换备用信道**（reroute through alternate channels）

## 评测方法论的关键发现

### CORPGEN 与 Baseline 对比（46 任务场景）

| 系统 | 完成率 |
|------|:------:|
| CORPGEN | **15.2%** |
| Baselines（最优） | 4.3% |
| **提升倍数** | **~3.5x** |

### 评测方法论的启示

| 评测方法 | 与人工判断一致率 |
|----------|:--------------:|
| 输出文件审查（Output file inspection） | **90%** |
| 截图评估（Screenshot-based） | 仅 **40%** |

> **关键启示**：评测方法选择会严重影响结论。输出文件级别审查比截图级别评估可靠得多（90% vs 40% 人类一致率）。

## 核心启示

> **Memory and retrieval, not just raw model capability, may be the key bottleneck for real-world agent work.**
>
> 记忆与检索能力——而非单纯的模型能力——可能是真实世界 Agent 工作的关键瓶颈。

## 关联的概念

- [[概念/Agent-Memory体系|Agent-Memory 体系]] — CORPGEN 的 tiered memory 架构（Working Memory → Long-Term Memory → Semantic Memory via Mem0）
- [[概念/Agent架构设计模式|Agent 架构设计模式]] — Hierarchical Planning + Isolated Subagents 是 Orchestrator-Workers 模式的复杂场景实现
- [[概念/Agent长任务方法论|Agent 长任务方法论]] — MHTE 的 10-30 步任务链直接对应长任务的 Work Breakdown Structure
- [[概念/语义层|语义层]] — Mem0 的结构化内存组织与语义层的知识抽象逻辑相似
- [[概念/Agent可观测性|Agent 可观测性]] — Adaptive Summarization 和 reflection 日志是可观测性的关键组件
- [[概念/Compact|Compact（上下文压缩）]] — Adaptive Summarization 是 Compact 原理在 Agent 执行中的应用

## 关联的实体

- [[Microsoft Research]] — CORPGEN 的研究团队
