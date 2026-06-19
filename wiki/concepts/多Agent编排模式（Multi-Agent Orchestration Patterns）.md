---
title: "多Agent编排模式（Multi-Agent Orchestration Patterns）"
tags: [concept, multi-agent, orchestration, architecture, pattern, status/seedling]
aliases: [Multi-Agent Orchestration, 多Agent编排, 编排模式, Agent协调模式]
created: 2026-06-13
updated: 2026-06-13
type: concept
sources:
  - azure-agent-orchestration-patterns.md
  - anthropic-multi-agent-research-system.md
  - google-cloud-multi-agent-system.md
---

# 多Agent编排模式（Multi-Agent Orchestration Patterns）

## 定义

多Agent编排模式是协调**多个专业 Agent** 协同解决复杂问题的**架构模式目录**。当单 Agent 因提示词复杂度、工具过载或安全边界限制无法可靠完成任务时，多 Agent 编排成为必要选择。

## 复杂度层级选择

在采用多 Agent 编排前，先评估是否真的需要：

| 层级 | 描述 | 适用场景 |
|------|------|---------|
| **直接模型调用** | 单次 LLM 调用，无 Agent 逻辑，无工具 | 分类、摘要、翻译等单步任务 |
| **单 Agent + 工具** | 一个 Agent 推理+选择工具/API/知识源 | 大多企业用例如订单查询。更易调试和测试 |
| **多 Agent 编排** | 多个专业 Agent 协调，Orchestrator 或对等协议管理 | 跨领域问题、独立安全边界、并行专业化收益 |

> 使用能满足需求的最低复杂度层级。

## 五种核心编排模式

### 1. 顺序编排（Sequential）

**别名**：Pipeline、Prompt Chaining、Linear Delegation

Agent 以预定义的线性顺序链式处理，每个 Agent 处理上一个的输出。

**适用场景**：
- 具有清晰线性依赖的多阶段流程
- 数据转换管线，每阶段为下一阶段增加特定价值
- 渐进式优化：起草→审查→润色
- 无法并行化的阶段

**避免场景**：
- 可"尴尬并行"的任务
- 单 Agent 即可完成
- 需要 Agent 协作而非交接
- 需要基于中间结果动态路由

**典型例子**：律所合同生成 — 模板选择 → 条款定制 → 合规审查 → 风险评估

### 2. 并发编排（Concurrent）

**别名**：Parallel、Fan-out/Fan-in、Scatter-Gather、Map-Reduce

多个 Agent 同时在**同一任务**上独立分析，结果聚合。

**适用场景**：
- 多种独立视角贡献同一问题（头脑风暴、集成推理、投票决策）
- 时间敏感场景，并行降低延迟

**避免场景**：
- Agent 需要彼此成果顺序依赖
- 需要确定性、可重现的结果
- 资源约束使并行不可行
- 无清晰冲突解决策略

**聚合策略**：投票/多数规则（分类）、加权合并（评分）、LLM 综合摘要（调和矛盾）

**典型例子**：股票分析 — 基本面分析 + 技术分析 + 情感分析 + ESG 分析 四 Agent 并行

### 3. 群聊编排（Group Chat）

**别名**：Roundtable、Collaborative、Multiagent Debate、Council

多个 Agent 在**共享会话线程**中协作讨论，聊天管理器控制流程。Agent 通常为**只读**模式（不使用工具更改外部系统）。

**适用场景**：
- 创意头脑风暴
- 需要辩论和共识的决策
- 迭代式 Maker-Checker 验证循环（创建→评估→反馈→迭代）
- 合规审查、质量审核需多专家视角

**避免场景**：
- 基本任务委派或线性管线即可
- 实时处理不允许讨论开销
- 聊天管理器无法客观判断完成

**重要限制**：建议不超过 3 个 Agent，防失控。

**Maker-Checker 循环**（Evaluator-Optimizer / Critic Loop）：
- Maker 创建/提出方案
- Checker 按定义标准评估
- 不达标则反馈回 Maker 修改
- 循环直至批准或达到最大迭代数
- 需清晰验收标准、迭代上限、兜底策略（升级到人）

**典型例子**：城市公园规划 — 社区参与 Agent + 环境规划 Agent + 预算运营 Agent 辩论

### 4. 交接编排（Handoff）

**别名**：Routing、Triage、Transfer、Dispatch、Delegation

Agent **动态委派**任务给更合适的专业 Agent，一次只有一个 Agent 活跃。

**适用场景**：
- 任务最优 Agent 无法预先确定
- 专业要求在运行中才浮现
- 多领域问题需不同专家逐一出场

**避免场景**：
- 从初始输入即可确定 Agent（此时用确定性路由）
- 路由决策可基于规则
- 容易陷入无限传递循环

**典型例子**：电信 CRM — 分流 Agent → 网络技术支持 / 财务结算 / 人工客服

### 5. Magentic 编排

**别名**：Dynamic Orchestration、Task-Ledger-based、Adaptive Planning

面向**开放式复杂问题**——管理器 Agent 动态构建和优化**任务台账（Task Ledger）**，专业 Agent 使用工具对外部系统做更改。

**核心流程**：管理器 Agent 与专业 Agent 协作构建任务台账 → 持续迭代/回溯/委派 → 完善计划后执行 → 管理器定期检查进度并调整

**适用场景**：
- 没有预定解决方案路径的复杂/开放式用例
- 需要多专业 Agent 输入才能制定有效方案
- 需要生成完整计划供人工审查
- Agent 使用工具与外部系统交互

**避免场景**：
- 确定性路径即可解决
- 低复杂度
- 时间敏感（Magentic 关注方案构建，非速度优化）

**与群聊的区别**：Agent 使用工具改变外部系统，而非仅用知识库达成结论。

**典型例子**：SRE 事故响应 — 诊断 Agent + 基础设施 Agent + 通信 Agent + 回滚 Agent，管理器动态调整排查方向

---

## 模式对比总表

| 模式 | 协调方式 | 路由方式 | 最佳场景 | 主要风险 |
|------|---------|---------|---------|---------|
| **顺序** | 线性管线 | 确定性预定义顺序 | 有清晰阶段依赖的逐步流程 | 早期失败传播；无并行 |
| **并发** | 并行管线 | 确定性或动态选择 | 多视角独立分析；延迟敏感 | 结果冲突需解决；资源密集 |
| **群聊** | 会话式 | 聊天管理器控制轮次 | 共识构建头脑风暴；Maker-Checker | 会话循环难控；Agent≤3个 |
| **交接** | 动态委派 | Agent 决定何时转移控制 | 运行中浮现最佳专家 | 无限交接循环；路径不可预测 |
| **Magentic** | 编制-构建-执行 | 管理器动态分配和重排 | 无预定路径的开放式问题 | 收敛慢；模糊目标时停滞 |

---

## 实现注意事项

### 上下文与状态管理
- 多 Agent 编排中上下文窗口增长迅速——每个 Agent 添加自身推理、工具结果和中间输出
- 使用 **Compaction**（摘要/选择性剪枝）在 Agent 间压缩上下文
- 持久化状态到外部存储而非仅内存中

### 可靠性
- 实现超时和重试机制
- 优雅降级——一个 Agent 失败不影响整体
- 验证 Agent 输出后再传给下一 Agent
- 断路器模式保护 Agent 依赖
- 计算隔离——Agent 间不共享单点故障
- 使用检查点从中断恢复

### 安全
- Agent 间认证与安全网络
- **最小权限原则**——每个 Agent 只获得所需权限
- 安全裁剪（Security Trimming）——确保 Agent 不返回用户无权访问的数据
- 在用户输入、工具调用、工具响应和最终输出多处应用安全护栏

### 成本优化
- **为每个 Agent 分配合适模型**——分类/提取等任务可用小模型
- 监控每个 Agent 的 Token 消耗
- Agent 间应用上下文压缩

### 可观测性
- 为所有 Agent 操作和交接埋点
- 跟踪每个 Agent 的性能和资源指标
- 多 Agent 工作流使用 LLM-as-Judge 评估（非精确匹配断言）

### 常见反模式
- 用复杂模式解决本可用简单模式的问题
- 增加没有意义专业化的 Agent
- 并发 Agent 间共享可变状态
- 对非确定性流程使用确定性模式（反之亦然）
- 选择并发编排时忽略资源约束

### 组合模式
- 应用的不同阶段可使用不同模式
- 例如：初始数据处理用顺序编排 → 并行分析任务用并发编排

---

## Anthropic 多 Agent 研究系统实战经验

### 架构：Orchestrator-Worker

- **主导 Agent（Lead）**：分析查询、制定策略、生成子 Agent、综合结果
- **子 Agent（Subagent）**：并行使用搜索工具收集信息，使用交错思考（Interleaved Thinking）评估结果
- **引文 Agent**：处理文档定位具体引用位置
- 主导 Agent 将研究计划保存到 Memory，以支持 200K token 以上的长上下文

### 关键数据

- 多 Agent 系统（Opus 4 主导 + Sonnet 4 子 Agent）比单 Agent Opus 4 性能提升 **90.2%**
- BrowseComp 评估中：Token 使用量解释 **80%** 的性能差异（3 因素共解释 95%）
- 多 Agent 系统消耗约 **15×** 聊天交互的 Token
- 并行工具调用最高可减少 **90%** 的研究时间

### 8 条提示词工程原则

1. **像 Agent 一样思考** — 构建仿真环境，逐步观察 Agent 行为
2. **教编排者如何委派** — 为子 Agent 提供：目标、输出格式、工具/来源指引、任务边界
3. **按查询复杂度分配资源** — 简单事实查询：1 Agent 3-10 次调用；复杂研究：10+ 子 Agent
4. **工具设计至关重要** — 每个工具有明确用途和清晰描述。坏描述会让 Agent 完全走错路
5. **让 Agent 自我改进** — Claude 4 模型是优秀的提示工程师。工具测试 Agent 重写工具描述后任务完成时间减少 **40%**
6. **先广后窄** — 先短宽查询，评估后再逐渐聚焦（像人类专家一样）
7. **引导思考过程** — Extended Thinking 作为可控草稿纸
8. **并行工具调用** — 3-5 子 Agent 并行 + 子 Agent 内部 3+ 工具并行

### Agent 评估

- **从小样本开始**：20 个查询即可发现重大变化（30%→80%），不要等到构建大规模 Eval
- **LLM-as-Judge**：单次 LLM 调用 + 单一提示输出 0.0-1.0 分数 + 通过/失败——最一致的方法
- **人工评估**：发现自动化遗漏的边缘案例（幻觉回答、来源选择偏见）
- **最终状态评估**：对修改状态的 Agent，评估最终状态而非每步过程

### 生产部署挑战

- **状态化与错误累积**：Agent 长时间运行维护状态。构建恢复能力（让 Agent 知道工具失败了，让它自适应）
- **Rainbow 部署**：逐步转移流量，避免打断运行中的 Agent
- **同步执行瓶颈**：主导 Agent 等待子 Agent 完成造成阻塞——异步执行是未来方向
- **子 Agent 输出到文件系统**：最小化"传话游戏"——子 Agent 将成果写入外部系统，传递轻量引用

---

## 与知识库的联系

- [[概念/Agent架构设计模式|Agent 架构设计模式]] — 多 Agent 编排是架构模式的最高复杂度层级
- [[概念/上下文工程（Context Engineering）|上下文工程]] — 多 Agent 间上下文压缩与管理
- [[概念/Agent可观测性|Agent 可观测性]] — 多 Agent 系统的跟踪与评估
- [[概念/Agent-Memory体系|Agent-Memory 体系]] — 子 Agent 记忆隔离与持久化
- [[概念/Agent运行框架（Harness）|Agent 运行框架（Harness）]] — 多 Agent 运行时的基础设施
- [[概念/数字员工（Digital Employee Pattern）|数字员工模式]] — CORPGEN 的多任务并发编排
- [[概念/工具设计法则（Tool Design Principles）|工具设计法则]] — 多 Agent 系统的工具设计
