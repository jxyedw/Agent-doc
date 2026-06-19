---
title: "MCP 代码执行模式（Code Execution with MCP）"
tags: [concept, mcp, code-execution, tool-use, anthropic, status/seedling]
aliases: [Code Execution with MCP, MCP代码执行, MCP Code Mode, PTC]
created: 2026-06-13
updated: 2026-06-13
type: concept
sources:
  - anthropic-code-execution-mcp.md
  - anthropic-advanced-tool-use.md
---

# MCP 代码执行模式（Code Execution with MCP）

## 定义

MCP 代码执行模式是将 MCP（Model Context Protocol）工具以 **代码 API** 而非直接工具调用的方式呈现给 Agent 的范式。Agent 通过编写代码来编排工具调用，而不是通过交替的 LLM 推理回合逐个调用工具。

> "这些问题的很多解决方案——上下文管理、工具组合、状态持久化——在软件工程中早已有之。代码执行将这些成熟模式应用到 Agent 领域。"

## 核心问题

随着 MCP 生态快速扩展（数千个 MCP Server、全语言 SDK），Agent 可能连接数百甚至数千个工具，带来两个瓶颈：

### 1. 工具定义撑爆上下文窗口

典型场景：一个 5 服务器的 MCP 配置在对话开始前消耗约 55K token：

| MCP 服务 | 工具数 | Token 消耗 |
|---------|:------:|:---------:|
| GitHub | 35 | ~26K |
| Slack | 11 | ~21K |
| Sentry | 5 | ~3K |
| Grafana | 5 | ~3K |
| Splunk | 2 | ~2K |
| **合计** | **58** | **~55K** |

加入 Jira（~17K）后接近 100K+。Anthropic 实际观测到过 **134K token** 的预开销。

### 2. 中间结果反复进入上下文

传统模式下，每次工具调用的结果都流经模型。例如"从 Google Drive 下载会议记录并附到 Salesforce"的流程中，完整转录文本需在上下文中通过两次，50,000+ token 被消耗在中间结果上。

---

## 两种解决方案

### 方案 A：代码执行 + MCP（Code Execution with MCP）

将 MCP 工具以代码文件树的形式呈现：

```
servers/
├── google-drive/
│   ├── getDocument.ts     # 每个工具对应一个文件
│   └── index.ts
└── salesforce/
    ├── updateRecord.ts
    └── index.ts
```

Agent 通过探索文件系统发现工具（列出目录 → 按需读取特定工具文件）。从 150,000 token 降至 **2,000 token**——**98.7% 的缩减**。

### 方案 B：高级工具使用三件套（Advanced Tool Use）

Anthropic 发布的三个互补功能：

#### B1. Tool Search Tool（工具搜索工具）

**原理**：工具标记 `defer_loading: true`，Agent 在需要时通过搜索发现并加载工具。

- 传统方式：~77K token 预开销
- 搜索方式：~8.7K token，保留 **95%** 上下文窗口——**85% 缩减**
- 精度提升：Opus 4 从 49%→74%，Opus 4.5 从 79.5%→88.1%
- 不破坏 Prompt Caching（deferred tools 排除在初始提示外）

**使用决策**：

| 场景 | 推荐 |
|------|:----:|
| 工具定义 >10K token | ✅ |
| 工具选择精度问题 | ✅ |
| MCP 多服务器架构 | ✅ |
| 10+ 个工具 | ✅ |
| 小工具库（<10）或所有工具每轮都用到 | ❌ |

#### B2. Programmatic Tool Calling（程序化工具调用）

**原理**：Agent 编写 Python 代码编排多个工具调用，中间结果在代码执行环境中处理，只有最终输出进入上下文。

**关键数据**：
- Token 消耗：43,588 → 27,297（**-37%**）
- 内部知识检索：25.6% → 28.5%
- GIA 基准：46.5% → 51.2%

**代码示例**——预算合规检查：
```python
team = await get_team_members("engineering")
# 并行获取所有级别预算和费用
budget_results = await asyncio.gather(*[get_budget_by_level(l) for l in levels])
expenses = await asyncio.gather(*[get_expenses(m["id"], "Q3") for m in team])
# 聚合计算，只有最终结果进入上下文
exceeded = [{"name": m["name"], "spent": total, "limit": budget["travel_limit"]}
            for m, exp in zip(team, expenses) 
            if (total := sum(e["amount"] for e in exp)) > budgets[m["level"]]["travel_limit"]]
```

Agent 上下文只收到最终的 2-3 个超标人员，而非 2,000+ 行费用明细（200KB → 1KB）。

#### B3. Tool Use Examples（工具使用示例）

**原理**：在工具定义中添加 `input_examples`，提供具体的调用示例，弥补 JSON Schema 无法表达的使用模式。

**解决的问题**：Schema 定义了"什么是结构合法的"，但无法表达：
- 日期格式是什么（YYYY-MM-DD？）
- ID 约定是什么（UUID？"USR-12345"？）
- 嵌套结构在什么场景下使用
- 可选参数之间的相关性

**精度提升**：复杂参数处理从 **72%→90%**

**最佳实践**：使用真实数据、展示 minimal/partial/full 三种模式、每工具 1-5 个示例、只针对有歧义的参数。

---

## 四大优势

### 1. 渐进式披露（Progressive Disclosure）

Agent 通过文件系统导航按需读取工具定义。也可实现 `search_tools` 工具，支持三级粒度控制（仅名称、名称+描述、完整定义+Schema）。

### 2. 上下文高效的结果处理

在代码执行环境中过滤/聚合数据后再返回：

```python
# 10,000 行表格 → 代码中筛选 → 模型只看到 5 行
const allRows = await gdrive.getSheet({ sheetId: 'abc123' });
const pendingOrders = allRows.filter(row => row["Status"] === 'pending');
console.log(`Found ${pendingOrders.length} pending orders`);
console.log(pendingOrders.slice(0, 5));
```

循环、条件、错误处理等控制流用代码而非链式工具调用：

```python
# 用 while 循环轮询部署状态，而非交替工具调用
while (!found) {
  const messages = await slack.getChannelHistory({ channel: 'C123456' });
  found = messages.some(m => m.text.includes('deployment complete'));
  if (!found) await new Promise(r => setTimeout(r, 5000));
}
```

### 3. 隐私保护操作

中间结果默认留在执行环境中。MCP Client 可在数据到达模型前 **tokenize PII**：

```python
# Agent看到的是 tokenized 数据
# [EMAIL_1], [PHONE_1], [NAME_1]
# 真实数据从 Google Sheets 流到 Salesforce，从未经过模型
```

### 4. 状态持久化与 Skills

Agent 将中间结果写入文件，支持恢复执行：

```python
# 写入中间结果
await fs.writeFile('./workspace/leads.csv', csvData);
# 后续执行读取继续
const saved = await fs.readFile('./workspace/leads.csv', 'utf-8');
```

Agent 可将自己的代码持久化为可复用函数，配合 `SKILL.md` 形成结构化 [[概念/Agent-Skills（Agent技能）|Agent Skills]]。

---

## 选择指南

### 按瓶颈选择

| 你遇到的问题是 | 对应的方案 |
|-------------|----------|
| 工具定义撑爆上下文 | Tool Search Tool（defer_loading） |
| 大量中间结果污染上下文 | Programmatic Tool Calling |
| 工具参数错误、调用格式不对 | Tool Use Examples |

### 按场景选择

| 方案 | 最适用 | 不适用 |
|------|-------|-------|
| **代码执行 + MCP** | 大文件处理、复杂编排、隐私敏感场景 | 简单单工具调用 |
| **Tool Search Tool** | 多服务器、大工具库、选择精度问题 | 小工具库（<10个） |
| **PTC** | 3+ 步聚合工作流、并行操作 | 单一查询、需观察所有中间结果 |
| **Tool Use Examples** | 复杂嵌套参数、领域特定约定 | 简单参数、标准格式 |

三层协同：Tool Search → 找对工具 | PTC → 高效执行 | Examples → 正确调用

---

## 注意事项

代码执行引入自身的复杂度：
- 需要安全的沙箱执行环境（[[概念/Agent运行框架（Harness）|Sandbox]]）
- 资源限制和监控
- 运维开销需与 token 节省权衡

---

## 与知识库的联系

- [[概念/上下文工程（Context Engineering）|上下文工程]] — 代码执行是上下文工程"即时策略"的核心实现
- [[概念/Agent-Skills（Agent技能）|Agent Skills]] — 代码执行使 Agent 可将其代码持久化为可复用 Skill
- [[概念/Agent运行框架（Harness）|Agent 运行框架（Harness）]] — 需要安全沙箱支持代码执行
- [[概念/Agent架构设计模式|Agent 架构设计模式]] — PTC 改变了工具编排模式
- [[概念/Compact|Compact]] — 代码执行的上下文节省效果类似 Compaction
- [[entities/Anthropic|Anthropic]] — 三项功能的创造者
