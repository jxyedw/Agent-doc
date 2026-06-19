---
title: "Introducing Advanced Tool Use on the Claude Developer Platform"
tags: [source, anthropic, tool-use, mcp]
created: 2026-06-13
updated: 2026-06-13
aliases: [Anthropic Advanced Tool Use, Tool Search Tool, PTC, Tool Use Examples]
type: source
---

# Introducing Advanced Tool Use on the Claude Developer Platform

**作者**: Bin Wu（Anthropic），contributed by Adam Jones, Artur Renault, Henry Tay, Jake Noble, Noah Picard, Sam Jiang
**平台**: Anthropic Claude Developer Platform
**核心主题**: 解决 MCP（[[MCP 代码执行模式]]）和 [[概念/Agent架构设计模式]] 中 tool use 的三个关键瓶颈

---

## 概述

随着 [[Anthropic]] MCP 生态的发展，工具调用面临三个严重问题：**上下文膨胀**（tool definitions 吃掉大量 context window）、**中间结果污染**（大量原始数据进入 context）、以及 **参数歧义**（JSON Schema 无法表达使用模式）。这篇文章提出了三项对应的新特性，分别解决上述瓶颈。

---

## Feature 1: Tool Search Tool（工具搜索工具）

### 问题背景

MCP tool definitions 消耗大量 context tokens。实际数据：

| MCP Server | Tool 数量 | Token 开销 |
|---|---|---|
| GitHub | 35 | ~26K tokens |
| Slack | 11 | ~21K tokens |
| Sentry | 5 | ~3K tokens |
| Grafana | 5 | ~3K tokens |
| Splunk | 2 | ~2K tokens |
| **合计** | **58** | **~55K tokens** |

接入 Jira（~17K tokens）后 overhead 接近 100K+ tokens。Anthropic 内部曾观察到 **134K tokens** 的 tool definitions 开销才做优化。此外，名称相似的 tools（如 `notification-send-user` vs `notification-send-channel`）容易导致调用错误，这是 [[概念/上下文工程]] 中的经典问题。

### 解决方案

将工具的加载方式从 **全部提前加载** 改为 **按需发现**。

**工作原理**：
1. 在 tool definition 中标记 `defer_loading: true`
2. 只有 Tool Search Tool 本身（~500 tokens）+ 少量核心非延迟工具加载到 context
3. Claude 在需要时主动搜索工具（例如搜索 "github"，只返回相关的 3-5 个工具）
4. 支持 **regex 搜索**、**BM25 搜索**、或 **自定义搜索**（如 embedding 搜索）
5. 可与 MCP 服务器配合：延迟整个 server，同时保留特定 tools 始终加载
6. **不会破坏 Prompt Caching**，因为延迟加载的工具被排除在初始 prompt 之外

### Token 节省效果

| 指标 | 传统方式 | 使用 Tool Search Tool | 改善 |
|---|---|---|---|
| 初始 token 开销 | ~77K tokens | ~8.7K tokens | **85% 减少** |
| Context window 保留 | — | 保留 95% | — |

### 准确率提升（内部 MCP 评测）

| 模型 | 不使用 | 使用 | 提升 |
|---|---|---|---|
| Opus 4 | 49% | 74% | **+25%** |
| Opus 4.5 | 79.5% | 88.1% | **+8.6%** |

### 决策框架

**使用 Tool Search Tool 当**：
- Tool definitions 总大小 > 10K tokens
- 多个 MCP Server 集成
- 工具选择准确率出现下降（尤其同名/近名工具）
- 工具数量 > 10 个

**跳过 Tool Search Tool 当**：
- 工具数量 < 10 个
- 所有工具在每次 session 中都会被调用
- tool definitions 非常精简

---

## Feature 2: Programmatic Tool Calling / PTC（编程式工具调用）

### 问题背景

传统工具调用的两大问题：
1. **上下文污染** — 10MB 的日志文件会完整进入 context；2,000 多条报销记录（50KB+）全部进入 context
2. **推理开销** — 每次工具调用都是一次完整推理 pass；20 次工具调用需要 20 次 API round-trip

### 解决方案

Claude **通过代码编排工具调用**，而非逐个进行 API round-trip。Claude 编写 Python 脚本，脚本中统一调用多个工具、处理输出结果、控制哪些内容进入 context。这是在 [[概念/Agent运行框架（Harness）]] 层面实现的优化。

**实现方式**：
1. 在 tool definition 中标记 `allowed_callers: ["code_execution_20250825"]`
2. Claude 编写包含编排逻辑的 Python 代码
3. 工具的结果由代码处理，**不进 Claude 的 context**
4. 只有最终 stdout / 最终结果进入 context

### 案例：超预算查询

**用户请求**："Which team members exceeded Q3 travel budget?"

| 维度 | 传统方式 | PTC 方式 |
|---|---|---|
| 工具调用次数 | 20 次 | 1 次代码执行 |
| 进入 context 的数据 | 2,000+ 报销项（50KB+） | 2-3 人超额结果（1KB） |
| 数据缩减 | — | **200KB → 1KB（99.5% 减少）** |

Claude 使用 `asyncio.gather` 并行调用多个工具，在代码中做过滤/聚合，只返回最终结论。

### 效率提升量化数据

| 指标 | 传统方式 | PTC 方式 | 改善 |
|---|---|---|---|
| Token 消耗 | 43,588 | 27,297 | **37% 减少** |
| 推理 pass 次数 | 20+ 次 | 1 次 | **19+ 次消除** |
| 内部知识检索准确率 | 25.6% | 28.5% | **+2.9%** |
| GIA 基准测试 | 46.5% | 51.2% | **+4.7%** |

### 决策框架

**使用 PTC 当**：
- 需要处理大型数据集（需要聚合、过滤、排序）
- 多步骤工作流（3+ 个依赖调用链）
- 需要代码层过滤/排序/转换后才能给 Claude 看
- 多个独立工具调用可以并行（`asyncio.gather`）

**跳过 PTC 当**：
- 简单的单次工具调用
- 需要模型看到所有中间结果
- 快速查询类操作

---

## Feature 3: Tool Use Examples（工具使用示例）

### 问题背景

JSON Schema 只能定义参数的结构和类型，但无法表达**实际使用模式**：
- 日期格式是 `YYYY-MM-DD` 还是 `MM/DD/YYYY`？
- ID 是 UUID 还是 `"USR-12345"`？
- 嵌套结构怎么用？
- 哪些参数通常会一起出现？

### 解决方案

在 tool definition 中添加 `input_examples` 字段，提供实际调用模式。这是 [[概念/上下文工程]] 中的经典 few-shot 实践。

**示例**：Support Ticket API 提供 3 个 input_examples：
- **Example 1**（严重 Bug）：带完整 contact 信息 + escalation（紧的 SLA 时限，几小时级别）
- **Example 2**（Feature Request）：有 reporter，但无 contact/escalation
- **Example 3**（内部任务）：只有标题

从这 3 个例子中，Claude 能学会：
- 日期/ID 的格式约定
- 嵌套结构的参数模式
- 可选参数之间的相关关系

### 准确率提升

| 指标 | 不使用 | 使用 | 改善 |
|---|---|---|---|
| 复杂参数处理准确率 | 72% | **90%** | **+18%** |

### 最佳实践

- 使用**真实数据**（不要写 `"string"`）
- 展示 **minimal / partial / full** 三种模式
- 每个工具 1-5 个示例
- 只针对有歧义的参数提供示例

### 决策框架

**使用 Tool Use Examples 当**：
- 参数是复杂的嵌套结构
- 有大量可选参数
- 有领域特定的格式惯例
- 多个工具功能相似，需要区分

**跳过 Tool Use Examples 当**：
- 简单的单参数工具
- 标准格式（URL、Email）被 schema 覆盖
- JSON Schema 的验证已经足够

---

## 特性组合策略

### 分层优化——从最大瓶颈开始

```
Context 膨胀严重？    → Tool Search Tool（先解决 token 开销）
中间结果污染严重？    → Programmatic Tool Calling（再解决数据污染）
参数格式经常出错？    → Tool Use Examples（最后消除歧义）
```

### 各特性配置要点

**Tool Search Tool 设置**：
- 给工具起**清晰的描述性名称和描述**
- 在 system prompt 中引导搜索策略
- 保持 3-5 个最常用工具**始终加载**（不延迟）

**PTC 设置**：
- 文档化工具返回格式（Claude 写编排代码时需要知道返回结构）
- 只有**可并行、幂等**的工具才 opt-in 给程序化编排
- 使用 `allowed_callers: ["code_execution_20250825"]` 控制哪些工具可被 PTC 调用

**Tool Use Examples 设置**：
- 使用真实、多样的数据
- 保持简洁（每个工具 1-5 个示例）
- 只覆盖有歧义的参数组合

---

## 相关页面

- [[Anthropic]] — 平台提供方
- [[概念/上下文工程]] — 所有三个特性都涉及上下文优化
- [[概念/Agent架构设计模式]] — MCP 工具调用是 agent 架构的核心
- [[MCP 代码执行模式]] — PTC 特性引入的新编程模式
- [[概念/Agent运行框架（Harness）]] — PTC 在运行框架层面实现编排
