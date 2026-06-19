---
title: "Writing effective tools for AI agents — using AI agents"
tags: [source, anthropic, tool-design, mcp]
created: 2026-06-13
updated: 2026-06-13
aliases: [Effective Tool Design for AI Agents]
type: source
---

# Writing Effective Tools for AI Agents

> **作者**: Ken Aizawa (with contributions from Barry Zhang, Zachary Witten, Daniel Jiang, et al.)
> **来源**: Anthropic
> **类型**: 工程方法论 + 设计原则

---

## 核心论点 (Core Thesis)

Tools 是一种**全新的软件类型**——它是确定性系统 (deterministic systems) 与非确定性 Agent (non-deterministic agents) 之间的契约。这要求我们从根本上重新思考软件开发实践。

### Tools vs 传统函数

| 维度 | 传统函数 | Tools |
|------|---------|-------|
| 契约双方 | 确定性系统 ↔ 确定性系统 | 确定性系统 ↔ 非确定性 Agent |
| 行为可预测性 | `getWeather("NYC")` 每次返回相同结果 | Agent 可能调用天气工具、从知识库回答、或反问澄清问题 |
| 设计哲学 | 精确、可组合、无歧义 | 友好、容错、引导性强 |

---

## 方法论：三步流程

### Step 1: 构建原型 (Build a Prototype)

- 快速手写 prototype
- 将 libraries/SDKs/MCP APIs 的文档提供给 Claude Code
- 包装成本地 MCP server 或 Desktop Extension (DXT) 进行测试
- 自己测试找出粗糙边缘，收集用户反馈

### Step 2: 运行评估 (Run an Evaluation)

生成大量基于真实使用场景的 evaluation tasks：

**好任务 (Strong)**：
- *"Schedule a meeting with Jane next week to discuss our latest Acme Corp project. Attach the notes from our last project planning meeting and reserve a conference room."*
- 需要多次 tool call，复杂度贴近真实

**差任务 (Weak)**：
- *"Schedule a meeting with jane@acme.corp next week."*
- 过于简化，无法充分测试 tool 设计的完整性

#### 评估设计要点

- 每个 prompt 搭配一个可验证的 response
- Verifier 可以是简单字符串对比，也可以用 LLM-as-judge
- **避免过于严格的 verifier**

#### 收集的指标

- 总运行时间 (total runtime)
- Tool call 数量
- Token 消耗量
- Tool 错误数

#### 分析结果

- 阅读 agent 的 reasoning / Chain-of-Thought 发现粗糙边缘
- 审查原始 transcripts（tool calls + responses）
- **大量冗余调用** → 分页/截断问题
- **大量参数错误** → 需要更清晰的参数描述
- **实例**：Claude 在 web search query 末尾追加 "2025" → 改进 tool description 后解决

### Step 3: 与 Agent 协作 (Collaborate with Agents)

- 将评估 transcripts 粘贴到 Claude Code
- Claude 重构 tools，确保自洽性 (self-consistency)
- 使用 held-out test sets 避免过拟合 (overfitting)
- **关键发现**：Claude 优化后的 tools 表现优于"专家"手写的 tools

---

## 七大工具设计原则 (Seven Principles for Writing Effective Tools)

### 1. 选择**正确**的工具（而非所有可能的工具）

- **更多工具 ≠ 更好的结果**
- 常见错误：把每个 API endpoint 都简单包装成一个 tool，不考虑 agent 的 affordances
- Agent 的上下文有限，软件的内存很廉价 → **为 Agent 的约束设计**

**合并功能的模式**（把多个底层操作封装到一个 tool 中）：
- ✅ `schedule_event`（内部合并 `list_users` + `list_events` + `create_event`）
- ✅ `search_logs`（替代 `read_logs`）
- ✅ `get_customer_context`（替代 `get_customer_by_id` + `list_transactions` + `list_notes`）

**设计原则**：每个 tool 应有清晰、独特的用途。过多或功能重叠的 tools 会分散 agent 注意力。

**搜索 vs 列表**：
- ❌ `list_contacts`（返回所有，不满足 agent 需求）
- ✅ `search_contacts` 或 `message_contact`

### 2. 命名空间化你的工具 (Namespace Your Tools)

- Agent 可能同时有数十个 MCP servers、数百个 tools
- Namespacing 通过公共前缀对相关 tools 进行分组

**命名方式**：
- 按服务：`asana_search`, `jira_search`
- 按资源：`asana_projects_search`, `asana_users_search`
- **前缀与后缀命名有显著差异**——需要通过 evaluate 选择最佳方式
- 良好的命名空间设计能减少 selection errors

### 3. 返回有意义的上下文 (Return Meaningful Context)

- 只返回**高信号** (HIGH SIGNAL) 信息
- **优先级**：上下文相关性 > 灵活性
- **避免**低级别的技术标识符：uuid、256px_image_url、mime_type
- **推荐**：name、image_url、file_type

> **关键发现**：将 UUID 解析为语义上有意义的名称 → 显著提升精确率，减少幻觉 (hallucinations)

**灵活性方案**：可以暴露 `response_format` 枚举参数（concise / detailed），让 agent 根据场景选择。

### 4. 优化 Token 效率 (Optimize for Token Efficiency)

- 分页 (Pagination)、范围选择、过滤、截断并带合理默认值
- Claude Code 默认限制 tool response 为 **25,000 tokens**
- 截断 + 有用的使用指引（helpful instructions）引导 agent 采用高效策略
- **错误响应**：应包含清晰、可操作的改进建议，而非晦涩的错误码

### 5. Prompt-Engineer Tool 描述 (Prompt-engineer Tool Descriptions)

- 像对**新员工**一样描述——把隐含的上下文显式化
- 参数命名要无歧义：`user_id` 而非 `user`

> **实证数据**：小幅度的描述改进就能带来显著效果——Sonnet 3.5 在 SWE-bench Verified 上达到 SOTA 的关键因素之一就是精确的 tool description 优化。

- **必须通过 eval 衡量改进效果**

### 6. 响应结构的重要性 (Response Structure Matters)

- XML、JSON、Markdown 等格式具有不同的性能特征
- **LLM 在匹配其训练数据格式时表现更好**
- **没有普适的最佳格式**——基于你自己的 evaluation 选择

### 7. MCP Tool Annotations

- 使用 tool annotations 声明 open-world 访问或破坏性操作（destructive changes）

---

## 关键引语

> *"Tools are a new kind of software which reflects a contract between deterministic systems and non-deterministic agents."*

> *"The tools that are most 'ergonomic' for agents also end up being surprisingly intuitive to grasp as humans."*

> *"What agents omit in their feedback and responses can often be more important than what they include."*

---

## 相关链接

- [[Anthropic]] — 来源组织
- [[概念/上下文工程]] — Tool 设计是上下文工程的核心实践
- [[概念/工具设计法则]] — 本页面建立的七大设计原则构成该概念的核心内容
- [[概念/Agent架构设计模式]] — Tool 设计是 Agent 架构的关键组成部分
