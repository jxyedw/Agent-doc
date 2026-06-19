---
title: "Demystifying Evals for AI Agents"
tags: [source, anthropic, evaluation, testing, evals]
author: "Mikaela Grace, Jeremy Hadfield, Rodrigo Olivares, Jiri De Jonghe (Anthropic)"
url: "https://www.anthropic.com/engineering/demystifying-evals"
created: 2026-06-13
updated: 2026-06-13
type: source
---

# Demystifying Evals for AI Agents

> **核心主题**：Anthropic 系统化阐述 AI Agent 评估（Eval）的定义、类型、方法、最佳实践与陷阱。从"为什么要做 Eval"出发，覆盖三种评分类别、四种 Agent 类型的专项评估、非确定性指标、以及从0到1构建评估体系的 8 步路线图。
> **核心主题**：A systematic guide to AI Agent evaluation — definitions, grader types, per-agent-type evals, non-determinism metrics, and an 8-step roadmap from zero to a healthy evaluation suite.
> **目标读者**：所有 Agent 开发者、产品经理、AI 工程师。

---

## 一、核心定义（Core Definitions）

| 术语 | 英文 | 定义 |
|---|---|---|
| 任务/问题/测试用例 | Task / Problem / Test Case | 一个具体的、需要 Agent 完成的输入，包含明确的可验证条件 |
| 试验 | Trial | Agent 对某个任务的一次执行尝试（可重复多次） |
| 评分器 | Grader | 对 Trial 的结果进行判断的程序/流程，包含一系列断言（assertions）或检查（checks） |
| 转录/追踪 | Transcript / Trace | 一次 Trial 的完整执行记录，包含 Agent 的所有推理步骤、工具调用及输出 |
| 结果 | Outcome | 评分器对一次 Trial 的最终判定（Pass / Fail / Partial） |
| 评估框架（Eval Harness） | Evaluation Harness | 运行试验、调用评分器、聚合结果的基础设施 |
| Agent 框架（Agent Harness） | Agent Harness | 驱动 Agent 与环境交互的执行框架（与 Eval Harness 配合使用） |
| 评估套件 | Evaluation Suite | 多个测试用例的集合，用于衡量 Agent 在某个方面的整体表现 |

---

## 二、为什么要做 Eval（Why Build Evals）

Eval 在整个 Agent 生命周期中产生复合价值（compound value over lifecycle）：

| 场景 | 没有 Eval | 有 Eval |
|---|---|---|
| 日常开发 | 被动调试（reactive debugging） | 快速迭代（faster iteration） |
| 模型升级 | 不确定新模型是否更好 | 有定量对比，加速模型升级决策 |
| 跨团队协作 | 产品与研究团队各自为政 | Eval 成为产品与研究之间的沟通通道（communication channel） |

**核心理念**：Eval 不是一次性的 QA 步骤，而是**持续积累的资产**（compound asset）。越早投入，回报越大。

> **Key Insight**：Don't wait for the perfect eval suite. 20-50 tasks curated from real failures is enough to start (8-step roadmap, Step 0).

---

## 三、三种评分器类型（Three Grader Types）

### 1. 基于代码的评分器（Code-based Grader）

- **实现方式**：字符串匹配 / 二进制测试 / 静态分析 / 结果验证 / 工具调用验证
- **优点**：快速、廉价、客观（Fast / Cheap / Objective）
- **缺点**：脆弱（Brittle）——小改动（比如增加一句解释）可能导致误判
- **适用**：结构化输出验证（JSON schema、函数调用、单元测试）

### 2. 基于模型的评分器 / LLM-as-Judge（Model-based Grader）

- **实现方式**：基于评分规则（rubric-based） / 两两比较（pairwise comparison） / 多评委共识（multi-judge consensus）
- **优点**：灵活、可扩展，能评估语言质量、推理深度等主观维度
- **缺点**：非确定性（non-deterministic）——同类输入可能得到不同评分
- **最佳实践**：需用人工校准（calibrate with human raters），监控评分一致性

### 3. 人工评分器（Human Grader）

- **实现方式**：领域专家评审（SME review） / 众包（crowdsourced） / 抽检（spot-check）
- **优点**：黄金标准（gold standard），能捕捉细微的语义差异
- **缺点**：昂贵、慢、不可规模化
- **应用场景**：评估套件定期校准、边缘案例审查

---

## 四、能力 Eval vs 回归 Eval（Capability vs Regression Evals）

| 维度 | 能力 Eval（Capability Evals） | 回归 Eval（Regression Evals） |
|---|---|---|
| 目的 | 衡量 Agent 能做什么（上限） | 确保旧功能不被破坏（基线） |
| 预期通过率 | 低通过率也是好结果（e.g., 40%） | 应该接近 100% 通过 |
| 含义 | 知道弱项在哪里 | 确保稳定性和向后兼容 |
| 变更时 | 通过率上升表示进步 | 通过率下降表示退步（bug） |

> **实际应用**：一个健康的评估套件应同时包含两类。能力 Eval 告诉你该投资哪里；回归 Eval 告诉你的投资没搞砸已有功能。

---

## 五、四种 Agent 类型的专项评估（Per-Agent-Type Evals）

### 1. 编码 Agent（Coding Agents）

- **评估手段**：单元测试（unit tests）、静态分析（static analysis）
- **基准（Benchmarks）**：
  - **SWE-bench Verified** — 40% -> 80%（一年翻倍）的通过率进展
  - **Terminal-Bench** — 终端操作任务
- **YAML Eval 示例**：完整定义了 task、trial、grader、transcript 的配置结构（见原文）

### 2. 对话 Agent（Conversational Agents）

- **评估特点**：多轮交互（multi-turn）、端状态（end-state）+ 评分规则（rubric）
- **基准**：
  - **τ-Bench / τ2-Bench** — 支持多轮对话评估
- **特殊要求**：需要第二个 LLM 模拟用户（user simulator），与 Agent 进行多轮对话
- **YAML 示例**：完整展示了 multi-turn eval 的配置（见原文）

### 3. 研究 Agent（Research Agents）

- **评估维度**：
  - **Groundedness（接地性）** — 输出是否基于检索到的源材料
  - **Coverage（覆盖率）** — 是否覆盖了所有关键信息维度
  - **Source Quality（源质量）** — 引用来源是否可靠
- **基准**：**BrowseComp**
- **难点**：主观性高，评估标准难以统一

### 4. 计算机操作 Agent（Computer Use Agents）

- **评估方式**：WebArena（Web 任务）、OSWorld（操作系统任务）
- **核心权衡**：DOM 解析 vs 截图识别（DOM-based vs screenshot-based）
  - DOM 更精确但依赖页面结构化
  - 截图更通用但需要视觉理解能力

---

## 六、非确定性指标（Non-Determinism Metrics）

由于 Agent 执行的非确定性（non-determinism），单次 trial 的结果不可信任。需要统计多次试验：

| 指标 | 公式 | 含义 | 行为 |
|---|---|---|---|
| **pass@k** | 在 k 次尝试中至少 1 次正确 | "至少有一次能用" | 随 k 增大而**上升** |
| **pass^k** | k 次尝试全部正确 | "每次都稳定正确" | 随 k 增大而**下降** |

- **pass@k**（with k=10~100）: 适合衡量能力上限，用于**能力 Eval**
- **pass^k**（with k≥3）: 适合衡量可靠性，用于**回归 Eval / 生产评估**
- 两种指标都（各自）有用，取决于产品的可靠性要求

> **Lesson**：0% pass@100 通常是 Task broken（测试用例写错了），而不是 Agent incapable（Agent 能力不足）。CORE-Bench 案例：Opus 4.5 从 42% -> 95% 是因为修复了评分 bug。

---

## 七、8 步路线图（8-Step Roadmap from Zero to a Healthy Eval Suite）

### Step 0：尽早开始（Start Early）
- 20-50 个来自**真实失败场景**的任务（real-world failures）就足够起步
- 不要追求完美，不要求大求全

### Step 1：从手动流程收集素材（Mine Manual Workflows）
- 手动测试检查清单（manual test checklist）
- Bug 追踪系统（bug tracker）中的回归 bug
- 用户工单（support queue）中的失败模式

### Step 2：编写无歧义的任务（Write Unambiguous Tasks）
- 每个任务必须有**参考解决方案（reference solution）**
- 减少主观判断空间，确保不同评分者一致

### Step 3：构建均衡的问题集（Build Balanced Problem Sets）
- 包含 **Should** 测试（应该做的事）和 **Should Not** 测试（不该做的事）
- 例：客服 Agent 应该退款，但不应在没有核实身份的情况下退款

### Step 4：构建健壮的评估框架（Build Robust Eval Harness）
- 稳定、隔离的执行环境（stable, isolated environment）
- 可复现（deterministic as possible）
- 支持并行执行（parallel trials）

### Step 5：精心设计评分器（Design Graders Thoughtfully）
- **评分结果，不评分路径（Grade outcome, not path）** — 不要惩罚创新的解决方式
- **支持部分分数（Partial credit）** — 并非非黑即白
- **用人工校准 LLM-as-Judge**（Calibrate LLM judges with humans）
- 有歧义时回到 Step 2 改进任务定义

### Step 6：检查转录——验证公平性（Check the Transcripts）
- 阅读 Transcript 是发现评估设计缺陷的最有效手段
- 确认评分器没有错判、任务是否清晰、环境是否稳定

### Step 7：监控能力 Eval 饱和（Monitor Capability Eval Saturation）
- 当某个能力 Eval 的通过率接近 100%，说明它已失去区分能力
- 需要**更新或替换**该 Eval，或转而测量更高难度的能力

### Step 8：保持套件健康——持续投入（Keep Suites Healthy）
- **建立专门的 Eval 团队**（dedicated eval team）
- **领域专家持续贡献**（domain expert contributions）
- 定期审查、淘汰过时任务、补充新场景

---

## 八、Eval 框架参考（Eval Frameworks Appendix）

- **Harbor** — 开源框架
- **Braintrust** — 商业平台
- **LangSmith** — LangChain 生态
- **Langfuse** — 开源可观测性平台
- **Arize / Phoenix** — 开源 ML 可观测性

---

## 九、Eval vs 其他评估方法对比（Eval vs Other Methods）

| 方法 | 优点 | 缺点 | 适用阶段 |
|---|---|---|---|
| **自动化 Eval（Automated Evals）** | 快速、可重复、可扩展 | 评估维度有限、可能误判 | 开发 & CI |
| **生产监控（Production Monitoring）** | 真实用户场景、大规模 | 缺乏 ground truth、噪声多 | 生产环境 |
| **A/B 测试（A/B Testing）** | 因果归因清晰 | 需要大量流量、周期长 | 上线前 |
| **用户反馈（User Feedback）** | 最接近产品目标 | 有偏（只收集极端满意/不满）、低率 | 全周期 |
| **人工 Transcript 审查（Manual Transcript Review）** | 深度理解 Agent 行为 | 慢、昂贵、难规模化 | 关键节点 |
| **系统性人工研究（Systematic Human Studies）** | 最高质量 | 极其昂贵 | 核心能力验证 |

---

## 十、关键经验教训（Key Lessons）

1. **0% pass@100 通常是测试用例问题，而非 Agent 能力问题**（broken task, not incapable agent）
2. **CORE-Bench 案例**：Opus 4.5 通过率从 42% -> 95%，不是模型变了，而是**修复了评分 bug**
3. **评分结果，不评分路径**（Grade outcome not path）——不惩罚创新性解决方案
4. **阅读 Transcript 是验证 Eval 质量的最佳方法** — 几乎所有团队都低估了这一步
5. **Eval 饱和**（Eval saturation）：当通过率达到 100%，这个 Eval 已经失去了衡量进步的能力
6. **Eval 是跨越时段的复合投资** — 早投入、持续维护、它就是你理解 Agent 行为的放大镜

---

## 关联概念（Related Concepts）

- [[概念/Agent评估|Agent 评估（Agent Evals）]] — 本文系统化的评估方法论底座
- [[概念/Agent可观测性|Agent 可观测性（Agent Observability）]] — 评估后的 Transcript 分析与生产监控
- [[概念/Agent架构设计模式|Agent 架构设计模式（Agent Architecture Patterns）]] — 不同 Agent 类型需要不同的 Eval 类型
- [[概念/Agent长任务方法论|Agent 长任务方法论（Agent Long Task Methodology）]] — 长任务评估：由于结果延迟和路径多样，Eval 难度远高于短任务
- [[概念/Agent运行框架（Harness）|Agent 运行框架（Harness）]] — Eval Harness 与 Agent Harness 的配合关系

## 关联实体（Related Entities）

- [[entities/Anthropic|Anthropic]] — 本文所属公司
