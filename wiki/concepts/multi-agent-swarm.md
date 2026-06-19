---
title: "Multi-Agent / Swarm 协作"
tags: [concept, claude-code, multi-agent, swarm, teammate, coordinator]
created: 2026-06-13
updated: 2026-06-13
aliases: [多Agent, Swarm模式, Coordinator, Teammate, Subagent]
type: concept
sources: [liuup-claude-code-analysis.md]
---

# Multi-Agent / Swarm 协作

## 一句话总结

Claude Code 不是"支持多 agent"，而是已经实现了**一套分层的 multi-agent runtime**，包含三种并存的多 agent 模型：普通 subagent、Coordinator Mode、Swarm/Teammates。

## 三种并存的 Multi-Agent 模型

```
一、普通 AgentTool 子代理
   - 单个主 agent 派出一个 subagent
   - 可同步、可后台、可 fork

二、Coordinator Mode
   - 主线程变成 coordinator
   - 通过 AgentTool 持续派出多个 worker
   - worker 结果用 task-notification 回流

三、Swarm / Teammates
   - 创建 team（有 team file）
   - 产生 lead + teammates
   - 支持 in-process / tmux / iTerm2 后端
   - 支持 mailbox 通信、权限回流、task list 协作
```

## AgentTool — 多 agent 统一入口

### 输入 Schema

```typescript
const baseInputSchema = {
  description: string,
  prompt: string,
  subagent_type?: string,        // 决定 agent 类型
  model?: 'sonnet' | 'opus' | 'haiku',
  run_in_background?: boolean,    // 同步还是异步
}

const multiAgentInputSchema = {
  name?: string,                  // agent 可被后续寻址
  team_name?: string,             // 进入 swarm/teammate 路径
  mode?: permissionMode,          // 权限模式继承
}
```

### 核心分流逻辑

```typescript
// 当同时带 teamName + name → spawnTeammate()
// 当只有 subagent_type / prompt → 普通子代理路径
if (teamName && name) {
  return spawnTeammate({ name, prompt, team_name: teamName, ... })
} else {
  return runAgent({ ... })
}
```

### 拓扑约束

```typescript
// teammate 不能无限嵌套 teammate
if (isTeammate() && teamName && name) {
  throw new Error('Teammates cannot spawn other teammates')
}
// in-process teammate 不能再启动 background agent
if (isInProcessTeammate() && teamName && run_in_background === true) {
  throw new Error('In-process teammates cannot spawn background agents')
}
```

## 普通 Subagent

- 完整复用 `query()` runtime，不是"主线程里跑个函数"
- 有独立的 agent-specific MCP servers、ToolUseContext、transcript sidechain
- fork 模式（省略 `subagent_type`）：child 继承 parent 的**已渲染 prompt 字节**（而非重新生成），保证 prompt cache 命中率

## Coordinator Mode

通过 prompt 把主线程角色重写为调度器：
```typescript
"You are Claude Code, an AI assistant that orchestrates software engineering tasks across multiple workers."
```

### 四阶段工作流

| 阶段 | 执行者 | 目的 |
|------|--------|------|
| Research | Workers | 找文件、理解问题 |
| Synthesis | Coordinator | 汇总研究结果、设计方案 |
| Implementation | Workers | 按 spec 实施修改 |
| Verification | Workers | 跑验证 |

### worker 结果回流格式

```xml
<task-notification>
<task-id>{agentId}</task-id>
<status>completed|failed|killed</status>
<summary>...</summary>
<result>...</result>
</task-notification>
```

Coordinator 必须识别 `<task-notification>` 结构，不能把 worker 结果当成"普通用户在说话"。

## Swarm / Teammates

### Team 创建

`TeamCreateTool` 创建持久化 team file：
```typescript
const teamFile = {
  name, description, createdAt,
  leadAgentId, leadSessionId,
  members: [{ agentId, name, agentType, model, ... }]
}
```

同时初始化：
- team file（磁盘持久）
- task list 目录
- AppState 中的 `teamContext`

### in-process teammate

**关键特征**：使用 `AsyncLocalStorage` 隔离上下文，同一 Node.js 进程里并发多个 teammate。

```typescript
// 不是开新进程，每个 teammate 有独立：
// - identity / context / abortController
// - 在调度系统里与 shell task、local agent task 同级
const taskState = {
  type: 'in_process_teammate',
  status: 'running',
  identity, prompt, model,
  abortController,
  pendingUserMessages: [],
  messages: [],
}
registerTask(taskState, setAppState)
```

### backend 自动检测

```typescript
// 优先级：tmux > iTerm2 native pane > in-process
async function detectAndGetBackend() {
  if (insideTmux)  return tmuxBackend
  if (iTerm2)      return iTermBackend  // 需安装 it2
  return inProcessBackend  // 零依赖兜底
}
```

## 通信机制：mailbox + direct resume 双轨制

### Mailbox 文件通信

每个 teammate 有 inbox 文件：`.claude/teams/{team_name}/inboxes/{agent_name}.json`

```typescript
// 写操作带锁文件，考虑多 agent 并发写入
release = await lockfile.lock(inboxPath, { lockfilePath, ...LOCK_OPTIONS })
```

核心操作：`readMailbox()` / `readUnreadMessages()` / `writeToMailbox()` / `markMessageAsReadByIndex()`

### SendMessageTool — 消息路由器

```typescript
// 目标是本地 agentId → 走本地队列或 resume
// 目标是 teammate → 走 mailbox
// 目标是 '*' → 支持 broadcast
```

### useInboxPoller() — 周期性轮询

处理的消息类型：permission request/response、shutdown request/approval、plan approval、regular messages

## 权限机制：leader 为 teammate 兜底

**关键设计**：teammate 自己不弹权限框，权限请求回流到 leader 的 ToolUseConfirmQueue

```typescript
// leader bridge 可用 → 借用 leader 权限 UI 弹窗（带 workerBadge 标识）
// leader bridge 不可用 → 退回 mailbox 权限同步（发 request → 等 response）
```

## 任务协作平面

### 共享 task list

- team 创建时自动绑定 task list
- teammate 主动 `tryClaimNextTask()` 声明任务
- claim 后立刻更新任务状态

### 工具注入

teammate 工具池被强制注入 swarm-essential tools：
```typescript
tools: [
  ...agentDefinition.tools,  // 自定义工具
  SEND_MESSAGE_TOOL_NAME,    // 协作必需
  TEAM_CREATE_TOOL_NAME,
  TASK_CREATE_TOOL_NAME,
  TASK_GET_TOOL_NAME,
  TASK_LIST_TOOL_NAME,
  TASK_UPDATE_TOOL_NAME,
]
```

## 多 Agent 主链路图

```
AgentTool.call()
  ├ if team_name + name → spawnTeammate()
  │   ├ in-process teammate（AsyncLocalStorage 隔离）
  │   └ tmux/iTerm2 teammate（独立 pane）
  └ else → runAgent() → query() → task-notification / transcript
```

Swarm 内部协作：
```
TeamCreate → team file + task list + leader teamContext
teammate 运行 → claimTask() → 执行 → SendMessage/writeToMailbox → leader inbox poller → 决策/批准/派工
```

## 设计评价

**优点**: 层级清楚、复用主执行内核、通信机制实用、权限统一入口、任务视角明确

**代价**: 系统复杂度高（横跨工具层/任务层/UI层/权限层/上下文层）、状态面多、调试成本高、模式语义多但都叫"agent"

## 相关页面
- [[liuup-claude-code-analysis|Claude Code 源码分析（源）]]
- [[claude-code-architecture|Claude Code 架构与执行内核]]
- [[permission-security|权限与安全体系]]
- [[agent-memory-system|Agent Memory 分层系统]]
