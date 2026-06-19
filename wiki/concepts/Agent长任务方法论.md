---
title: "Agent 长任务方法论"
tags: [concept, methodology, task-management, status/evergreen]
aliases: [长任务治理, Agent Long Task Methodology]
created: 2026-06-06
updated: 2026-06-10
type: concept
sources:
  - agent长任务-个人执行手册.md
  - agent长任务-团队运行手册.md
  - agent长任务-平台架构说明.md
  - agent长任务-文档设计.md
  - anthropic-long-running-agent-harness.md
---

# Agent 长任务方法论

## 定义

一套系统化的方法，用于**治理 AI Agent 在执行长时间、多会话任务时的信息流**。核心思想是：把不同性质的信息拆分到不同层，由不同的规则管理，而不是混写在一个容器里。

## 核心问题

这套方法论要解决的四个核心问题：

1. **目标漂移** — 做着做着不知道最终要交付什么
2. **上下文失序** — current context 混入大量旧背景和无关讨论
3. **错误记忆写入** — 一次性中间结论被当成长久事实
4. **无证据完成** — "感觉做完了"但找不到可验证的证据

## 体系全景

该方法论由三份文档从三个视角覆盖：

| 文档 | 视角 | 解决的核心问题 |
|---|---|---|
| [[wiki/sources/agent长任务-个人执行手册\|个人执行手册]] | 个人执行者 | 一个人怎么不丢目标、不脏记忆、不假完成 |
| [[wiki/sources/agent长任务-团队运行手册\|团队运行手册]] | 团队协作 | 多人怎么统一规则、知识、验收口径 |
| [[wiki/sources/agent长任务-平台架构说明\|平台架构说明]] | 系统设计 | 如果平台化，系统能力如何分层 |

三份文档由一份 [[wiki/sources/agent长任务-文档设计\|文档设计]] 作为元蓝图统一约束。

## 执行流程生命周期

### 开工前：先定边界，再开做

1. 写清任务目标——最终要交付什么，不交付什么
2. 写清完成标准——什么证据出现后才算完成
3. 建立 task ledger——至少有任务名、状态、下一步、证据位置
4. 明确长期记忆禁写原则——未验证、一次性、易过期的信息先不写
5. 确认当前输入材料是否足够

### 执行中：持续维持当前上下文干净

只把真正支撑当前动作的信息放进 current context：当前子任务目标、上一步已确认的内容、现在正在验证的内容、被打断后下一步从哪里接。一旦开始堆积旧结论、重复背景、无关分支，就考虑做 Compact。

### 会话变长时：做 Compact，而不是硬扛

触发条件：当前会话难以完整回看 → 同一背景信息重复出现 → 下一轮只需要少数关键事实 → 无法一句话说清"现在做到哪了"。

Compact 最低必填只保留四项：当前目标、已确认事实、未解决问题、下一步动作。可选补充：已产出内容、证据位置、禁止误读。

### 关键节点：判断是否写入 long-term memory

通过 MEMORY 写入判定三问才写，否则留在任务材料或证据中。判定不过的信息，继续留在任务文档/工作记录或证据里，不强行记忆化。

### 中断时：先封口，再离场

1. 更新 task ledger 的当前状态与下一步
2. 把中间事实整理进任务文档/工作记录
3. 产出一个可恢复的 Compact 摘要
4. 标记最新 evidence chain 所在位置

### 完成前：先验收证据，再宣布完成

逐项检查：目标已覆盖 → 交付物已存在 → 关键判断有来源或验证 → 未完成项已列出 → 风险已显式暴露。

## 恢复任务读取顺序

恢复长任务时，严格按以下固定顺序读取，避免一上来就陷入噪声：

1. **TASK_LEDGER**：先看目标、状态、下一步、证据位置
2. **最新 COMPACT**：用四项必填摘要恢复方向
3. **任务文档/工作记录**：补中间事实、过程记录和待验证项
4. **最终交付物或半成品**：确认已经产出了什么
5. **最新 evidence chain**：确认哪些事实已被验证
6. **必要的原始输入材料**：只补当前步骤真正需要的部分
7. **聊天或操作历史**：仅在前面仍无法恢复时再回看

## 核心模型

### 信息分层模型（个人五层）

由低到高，稳定性递增：

current context → Compact → task ledger → evidence chain → long-term memory

详见 [[概念/信息分层模型|信息分层模型]]。

### 平台六层模型（系统视角）

current context → Compact → Wiki → task ledger → evidence chain → long-term memory

### 团队五职责位

Rule Owner → Task Steward → Memory Approver → Wiki Maintainer → Evidence Reviewer

## MEMORY 写入判定三问

写入 long-term memory 前，必须通过三问判定。**任意一问回答"否"，都先不写**：

1. **持久性问题**：这条信息在下一个会话之外，未来仍然大概率有效吗？
2. **验证性问题**：这条信息是否已经被证据、规则或重复实践验证，而不是一次性猜测？
3. **成本性问题**：不写入 long-term memory，未来是否会重复付出明显恢复成本？

### 判定逻辑

| 判定维度 | 通过条件 | 不通过的处理 |
|---|---|---|
| 持久性 | 信息在当前任务结束后仍成立 | 留在任务材料，不升格 |
| 验证性 | 有明确来源、测试结果或重复经验支撑 | 留在 Compact 或证据，标注"待验证" |
| 成本性 | 不写会导致未来明显重复工作 | 写入任务文档/工作记录，暂不升级为长期记忆 |

## 团队最低职责映射规则

小团队可兼任，但至少满足以下硬性约束：

- `AGENTS.md` 必须有唯一 Rule Owner
- 团队必须有默认的 Memory Approver，写入 `AGENTS.md`
- 每个任务的 `TASK_LEDGER.md` 条目必须有唯一 Task Steward
- 每个任务的 `TASK_LEDGER.md` 条目必须明确 Wiki Maintainer
- 每个任务的 `TASK_LEDGER.md` 条目必须明确 Evidence Reviewer

同一人可以同时承担多个职责，但不能出现"谁都可以改、谁都不用负责"的空白状态。

### 兼任约束细则

- Rule Owner 是团队常设职责，记录在 `AGENTS.md`
- Memory Approver 默认是团队常设职责，记录在 `AGENTS.md`；例外可在 `TASK_LEDGER.md` 中用 `memory_approver_override` 覆盖
- Task Steward、Wiki Maintainer、Evidence Reviewer 必须按任务显式指定，并记录在 `TASK_LEDGER.md` 对应条目中
- `memory_approver_override` 为空时，默认回退到 `AGENTS.md` 中定义的团队默认 Memory Approver

## 失控信号与纠偏

### 1. 目标漂移

**表现**：一直在做事，但越来越说不清最终要交付什么；新增动作越来越多，和原目标关联越来越弱。
**纠偏**：立即回到 task ledger，重写 objective、current_step、next_step；删掉与当前目标无关的动作，必要时拆成新任务。

### 2. 上下文污染

**表现**：current context 里混入大量旧背景、无关讨论、重复解释；每次续接都要重讲一遍任务背景。
**纠偏**：停止继续堆对话；产出一个新的 Compact，只保留续接必需信息；中间事实优先移回任务文档/工作记录；原始证据移回证据位置。

### 3. Compact 失真

**表现**：压缩后只剩结论，没有依据；推测被写成事实，导致后续方向偏掉。
**纠偏**：为每条结论补一个来源或验证状态；把"已确认"和"待验证"分开写；无法确认的内容降级为问题，不继续当事实使用。

### 4. 记忆滥写

**表现**：把一次性任务细节写进 long-term memory；没验证过的偏好或判断被当成长期规则。
**纠偏**：重新过一遍 MEMORY 写入判定三问；不满足条件的内容移回任务文档/工作记录、Compact 或证据记录。

### 5. 假完成

**表现**：说"已经好了"，但找不到交付物、测试结果或明确证据；任务状态标记 done，但下一位自己根本无法确认完成度。
**纠偏**：暂时取消 done 状态；依据完成前证据检查表补齐缺口；无法补证的部分明确标记为未完成或待人工确认。

## 禁区清单

### 个人执行禁区

1. 不要把 current context 当成长期知识库
2. 不要把 Compact 当成最终事实来源
3. 不要把 long-term memory 写成"什么都记一点"的杂物箱
4. 不要跳过 task ledger，直接靠聊天历史恢复任务
5. 不要在没有 evidence chain 的情况下宣布完成
6. 不要把团队制度、审批机制、平台架构细节混进个人执行手册

### 团队运行禁区

1. 不要把原始聊天、会议片段、外部摘抄直接当作团队知识
2. 不要在没有批准和留痕的情况下写入 long-term memory
3. 不要跳过 Wiki 结构化整理，直接把 raw sources 升格为长期记忆
4. 不要在没有 evidence chain 的情况下宣布任务完成
5. 不要把存储引擎、召回服务、TTL、provenance 等平台底层设计展开为团队运行手册主线内容
6. 不要把个人操作习惯、单人技巧清单混入团队治理规范

## 冲突处理流程

当 Wiki 或 long-term memory 出现冲突信息时，按以下流程处理：

1. **暂停**：停止继续引用冲突条目作为确定事实
2. **回溯**：回到 raw sources 和最近可验证证据
3. **裁决**：由 Wiki Maintainer 和 Memory Approver 共同判断哪条信息有效
4. **更新**：更新 Wiki 的当前结论，并记录冲突说明
5. **同步**：如涉及长期记忆，同步执行修订、删除或降级

### 处理原则

- **无法确认真伪时**：优先降级为"待确认"，不要强行定论
- **回写必须同步**：冲突解决后的回写必须同步到实际引用入口，避免旧版本继续被使用

## TTL 与冲突检测机制

### TTL 三种到期动作

平台内可复用信息必须带 TTL。TTL 不等于自动删除，平台至少支持三种到期动作：

| 到期动作 | 含义 |
|---|---|
| **invalidate** | 标记失效，不再默认读取 |
| **review_required** | 继续保留，但读取前提示待复核 |
| **downgrade** | 从当前层降级到更低层（如长期记忆 → Wiki 或归档区） |

### 冲突检测三类模式

平台至少要检测三类冲突，按以下顺序判定：

1. **内容冲突**：两条记录表达相反结论
2. **作用域冲突**：低 scope 结论试图覆盖高 scope 约束，或跨项目误复用
3. **时效冲突**：旧记录试图覆盖新记录，或已过期记录仍被高优先级读取

**最小判定顺序**：比较 scope 是否一致 → 比较 provenance 是否可信可回溯 → 比较验证状态和更新时间 → 决定覆盖、并存待裁决还是降级退回。

## 最小落地路径

### 个人最小五步（零基础起步）

1. 为每个长任务建立一个 TASK_LEDGER 条目
2. 每次中断前产出一个 Compact 摘要
3. 只对通过 MEMORY 判定三问的信息写入 long-term memory
4. 每次恢复时按固定读取顺序进入任务
5. 每次宣布完成前，先过完成前证据检查表

做到这五步，已能显著降低长任务中的丢目标、乱记忆和假完成问题。

### 团队最小七步（最低治理配置）

1. 指定五个职责位，允许兼任但不得缺位
2. 建立并维护一个有效的 `AGENTS.md`
3. 建立并维护一个可恢复的 `TASK_LEDGER.md`
4. 把 raw sources 和 Wiki 分开管理
5. 为 long-term memory 增加批准和留痕机制
6. 为每个长任务建立 evidence chain 验收检查表
7. 固定执行周期性清理和冲突修订

### 平台最小三阶段

- **第一阶段：文件化闭环** — 用文件实现六层逻辑边界，先明确"信息写在哪里、何时读、如何回写"，不要求复杂服务
- **第二阶段：受控编排** — 任务启动时自动读取与组装、Compact 自动生成、证据链最小自动采集、基于 scope/TTL/provenance 的写入校验
- **第三阶段：冲突治理** — 跨层冲突检测、长期记忆审批流或规则引擎、过期提醒与降级复核、审计视图与回写历史

## AGENTS.md 与 Wiki 模板速查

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

### Wiki 页面最小模板

```markdown
# <知识主题>

## 结论
- <当前团队可引用的结构化结论>

## 适用范围
- <结论适用于哪些场景，不适用于哪些场景>

## 来源
- <raw sources 链接或路径>

## 最近核验
- 时间：<日期>
- 责任人：<姓名或角色>

## 备注
- <冲突说明、待确认项、更新提示>
```

## 工程实践模式

### 模式一：SupervisorAgent + 专业工具

来自 Troubleshooter 系统的工程实践（详见 [[wiki/sources/溪石-llm-agent-troubleshooter|用 LLM Agent 重构告警排查流程]]）：

- **SupervisorAgent**：一个编排 Agent 持有 4 个 `@Tool`，运行 ReAct 推理循环
- **动态策略组装**：按 (service, alert_type) 从数据库匹配指令，未匹配用兜底策略
- **工具超时隔离**：独立线程池 + Future.get(timeout)，超时降级不中断流程

### 模式二：验证循环（Validation Loop）

```
SupervisorAgent 产出 → 独立验收 Agent 检查 → 不通过则反馈重试 → 最多 2 次 → 通过
```

- 格式校验（零 LLM 调用，毫秒级）
- 内容质量审查（独立 Agent 检查结论明确性和证据充分性）
- 多工具交叉验证（不同工具结果相互印证）

### 模式三：指纹知识库匹配

告警事件的 5 维指纹（服务名 + 告警类型 + 错误模式 + 指标名 + 错误摘要）→ 32 位 MD5 → 匹配历史结论 → 秒级复用。这是一种 [[概念/Compact|Compact]] 机制的工程实现。

## Anthropic 长周期 Agent 工程实践

Anthropic 在其官方博客中分享了构建长周期 Agent 的工程实践经验（参见 [[wiki/sources/anthropic-long-running-agent-harness|Effective Harnesses for Long-Running Agents]]），这套方案与现有的长任务方法论高度互补。

### 1. 核心问题

长周期 Agent 的核心挑战在于：**Agent 必须工作在多段离散的会话中，每段新会话对之前发生的事没有记忆**。类比于软件项目由轮班工程师完成，每班新来的工程师对上一班次发生的事情毫无记忆。

即使有 [[概念/Compact|Compact]] 机制，模型仍可能出现两种典型失败：
- **一次做太多**：试图在一个会话中一次性完成整个项目，导致上下文耗尽、功能半实现、无文档
- **过早宣布完成**：后续 Agent 看到进展后直接宣告项目已完成

### 2. 双代理方案（Initializer + Coding）

**Initializer Agent**（首次会话专用）：
- 使用专门的 prompt，要求设置完整环境
- 创建 `init.sh` 脚本（启动开发服务器）
- 创建 `claude-progress.txt`（进展日志）
- 创建初始 git commit
- 生成 **Feature List JSON 文件**（200+ features，均标记 `"passes": false`）

**Coding Agent**（后续每次会话）：
- 每次专注于一个 feature
- 结束时提交 git commit + 更新 progress 文件
- 保持环境干净状态（clean state）

两个 Agent 的区别仅在于初始 user prompt 不同，底层 system prompt、工具集和 Agent harness 完全一致。

### 3. Feature List 管理

JSON 格式，每个 feature 包含 category、description、steps（验证步骤）、passes（布尔值）：

```json
{
  "category": "functional",
  "description": "New chat button creates a fresh conversation",
  "steps": [
    "Navigate to main interface",
    "Click the 'New Chat' button",
    "Verify a new conversation is created",
    "Check that chat area shows welcome state",
    "Verify conversation appears in sidebar"
  ],
  "passes": false
}
```

关键设计决策：
- 初始清单包含 **200+ features**，全部初始化为 `passes: false`
- Coding Agent 只能修改 `passes` 字段，不得删除或修改 feature 定义
- 使用强指令约束：*"It is unacceptable to remove or edit tests because this could lead to missing or buggy functionality"*
- **JSON 比 Markdown 更不易被模型意外修改**，是经过实验验证的更可靠格式

### 4. 增量进度策略

- Coding Agent **每次只做一个 feature**，从根本上解决"一次做太多"的问题
- 结束时强制 git commit + progress 摘要写入
- 下个 session 开始时可通过 `git revert` 恢复工作状态
- 效率提升：Agent 不再需要猜测之前发生了什么

### 5. 测试与验证

- 未显式提示时，Claude 倾向于标记 feature 完成但不做端到端测试
- 解决方案：提供 **Puppeteer MCP** 做浏览器自动化测试
- 提示 Agent **像人类用户一样**做端到端测试（点击、输入、验证交互结果）
- 局限性：Claude 无法通过 Puppeteer MCP 看到浏览器原生 alert 弹窗

### 6. 每次会话的标准启动流程

每次 Coding Agent 会话按以下固定流程启动：

1. `pwd` — 确认工作目录
2. 读取 git logs 和 progress 文件 — 了解最新进展
3. 读取 feature list 文件 — 选择最高优先级未完成 feature
4. 运行 `init.sh` 启动开发服务器
5. 执行基本端到端测试 — 确保应用没有被破坏
6. 开始新 feature 实现

这套流程节省了大量 token，因为 Agent 不需要自己摸索如何运行和测试应用。

### 7. 四种失败模式及解决方案

| 问题 | Initializer Agent 行为 | Coding Agent 行为 |
|------|----------------------|-------------------|
| Agent 过早宣布整个项目完成 | 设置 feature list JSON 文件 | 每次读取 feature list，选一个开始 |
| Agent 留下有 bug 或无记录的代码 | 写初始 git repo 和 progress notes | 读取 progress + git log，先跑基本测试；结束时 git commit + progress update |
| Agent 过早把 feature 标记为完成 | 设置 feature list | 自验证所有 features，只有仔细测试后才标记 passing |
| Agent 花费时间理解如何运行应用 | 写 `init.sh` 启动脚本 | 每次先读 `init.sh` |

### 8. 与现有概念的连接

- **SupervisorAgent 模式**：Anthropic 的 Initializer + Coding 双 Agent 模式是 [[概念/Agent架构设计模式|SupervisorAgent（Orchestrator-Workers）]] 的另一种具体实现——由 Initializer 做环境初始化编排，Coding Agent 做具体执行
- **验证循环**：每次 session 启动时的基本测试 + feature 完成时的端到端测试，对应 [[概念/Agent架构设计模式|Evaluator-Optimizer 模式]] 的工程实例
- **证据链**：git commit + progress file + feature list 共同构成完成证据链，是 [[概念/Evidence-Chain|Evidence Chain（证据链）]] 的具体实现
- **Compact**：Anthropic 的 compaction 机制与长任务方法论中的 [[概念/Compact|Compact（上下文压缩）]] 概念互补——Compaction 处理上下文压缩，工程实践解决跨会话接续

## 与 LLM Wiki 的关系

这两套方法论高度互补：

| 维度 | Agent 长任务方法论 | LLM Wiki |
|---|---|---|
| 焦点 | **任务执行**的信息流治理 | **知识组织**的结构化积累 |
| 核心概念 | Current Context, Compact, Task Ledger, Evidence Chain | raw sources, wiki pages, index, schema |
| 解决的问题 | 长任务失控、假完成 | 知识碎片化、检索困难 |
| 互补点 | 它的 Task Ledger 是 LLM Wiki 的"任务管理"维度；它的 Wiki 层对应 LLM Wiki 的 wiki/ 目录 |

**结合使用**：用 Task Ledger 管理任务状态和证据链，用 LLM Wiki 管理知识沉淀和交叉引用。

## 应用场景

- 个人使用 Cursor/Claude Code 进行长代码任务
- 团队协作使用 Agent 进行多日多阶段的研发任务
- 设计 Agent 平台或运行时框架
- 建立团队知识治理体系

## 相关概念

- [[概念/信息分层模型|信息分层模型]] — 方法论的理论基石
- [[概念/Task-Ledger|Task Ledger（任务台账）]] — 恢复方向的主入口
- [[概念/Evidence-Chain|Evidence Chain（证据链）]] — 完成判断的硬标准
- [[概念/Compact|Compact（上下文压缩）]] — 跨会话续接的关键
- [[概念/LLM-Wiki-Pattern|LLM Wiki Pattern]] — 互补的知识管理方法论
- [[概念/Agent-Memory体系|Agent-Memory 体系]] — 长期记忆系统评估，与长任务治理互补
- [[概念/Agent可观测性|Agent 可观测性]] — 长任务治理需要可观测性支撑
- [[概念/AI产品化三元框架|AI 产品化三元框架]] — 企业级 Agent 需要上下文/权限/责任
- [[概念/Agent架构设计模式|Agent 架构设计模式]] — SupervisorAgent = Orchestrator-Workers；验证循环 = Evaluator-Optimizer
- [[Memex]] — 个人知识管理的原始愿景
