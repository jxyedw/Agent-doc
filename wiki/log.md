---
title: "Activity Log"
tags: [log, timeline]
created: 2026-06-06
updated: 2026-06-06
type: index
---

# Activity Log

> 知识库的完整时间线。每个条目以 `## [YYYY-MM-DD] 操作类型 | 标题` 开头。
> Append-only chronological record. Every entry starts with `## [YYYY-MM-DD] action | Title`.

## [2026-06-06] init | LLM Wiki 知识库初始化

- 按照 [[LLM Wiki]] 方法论初始化知识库结构
- 创建 CLAUDE.md（Schema 层）
- 创建目录结构：raw/, wiki/, templates/
- 创建 index.md, log.md, overview.md
- 创建实体/概念/来源模板

## [2026-06-13] ingest | Claude Code 源码分析 | liuup/claude-code-analysis

- 处理 `raw/claude源码/` 目录 27 个分析文档
- 创建源摘要：[[wiki/sources/liuup-claude-code-analysis]]
- 创建实体：[[wiki/entities/claude-code]]
- 创建 12 个概念页面：
  - [[wiki/concepts/claude-code-architecture]] — 六层架构与执行内核
  - [[wiki/concepts/agent-memory-system]] — 四层文件化记忆系统
  - [[wiki/concepts/permission-security]] — 双闸门安全体系
  - [[wiki/concepts/tool-call-mechanism]] — 多层 Tool Pipeline
  - [[wiki/concepts/mcp-integration]] — MCP 四种传输协议
  - [[wiki/concepts/multi-agent-swarm]] — 三种多 agent 模型
  - [[wiki/concepts/prompt-management]] — 6 层 prompt runtime
  - [[wiki/concepts/sandbox-isolation]] — 四层沙箱隔离
  - [[wiki/concepts/session-transcript-resume]] — JSONL 持久化与 resume
  - [[wiki/concepts/skills-system]] — Markdown+YAML 扩展
  - [[wiki/concepts/component-architecture]] — TUI 工作台组件体系
  - [[wiki/concepts/context-compaction]] — 自动压缩与能力复灌
- 更新 [[wiki/index.md]] 目录

## [2026-06-13] supplement | Claude Code 补充页面（复查后补全）

- 创建 [[wiki/concepts/easter-eggs-and-personality]] — Buddy 18 种物种、稀有度系统、Clawd、Undercover、89 个 feature() 开关、24 个内部命令、beta headers
- 创建 [[wiki/concepts/frustration-detection]] — 负面关键词、frustration 产品链路、transcript sharing、telemetry 隐私隔离、AnalyticsMetadata 类型屏障、Grove
- 更新 [[wiki/entities/claude-code]] 隐藏能力章节
- 更新 [[wiki/index.md]] 添加新页面链接

---

---

## [2026-06-10] ingest | Agent 运行框架（Harness）专题（批量 5 篇）

> 跳过 1 篇重复：`raw/Agent Loop 与 Harness/Building Effective AI Agents.md` 已存在于 `raw/agent架构总览/`。

- 批量摄入 5 篇 Agent 运行框架（Harness）核心文献（Anthropic x2 + OpenAI x3）
- 创建概念页面:
  - [[概念/Agent运行框架（Harness）]] — Agent 智能体循环核心基础设施（新概念，21 个来源的基础设施核心）
- 创建实体页面:
  - [[wiki/entities/Anthropic|Anthropic]] — AI 安全研究公司
  - [[wiki/entities/Codex|Codex]] — OpenAI 编码智能体产品系列
- 创建来源摘要:
  - [[wiki/sources/openai-agents-sdk-evolution|Agents SDK 的全新演进]] — OpenAI 原生沙箱与模型原生运行框架
  - [[wiki/sources/anthropic-effective-harnesses|Effective harnesses for long-running agents]] — 长周期 Agent 双代理方案（Justin Young）
  - [[wiki/sources/anthropic-managed-agents|Scaling Managed Agents]] — 大脑/手解耦与 Meta-Harness（Lance Martin, Gabe Cemaj, Michael Cohen）
  - [[wiki/sources/openai-codex-agent-loop|深入解析 Codex 智能体循环]] — Codex Agent Loop 深度技术剖析（Michael Bolin）
  - [[wiki/sources/openai-codex-app-server|解锁 Codex 运行框架：App Server]] — App Server 架构与协议（Celia Chen）
- 更新概念页面:
  - [[概念/Agent架构设计模式]] — 补充 Agent 运行框架作为基础设施核心
- 当前状态: **27 个来源, 10 个实体, 21 个概念**

---

## [2026-06-11] ingest | Amazon Bedrock AgentCore 记忆体系（批量 2 篇）

- 批量摄入 2 篇 AWS AgentCore 记忆体系深度文章（AWS Blog）
- 创建来源摘要:
  - [[wiki/sources/aws-agentcore-episodic-memory|Build agents to learn from experiences — Episodic Memory]] — AgentCore 情节记忆详解（Jiarong Jiang 等）
  - [[wiki/sources/aws-agentcore-long-term-memory|Building Smarter AI Agents — Long-Term Memory Deep Dive]] — AgentCore 长期记忆三大策略（Akarsha Sehwag 等）
- 更新概念页面:
  - [[概念/Agent-Memory体系]] — 补充 Emotion Memory 生产级实现（Semantic/Preference/Summary/Episodic 四类完整框架）
- 创建[[wiki-links]] for new entity [[Amazon Bedrock AgentCore]]（待创建实体页面）
- 当前状态: **29 个来源, 10 个实体, 21 个概念**

---

## [2026-06-11] ingest | Microsoft Research Agent 记忆与多任务专题（批量 2 篇）

- 批量摄入 2 篇 Microsoft Research 关于 Agent 记忆与多任务的核心文献
- 创建来源摘要:
  - [[wiki/sources/microsoft-corpgen|CORPGEN advances AI agents for real work — Digital Employees]] — Microsoft 数字员工：多任务并发 Agent 架构（Office of CTO + MAIDAP）
  - [[wiki/sources/microsoft-plugmem|PlugMem — A single memory system adaptable across AI agent tasks]] — Microsoft 任务无关插件式记忆模块（TIMAN group）
- 当前状态: **31 个来源, 10 个实体, 21 个概念**

## [2026-06-06] ingest | LLM Wiki Pattern 方法论文章

- 将 [[LLM Wiki]] 文章复制到 raw/ 作为首个原始资料
- 创建来源摘要: [[wiki/sources/llm-wiki-pattern|LLM Wiki Pattern]]
- 创建概念页面: [[LLM Wiki Pattern]], [[Memex]]
- 创建实体页面: [[Vannevar Bush]]
- 更新 [[wiki/index.md|索引]] 和 [[wiki/overview.md|总览]]
- 当前状态: 1 个来源, 1 个实体, 2 个概念

---

## [2026-06-06] ingest | Agent 长任务方法论（批量 4 篇）

- 批量摄入四篇关于 Agent 长任务治理的方法论文档
- 创建来源摘要:
  - [[wiki/sources/agent长任务-文档设计|文档设计（元蓝图）]]
  - [[wiki/sources/agent长任务-个人执行手册|个人执行手册]]
  - [[wiki/sources/agent长任务-团队运行手册|团队运行手册]]
  - [[wiki/sources/agent长任务-平台架构说明|平台架构说明]]
- 创建概念页面:
  - [[概念/Agent长任务方法论]] — 总览
  - [[概念/信息分层模型]] — 核心理论框架
  - [[概念/Task-Ledger]] — 恢复主入口
  - [[概念/Evidence-Chain]] — 完成判断硬标准
  - [[概念/Compact]] — 跨会话续接
- 所有新页面与现有 [[LLM Wiki Pattern]]、[[Memex]]、[[Vannevar Bush]] 建立交叉链接
- 在 overview.md 中添加两大方法论的对比表
- 更新 [[wiki/index.md|索引]] 和 [[wiki/overview.md|总览]]
- 当前状态: **5 个来源, 1 个实体, 7 个概念**

---

## [2026-06-06] ingest | RAG 全链路技术详解

- 摄入一篇关于 RAG 全链路技术的实战指南文章（自微信公众号"大淘宝技术"）
- 创建来源摘要: [[wiki/sources/RAG全链路技术详解|RAG 全链路技术详解]]
- 创建概念页面:
  - [[概念/RAG]] — RAG 全链路技术总览
  - [[概念/Meta-Chunking]] — 基于 PPL 曲线的智能语义切分
  - [[概念/HyDE]] — 假设文档嵌入与 Doc2Query
  - [[概念/Graph-RAG]] — 知识图谱驱动的多跳推理
  - [[概念/Ragas]] — 自动化 RAG 评估框架
- 创建实体页面:
  - [[驰海]] — 文章作者
  - [[天猫品牌行业架构团队]] — 淘天集团 AI Agent 架构团队
- 所有新页面与现有 [[概念/Agent长任务方法论|Agent 长任务方法论]]、[[概念/LLM-Wiki-Pattern|LLM Wiki Pattern]] 建立交叉链接
- 更新 [[wiki/index.md|索引]] 和 [[wiki/overview.md|总览]]
- 当前状态: **6 个来源, 3 个实体, 12 个概念**

---

## [2026-06-06] ingest | 别再把本体论和语义层混为一谈

- 摄入一篇关于 Data Agent 本体论与语义层辨析的深度文章
- 创建来源摘要: [[wiki/sources/Data-Agent-本体论与语义层|别再把本体论和语义层混为一谈]]
- 创建概念页面:
  - [[概念/语义层]] — Schema 语义层 + Metrics 语义层
  - [[概念/本体论]] — 业务世界对象化表达
- 创建实体页面:
  - [[苏奕嘉]] — 文章作者，亿问 Data Agent 创始人
  - [[亿问 Data Agent]] — 一体化 Data Agent 产品
- 所有新页面与 [[概念/RAG|RAG]]、[[概念/信息分层模型|信息分层模型]] 建立交叉链接
- 更新 [[wiki/index.md|索引]] 和 [[wiki/overview.md|总览]]
- 当前状态: **7 个来源, 5 个实体, 14 个概念**

---

## [2026-06-06] ingest | Data Agent 三部曲完结篇（批量 2 篇）

- 批量摄入 Data Agent 系列完结篇两篇文章（苏奕嘉同作者）
- 创建来源摘要:
  - [[wiki/sources/本体化语义层-AI数据平台新地基|本体化语义层：AI 数据平台的新地基？]]
  - [[wiki/sources/Data-Agent至Palantir的终极进化之路|Data Agent 至 Palantir 的终极进化之路]]
- 创建概念页面:
  - [[概念/本体化语义层]] — AI 时代数据基建的新地基
  - [[概念/Data-Agent进化路径]] — 三级火箭：账房先生→经营参谋→战场指挥官
- 更新已有概念页面的交叉引用（[[概念/本体论]] 和 [[概念/语义层]]）
- 所有新页面与现有 [[概念/RAG|RAG]]、[[概念/本体论|本体论]]、[[概念/语义层|语义层]]、[[概念/Agent长任务方法论|Agent 长任务方法论]] 建立稠密链接
- 更新 [[wiki/index.md|索引]] 和 [[wiki/overview.md|总览]]
- 当前状态: **9 个来源, 5 个实体, 16 个概念**

---

## [2026-06-06] ingest | Agent-Memory 评测全景

- 摄入一篇关于 Agent 长期记忆评测体系的深度技术文章（来自淘天集团-场景智能技术团队）
- 创建来源摘要: [[wiki/sources/场景智能技术团队-agent-memory-benchmark|Agent-Memory 评测全景]]
- 创建概念页面: [[概念/Agent-Memory体系]] — Agent 记忆评测、基准与系统实现
- 创建实体页面:
  - [[场景智能技术团队]] — 淘天集团 AI 技术团队
- 更新实体页面:
  - [[天猫品牌行业架构团队]] — 添加关联兄弟团队
- 概念交叉链接:
  - [[概念/RAG]] — 补充 Memory 与 RAG 的关系
  - [[概念/Agent长任务方法论]] — 补充长期记忆作为五层模型顶层
  - [[概念/信息分层模型]] — 补充长期记忆层连接
  - [[概念/本体化语义层]] — 补充结构化知识源
- 当前状态: **10 个来源, 6 个实体, 17 个概念**

---

## [2026-06-06] ingest | 未来 AI 产品化会走向哪里？

- 摄入一篇关于 AI 产品化战略的深度文章（作者苏奕嘉，公众号"元一OPCS"）
- 创建来源摘要: [[wiki/sources/苏奕嘉-ai产品化上下文权限责任|未来 AI 产品化会走向哪里？]]
- 创建概念页面:
  - [[概念/AI产品化三元框架]] — 上下文 × 权限 × 责任 三元框架
  - [[概念/Agent可观测性]] — AgentOps、日志与审计体系
- 更新实体页面:
  - [[苏奕嘉]] — 补充 AI 产品化战略思想、三元框架
- 概念交叉链接:
  - [[概念/Data-Agent进化路径]] — 补充同作者上下层思想链路
  - [[概念/本体论]] — 补充产品化框架关联
  - [[概念/本体化语义层]] — 补充路径3连接
  - [[概念/Agent长任务方法论]] — 补充企业 Agent 治理维度
- 当前状态: **11 个来源, 6 个实体, 19 个概念**

---

## [2026-06-06] ingest | 用 LLM Agent 重构告警排查流程

- 摄入一篇关于 Agent 工程落地的实战文章（作者溪石，得物技术）
- 创建来源摘要: [[wiki/sources/溪石-llm-agent-troubleshooter|用 LLM Agent 重构告警排查流程]]
- 创建实体页面:
  - [[溪石]] — 得物技术作者
  - [[得物技术]] — 得物（毒）技术品牌
- 交叉链接和概念更新:
  - [[概念/Agent长任务方法论]] — 添加 SupervisorAgent、验证循环、指纹知识库三种工程模式
  - [[概念/信息分层模型]] — 补充可观测性连接
  - [[概念/Agent可观测性]] — 本文核心实践案例
  - [[概念/Evidence-Chain]] — 多工具交叉验证即证据链
- 当前状态: **12 个来源, 8 个实体, 19 个概念**

---

## [2026-06-06] ingest | 聊了这么久的 Palantir，给想做 Data Agent 的兄弟们交个底

- 摄入一篇关于 Data Agent 落地实战的方法论文章（作者苏奕嘉，同作者续篇）
- 创建来源摘要: [[wiki/sources/苏奕嘉-data-agent落地实战|聊了这么久的 Palantir，给想做 Data Agent 的兄弟们交个底]]
- 更新概念页面:
  - [[概念/语义层]] — 添加三步构建法（洗澡/穿衣/上户口）+ NL2LF2SQL 路线
  - [[概念/Data-Agent进化路径]] — 添加五步落地执行方法论
- 更新实体页面:
  - [[苏奕嘉]] — 补充落地实战方法论
- 概念交叉链接:
  - [[概念/AI产品化三元框架]] — 打通产品战略→技术落地的完整链路
  - [[概念/本体化语义层]] — 落地方法论关联
- 当前状态: **13 个来源, 8 个实体, 19 个概念**

---

## [2026-06-06] ingest | Agent 架构总览（批量 6 篇）

- 批量摄入 6 篇 Agent 架构核心文献（来自 Anthropic/OpenAI/Google/AWS/Microsoft + ReAct 论文）
- 创建来源摘要:
  - [[wiki/sources/anthropic-building-effective-agents|Building Effective AI Agents]] — 5 种 Workflow 模式 + Agent 设计三原则
  - [[wiki/sources/openai-practical-guide-building-agents|A Practical Guide to Building AI Agents]] — Agent 三要素 + Manager/Decentralized 编排 + Guardrails
  - [[wiki/sources/google-adk-agent-development-kit|Agent Development Kit (ADK)]] — Google 多 Agent 框架核心理念
  - [[wiki/sources/aws-bedrock-agents-how-it-works|How Amazon Bedrock Agents Works]] — 企业级 Agent 平台架构（构建时+运行时）
  - [[wiki/sources/microsoft-autogen-introduction|Introduction — AutoGen]] — Microsoft 多 Agent 框架
  - [[wiki/sources/yao-react-reasoning-acting|ReAct: Synergizing Reasoning and Acting]] — Agent 理论基础论文
- 创建概念页面:
  - [[概念/Agent架构设计模式]] — Agent 架构模式全景与厂商对比（核心概念，20 个来源的基础设施）
- 更新概念页面:
  - [[概念/Agent长任务方法论]] — 补充 Agent 架构模式链接
  - [[概念/Agent-Memory体系]] — 补充 ADK/Bedrock 框架级实现
  - [[概念/Agent可观测性]] — 补充 Bedrock Trace/OpenAI Tracing/ADK Dev UI
  - [[概念/RAG]] — 补充 Bedrock Knowledge Bases 链接
- 当前状态: **19 个来源, 8 个实体, 20 个概念**

---

## [2026-06-10] ingest | 定义 Agent 总体架构（补充 3 篇）

- 批量摄入 3 篇 Agent 企业级架构文献（来自 Google Cloud x2 + Microsoft Azure）
- 跳过 1 篇重复（OpenAI `A practical guide to building agents` 已存在）
- 创建来源摘要:
  - [[wiki/sources/microsoft-azure-building-agent|Building your Agent on Azure]] — 企业级 Agent 四大设计领域
  - [[wiki/sources/google-cloud-design-pattern-agentic-ai|Choose a Design Pattern for Your Agentic AI System]] — 10+ 种设计模式全景+选择矩阵
  - [[wiki/sources/google-cloud-architecture-components|Choose Your Agentic AI Architecture Components]] — 7 大组件选型指南
- 更新概念页面:
  - [[概念/Agent架构设计模式]] — 升级为 status/evergreen；新增 Google Cloud 模式全景（确定性/动态/特殊三类 12 种模式）、模式选择矩阵、企业级架构组件 7 层模型、Azure 企业案例；对比表扩展为 7 厂商（含 Azure）
- 当前状态: **22 个来源, 8 个实体, 20 个概念**

---

## [2026-06-10] update | Agent-Memory 体系概念页全面补充缺失内容

- 补充 **A. 关键实验数据点**：
  - LOCOMO 问答任务对比表（GPT-4-turbo 32.4 vs 人类 87.9）
  - MemoryAgentBench 四维度实验结果表（CR 多跳最高 6%）
  - Mem0/Mem0g 性能对比
- 补充 **B. 数据集构建方法论**：
  - LOCOMO 时间事件图、反思与回应机制、人工验证（编辑 15% 轮次、替换 19% 图像）
  - MUSE 三个生成器（用户画像/模拟对话/对话优化）
- 补充 **C. 评估框架细节**：
  - MemoryAgentBench 四核心能力精确定义 + 三种代理类型对比表
  - LONGMEMEVAL 四阶段框架、三项优化策略、两种配置（S/M）
  - MemBench 双维度（事实/反思）+ 双场景（参与/观察）+ 四指标
- 补充 **D. 记忆系统实现细节**：
  - THEANINE 时间线因果图 + TeaFarm 反事实评估
  - RMM 前瞻+回顾双反射 + RL 优化
  - M3-Agent 双轨记忆（情节/语义）+ RL + M3-Bench 实验结果
  - Mem0 提取→更新 pipeline + Mem0g 有向标记图 + LOCOMO 评估分项
- 补充 **E. 评估综述**：四个共性问题、五大错误类型、四个评估维度建议
- 升级 status 为 status/evergreen
- 当前状态: **22 个来源, 8 个实体, 20 个概念**（不变）

---

## [2026-06-10] maintenance | 合并 raw 目录：定义agent总体架构 → agent架构总览

- 将 `raw/定义agent总体架构/` 目录下的 4 篇文章合并至 `raw/agent架构总览/`
- OpenAI `A practical guide to building agents` 保留较大版本（31KB），删除重复的 28KB 版本
- 删除空目录 `raw/定义agent总体架构/`
- 涉及文件：
  - [[raw/agent架构总览/Building your Agent on Azure|Building your Agent on Azure]]
  - [[raw/agent架构总览/Choose a design pattern for your agentic AI system    Cloud Architecture Center|Choose a Design Pattern for Your Agentic AI System]]
  - [[raw/agent架构总览/Choose your agentic AI architecture components    Cloud Architecture Center|Choose Your Agentic AI Architecture Components]]
  - [[raw/agent架构总览/A practical guide to building agents|A Practical Guide to Building Agents]]（保留版本）
- 当前状态: **22 个来源, 8 个实体, 20 个概念**（不变）

---

## [2026-06-10] batch-update | 全面补充 20 个概念页缺失的精华内容

> 系统性审计发现：wiki 概念页普遍存在"重框架分类、丢失实战精华"的问题。10 个并行 Agent 对全部 20 个概念/实体页进行了补充。

### 🔴 严重补充（4 页 — 新增 70%+ 内容）

| 页面 | 补充内容规模 |
|------|------------|
| [[概念/本体化语义层]] | 12 项：隐性知识差距、"胶带修地基"论证、两条错误路线、世界模型、五步实施路径、行业趋势细节、团队转型 |
| [[概念/AI产品化三元框架]] | 10 项：个人超级助理竞品分析、压路机前捡硬币、7 个决策问题、8 条路径壁垒、非 Transformer 论证、AgentOps 清单 |
| [[概念/Agent可观测性]] | 13 项：SupervisorAgent 架构+代码、四个排查工具设计、动态策略、幻觉控制、性能数据、完整案例研究 |
| [[概念/Agent-Memory体系]] | 5 类：实验数据点、数据集构建方法论、评估框架细节、系统实现机制、评测综述与未来方向 |

### 🟡 中等补充（8 页 — 新增决策框架/操作细节）

| 页面 | 补充内容规模 |
|------|------------|
| [[概念/Agent架构设计模式]] | ACI 完整指南、Guardrails 分类、Azure 4 层架构、编排层 5 职责、ReAct 论文数据、ADK 原语 |
| [[概念/Agent长任务方法论]] | 执行生命周期、6 步恢复顺序、失控信号×5、冲突处理、TTL 到期动作、最小落地路径、模板 |
| [[概念/RAG]] | Embedding 模型对比表、ReRank 优劣势、生成阶段 5 问题、SFT 目标、模型选型规则 |
| [[概念/Ragas]] | 噪声敏感度计算、Python 代码示例（EntityQuerySynthesizer）、4 种关系构建器、提取器类型 |
| [[概念/语义层]] | 三层结构（Schema→Metrics→Ontology）、三个问题推演、概念升级≠能力升级、实操推演 |
| [[概念/Data-Agent进化路径]] | "受精卵"隐喻、CIO 开场、扫地僧角色、以用促治叙事、NL2LF2SQL 技术细节、50 指标方法论 |
| [[概念/LLM-Wiki-Pattern]] | 核心隐喻、CLI qmd 工具、Obsidian 集成技巧、自我积累机制、批量 vs 逐个策略 |
| [[entities/Vannevar-Bush]] | 更广泛历史贡献（OSRD/NSF/微分分析仪）、影响力链、原典引文 |

### 🟢 轻微补充（8 页 — 边界规则/量化数据）

| 页面 | 补充内容 |
|------|---------|
| [[概念/本体论]] | 三层工程结构、过度包装警示、亿问实践参考、渐进式路径 |
| [[概念/信息分层模型]] | 任务文档边界规则、raw sources 元数据、升格禁忌 |
| [[概念/Task-Ledger]] | 平台版模板、恢复读取顺序 7 步、AGENTS.md 配合 |
| [[概念/Evidence-Chain]] | 验收检查表 7 项、平台层规范、冲突裁决最高层级 |
| [[概念/Compact]] | 恢复顺序位置、失真纠偏 4 步、平台层规范 |
| [[概念/Meta-Chunking]] | 论文全名、PPL 信息论定义、极长文档预处理 |
| [[概念/HyDE]] | 向量相似度定量数据（0.6 vs 0.9）、标签过滤 |
| [[概念/Memex]] | "谁来做维护"桥接洞察、与万维网对比、出版细节 |

### 元数据变更
- `status/seedling → status/evergreen`：AI产品化三元框架、Agent可观测性、Agent-Memory体系
- 所有页面 `updated` 更新为 `2026-06-10`
- 大量新增交叉 wiki-link

- 当前状态: **22 个来源, 8 个实体, 20 个概念**（不变）

---

## [2026-06-11] ingest | Google ADK State and Memory — Remember this

- 摄入一篇 Google ADK 关于 Agent State（短期状态）与 Memory（长期记忆）的深度文章（Megan O'Keefe, Amit Maraj，2025-08-01）
- 创建来源摘要: [[wiki/sources/google-adk-state-memory|Remember this — Agent State and Memory with ADK]]
- 关联概念:
  - [[概念/Agent-Memory体系]] — ADK 的 Session/Memory 体系具体实现
  - [[概念/RAG]] — 语义检索用于记忆召回
  - [[概念/Agent架构设计模式]] — ADK 原语支持
  - [[概念/Agent长任务方法论]] — 有状态执行的长任务模式
- 当前状态: **33 个来源, 10 个实体, 21 个概念**

---

## [2026-06-11] ingest | OpenAI Internal Data Agent — 六层 Context 体系深度解析

- 摄入一篇 OpenAI 内部数据智能体深度文章（Bonnie Xu, Aravind Suresh, Emma Tang，2026-05-27）
- 创建来源摘要: [[wiki/sources/openai-internal-data-agent|Inside OpenAI's In-House Data Agent — 深入了解 OpenAI 的内部数据智能体]]
- 关联概念:
  - [[概念/Agent-Memory体系]] — Layer 5 Memory 对应持久记忆理论
  - [[概念/RAG]] — 六层 Context 本质上是多层 RAG 架构
  - [[概念/Agent可观测性]] — 推理过程透明化、Eval 系统、CI 回归检测
  - [[概念/Agent长任务方法论]] — Workflow 封装、自纠错循环、跨步骤学习
- 当前状态: **34 个来源, 10 个实体, 21 个概念**

---

## [2026-06-11] ingest | Context、Memory 与 Knowledge 专题（批量 8 篇 + 综合更新）

> 本批次摄入来自 `raw/Context、Memory 与 Knowledge/` 目录的 8 篇文章，涉及上下文工程、Agent 记忆系统、Agent 技能三大主题，横跨 Anthropic/AWS/Microsoft/Google/OpenAI 五家厂商。

### 创建来源摘要（8 篇）

| # | 来源 | 核心贡献 |
|---|------|---------|
| 1 | [[wiki/sources/anthropic-context-engineering\|Effective Context Engineering]] | 上下文工程范式；注意力预算/上下文腐烂/Compaction/结构化笔记/子 Agent 三种长周期技术 |
| 2 | [[wiki/sources/anthropic-agent-skills\|Equipping Agents with Agent Skills]] | SKILL.md 开放标准；渐进式披露三层级；代码执行集成 |
| 3 | [[wiki/sources/aws-agentcore-episodic-memory\|AgentCore Episodic Memory]] | 两阶段 Episode 提取（Turn 级+Episode 级）；跨 Episode 反思；τ2-bench Pass^1 +11.4% |
| 4 | [[wiki/sources/aws-agentcore-long-term-memory\|AgentCore Long-Term Memory Deep Dive]] | 三大记忆策略（Semantic/Preference/Summary）+ 整合管线；89-95% 压缩率 |
| 5 | [[wiki/sources/microsoft-corpgen\|CORPGEN Digital Employees]] | 数字员工框架；层级规划+隔离子 Agent+分层记忆+经验学习；3.5x 完成率提升 |
| 6 | [[wiki/sources/microsoft-plugmem\|PlugMem Memory Module]] | 任务无关插件式记忆模块；知识记忆图；效用 vs 上下文消耗指标 |
| 7 | [[wiki/sources/google-adk-state-memory\|ADK State and Memory]] | ADK 短期状态与长期记忆；SQL/Vertex AI 存储 |
| 8 | [[wiki/sources/openai-internal-data-agent\|OpenAI Internal Data Agent]] | 六层 Context 体系；3,500+ 用户实战；Less is More / Guide the Goal / Meaning Lives in Code |

### 创建实体页面（3 个）
- [[entities/Amazon-Bedrock-AgentCore\|Amazon Bedrock AgentCore]] — AWS 全托管 Agent 记忆服务（四种记忆策略 + 情景记忆 Pipeline + τ2-bench 性能数据）
- [[entities/OpenAI\|OpenAI]] — AI 研究公司（六层 Context 体系、三条经验教训）
- [[entities/Microsoft-Research\|Microsoft Research]] — CORPGEN 数字员工框架与 PlugMem 通用记忆模块

### 创建概念页面（3 个）
- [[概念/上下文工程（Context Engineering）\|上下文工程（Context Engineering）]] — 从提示工程到上下文策划的范式演进（注意力预算、上下文腐烂、三种长周期技术）
- [[概念/Agent-Skills（Agent技能）\|Agent Skills（Agent 技能）]] — 渐进式披露的模块化 Agent 技能系统（SKILL.md、三级加载、代码执行）
- [[概念/数字员工（Digital Employee Pattern）\|数字员工模式（Digital Employee Pattern）]] — 多任务并发 Agent 架构（层级规划、隔离子 Agent、分层记忆、经验学习）

### 更新的概念页面
- [[概念/Agent-Memory体系\|Agent-Memory 体系]] — 新增 **Section F: 生产级记忆系统实现**（Bedrock AgentCore 四种记忆策略 + PlugMem + CORPGEN 分层记忆 + ADK 状态与记忆 + OpenAI 六层 Context + 生产级 vs 学术级对比表）

### 更新的实体页面
- [[entities/Anthropic\|Anthropic]] — 新增 Context Engineering 和 Agent Skills 贡献
- [[entities/Codex\|Codex]] — 新增 OpenAI 内部数据智能体的 Codex 增强上下文（Lesson #3: Meaning Lives in Code）

### 当前状态
- **已处理来源: 33 → +8 → 33**（已有旧来源合并后净增 8 篇新来源）
  - 实际累计：22（上一批）+ 3（Azure 企业级）+ 8（本批-Context/Memory/Knowledge） + 已有来源不变... 
- **实体页面: 13**（原有 10 + 新增 3）
- **概念页面: 24**（原有 21 + 新增 3）
- 关联文章：这 8 篇文章与 [[概念/Agent-Memory体系\|Agent-Memory体系]]、[[概念/Agent架构设计模式\|Agent架构设计模式]]、[[概念/上下文工程（Context Engineering）\|上下文工程]] 形成深度交叉链接

---

## [2026-06-13] ingest | Tools 与 MCP 专题（批量 3 篇）

> 本批次摄入来自 `raw/Tools 与 MCP/` 目录的 3 篇文章，全部来自 Anthropic，聚焦工具设计与 MCP 代码执行范式。

### 创建来源摘要（3 篇）

| # | 来源 | 核心贡献 |
|---|------|---------|
| 1 | [[wiki/sources/anthropic-code-execution-mcp\|Code Execution with MCP]] | MCP 代码执行模式：150K→2K tokens（-98.7%）、渐进式披露、隐私保护、状态持久化与 Skills |
| 2 | [[wiki/sources/anthropic-advanced-tool-use\|Introducing Advanced Tool Use]] | 三大功能：Tool Search Tool（85%缩减+Opus 4.5 79.5%→88.1%）、PTC（37%缩减+GIA 46.5%→51.2%）、Tool Use Examples（72%→90%） |
| 3 | [[wiki/sources/anthropic-writing-effective-tools\|Writing Effective Tools for AI Agents]] | 工具设计三轮迭代方法论 + 七大设计原则（选工具/命名空间/高信号/Token效率/描述优化/响应结构/注解） |

### 创建概念页面（2 个）
- [[概念/MCP 代码执行模式（Code Execution with MCP）\|MCP 代码执行模式（Code Execution with MCP）]] — 将 MCP 工具以代码 API 呈现，涵盖 Tool Search / PTC / Examples 三件套及其选择指南
- [[概念/工具设计法则（Tool Design Principles）\|工具设计法则（Tool Design Principles）]] — 为 Agent 编写工具的系统方法论与七大设计原则

### 更新的实体页面
- [[entities/Anthropic\|Anthropic]] — 新增 Code Execution with MCP、Advanced Tool Use、Writing Effective Tools 三项贡献和对应的 3 个来源

### 更新的概念页面
- [[概念/上下文工程（Context Engineering）\|上下文工程]] — 补充 MCP 代码执行模式和工具设计法则的交叉链接

### 当前状态
- **已处理来源**: 38（原有 35 + 新增 3）
- **实体页面**: 13（不变）
- **概念页面**: 26（原有 24 + 新增 2）
- 关联文章：这 3 篇文章与 [[概念/上下文工程（Context Engineering）\|上下文工程]]、[[概念/Agent-Skills（Agent技能）\|Agent Skills]]、[[概念/Agent架构设计模式\|Agent架构设计模式]]、[[概念/Agent运行框架（Harness）\|Agent运行框架]] 形成深度交叉链接

---

## [2026-06-13] ingest | Multi-Agent 与编排专题（批量 3 篇）

> 本批次摄入来自 `raw/Multi-Agent 与编排/` 目录的 3 篇文章，涵盖 Microsoft Azure 编排模式体系、Anthropic 多 Agent 系统实战、Google Cloud 多 Agent 参考架构。

### 创建来源摘要（3 篇）

| # | 来源 | 核心贡献 |
|---|------|---------|
| 1 | [[wiki/sources/azure-agent-orchestration-patterns\|AI Agent Orchestration Patterns]] | Azure 五种编辑模式全景（顺序/并发/群聊/交接/Magentic）+ 选择矩阵 + 实现考量（上下文/可靠性/安全/成本/可观测性/反模式/组合） |
| 2 | [[wiki/sources/anthropic-multi-agent-research-system\|How We Built Our Multi-Agent Research System]] | Anthropic Research 实战：Orchestrator-Worker 架构、+90.2% 性能提升、8 条提示工程原则、LLM-as-Judge 评估方法论、生产可靠性挑战 |
| 3 | [[wiki/sources/google-cloud-multi-agent-system\|Multi-Agent AI System in Google Cloud]] | 参考架构（ADK/A2A/MCP/Model Armor）、三个用例（金融/研究/供应链）、全栈设计考量 |

### 创建概念页面（1 个）
- [[概念/多Agent编排模式（Multi-Agent Orchestration Patterns）\|多Agent编排模式（Multi-Agent Orchestration Patterns）]] — 五种核心协调模式 + Anthropic 实战经验 + 实现注意事项（上下文/可靠性/安全/成本/可观测性/反模式）

### 更新的实体页面
- [[entities/Anthropic\|Anthropic]] — 新增 Multi-Agent Research System 贡献

### 更新的概念页面
- [[概念/Agent架构设计模式\|Agent 架构设计模式]] — 新增 3 篇来源引用，链接多Agent编排模式

### 当前状态
- **已处理来源**: 41（原有 38 + 新增 3）
- **实体页面**: 13（不变）
- **概念页面**: 27（原有 26 + 新增 1）
- 关联文章：这 3 篇文章与 [[概念/Agent架构设计模式\|Agent架构设计模式]]、[[概念/多Agent编排模式（Multi-Agent Orchestration Patterns）\|多Agent编排模式]]、[[概念/上下文工程（Context Engineering）\|上下文工程]]、[[概念/Agent可观测性\|Agent可观测性]] 形成深度交叉链接

---

## [2026-06-13] ingest | 优化 AI 智能体设计：提升对"提示注入"的免疫力 | OpenAI

- 摄入一篇 OpenAI 关于 Prompt Injection 防御的安全指南（OpenAI，2026-05-13）
- 创建来源摘要: [[wiki/sources/openai-prompt-injection-defense|优化 AI 智能体设计：提升对"提示注入"的免疫力]]
- 核心贡献：三方博弈模型（Three-Party Game Model）、Source-Sink 分析框架、Safe URL 缓解策略、Canvas/Apps 沙箱机制
- 关联概念:
  - [[概念/Agent安全蓝图]] — Source-Sink 分析框架的系统化落地（需创建）
  - [[概念/Agent可观测性]] — 异常通信检测和越权行为监控的基础设施
  - [[概念/Agent运行框架（Harness）]] — Sandbox 隔离与凭据管理是 Source-Sink 的具体工程实现
- 当前状态: **42 个来源, 13 个实体, 27 个概念**

---

## [2026-06-13] ingest | Safety、权限与 Human-in-the-loop 专题（批量 3 篇 + 综合更新）

> 本批次摄入来自 `raw/Safety、权限与 Human-in-the-loop/` 目录的 3 篇文章，覆盖 Microsoft Azure 安全蓝图、Anthropic 沙箱隔离、OpenAI 提示注入防御三大视角。

### 创建来源摘要（3 篇）

| # | 来源 | 核心贡献 |
|---|------|---------|
| 1 | [[wiki/sources/azure-agent-factory-safety-blueprint\|Agent Factory Safety Blueprint]] | Azure 安全蓝图：Entra Agent ID、跨提示注入分类器、PyRIT 红队评估、Purview/Defender 集成、6 步落地路线图 |
| 2 | [[wiki/sources/anthropic-claude-code-sandboxing\|Claude Code Sandboxing]] | OS 级沙箱：文件系统+网络双重隔离、84% 权限提示缩减、凭据永不进入沙箱、开源沙箱运行时 |
| 3 | [[wiki/sources/openai-prompt-injection-defense\|优化 AI 智能体设计：提升对提示注入的免疫力]] | 三方博弈模型、Source-Sink 分析框架、Safe URL 缓解策略、社会工程学视角的提示注入 |

### 创建概念页面（1 个）
- [[概念/Agent安全蓝图（Agent Safety Blueprint）\|Agent 安全蓝图（Agent Safety Blueprint）]] — 身份与权限/沙箱与隔离/对抗防御三层安全架构，融合三家厂商实践

### 更新的实体页面
- [[entities/Anthropic\|Anthropic]] — 新增 Claude Code Sandboxing 贡献
- [[entities/OpenAI\|OpenAI]] — 新增 Prompt Injection 防御贡献（三方博弈/Source-Sink/Safe URL）

### 当前状态
- **已处理来源**: 44（原有 41 + 新增 3）
- **实体页面**: 13（不变）
- **概念页面**: 28（原有 27 + 新增 1）
- 关联文章：这 3 篇文章与 [[概念/Agent安全蓝图（Agent Safety Blueprint）\|Agent 安全蓝图]]、[[概念/Agent可观测性\|Agent可观测性]]、[[概念/Agent运行框架（Harness）\|Agent运行框架]]、[[概念/AI产品化三元框架\|AI产品化三元框架]] 形成深度交叉链接

---

## [2026-06-13] ingest | Build Trustworthy AI Agents with Bedrock AgentCore Observability

- 摄入一篇 AWS 关于 Bedrock AgentCore 可观测性的深度文章（Ishan Singh 等 7 位作者，2025-09-10）
- 创建来源摘要: [[wiki/sources/aws-agentcore-observability|Build Trustworthy AI Agents with Bedrock AgentCore Observability]]
- 核心贡献：Runtime-hosted / Non-runtime 两种可观测性部署方案、OpenTelemetry 自定义属性（Baggage）、W3C Trace Context 高级追踪、CloudWatch Dashboard 三视图（Main/Per-Agent/Per-Session）、5 条生产最佳实践
- 关联概念:
  - [[entities/Amazon-Bedrock-AgentCore]] — AgentCore 平台的可观测性能力
  - [[概念/Agent可观测性|Agent 可观测性]] — AWS 视角的生产级可观测性方案，与 Troubleshooter 的 AgentOps 体系互补
  - [[概念/Agent安全蓝图（Agent Safety Blueprint）|Agent 安全蓝图]] — 可观测性与安全一体两面：看见 + 掌控
- 当前状态: **45 个来源, 13 个实体, 28 个概念**

---

## [2026-06-13] ingest | Building Multi-Tenant Agents with Amazon Bedrock AgentCore

- 摄入一篇 AWS 多租户 Agent 架构指南（AWS Blog, 2026-05-22, Part 1 of Series）
- 创建来源摘要: [[wiki/sources/aws-multi-tenant-agents|Building Multi-Tenant Agents with Amazon Bedrock AgentCore]]
- 核心贡献：10 大设计考量（Runtime/Model/Workflow/RAG/Identity/Auth/Memory/Trust/Cost/Guardrails）、3 种部署模型（Silo/Pool/Bridge）、Agent Identity vs Trust vs Discovery 辨析
- 关联概念:
  - [[entities/Amazon-Bedrock-AgentCore]] — AgentCore 平台的多租户架构能力
  - [[概念/Agent可观测性|Agent 可观测性]] — 多租户代价追踪与可观测性
  - [[概念/Agent安全蓝图（Agent Safety Blueprint）|Agent 安全蓝图]] — 多租户场景下的身份、隔离与 Guardrails
  - [[概念/Agent架构设计模式|Agent 架构设计模式]] — Silo/Pool/Bridge 模式在 SaaS 场景的实现
  - [[概念/Agent-Memory体系|Agent-Memory 体系]] — AgentCore 五层级命名空间隔离
- 当前状态: **46 个来源, 13 个实体, 28 个概念**

---

## [2026-06-13] ingest | Demystifying Evals for AI Agents — Anthropic 评估方法论深度解析

- 摄入一篇 Anthropic 关于 AI Agent 评估（Eval）的系统化指南（Mikaela Grace, Jeremy Hadfield, Rodrigo Olivares, Jiri De Jonghe）
- 创建来源摘要: [[wiki/sources/anthropic-demystifying-evals|Demystifying Evals for AI Agents]]
- 创建概念页面: [[概念/Agent评估|Agent 评估（Agent Evals）]] — 衡量 AI Agent 能力与可靠性的系统化评估方法论
- 核心贡献：三种评分器类型（Code-based / Model-based / Human）、能力 vs 回归 Eval、四种 Agent 类型专项评估（编码/对话/研究/计算机操作）、非确定性指标（pass@k / pass^k）、8 步路线图、Eval vs 其他方法对比表
- 关联概念:
  - [[概念/Agent可观测性|Agent 可观测性]] — Transcript 分析与 Eval 互补验证
  - [[概念/Agent架构设计模式|Agent 架构设计模式]] — 不同 Agent 类型的评估策略
  - [[概念/Agent长任务方法论|Agent 长任务方法论]] — 长任务评估的特殊挑战
  - [[概念/Agent运行框架（Harness）|Agent 运行框架]] — Eval Harness 与 Agent Harness 的配合
- 当前状态: **47 个来源, 13 个实体, 29 个概念**

---

## [2026-06-13] ingest | Evals、Observability 与生产运行专题（批量 4 篇 + 综合更新）

> 本批次摄入来自 `raw/Evals、Observability 与生产运行/` 目录的 4 篇文章，覆盖 AgentOps 运营体系、可观测性实现、多租户架构、Agent 评估方法论。

### 创建来源摘要（4 篇）

| # | 来源 | 核心贡献 |
|---|------|---------|
| 1 | [[wiki/sources/aws-agentops-operationalize\|AgentOps: Operationalize Agentic AI]] | AgentOps 四大支柱 + AgentOps 生命周期 + 多账户参考架构 + 四级评估（On-demand/Online）+ 四层遥测 |
| 2 | [[wiki/sources/aws-agentcore-observability\|Build Trustworthy Agents with Observability]] | AgentCore Observability 实现：Runtime 4 行代码 / 非 Runtime 环境变量 + OpenTelemetry + CloudWatch Dashboard |
| 3 | [[wiki/sources/aws-multi-tenant-agents\|Building Multi-Tenant Agents]] | Silo/Pool/Bridge 三种多租户模式 + 10 大设计考量 + Agent Identity/Trust/Discovery 区分 |
| 4 | [[wiki/sources/anthropic-demystifying-evals\|Demystifying Evals for AI Agents]] | 三种评分器（Code/Model/Human）+ 四类 Agent 评估 + pass@k/pass^k + 8 步路线图 + 评估框架 |

### 创建概念页面（1 个）
- [[概念/Agent评估（Agent Evaluation）\|Agent 评估（Agent Evaluation）]] — 三种评分器类型、四类 Agent 专项评估方法、非确定性指标、8 步搭建路线图、评估框架附录

### 更新的实体页面
- [[entities/Amazon-Bedrock-AgentCore\|Amazon Bedrock AgentCore]] — 新增 AgentOps、Observability、多租户架构三大能力板块；从"记忆服务"升级为"全托管 Agentic AI 平台"
- [[entities/Anthropic\|Anthropic]] — 新增 Demystifying Evals 贡献

### 当前状态
- **已处理来源**: 48（原有 44 + 新增 4）
- **实体页面**: 13（不变）
- **概念页面**: 29（原有 28 + 新增 1）
- 关联文章：这 4 篇文章与 [[概念/Agent评估（Agent Evaluation）\|Agent 评估]]、[[概念/Agent可观测性\|Agent 可观测性]]、[[概念/Agent运行框架（Harness）\|Agent 运行框架]]、[[概念/Agent架构设计模式\|Agent 架构设计模式]]、[[概念/Agent安全蓝图\|Agent 安全蓝图]] 形成深度交叉链接

## [2026-06-13] ingest | 大数据基建如何迈向 AI Infra？（上/下） — 苏奕嘉

- 创建来源摘要 [[wiki/sources/苏奕嘉-大数据基建迈向AI Infra]]
- 向 [[wiki/concepts/本体化语义层（Ontology-based Semantic Layer）|本体化语义层]] 概念页补充：
  - RAG/Prompt/SQL Agent 五条天花板（召回-语义断层、版本责任、错误藏于成功、跨对象歧义、无回归体系）
  - YLP 链路（NL → Candidate Graph → 语义组合 → YLP → Query Guard → SQL → Answer Contract → Trace/Golden/Feedback）
  - 数据负责人七项实操准备（业务对象清单、指标归属对象、对象关系梳理、经营问题集、语义权限、版本审核回滚、业务专家建模）
  - 三类资产框架（数据资产/语义资产/Agent 可用资产）
- 更新 [[wiki/index.md]] 添加新来源链接
