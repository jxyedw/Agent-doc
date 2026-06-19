---
title: "Claude Code 架构与执行内核"
tags: [concept, claude-code, architecture, agent-platform]
created: 2026-06-13
updated: 2026-06-13
aliases: [ClaudeCode架构, 执行内核, Query主循环]
type: concept
sources: [liuup-claude-code-analysis.md]
---

# Claude Code 架构与执行内核

## 一句话总结

Claude Code 不是"把 Claude API 包一层 CLI 皮肤"，而是一套有独立 query 内核、文件化 memory、主干化权限系统和多 agent runtime 的**本地 agent 平台**。

## 六层分层架构

```
+------------------------------+
| CLI 引导层                   |
| entrypoints/cli.tsx          |
| main.tsx                     |
+------------------------------+
               |
               v
+------------------------------+
| 初始化层                     |
| entrypoints/init.ts          |
| setup.ts                     |
+------------------------------+
      |                  |
      v                  v
+------------------+   +------------------------------+
| 控制面 / 命令层  |   | TUI / REPL 层                |
| commands.ts      |-->| replLauncher.tsx / REPL.tsx  |
| slash/menu       |   +------------------------------+
+------------------+                  |
                                      v
                         +------------------------------+
                         | 执行内核                     |
                         | query.ts / QueryEngine.ts    |
                         +------------------------------+
                           |            |            |
                           v            v            v
                 +---------------+ +-----------------+ +------------------+
                 | Tool/Perm 层  | | Memory/Persist  | | 扩展层           |
                 | Tool.ts       | | sessionStorage  | | MCP/Plugin/      |
                 | orchestration | | memdir/SM       | | Remote/Swarm     |
                 +---------------+ +-----------------+ +------------------+
```

## 多入口系统

### cli.tsx — 轻量入口分流器
职责：识别快路径并提前退出，避免启动完整应用。

快路径分流：
- `--version` → 打印版本号并退出
- `--dump-system-prompt` → 导出 prompt 并退出
- `remote-control` → 进入远程控制模式
- `daemon/bg/runner` → 后台守护模式
- 兜底 → `import('./main.tsx').then(m => m.main(argv))`

好处：普通快速命令不需要加载整个应用（React、Ink、MCP 等），启动速度快且副作用少。

### main.tsx — 系统编排中心
主流程：
1. 早期初始化 `init(argv)`（不依赖 trust）
2. 解析 CLI 参数 → permission mode、模型、工具等
3. 条件分支：`--print`/`--sdk` headless 模式、`bridge`、`remote`
4. 默认路径：拉取远端配置 → 连接 MCP → 组装工具池 → 加载内置技能和 agent 定义 → 进入 REPL

### init.ts + setup.ts — 分阶段初始化

**init.ts**（逻辑初始化）：
- `applySafeEnvironmentVariables()` — Trust 前只应用安全的 env var
- `initializeCertificates()` — 证书与 HTTPS 代理
- `initTelemetrySkeleton()` — 注册 telemetry sink 但不发事件

**setup.ts**（运行环境初始化）：
- `setCwd()` — 设置工作目录
- `startHooksWatcher()` — 监听 hooks 配置变化
- `initWorktreeSnapshot()` — tmux/worktree 快照
- `initSessionMemory()` — 初始化 session memory
- `startTeamMemoryWatcher()` — 启动 team memory 文件监听

## 执行内核：query() 主循环

`query.ts` 是系统的核心主循环，所有运行形态（REPL/SDK/subagent/bridge）共用同一套代码。

```typescript
// query.ts 主循环骨架
while (true) {
    // 1. 组装 context（memory 注入发生在这里）
    const apiMessages = normalizeMessagesForAPI(messages)

    // 2. 调用 Claude API，流式接收
    for await (const event of deps.claudeApi.stream(apiMessages, systemPrompt)) {
      yield event
    }

    // 3. 提取模型输出的 tool_use 列表
    const toolUseBlocks = extractToolUseBlocks(messages)
    if (toolUseBlocks.length === 0) break

    // 4. 执行工具（并发/串行由 partitionToolCalls 决定）
    for await (const update of runTools(toolUseBlocks, ...)) {
      yield update
      toolResults.push(update.message)
    }

    // 5. 把工具结果追加到 messages → 进入下一轮
    messages = [...messages, ...toolResults]

    // 6. compact 检查、hook 执行
    await executePostSamplingHooks(messages, toolUseContext)
    if (shouldCompact(messages)) await compact(messages, toolUseContext)
}
```

**输出**: `AsyncGenerator<StreamEvent>`，调用方（UI 层或 SDK 层）只需消费这个流。

## 多种运行形态

| 形态 | 入口 | 特征 |
|------|------|------|
| REPL/TUI | `replLauncher.tsx` → App + REPL | 完整墨水渲染，用户交互 |
| Headless/SDK | `QueryEngine.ts` | 无 UI，可被 SDK 直接实例化 |
| MCP Server | `entrypoints/mcp.ts` | 把内部 Tool 包装为 MCP tool schema |
| Remote/Bridge | `bridge/bridgeMain.ts` | WebSocket 连接远端编排器 |

## AppState — 共享状态总线

```typescript
type AppState = {
  messages:              Message[]
  toolPermissionContext: ToolPermissionContext
  mainLoopModel:         string
  mcpClients:            McpClient[]
  plugins:               Plugin[]
  agentRegistry:         AgentDefinition[]
  notifications:         NotificationQueue
  remoteBridgeState:     BridgeState | null
  // ... 约 20 个字段
}
```

## 命令系统

`commands.ts` 负责命令注册，支持：
- 编译期 feature flag 开关（`feature('VOICE_MODE')`）
- 内部/外部构建分流（`USER_TYPE === 'ant'` → INTERNAL_ONLY_COMMANDS）
- `isHidden` / `isEnabled` 运行时控制

## 架构亮点

1. **统一执行内核** — 所有运行形态复用同一套 query/tool/permission 闭环，不存在行为差异风险
2. **分层解耦** — UI、执行内核、工具层、memory 层、扩展层各自独立
3. **平台化设计** — 不只是"聊天工具加壳"，而是一套有独立执行内核、权限系统、memory 体系和多 agent runtime 的本地 agent 平台

## 相关页面
- [[liuup-claude-code-analysis|Claude Code 源码分析（源）]]
- [[claude-code|Claude Code 实体]]
- [[agent-memory-system|Agent Memory 分层系统]]
- [[tool-call-mechanism|Tool Call 机制]]
- [[permission-security|权限与安全体系]]
