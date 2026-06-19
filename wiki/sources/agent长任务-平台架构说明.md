---
title: "Agent 长任务方法论：平台架构说明"
tags: [source, methodology, architecture]
created: 2026-06-06
updated: 2026-06-06
type: source
---

# Agent 长任务方法论：平台架构说明

> **核心问题**：如果把 Agent 长任务治理方法平台化，系统应具备哪些最小能力分层。
> **目标读者**：技术负责人、架构师、平台设计者。

## 核心主张

长任务平台的核心问题不是"存更多"，而是**分层治理**。不同性质的信息被混写到同一个容器里是失败根源。平台架构的首要目标是**把不同信息对象拆到不同层**。

## 六层模型

| 层 | 职责 | 关键元数据 |
|---|---|---|
| **Current Context** | 本轮运行时工作台 | — |
| **Compact** | 跨会话续接摘要 | scope: task |
| **Wiki** | 结构化知识页 | scope: project/team, last_reviewed_at |
| **Long-term Memory** | 高复用稳定约束 | scope: user/team, expires_at |
| **Task Ledger** | 任务状态 + 索引入口 | scope: task |
| **Evidence Chain** | 完成证明 | scope: task |

**附加受管容器**：raw sources（原始资料）和 task materials（任务材料）——不是正式层，但必须存在。

## 三大平台级约束

1. **Scope（作用域）**：每层定义作用域，不应默认向上扩大
2. **TTL（生存时间）**：每层不同策略（invalidate / review_required / downgrade）
3. **Provenance（来源追踪）**：所有回写可追溯（source_type, source_ref, derived_by, written_by, written_at, validation_status）

## 回写规则

```
Current Context → Compact（允许自动）
Current Context → Task Ledger（按模板）
Current Context → Evidence Chain（仅关键结果）
Evidence Chain → Wiki（提炼经验）
Wiki → Long-term Memory（必须审批）
```

**明确禁止**：Current Context 直写 Long-term Memory、Compact 直写 Long-term Memory、无 provenance 记录进入 Wiki 以上层。

## 关联的概念

- [[概念/信息分层模型|信息分层模型]] — 六层模型的理论基础
- [[概念/LLM-Wiki-Pattern|LLM Wiki Pattern]] — 对应的知识管理方法论
- [[概念/Task-Ledger|Task Ledger（任务台账）]] — 运行入口
- [[概念/Evidence-Chain|Evidence Chain（证据链）]] — 完成判断入口

## 与 LLM Wiki 的映射

| 本方法论 | LLM Wiki |
|---|---|
| Wiki 层 | wiki/ 目录 |
| raw sources | raw/ 目录 |
| Schema/规则 | CLAUDE.md |
| Task Ledger | 类似 task-ledger.md |
| Evidence Chain | 类似完成检查机制 |
