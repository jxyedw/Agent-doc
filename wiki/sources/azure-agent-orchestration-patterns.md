---
title: "AI Agent Orchestration Patterns - Azure Architecture Center"
tags: [source, azure, microsoft, orchestration, multi-agent]
author: "Chad Kittel, Clayton Siemens"
team: "Microsoft Azure Architecture Center"
url: "https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/agent-orchestration-patterns"
created: 2026-06-13
updated: 2026-06-13
type: source
---

# AI Agent Orchestration Patterns — Azure Architecture Center

> **核心主题**：5 种多 Agent 编排模式的全面对比，从架构决策到落地实现的完整指南。
> **目标读者**：AI 架构师、多 Agent 系统开发者、技术决策者。
> **强调原则**：从合适的复杂度起步，避免过度工程化。

## 复杂度演进路径

```
Direct Model Call → Single Agent with Tools → Multi-Agent Orchestration
```

**Multi-Agent 的核心优势**：
1. **Specialization** — 每个 Agent 聚焦单一职责，Prompt 更加专注
2. **Scalability** — 独立扩展瓶颈 Agent，无需整体重构
3. **Maintainability** — 独立开发、测试、部署，修改一个不影响其他
4. **Optimization** — 每个 Agent 可使用最适合的模型和配置

## 五种编排模式详解

### 1. Sequential（顺序/管道模式）

**别名**：Pipeline, Prompt Chaining, Linear Delegation

**工作方式**：线性顺序执行，每个 Agent 消费上一个 Agent 的输出结果，流程和路由完全预定。

**适用场景**：
- 具有明确线性依赖关系的多阶段任务
- 数据转换管道（Data Transformation Pipelines）
- 渐进式精炼流程（Draft → Review → Polish）

**避免场景**：
- 可并行执行的任务（Embarrassingly Parallel）
- 单一 Agent 即可完成
- 需要协作、回退或动态路由

**实例**：律所合同生成流程
```
Template Selection → Clause Customization → Regulatory Compliance → Risk Assessment
```
每个阶段必须按顺序进行，前一阶段的输出是后一阶段的输入。

---

### 2. Concurrent（并发/并行模式）

**别名**：Parallel, Fan-out / Fan-in, Scatter-Gather, Map-Reduce

**工作方式**：多个 Agent 同时处理同一任务，各自独立分析，最终汇聚结果。

**适用场景**：
- 头脑风暴（多角度并行输出）
- Ensemble Reasoning（集成推理）
- Quorum / Voting（投票表决）
- 时间敏感型任务

**避免场景**：
- Agent 之间需要顺序上下文
- 需要确定性结果
- 资源受限
- 没有有效的冲突解决机制

**实例**：股票综合分析
```
Stock Analysis Request
├── Fundamental Analysis Agent ──┐
├── Technical Analysis Agent ────┤
├── Sentiment Analysis Agent ────┤──→ Merge & Final Report
├── ESG Analysis Agent ──────────┘
```
四个分析维度的 Agent 并行运行，最后合并输出综合报告。

---

### 3. Group Chat（群聊模式）

**别名**：Roundtable, Collaborative, Multi-Agent Debate, Council

**工作方式**：所有 Agent 共享同一个对话线程，Chat Manager 控制发言顺序与流程，支持只读 Agent（Observer）。

**适用场景**：
- 头脑风暴
- 共识建立（Consensus-Building）
- 验证/质量控制
- Maker-Checker Loop（一人创建/提议，另一人按标准评估，迭代直至通过）

**避免场景**：
- 基本的委托模式即可满足
- 实时性要求高
- 缺乏客观完成标准

**设计约束**：建议不超过 **3 个 Agent**，否则容易陷入对话循环。

**Maker-Checker Loop 细节**：一个 Agent 负责创建/提出方案，另一个 Agent 根据预设标准评估，迭代直到通过审批。

**实例**：城市公园规划
- **Community Engagement Agent**：收集居民需求
- **Environmental Agent**：评估生态影响
- **Budget Agent**：核算成本与预算
- 三个 Agent 共同讨论，达成一致后输出最终规划方案。

---

### 4. Handoff（移交/路由模式）

**别名**：Routing, Triage, Transfer, Dispatch, Delegation

**工作方式**：动态委托，任意时刻仅一个 Agent 活跃，Agent 自行决定何时将控制权移交给其他 Agent。

**适用场景**：
- 处理过程中才能确定需要哪个专家
- 跨领域问题（Multi-Domain Problems）

**避免场景**：
- 确定性路由已满足需求
- 路由不优会严重影响用户体验
- 存在无限循环风险

**实例**：电信 CRM 客服流程
```
用户请求进入
    → Triage Agent（分类派单）
        ├── Technical Infrastructure Agent（技术类问题）
        ├── Financial Resolution Agent（账务类问题）
        └── Human Support Agent（需要人工介入）
```
Triage Agent 判断问题类型后，移交至对应的 Specialist Agent。

---

### 5. Magentic（动态规划/任务账本模式）

**别名**：Dynamic, Task-Ledger, Adaptive Planning

**工作方式**：针对开放式的复杂问题，Manager Agent 动态构建 Task Ledger（任务账本），各 Agent 可以使用工具与外部系统交互。本质上是 Group Chat 的扩展，但 Agent 可以通过 Tool Use 改变外部系统状态。

**适用场景**：
- 没有预定解决方案路径的问题
- 需要生成计划供人类审核
- 需要与外部系统交互

**避免场景**：
- 确定性方法已能解决
- 复杂度过低
- 时间敏感型

**实例**：SRE 故障应急响应
```
故障告警
    → Manager Agent 创建 Task Ledger
        ├── Diagnostics Agent（诊断根因）
        ├── Infrastructure Agent（检查基础设施）
        ├── Communication Agent（通知相关人员）
        └── Rollback Agent（执行回滚操作）
```
Manager 根据故障情况动态分配任务，各 Agent 使用工具操作实际系统。

---

## Pattern Comparison Table（核心对比）

| Pattern | Coordination | Routing | Best for | Watch out for |
|---------|-------------|---------|----------|---------------|
| **Sequential** | Linear pipeline | Deterministic, predefined | Step-by-step with clear dependencies | Early failures propagate |
| **Concurrent** | Parallel pipeline | Deterministic / dynamic selection | Independent analysis, latency-sensitive | Conflict resolution needed |
| **Group Chat** | Conversational | Chat manager | Consensus, brainstorming, maker-checker | Conversation loops |
| **Handoff** | Dynamic delegation | Agents decide transfer | Specialist emerges during processing | Infinite handoff loops |
| **Magentic** | Plan-build-execute | Manager assigns dynamically | Open-ended problems | Slow convergence |

---

## Implementation Considerations（落地要点）

### 复杂度起点
- 始终从 **Single Agent + Multi-Tool** 开始
- 只有确认需要时才引入 Multi-Agent 编排

### Context & State Management
- Agent 之间传递的上下文要 **精简紧凑**（compact）
- 持久化状态应放在外部存储，而非 Agent 内部

### Reliability（可靠性）
| 技术 | 说明 |
|------|------|
| **Timeout / Retry** | 避免 Agent 卡死 |
| **Graceful Degradation** | 部分 Agent 失败时系统仍能运行 |
| **Validate Output** | 校验每个 Agent 的输出质量 |
| **Circuit Breaker** | 防止级联故障 |
| **Compute Isolation** | Agent 之间计算资源隔离 |
| **Checkpoint** | 关键节点保存进度，支持恢复 |

### Security（安全）
- **Auth between agents** — Agent 间调用必须鉴权
- **Least privilege** — 最小权限原则
- **Security trimming across agents** — 跨 Agent 的安全剪裁
- **Guardrails** — 每个 Agent 配置独立的安全护栏

### Cost（成本优化）
- 根据任务复杂度为每个 Agent 分配**合适的模型**（大模型做推理、小模型做分类）
- 监控 Token 消耗
- **Compaction**（上下文压缩）减少重复传递

### Observability（可观测性）
- 对所有操作进行 Instrumentation
- 按 Agent 维度追踪 Metrics
- 使用 **LLM-as-a-Judge** 做集成测试

### Human Participation
- **HITL（Human-in-the-Loop）** — 观察者模式
- **Human Reviewer** — 关键节点人工审核
- **Escalation Targets** — 失败时的升级目标

### Common Pitfalls（常见陷阱）
1. **Unnecessary complexity** — 过度设计，能用 Single Agent 解决却引入多 Agent
2. **Agents without specialization** — Agent 没有明确职责边界
3. **Sharing mutable state** — Agent 间共享可变状态导致冲突
4. **Ignoring resource constraints** — 忽略延迟、成本、并发限制

### Combining Patterns（模式组合）
不同阶段可以使用不同编排模式。例如：先用 **Concurrent** 并行分析，再通过 **Group Chat** 讨论达成共识，最后用 **Sequential** 执行确认好的步骤。

---

## 关联的概念

- [[概念/Agent架构设计模式]] — 本文的核心主题，五种编排模式的总体框架
- [[概念/多Agent编排模式]] — 五种具体编排模式的深入分析
- [[概念/上下文工程（Context Engineering）|上下文工程]] — Agent 之间上下文传递与压缩的基础理论
- [[概念/Agent可观测性]] — LLM-as-a-Judge 等可观测性实践

## 关联的实体

- [[Chad Kittel]] — Microsoft Azure Architecture Center 作者
- [[Clayton Siemens]] — Microsoft Azure Architecture Center 作者
- [[Microsoft Azure Architecture Center]] — 本文发布团队
