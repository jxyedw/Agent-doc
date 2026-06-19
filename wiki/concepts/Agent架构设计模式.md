---
title: "Agent 架构设计模式"
tags: [concept, agent, architecture, pattern, workflow, status/evergreen]
aliases: [Agent Architecture Patterns, Agent 工作流模式, Agent Workflow Patterns]
created: 2026-06-06
updated: 2026-06-13
type: concept
sources:
  - anthropic-building-effective-agents.md
  - openai-practical-guide-building-agents.md
  - openai-unrolling-codex-agent-loop.md
  - google-adk-agent-development-kit.md
  - aws-bedrock-agents-how-it-works.md
  - microsoft-autogen-introduction.md
  - yao-react-reasoning-acting.md
  - google-cloud-design-pattern-agentic-ai.md
  - google-cloud-architecture-components.md
  - microsoft-azure-building-agent.md
  - microsoft-corpgen.md
  - azure-agent-orchestration-patterns.md
  - anthropic-multi-agent-research-system.md
  - google-cloud-multi-agent-system.md
---

# Agent 架构设计模式

## 定义

Agent 架构设计模式是构建 AI Agent 系统的**可复用方案目录**。涵盖从底层的 ReAct 推理循环到顶层多 Agent 协作架构的完整模式谱系。不同厂商（Anthropic、OpenAI、Google、AWS、Microsoft）的框架各有侧重，但底层模式高度一致。

---

## 基础模式：ReAct 循环

所有 Agent 架构的**理论基础**。来自 [[wiki/sources/yao-react-reasoning-acting|ReAct 论文]]（Yao et al., 2022）。

```
Thought（推理）→ Action（行动）→ Observation（观察）→ Thought → ...
```

- Thought：LLM 生成的推理轨迹，引导下一步
- Action：调用外部工具/API
- Observation：工具返回的结果，作为下一步的输入

**现代变体**：各框架的 Agent Loop 都基于此——Anthropic 的 Agent Loop、OpenAI 的 `Runner.run()`、Bedrock 的编排循环、ADK 的 Runner。

### ReAct 论文评测数据

来自 [[wiki/sources/yao-react-reasoning-acting|ReAct 论文]] 的关键实验结果：

- **ALFWorld（具身推理环境）**：ReAct 在成功率上超越模仿学习和强化学习方法 **+34%**（绝对提升）
- **WebShop（在线购物环境）**：ReAct 超越基线 **+10%**
- **few-shot 效率**：ReAct 仅需 **1-2 个 in-context examples** 即可达到最佳性能，无需大规模微调
- **HotpotQA / Fever（问答+事实验证）**：ReAct 通过与 Wikipedia API 交互，克服了 CoT（思维链）的幻觉和错误传播问题

### 人类可解释性提升

ReAct 论文的另一重要发现是**人类可解释性显著提升**。与纯思维链推理相比：

- ReAct 生成的任务解决轨迹更接近人类思维方式，推理步骤与外部行动交织
- 工具的观察结果可以作为推理的"事实锚点"，让人类更容易验证模型每一步是否合理
- 与无推理轨迹的基线相比，ReAct 的决策过程更透明、更可审计

---

### Agent Loop 实现模式：以 Codex 为例

来自 [[wiki/sources/openai-unrolling-codex-agent-loop|OpenAI Codex 智能体循环深度解析]]，本节从 OpenAI Codex CLI 的实际工程实现出发，深入展示 Agent Loop 的底层构建细节，是对"基础模式：ReAct 循环"的具体化工程映射。

#### 1. Agent Loop 核心流程

Codex 的 Agent 循环遵循 ReAct 范式，但在工程上体现为一个精密的循环流程：

```
用户输入 → Prompt 构建 → 模型推理（Responses API）→
输出 Token 流 → 工具调用（function_call）→
工具执行 → 观察追加到 Prompt → 下一轮推理 →
...（循环）→ 助手消息（终结）
```

一次对话**轮次（Turn）**可能包含多次"推理+工具调用"的循环迭代。每个轮次结束时模型输出一条助手消息（assistant message），标志控制权交还给用户。当用户输入新消息时，包括之前所有轮次的消息和工具调用在内的完整对话历史，都会被纳入新轮次的 Prompt 中。

#### 2. Prompt 构建（以 Responses API 为例）

Codex 使用 OpenAI Responses API 进行模型推理。API 请求有三个核心字段：

- **`instructions`**：系统/开发者消息，内容来自模型特定的指令文件（如 `gpt-5.2-codex_prompt.md`），路径在 `~/.codex/config.toml` 中配置
- **`tools`**：工具定义列表（JSON 数组），需符合 Responses API schema
- **`input`**：消息历史列表，每个元素是包含 `type`、`role`、`content` 的 JSON 对象

Codex 在构建首次推理请求时，按以下顺序组装 `input` 的初始化部分（在添加用户消息之前插入）：

**沙盒权限描述（`role=developer`）**：基于 `workspace_write.md` 和 `on_request.md` 等 Markdown 代码片段模板构建，描述文件权限和网络访问规则。此沙盒仅作用于 Codex 内置的 `shell` 工具，MCP 等其他工具不受其限制：
```
<permissions instructions>
  - description of the sandbox explaining file permissions and network access
  - instructions for when to ask the user for permissions to run a shell command
  - list of folders writable by Codex, if any
</permissions instructions>
```

**开发者指令（`role=developer`，可选）**：来自用户 `~/.codex/config.toml` 中的 `developer_instructions` 配置项。

**用户指令（`role=user`，可选）**：聚合自多个来源：
- `$CODEX_HOME` 目录下的 `AGENTS.override.md` 和 `AGENTS.md` 内容
- 从 Git/项目根目录开始向上逐级遍历，添加 `AGENTS.override.md`、`AGENTS.md` 或 `config.toml` 中 `project_doc_fallback_filenames` 指定的文件（默认 32 KiB 大小限制）
- 已配置的 Skills 元数据和 Skills 使用说明

**环境上下文（`role=user`）**：描述当前运行环境：
```
<environment_context>
  <cwd>/Users/mbolin/code/codex5</cwd>
  <shell>zsh</shell>
</environment_context>
```

完成上述初始化后，用户消息追加为 `input` 中的最后一项，开始第一轮对话：

```json
{
  "type": "message",
  "role": "user",
  "content": [
    {
      "type": "input_text",
      "text": "Add an architecture diagram to the README.md"
    }
  ]
}
```

**`tools` 列表示例**：包含 Codex 内置工具、Responses API 工具和 MCP 工具：

```json
[
  {
    "type": "function",
    "name": "shell",
    "description": "Runs a shell command and returns its output...",
    "strict": false,
    "parameters": {
      "type": "object",
      "properties": {
        "command": {"type": "array", "description": "The command to execute"},
        "workdir": {"description": "The working directory"},
        "timeout_ms": {"description": "The timeout for the command"}
      },
      "required": ["command"]
    }
  },
  {
    "type": "function",
    "name": "update_plan",
    "description": "Updates the task plan...",
    "strict": false,
    "parameters": {
      "type": "object",
      "properties": {
        "plan": {},
        "explanation": {}
      },
      "required": ["plan"]
    }
  },
  {
    "type": "web_search",
    "external_web_access": false
  },
  {
    "type": "function",
    "name": "mcp__weather__get-forecast",
    "description": "Get weather alerts for a US state",
    "strict": false,
    "parameters": {
      "type": "object",
      "properties": {
        "latitude": {},
        "longitude": {}
      },
      "required": ["latitude", "longitude"]
    }
  }
]
```

Responses API 收到请求后，服务器会按 `instructions`、`tools`、`input` 的顺序构建最终提示，其中 `system message` 的内容由服务器端控制，`tools` 和 `instructions` 由客户端决定。

#### 3. 工具调用的完整生命周期

工具调用在 Codex 中经历完整的生命周期：

1. **模型输出 function_call**：模型推理产生一个或多个 `type=function_call` 的输出项
2. **追加到 input**：Codex 将 function_call 对象追加到 `input` 数组
3. **执行工具**：在本地执行对应的工具（如运行 shell 命令）
4. **追加 function_call_output**：将工具执行结果作为 `type=function_call_output` 追加到 `input`
5. **再次推理**：更新后的 `input` 用于下一次 Responses API 请求，循环继续

一个典型的中间 `input` 状态（包含推理轨迹、函数调用和调用结果）：

```json
[
  /* 原始 input 中的项目（5个） */
  {
    "type": "reasoning",
    "summary": [
      {"type": "summary_text", "text": "**Adding an architecture diagram for README.md**\n\nI need to..."}
    ],
    "encrypted_content": "gAAAAABpaDWNMxMeLw..."
  },
  {
    "type": "function_call",
    "call_id": "call_8675309...",
    "name": "shell",
    "arguments": "{\"command\":\"cat README.md\",\"workdir\":\"/Users/mbolin/code/codex5\"}"
  },
  {
    "type": "function_call_output",
    "call_id": "call_8675309...",
    "output": "<p align=\"center\"><code>npm i -g @openai/codex</code>..."
  }
]
```

Codex 的工具分为三类：

| 工具类别 | 说明 | 示例 |
|---------|------|------|
| **内置工具** | Codex CLI 自带 | `shell`（本地进程执行）、`update_plan`（任务计划更新） |
| **Responses API 工具** | API 提供的标准工具 | `web_search`（网页搜索） |
| **MCP 工具** | 通过 MCP 服务器动态提供 | 天气查询、数据库访问等 |

工具列表可在对话过程中动态变化。MCP 服务器可通过 `notifications/tools/list_changed` 通知动态更改可用工具列表。

#### 4. 提示缓存策略

提示缓存是 Codex 性能优化的核心策略。缓存命中的条件是**精确前缀匹配**——旧提示必须作为新提示的精确前缀。这一约束深刻影响了 Codex 的整个架构设计。

**为什么缓存至关重要**：模型采样的成本远高于网络流量成本。一旦命中缓存，模型采样开销从**二次复杂度降为线性复杂度**，这是 Codex 团队最主要的性能优化方向。

**可能导致缓存未命中的操作**：
- 对话中途更改 `tools` 列表（工具定义序列必须保持固定）
- 更改模型（本质上是改变了 `instructions` 中的模型特定指令）
- 更改沙盒配置、审批模式或当前工作目录
- MCP 工具列表动态变化

**Codex 团队的优化策略**：对可能破坏缓存的配置变更，不修改已有消息，而是向 `input` **追加新的消息**：
- 沙盒配置或审批模式变化 → 追加一条新的 `role=developer` 消息（格式同原始 `<permissions instructions>`）
- 当前工作目录变化 → 追加一条新的 `role=user` 消息（格式同原始 `<environment_context>`）

**缓存纪律**：Codex 团队在引入可能损害缓存的新功能时必须非常谨慎。早期对 MCP 工具的支持曾因工具枚举顺序不固定（排序 bug）导致缓存频繁未命中（PR [#2611](https://github.com/openai/codex/pull/2611) 修复此问题）。

#### 5. 上下文压缩（Compaction）

为避免耗尽模型上下文窗口，Codex 实现了两种压缩机制：

**手动压缩（`/compact` 命令）**：使用现有对话加上自定义摘要指令查询 Responses API，将生成的摘要内容作为新的 `input` 用于后续对话轮次。早期版本依赖此方式（PR [#1527](https://github.com/openai/codex/pull/1527)）。

**自动压缩（Responses API 原生端点）**：`/responses/compact` 端点进行更高效的对话压缩。该端点返回一个可替换先前 `input` 的项目列表，包含：
- 一个 `type=compaction` 项目
- 一个不透明的 `encrypted_content` 项目（保存模型对原始对话的潜在理解）

当 Token 总数超过 `auto_compact_limit` 阈值时，Codex 自动触发压缩，释放上下文窗口以继续对话。

#### 6. 多轮对话

每次用户输入新消息时，上一轮的助手消息和用户的新消息都被追加到 `input` 数组中：

```json
[
  /* 上一轮 Responses API 请求中所有项目 */
  {
    "type": "message",
    "role": "assistant",
    "content": [
      {
        "type": "output_text",
        "text": "I added a diagram to explain the client/server architecture."
      }
    ]
  },
  {
    "type": "message",
    "role": "user",
    "content": [
      {
        "type": "input_text",
        "text": "That's not bad, but the diagram is missing the bike shed."
      }
    ]
  }
]
```

对话历史随轮次持续增长，但一个关键的设计约束贯穿始终：**旧提示始终是新提示的精确前缀**，从而最大化缓存命中率。

#### 7. 技术要点总结

- **ZDR（零数据保留）支持**：Codex 不使用 `previous_response_id` 参数，保持请求完全无状态。这简化了服务端实现，也满足 ZDR 合规要求——不依赖需要服务端存储数据的 `previous_response_id`（相关 PR：[#642](https://github.com/openai/codex/pull/642)、[#1641](https://github.com/openai/codex/pull/1641)）
- **成本优化优先序**：模型采样成本 >> 网络流量成本，因此缓存是首要优化目标
- **工程核心约束**：保持精确前缀匹配是团队的核心设计纪律，所有功能变更都需评估对缓存的影响
- **静态工具枚举**：工具列表必须以固定顺序排列，避免因枚举顺序不一致导致缓存未命中
- **响应流式处理**：Codex 将 Responses API 返回的 SSE 流（`response.output_text.delta`、`response.output_item.added` 等事件）转换为内部事件对象，支持 UI 流式输出并自动维护 `input` 增量

## 5 种 Workflow 模式（Anthropic 分类）

来自 [[wiki/sources/anthropic-building-effective-agents|Building Effective AI Agents]]，按复杂度递增：

```
简单 ←────────────────────────────────────────→ 复杂
Prompt Chaining → Routing → Parallelization → Orchestrator-Workers → Evaluator-Optimizer
```

| 模式 | 核心机制 | 最佳场景 | 对应框架实现 |
|------|---------|---------|-------------|
| **Prompt Chaining** | 顺序执行，每步处理上一步输出 | 文档处理、翻译 | ADK SequentialAgent |
| **Routing** | 分类→定向到专业处理器 | 客服分流、模型路由 | Manager Triage |
| **Parallelization** | Sectioning（独立子任务）/ Voting（多次执行） | 安全审查、评估 | ADK ParallelAgent |
| **Orchestrator-Workers** | 中央 LLM 动态分解→分发→合成 | 编码、复杂搜索 | Manager Agent |
| **Evaluator-Optimizer** | 生成+评估=循环迭代 | 翻译、代码生成 | Validation Loop |

---

## 增强型 LLM —— 基本构建单元

来自 [[wiki/sources/anthropic-building-effective-agents|Building Effective AI Agents]]，所有 Agent 系统的基本构建块是**增强型 LLM（Augmented LLM）**：

```
LLM + Retrieval + Tools + Memory = Augmented LLM（基本构建单元）
```

- **LLM**：核心推理引擎
- **Retrieval**：检索外部知识
- **Tools**：工具调用能力
- **Memory**：记忆与上下文管理

当前 LLM 模型能够主动使用这些增强能力——生成自己的搜索查询、选择合适的工具、决定保留哪些信息。Anthropic 建议在实现时关注两个关键点：**针对用例定制增强能力**，以及**为 LLM 提供简洁、文档完善的接口**（如 MCP 协议）。

## 三条核心设计原则

同篇文章总结的 Agent 构建三原则：

1. **保持简单（Simplicity）**：用最简单的方案解决问题，只在必要时增加复杂度。先用单 LLM 调用 + 检索 + in-context examples 尝试，复杂模式逐步添加
2. **优先透明性（Transparency）**：明确展示 Agent 的规划步骤。ReAct 风格的思考轨迹让决策过程可审计、可调试
3. **精心设计 ACI（Agent-Computer Interface）**：投入与 HCI 同等的精力来设计 Agent 的工具接口

### ACI（Agent-Computer Interface）完整指南

ACI 是 Anthropic 提出的核心概念，强调将工具接口设计置于与人类交互接口同等重要的位置：

#### 工具格式选择
同一个动作可以用多种方式指定（diff vs 重写整个文件、JSON vs Markdown），但 LLM 对不同格式的处理能力差异显著：

| 建议 | 说明 |
|------|------|
| 给模型足够的 token 来"思考" | 避免模型在格式约束下写出错误的输出 |
| 格式贴近自然文本 | 保持与互联网文本中常见格式一致 |
| 避免格式开销 | 不用跟踪数千行的行号变化、不用对代码进行转义 |

#### Poka-yoke 防错
借鉴丰田生产系统的**防错法**（Poka-yoke），修改工具参数设计使模型更难犯错。Anthropic 在 SWE-bench Agent 中发现：
- 模型在使用相对路径时经常出错（Agent 切换工作目录后路径失效）
- 解决方案：**强制使用绝对路径**
- 结果：模型在使用这个修改后的工具时**完全没有错误**

#### 关键经验
**优化工具的时间比优化 prompt 更多**。Anthropic 在构建 SWE-bench Agent 时，大部分优化时间花在工具设计上，而非整体 prompt。好的工具定义应该包含：示例用法、边界情况、输入格式要求、清晰的工具边界。

## 客户支持和编码 Agent 案例

来自 [[wiki/sources/anthropic-building-effective-agents|Anthropic]] 的实践经验：

### 客户支持 Agent
客户支持是 Agent 最自然的应用场景之一，核心优势：

| 特征 | 说明 |
|------|------|
| **自然对话流** | 对话式交互同时需要外部信息和行动能力 |
| **工具集成** | 可集成客户数据、订单历史、知识库文章 |
| **程序化操作** | 退款、更新工单等操作可编程处理 |
| **可衡量成功** | 通过用户定义的分辨率清晰衡量效果 |

多家公司已通过**按成功分辨率收费**的定价模型证明了 Agent 的有效性。

### 编码 Agent
软件开发展示出 Agent 的最大潜力，从代码补全发展到自主问题解决：

- **可验证性**：代码方案可通过自动化测试验证
- **迭代改进**：Agent 可利用测试结果作为反馈进行迭代
- **结构化问题**：问题空间定义清晰明确
- **客观度量**：输出质量可客观衡量

Anthropic 的 SWE-bench Verified Agent 已能仅根据 PR 描述解决真实 GitHub Issue。

## Google Cloud 模式全景

来自 [[wiki/sources/google-cloud-design-pattern-agentic-ai|Google Cloud Architecture Center]] 的完整模式目录，提供了比 Anthropic 5 模式更细粒度的分类。

### 确定性工作流模式（无模型编排）

这些模式使用预定义逻辑而非 AI 模型来编排子 Agent。

| 模式 | 核心机制 | 最佳场景 | 对应已有模式 |
|------|---------|---------|-------------|
| **Sequential（顺序）** | 预定义线性顺序，前一个输出是后一个输入 | 数据处理流水线 | Prompt Chaining |
| **Parallel（并行）** | 多个子 Agent 同时独立执行 | 多源数据收集 | Parallelization (Sectioning) |
| **Loop（循环）** | 重复执行直到终止条件满足 | 监控轮询 | — |
| **Review & Critique（审查批评）** | 生成 + 评估 = 循环迭代 | 代码审查、安全审核 | Evaluator-Optimizer |
| **Iterative Refinement（迭代优化）** | 循环中逐步改进输出 | 写作、复杂生成 | Loop 的子模式 |

### 动态编排模式（AI 模型驱动）

这些模式使用 AI 模型来动态路由和编排任务。

| 模式 | 核心机制 | 最佳场景 | 对应已有模式 |
|------|---------|---------|-------------|
| **Coordinator（协调器）** | 中央 Agent 动态路由到专业 Agent | 客服分流 | Manager |
| **Hierarchical Task Decomposition（层级分解）** | 多层分解复杂任务，嵌套编排 | 复杂研究项目 | Coordinator 的泛化 |
| **Swarm（群体）** | 全对全通信，无中央协调，协作迭代 | 创意设计、多角度辩论 | — |

### 特殊模式

| 模式 | 说明 | 适用场景 |
|------|------|---------|
| **ReAct** | Thought → Action → Observation 循环 | 动态规划任务 |
| **Human-in-the-loop** | 预定义检查点等待人工介入 | 高风险操作、合规需求 |
| **Custom Logic** | 代码实现的条件分支和混合模式 | 不满足标准模式的特殊流程 |

### 模式选择矩阵

| 工作负载特征 | 推荐模式 |
|-------------|---------|
| 弹性预定义顺序流程 | Sequential |
| 可并行执行的独立子任务 | Parallel |
| 需要迭代改进的生成任务 | Iterative Refinement / Loop |
| 多步骤+外部工具的结构化任务 | **单 Agent**（起步） |
| 需要动态路由到专业 Agent | Coordinator |
| 模糊、开放、需多层分解 | Hierarchical Task Decomposition |
| 需多角度辩论创意 | Swarm |
| 需独立验证步骤 | Review & Critique |
| 需动态规划和适应 | ReAct |
| 高安全/合规需求 | Human-in-the-loop |
| 混合模式/特殊流程 | Custom Logic |

### 模式成本与延迟分析

| 模式 | 相对延迟 | 相对成本 | 说明 |
|------|---------|---------|------|
| **Sequential** | 中 | 中 | 线性执行，延迟 = 各步之和 |
| **Parallel** | 低-中 | 高 | 并行降低延迟但增加即时资源消耗 |
| **Loop / Iterative Refinement** | 高 | 高 | 循环次数不确定，成本和延迟累积 |
| **ReAct** | 中-高 | 中-高 | 多步推理循环，视工具调用次数而定 |
| **Review & Critique** | 中-高 | 中-高 | 生成+评估至少两次模型调用，迭代越多成本越高 |
| **Coordinator** | 高 | 高 | 协调器 + 专业 Agent 多次模型调用 |
| **Hierarchical Task Decomposition** | 非常高 | 非常高 | 多层嵌套，模型调用次数指数级增长 |
| **Swarm** | 非常高 | 非常高 | 全对全通信，多轮对话，最高成本模式 |
| **Human-in-the-loop** | 非常高 | 中 | 人工审批延迟不可预测，但可节省错误成本 |
| **Custom Logic** | 取决于实现 | 取决于实现 | 代码执行通常低成本，模型调用取决于混合程度 |

---

## 企业级架构组件

来自 [[wiki/sources/google-cloud-architecture-components|Google Cloud 组件选型指南]] 和 [[wiki/sources/microsoft-azure-building-agent|Azure 企业级 Agent 指南]]，生产级 Agent 系统需考虑的 7 大组件：

```
前端框架 → Agent 开发框架 → Agent 工具(MCP) → Agent 记忆(短期/长期) → AI 模型 → 模型运行时 → Agent 运行时
```

### 多租户（Multitenancy）— Azure 视角

企业级 Agent 平台的核心挑战：安全高效地服务多个客户。Azure 提出四大设计领域：
1. **逻辑 vs 物理隔离**：推荐混合模型
2. **身份与访问控制**：Entra ID + Managed Identities
3. **数据隔离**：per-tenant 向量命名空间/索引
4. **可观测性**：按租户跟踪使用和成本

> 详细内容见 [[wiki/sources/microsoft-azure-building-agent|Building your Agent on Azure]]

### Azure 4 层架构视角

Azure 将企业级 Agent 架构划分为**四个核心设计层**：

1. **Multitenancy（多租户）**：安全高效地服务多个客户（见上节）
2. **Application Layer（应用层）**：用户通过 API、Teams App、Web 界面与 Agent 交互的界面层，负责租户感知的请求路由和身份验证
3. **Orchestration Layer（编排层）**：协调推理、工具使用和动作执行的核心智能层
4. **Context Layer（上下文层）**：通过向量搜索、记忆存储和实时数据集成来检索、组织和推理相关知识的认知层

#### 编排层 5 项核心职责

| 职责 | 说明 | Azure 实现 |
|------|------|-----------|
| **意图理解** | 将用户提示或 API 调用转化为结构化动作或目标 | Azure Functions + Azure OpenAI |
| **上下文组装** | 在调用推理模型前检索相关数据、记忆或工具 | Azure AI Search + Cosmos DB |
| **工具调用** | 代表 Agent 执行 API 调用、工作流或集成 | Durable Functions + Service Bus |
| **响应合成** | 将推理输出与领域逻辑结合，生成有意义的回复 | 自定义编排逻辑 |
| **观察学习** | 记录结果、错误和指标以持续改进 | Application Insights + Monitor |

#### 上下文层三层记忆系统

Azure 实现的层级化记忆系统：

| 记忆层级 | 服务 | 用途 |
|---------|------|------|
| **Knowledge（知识）** | Azure AI Search + Cosmos DB | RAG 检索增强生成的静态知识库 |
| **Long-term Memory（长期记忆）** | Cosmos DB + Redis + PostgreSQL | 跨会话累积的语义记忆，支持个性化和适配 |
| **Short-term Memory（短期记忆）** | Redis Cache + PostgreSQL | 会话内的工作记忆，用于上下文管理和多 Agent 协作 |

这种层级化记忆架构使得 Agent 可以在不重训模型的情况下，随时间适配用户行为。

### 组件选型要点

| 组件 | 关键决策 | 影响 |
|------|---------|------|
| Agent 开发框架 | 高抽象（ADK）vs 精细控制（Genkit） | 开发效率 vs 灵活性 |
| 工具接入方式 | MCP vs API Management vs Custom Functions | 标准化 vs 企业治理 |
| 记忆存储 | 内存 vs Redis vs Memory Bank | 持久性 vs 成本 |
| 模型运行时 | Vertex AI vs Cloud Run vs GKE | 运维复杂度 vs 控制权 |
| Agent 运行时 | Agent Engine vs Cloud Run vs GKE | 托管程度 vs 灵活性 |
| 模型选择 | Gemini Pro + Model Routing | 性能 vs 成本 |

---

## 单 Agent vs 多 Agent

来自 [[wiki/sources/openai-practical-guide-building-agents|OpenAI Practical Guide]]：

### 单 Agent 模式
- 一个 LLM + 多个 Tool
- 用 Prompt Template 管理不同场景
- **优先选择**：先用单 Agent 扩展，不够再拆分

### 何时拆分多 Agent
1. **Prompt 过载**：条件分支过多
2. **工具过载**：>10 个相似工具导致选择困难
3. **需要专业分工**：不同领域知识无法放在一个 Agent

## Agent 三要素（OpenAI 定义）

来自 [[wiki/sources/openai-practical-guide-building-agents|OpenAI Practical Guide]]，Agent 由三个核心组件构成：

```
Agent = Model + Tools + Instructions
```

### 模型选择策略

| 步骤 | 策略 | 目的 |
|------|------|------|
| 1 | 用最强模型为所有任务建立性能基线 | 不要过早限制 Agent 能力 |
| 2 | 评估是否达到准确度目标 | 确认最强模型是否满足要求 |
| 3 | 逐步替换为更小模型 | 优化成本和延迟 |

核心原则：**先大后小，用 evals 做决策**。

### 三种工具类型

| 类型 | 说明 | 示例 |
|------|------|------|
| **Data Tools** | 检索上下文和信息 | 查询 CRM 数据库、读取 PDF、搜索网页 |
| **Action Tools** | 与外部系统交互并执行操作 | 发送邮件、更新 CRM 记录、转接工单 |
| **Orchestration Tools** | Agent 自身作为其他 Agent 的工具 | 退款 Agent、研究 Agent、写作 Agent |

### Instructions 最佳实践

1. **用现有文档转化**：将 SOP、支持脚本、政策文档转化为 LLM 友好的指令。可用高级模型自动完成转换
2. **拆解任务**：提供更小、更清晰的步骤，最大程度减少歧义
3. **定义清晰动作**：确保每一步对应一个具体的动作或输出，明确措辞
4. **捕获边界情况**：处理用户提供不完整信息或提出意外问题时如何应对

### Guardrails（护栏）完整分类

OpenAI 将 Guardrails 作为**一等公民**概念内建于 Agents SDK 中，采用**乐观执行**（optimistic execution）模式——主 Agent 继续生成输出，Guardrails 并发运行，在违规时触发异常。

| 类型 | 功能 | 实现方式 |
|------|------|---------|
| **Relevance Classifier** | 确保 Agent 响应不偏离预期范围 | LLM-based |
| **Safety Classifier** | 检测 jailbreak 或 prompt injection | LLM-based |
| **PII Filter** | 防止 PII 不当暴露 | 规则+模型 |
| **Moderation** | 标记有害/不当内容（仇恨言论、暴力等） | Moderation API |
| **Tool Safeguards** | 按风险等级（低/中/高）评估每个工具 | 配置+自动触发 |
| **Rules-based** | 防 SQL 注入、内容黑名单、输入长度限制 | 正则/规则 |
| **Output Validation** | 确保输出符合品牌价值和安全要求 | Prompt + 内容检查 |

### Human-in-the-loop 触发条件

OpenAI 定义两种主要的人工介入触发条件：

1. **超过失败阈值**：Agent 多次尝试后仍无法完成任务（如多次无法理解客户意图），自动升级到人工处理
2. **高风险动作**：敏感、不可逆或高影响的动作触发人工审批（如取消订单、授权大额退款、支付操作）

---

## 多 Agent 编排模式

### 1. Manager（管理者/编排器）
中央 Agent 通过 Tool Call 协调专业 Agent。适合需要统一控制、合成输出的场景。

```
用户 → Manager Agent → (Agent A → Agent B → Agent C) → Manager 合成 → 输出
```

**厂商实现**：
- OpenAI Agents SDK：Manager → `as_tool()` 包装子 Agent
- Anthropic：Orchestrator-Workers
- Google ADK：LlmAgent + AgentTool
- Bedrock：编排循环中调用 Action Groups

### 2. Decentralized（去中心化/Handoff）
Agent 间通过 Handoff 交接执行权，peer-to-peer 协作。

```
用户 → Triage Agent → Technical Agent / Sales Agent / Order Agent
```

**厂商实现**：
- OpenAI Agents SDK：`handoffs=[agent_a, agent_b]`
- AutoGen：RoundRobinGroupChat
- ADK：Transfer 机制

### 3. Triage（分诊）
单一入口 Agent 分类请求→转给专业 Agent。去中心化模式的常见变体。

### 4. Workflow Agents（ADK 原语）
来自 [[wiki/sources/google-adk-agent-development-kit|Google ADK]] 的确定性控制模式：

| ADK Agent | 语义 | 等价模式 |
|-----------|------|---------|
| **SequentialAgent** | 子 Agent 顺序执行 | Prompt Chaining |
| **ParallelAgent** | 子 Agent 并发执行 | Parallelization |
| **LoopAgent** | 循环直到条件满足 | Evaluator-Optimizer 变体 |

### ADK 核心原语列表

除了 Workflow Agents，Google ADK 还提供了完整的 Agent 构建原语体系：

| 原语 | 说明 |
|------|------|
| **Agent** | 基本工作单元，可以是 LlmAgent（LLM 驱动）或 Workflow Agent（确定性控制） |
| **Tool** | 赋予 Agent 外部交互能力（FunctionTool、AgentTool、Built-in Tool） |
| **Callbacks** | 在 Agent 流程特定点执行的自定义代码（检查、日志、行为修改） |
| **Session** | 用户与 Agent 之间的对话线程管理 |
| **State** | 会话内 Agent 使用和收集的数据（消息历史、工具结果、变量） |
| **Memory** | 跨多个会话的用户长期记忆（与短期 Session State 区分） |
| **Artifact** | 管理会话/用户相关的文件或二进制数据（图片、PDF） |
| **Code Execution** | Agent 生成并执行代码以完成复杂计算或操作 |
| **Planning** | Agent 将复杂目标分解为子步骤并规划执行（如 ReAct 规划器） |
| **Models** | 驱动 LlmAgent 推理和语言理解的基础 LLM |
| **Event** | 会话中发生的事件单元（用户消息、Agent 回复、工具使用） |
| **Runner** | 管理执行流程的引擎，协调 Agent 交互和后台服务 |

### ADK 10 项关键能力

1. **多 Agent 系统设计**：层级化编排，支持 LLM-driven transfer 和显式 AgentTool 调用
2. **丰富工具生态**：自定义函数工具、Agent 作为工具、内置工具（搜索、代码执行、数据库）
3. **灵活编排**：Workflow Agents（Sequential/Parallel/Loop）+ LLM 动态路由
4. **集成开发工具**：CLI + Developer UI，本地调试、可视化 Agent 定义
5. **原生流式支持**：双向流式传输（文本和音频），Gemini Live API 集成
6. **内置 Agent 评估**：多轮评估数据集创建和本地运行
7. **广泛 LLM 支持**：通过 BaseLlm 接口兼容多种模型
8. **Artifact 管理**：文件/二进制数据的保存、加载和版本管理
9. **可扩展性和互操作性**：开放生态系统，集成第三方工具和数据连接器
10. **状态和记忆管理**：SessionService 处理短期会话 State，Memory 服务处理长期记忆

### Bedrock 构建时 vs 运行时分离架构

来自 [[wiki/sources/aws-bedrock-agents-how-it-works|How Amazon Bedrock Agents Works]]，AWS 采用**构建时（Build-time）与运行时（Runtime）**分离的 Agent 架构：

#### 构建时：4 个基础 Prompt 模板

Bedrock Agent 在构建时使用以下 4 个基础 Prompt 模板：

| Prompt 模板 | 用途 |
|------------|------|
| **Pre-processing** | 管理 Agent 如何上下文化和分类用户输入，可用于验证输入 |
| **Orchestration** | 解释用户输入、调用 Action Group、查询 Knowledge Base |
| **Knowledge Base Response Generation** | LLM 对知识库检索结果进行总结生成 |
| **Post-processing** | 格式化最终响应返回用户（默认关闭） |

这些模板可以在构建时自定义编辑，加入额外逻辑和 few-shot 示例来提高准确性。模板中包含指令、动作描述、知识库描述和对话历史。

#### 运行时三阶段流程

1. **Pre-processing（预处理）**：验证和分类用户输入
2. **Orchestration（编排循环）**：ReAct 风格的循环——FM 生成推理（rationale）→ 预测需调用的 Action/Knowledge Base → 执行并获得 Observation → 循环直到输出最终响应
3. **Post-processing（后处理）**：格式化最终响应（默认关闭）

运行时可以通过 **Trace** 追踪每一步的推理过程、Action 选择、Knowledge Base 查询结果，对调试和优化至关重要。

### AutoGen AgentChat Teams

来自 [[wiki/sources/microsoft-autogen-introduction|AutoGen]]，AgentChat 提供 **Teams** 概念来组织多 Agent 协作：

| Team 模式 | 说明 |
|---------|------|
| **RoundRobinGroupChat** | 多个 Agent 轮流发言，按预设顺序参与对话。每位 Agent 在上一位完成后依次响应，适合需要所有 Agent 均匀参与的场景 |

RoundRobinGroupChat 是实现去中心化（Decentralized）编排模式的典型方式之一，每个 Agent 平等参与对话，没有中央协调器。

---

## 厂商框架对比

| 维度 | Anthropic | OpenAI | Google ADK | AWS Bedrock | Azure | AutoGen |
|------|-----------|--------|------------|-------------|-------|---------|
| **核心推荐** | 不依赖框架，直接调用 API | Agents SDK | ADK 开源 | AgentCore 托管 | Azure Functions | AgentChat |
| **多 Agent** | Orchestrator-Workers | Manager/Decentralized | 层级编排 + A2A | Action Groups | Durable Functions | RoundRobin |
| **Workflow** | 5 种概念模式 | Prompt Template | Sequential/Parallel/Loop | 4 阶段 Prompt | Logic Apps | Teams |
| **Pattern 目录** | 5 模式 | Manager/Decentralized | 12+ 模式（Google Cloud 指南） | ReAct | 4 层架构 | RoundRobin |
| **Guardrails** | 工具设计（ACI） | 一等公民 Guardrail | Callbacks | 可自定义 Prompt | Entra ID + Managed Identity | Human-in-Loop |
| **Memory** | 系统提示+工具 | Session + Compaction | Session + Memory + Memory Bank | 会话历史 | Redis + Cosmos DB | Managing State |
| **可观测性** | 无内置 | Tracing | Dev UI + Trace + Cloud Observability | Trace API | Azure Monitor + App Insights | 无内置 |
| **部署** | 自行部署 | API | adk deploy / Cloud Run / GKE | 全托管 | Azure Container Apps / AKS | 自行部署 |

---

## 与知识库的联系

- [[概念/Agent长任务方法论|Agent 长任务方法论]] — SupervisorAgent 模式是 Orchestrator-Workers 的实现；验证循环是 Evaluator-Optimizer 的实现
- [[概念/Agent-Memory体系|Agent-Memory 体系]] — Memory 是 Agent 架构的核心组件之一（ADK/Bedrock/Azure 皆有实现）
- [[概念/Agent可观测性|Agent 可观测性]] — Bedrock Trace、OpenAI Tracing、ADK Dev UI、Azure Monitor 的实现对比
- [[概念/AI产品化三元框架|AI 产品化三元框架]] — 模式选择决定产品在"上下文/权限/责任"中的位置；多租户支撑"权限"维度
- [[概念/RAG|RAG（检索增强生成）]] — Bedrock Knowledge Bases、Azure AI Search = RAG 的平台化实现
- [[概念/语义层|语义层]] — Data Tools 依赖语义层提供结构化数据访问
- [[概念/本体化语义层|本体化语义层]] — 企业级 Agent 的 Context Layer 需要本体化语义层提供稳定的业务表达
