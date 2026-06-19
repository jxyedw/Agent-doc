---
title: "工具设计法则（Tool Design Principles）"
tags: [concept, tool-design, agent, mcp, anthropic, status/seedling]
aliases: [Tool Design Principles, 工具设计, Writing Effective Tools, 工具开发规范]
created: 2026-06-13
updated: 2026-06-13
type: concept
sources:
  - anthropic-writing-effective-tools.md
  - anthropic-context-engineering.md
  - anthropic-advanced-tool-use.md
---

# 工具设计法则（Tool Design Principles）

## 定义

工具设计法则是为 AI Agent 编写工具的**系统性方法论**。工具是一种新型软件——**确定性系统与非确定性 Agent 之间的契约**，需要从根本上重新思考软件开发实践。

> "工具是确定性系统与非确定性 Agent 之间的契约。当用户问'我今天需要带伞吗？'，Agent 可能调用天气工具，可能用自己的知识回答，也可能先问澄清性问题。"

## 核心方法论：三轮迭代

### 第一轮：快速原型

1. 快速搭建工具原型
2. 或让 Claude Code 一次性生成工具（提供 API/SDK 文档）
3. 包装为本地 MCP Server 或 Desktop Extension (DXT)
4. 亲自测试，收集用户反馈

### 第二轮：系统评估

**创建评估任务**：
- 基于真实场景生成大量 Prompt-Response 对
- 好任务需多个工具调用（潜在数十个）
- 避免过于简单的"沙箱"环境

**收集指标**：
- 总运行时间、工具调用次数、Token 消耗、工具错误数
- 冗余调用 → 分页/截断参数需调整
- 参数错误 → 工具描述需改进

**分析结果**：
- 阅读 Agent 的推理链（CoT）发现粗糙边缘
- 审查原始转录（工具调用 + 响应）
- Agent 省略的内容往往比包含的更重要

### 第三轮：Agent 协作优化

- 将评估转录粘贴到 Claude Code
- Claude 可批量重构工具、确保自洽性
- 使用留出测试集（held-out test set）避免过拟合
- Claude 优化的工具在实验中超过了"专家"手写的工具

---

## 七大设计原则

### 原则一：选择合适的工具（而非实现所有工具）

> 更多工具 ≠ 更好的结果

**常见错误**：为每个 API 端点都包装一个工具，不考虑 Agent 的"可负担性"（affordances）。

**对比**：

| ❌ 不推荐 | ✅ 推荐 |
|-----------|--------|
| `list_contacts`（返回所有联系人不分页） | `search_contacts`（按关键词搜索） |
| `read_logs`（返回原始日志） | `search_logs`（仅返回相关行+上下文） |
| `get_customer_by_id` + `list_transactions` + `list_notes` | `get_customer_context`（一次编译所有相关客户信息） |
| `list_users` + `list_events` + `create_event` | `schedule_event`（查找可用性 + 安排会议） |

**核心思路**：Agent 的上下文有限，而计算机内存廉价丰富。工具应将多个离散操作封装在底层，减少上下文消耗。

### 原则二：命名空间化（Namespacing）

Agent 可能访问数十个 MCP Server、数百个工具。命名空间通过通用前缀分组：

- **按服务**：`asana_search`、`jira_search`
- **按资源**：`asana_projects_search`、`asana_users_search`

前缀 vs 后缀命名在不同模型中效果不同——建议通过评估选择。

### 原则三：返回高信号上下文

- 返回**仅高信号**信息
- 优先级：上下文相关 > 灵活性
- 避免低层级技术标识符（UUID、256px_image_url、mime_type）
- 偏好：name、image_url、file_type
- 将 UUID 解析为语义可读的名称 → **显著减少幻觉**
- 可通过 `response_format` 枚举（concise/detailed）提供灵活性

### 原则四：优化 Token 效率

- 对可能消耗大量上下文的工具响应实现分页、范围选择、过滤、截断
- Claude Code 默认限制工具响应为 **25,000 token**
- 截断 + 帮助性提示 → 引导 Agent 使用更高效的策略
- 错误响应：清晰、可操作的建议，而非模糊的错误码

**错误响应对比**：

| ❌ 无帮助 | ✅ 有帮助 |
|-----------|---------|
| `Error: Invalid input` | `Error: 'user' parameter expects 'user_id' format (e.g., 'USR-xxxx'). Received: 'john'` |

### 原则五：提示词工程化工具描述

- 像向新员工描述一样写工具描述——使隐含上下文显式化
- 参数名称无歧义：`user_id` 优于 `user`
- **小改动带来大提升**：Sonnet 3.5 在 SWE-bench Verified 上达到 SOTA 正是因为工具描述的精准优化
- 用评估衡量每次改动的影响

### 原则六：响应结构影响性能

- XML、JSON、Markdown 各有不同性能特征
- LLM 在与训练数据匹配的格式上表现更好
- 没有通用最优解——基于自己的评估选择

### 原则七：使用 MCP 工具注解

- 通过 [tool annotations](https://modelcontextprotocol.io/specification/2025-06-18/server/tools) 标明哪些工具需要开放世界访问或会产生破坏性更改

---

## Agent 工具 vs 传统 API 对比

| 维度 | 传统 API / 函数 | Agent 工具 |
|------|---------------|-----------|
| **消费者** | 其他开发者（确定性系统） | LLM Agent（非确定性系统） |
| **行为** | 相同输入 → 相同输出 | 相同输入 → 可能不同策略 |
| **设计目标** | 灵活性、通用性 | 上下文高效、高信号 |
| **成功标准** | 功能正确 | Agent 能否正确理解和调用 |
| **参数设计** | 完整、灵活 | 防错（Poka-yoke）、无歧义 |
| **响应设计** | 完整数据 | 高信号、可截断 |

---

## 工具开发工作流

```
快速原型 → 评估（真实场景任务）→ 分析（CoT + 指标）→ Agent 优化 → 留出测试集验证
    ↑                                                                     │
    └────────────────────────────── 迭代 ──────────────────────────────────┘
```

## 与知识库的联系

- [[概念/上下文工程（Context Engineering）|上下文工程]] — 工具设计是上下文工程"工具设计"部分的具体方法论
- [[概念/MCP 代码执行模式（Code Execution with MCP）|MCP 代码执行模式]] — 高级工具使用三件套（Tool Search / PTC / Examples）互为补充
- [[概念/Agent架构设计模式|Agent 架构设计模式]] — ACI（Agent-Computer Interface）设计的具体实践
- [[概念/Agent-Skills（Agent技能）|Agent Skills]] — 工具是 Skill 的核心组成部分
- [[概念/Agent可观测性|Agent 可观测性]] — 工具调用日志与评估指标
- [[entities/Anthropic|Anthropic]] — 工具设计方法论的提出者
