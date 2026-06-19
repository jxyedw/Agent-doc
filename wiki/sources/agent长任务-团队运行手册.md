---
title: "Agent 长任务方法论：团队运行手册"
tags: [source, methodology, team]
created: 2026-06-06
updated: 2026-06-06
type: source
---

# Agent 长任务方法论：团队运行手册

> **核心问题**：团队如何建立统一的 Agent 长任务运行规则，解决规则不一致、知识沉淀失序、长期记忆滥写、跨人恢复困难、验收无证据。
> **目标读者**：团队负责人、技术负责人、需建立统一协作规则的团队。

## 核心主张

团队长任务先失控的通常不是执行能力，而是**治理边界**。不同人记法不同、写法不同、验收口径不同，最终导致同一任务在不同会话里被重复理解、重复返工。

## 五个职责位

| 职责 | 负责 | 默认建议 |
|---|---|---|
| **Rule Owner**（规则维护人） | 维护 AGENTS.md，定义协作规则 | 技术负责人 |
| **Task Steward**（台账维护人） | 维护 TASK_LEDGER.md，确保任务可恢复 | 项目负责人 |
| **Memory Approver**（记忆批准人） | 批准 long-term memory 写入 | 知识治理负责人 |
| **Wiki Maintainer**（Wiki 维护人） | 整理 raw sources 为结构化 Wiki | 领域 owner |
| **Evidence Reviewer**（验收责任人） | 审核 evidence chain 是否支撑完成 | 验收人/技术负责人 |

## 团队治理五件套

1. `AGENTS.md` — 团队规则入口
2. `TASK_LEDGER.md` — 任务状态索引
3. Wiki 知识页集合 — 结构化知识
4. 长期记忆审批记录 — 写入留痕
5. Evidence chain / 验收检查记录 — 完成证明

## 知识流转路径

```
raw sources → Wiki → 任务引用 → long-term memory（需审批）
```

默认路径必须先过 Wiki，禁止 raw sources 直接写入长期记忆。

## 关联的概念

- [[概念/Agent长任务方法论|Agent 长任务方法论]] — 所属体系
- [[概念/Task-Ledger|Task Ledger（任务台账）]] — 核心工具
- [[概念/Evidence-Chain|Evidence Chain（证据链）]] — 验收标准
- [[概念/信息分层模型|信息分层模型]] — 理论基础
- [[概念/LLM-Wiki-Pattern|LLM Wiki Pattern]] — 本知识库也在实践类似模式
