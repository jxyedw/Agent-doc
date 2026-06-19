---
title: "Task Ledger（任务台账）"
tags: [concept, task-management, status/evergreen]
aliases: [任务台账, TASK_LEDGER, 任务账本]
created: 2026-06-06
updated: 2026-06-06
type: concept
sources:
  - agent长任务-个人执行手册.md
  - agent长任务-平台架构说明.md
  - agent长任务-团队运行手册.md
---

# Task Ledger（任务台账）

## 定义

任务台账是 **恢复长任务的主入口** —— 它告诉你任务目标、当前状态、最后一步做到哪里、下一步应该做什么、证据放在哪里。恢复任务时，**先看 task ledger，而不是先翻聊天记录**。

## 核心作用

- 跟踪任务目标、阶段、状态、下一步、证据位置
- 为中断恢复提供标准化入口
- 串联各层引用关系（指向 Compact、Wiki、证据链），但不复制全文

## 最小字段

| 字段 | 说明 |
|---|---|
| task_id | 任务唯一标识 |
| title | 任务名称 |
| objective | 任务目标 |
| owner | 当前执行者 |
| status | todo / doing / blocked / review / done / canceled |
| current_step | 当前正在做什么 |
| next_step | 下一步动作 |
| inputs | 关键输入材料 |
| output_target | 目标交付物路径 |
| evidence_links | 证据位置 |
| updated_at | 最近更新时间 |
| risks | 已知风险或未决问题 |

## 状态机

```
todo → doing → review → done
          ↓         ↓
       blocked   canceled
```

- `review`：产出已形成，正等待证据补齐或最终复核
- `canceled`：被明确取消，不是暂时卡住
- `blocked`：因外部依赖无法继续

## 团队扩展字段

团队版 task ledger 额外包含：

- task_steward — 台账维护人
- wiki_maintainer — Wiki 维护人
- evidence_reviewer — 验收责任人
- memory_approver_override — 默认批准人覆盖
- acceptance_decision — 验收结论（通过/补证/退回）
- wiki_refs — 关联 Wiki 页面

## 平台版字段模板

平台版 task ledger 在个人最小字段和团队扩展字段基础上，增加以下引用字段：

| 字段 | 说明 |
|---|---|
| done_definition | 完成标准摘要 |
| compact_ref | 最新 Compact 引用 |
| wiki_refs | 关联 Wiki 页面列表 |
| memory_refs | 相关长期记忆条目列表 |
| evidence_refs | 关键证据条目列表 |

完整平台版字段结构：

```
- task_id: <任务编号>
- goal: <任务目标>
- status: <todo|doing|blocked|review|done|canceled>
- next_step: <下一步动作>
- done_definition: <完成标准摘要>
- compact_ref: <最新 Compact 引用>
- wiki_refs:
  - <相关 Wiki 页面>
- memory_refs:
  - <相关长期记忆条目>
- evidence_refs:
  - <关键证据条目>
- updated_at: <最后更新时间>
```

## 使用规则

- **中断前**：更新状态和下一步
- **恢复时**：第一顺位读取（先于 Compact 和聊天记录）
- **关闭时**：更新为 done 或 canceled，保留索引用于追溯
- **不得替代**：保存大段分析、完整产出文档、领域知识

### 恢复读取顺序

恢复长任务时，task ledger 是第一顺位读取入口。完整读取顺序如下：

1. **TASK_LEDGER**：先看目标、状态、下一步、证据位置
2. **最新 COMPACT**：用四项必填摘要恢复方向
3. **任务文档/工作记录**：补中间事实、过程记录和待验证项
4. **最终交付物或半成品**：确认已经产出了什么
5. **最新 evidence chain**：确认哪些事实已被验证
6. **必要的原始输入材料**：只补当前步骤真正需要的部分
7. **聊天或操作历史**：仅在前面仍无法恢复时再回看

> task ledger 负责提供恢复方向的主入口；Compact 紧随其后提供续接方向。

## 与 AGENTS.md 的配合

AGENTS.md 维护团队统一的 Agent 协作规则。它与 task ledger 的分工如下：

- `AGENTS.md` 定义**全局规则**：协作口径、验证要求、禁区、默认角色分工
- `TASK_LEDGER.md` 定义**任务级信息**：每个任务的目标、状态、责任人、引用索引
- task ledger 中的 `memory_approver_override` 可覆盖 AGENTS.md 的默认 Memory Approver，为空时回退到 AGENTS.md 的定义
- Task Steward、Wiki Maintainer、Evidence Reviewer 必须按任务在 TASK_LEDGER.md 中显式指定

### AGENTS.md 最小维护模板

```markdown
## 适用范围
- <本规则适用于哪些任务、目录或团队>

## 团队协作规则
- <统一写作口径、验证要求、禁区>

## 角色分工
- Rule Owner: <姓名或角色>
- Memory Approver: <姓名或角色>

## 默认任务职责分配（可被 TASK_LEDGER 覆盖）
- Task Steward: <默认角色>
- Wiki Maintainer: <默认角色>
- Evidence Reviewer: <默认角色>

## 更新规则
- 生效日期：<日期>
- 最近更新人：<姓名>
- 更新触发条件：<何时必须更新>
```

## 相关概念

- [[概念/Evidence-Chain|Evidence Chain（证据链）]] — 完成判断的配套机制
- [[概念/Compact|Compact（上下文压缩）]] — 恢复时的第二读取顺序
- [[概念/信息分层模型|信息分层模型]] — Task Ledger 所在层级
- [[概念/Agent长任务方法论|Agent 长任务方法论]] — 所属体系
- [[概念/LLM-Wiki-Pattern|LLM Wiki Pattern]] — 本知识库用的知识管理方法
