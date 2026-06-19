---
title: "Claude Code 源码分析 — liuup/claude-code-analysis"
tags: [source, clippings, claude-code, ai-coding-agent]
created: 2026-06-13
updated: 2026-06-13
aliases: [ClaudeCodeAnalysis, claude-code-analysis]
type: source
---

# Claude Code 源码分析

**仓库**: [liuup/claude-code-analysis](https://github.com/liuup/claude-code-analysis)
**事件背景**: 2026年3月31日，安全研究者 Chaofan Shou 发现 Anthropic 发布到 npm 的 Claude Code 包未删除 source map 文件，导致完整 TypeScript 源码泄露（1902 个源文件，513,237 行代码）。
**分析范围**: 基于泄露源码的静态分析文档集，涵盖架构、安全、核心机制、组件体系、同类产品对比等。

## 核心结论

Claude Code 的本质不是"命令行聊天工具"，而是**面向代码工作流的本地 agent 平台**，具备三大核心特征：

1. **统一的执行内核** — `query.ts` / `QueryEngine.ts` 单套内核支撑 REPL、SDK、subagent、bridge/remote 所有运行形态
2. **文件化、分层的 memory 系统** — Auto/Session/Agent/Team 四层记忆，全部以 Markdown 文件存储，可审计可分发
3. **local-first 但可平滑扩展** — 从纯本地运行到 remote/bridge/swarm 多 agent 协作

## 整体架构

六层分层结构：
```
CLI 引导层 → TUI/REPL 交互层 → Query/Agent 执行内核 → Tool/Permission 层 → Memory/Persistence 层 → MCP/Remote/Swarm 扩展层
```

### 多入口系统
- **cli.tsx** — 轻量入口分流器，快路径（--version/--dump-system-prompt）提前退出
- **main.tsx** — 系统编排中心，所有主路径初始化
- **init.ts + setup.ts** — Trust 前/后分阶段初始化，防止配置文件本身是攻击面

### 多种运行形态
- REPL/TUI (默认)
- Headless/SDK (QueryEngine)
- MCP Server
- Remote / Bridge

## 核心机制详解

### 1. Agent Memory 分层体系

四层记忆，各自独立目录、独立 prompt、独立更新策略：

| 层级 | 作用域 | 存储位置 | 特性 |
|------|--------|----------|------|
| Auto Memory | 用户/项目维度 | `<memoryBase>/projects/<git-root>/memory/` | 长期协作信息沉淀，默认可关闭 |
| Session Memory | 当前会话 | `0o600` 权限文件 | 会话摘要，辅助 compact |
| Agent Memory | 某 agent 类型 | `<dir>/agent-memory/<agentType>/` | 三种 scope: user/project/local |
| Team Memory | 团队共享 | 云端同步 + 本地缓存 | pull/push/watcher/checksum/密钥扫描 |

**关键设计**:
- 底层存储是**文件夹 + `MEMORY.md` 索引**，不是数据库
- `MEMORY.md` 硬截断保护：200 行 / 25KB 上限
- `findRelevantMemories()` 轻量检索器（非向量库），每次最多选 5 个记忆文件
- Session Memory subagent 是严密沙箱化的：只有 FileEditTool，且只能操作精确路径
- Agent Memory Snapshot 机制让记忆可作为"可分发的角色资产"随项目发布

### 2. 权限与安全体系

**双闸门架构**: Tool Permission（应用层）→ Sandbox（系统层）

**权限模式分级**:
| 模式 | 说明 | 适用场景 |
|------|------|----------|
| default | 每次操作前弹出确认 | 日常使用 |
| acceptEdits | 自动批准文件编辑 | 轻度自动化 |
| plan | 只规划不执行写操作 | 方案评审 |
| auto | 分类器自动判断 | 高效开发 |
| bypassPermissions | 跳过所有权限检查 | CI/CD（危险！） |

**安全措施**:
- Sandbox 隔离: Linux bwrap / macOS 原生沙盒
- Unicode 隐写清洗: NFKC + 正则（循环最多 10 次）
- 密钥扫描: 30+ 种凭据模式（含 Anthropic 自家 API Key 编译期拼接保护）
- 危险 Bash 模式黑名单: python/node/bash/eval/sudo/ssh 等
- Git bare repo 逃逸防护: 命令执行后 cleanup 清理伪造的 Git 目录
- Telemetry 隐私隔离: `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` 类型屏障

### 3. Tool Call 机制

工具调用被拆成多层 Runtime Pipeline：
1. Zod schema 校验
2. `validateInput()` 独立语义校验
3. Pre-tool hooks
4. Permission 判定 (allow/deny/ask)
5. `tool.call()` 执行
6. 生成 tool_result / attachment / progress

**关键设计**:
- `buildTool()` 默认值 fail-closed：并发不安全、非只读、非破坏性
- `partitionToolCalls()` 按并发安全性分批执行
- `StreamingToolExecutor` 边收边跑：状态机流转 `queued → executing → completed → yielded`
- 异步 queue 中 contextModifier 押后收集，批次结束后统一应用（防竞态污染）

### 4. MCP 集成

四种传输协议: stdio / SSE / WebSocket / HTTP

关键设计数据:
- `MAX_MCP_DESCRIPTION_LENGTH = 2048` — 防止 OpenAPI 衍生工具描述撑爆上下文
- 本地连接并发 3 个，远程 20 个（`pMap` 控制）
- 认证雪崩防护: 15 分钟 Auth Cache，失败一次即短路
- 工具命名: `mcp__${serverName}__${toolName}`
- IDE 工具白名单控制

### 5. Multi-Agent / Swarm

三种并存的多 agent 模型：

1. **普通 subagent** — 主 agent 调 AgentTool，完整复用 query runtime
2. **Coordinator Mode** — 主线程变成 orchestrator，通过 prompt 明确角色
3. **Swarm / Teammates** — 创建 team，有 team file、task list、mailbox 通信、权限回流

**关键设计**:
- mailbox 文件通信 + 锁文件防止并发写入
- leader permission bridge（teammate 权限借 leader UI 弹窗）
- `useInboxPoller()` 周期性轮询 unread 消息
- 共享 task list + `tryClaimNextTask()` 任务声明机制

### 6. Prompt 管理

不是一段固定字符串，而是一套分层拼装的 prompt runtime：

6 层结构：
1. 默认主系统提示 (`prompts.ts`)
2. 有效 system prompt 组装器 (`systemPrompt.ts`) — 优先级：override > coordinator > agent > custom > default
3. 运行时上下文注入 (`context.ts`) — CLAUDE.md, currentDate, git status
4. 启动期附加指令 (`main.tsx`) — --system-prompt, --append-system-prompt
5. Prompt 缓存与失效管理 (`systemPromptSections.ts`) — section 缓存 + DYNAMIC_BOUNDARY
6. 专项 prompt 家族 — compact / session memory / extract memories 等

### 7. Session / Transcript / Resume

- **append-only JSONL 事件流**，不是可变快照
- 主 transcript `sessionId.jsonl` + subagent sidechain 独立文件
- metadata 周期性重挂到尾部（确保渐进加载可见）
- 远端 ingress 增量副本（PUT 单条 entry + Last-Uuid 乐观并发控制）
- Resume 恢复流水线: 日志加载 → 元数据恢复 → 链路修复（applySnipRemovals/buildConversationChain）→ UI 重新接管

### 8. Skills 技能系统

三种来源：File-based（本地 `.claude/skills/`）、Bundled（内建打包）、MCP Skills（协议映射）

**核心魔法**:
- `paths` 字段实现条件触发（订阅文件变更 Hook）
- 内嵌 Shell 执行 `!\`command\`` — 但 MCP 来源跳过（防止 RCE）
- 技能发现 `memoize` 缓存，`Promise.all` 并行加载，inode 级去重

### 9. Context / 自动压缩

**关键数据**:
- 默认上下文窗口 200K（Claude 3 系），百万级通过 `[1m]` 模型名识别
- `CAPPED_DEFAULT_MAX_TOKENS = 8000`（基于 p99 输出 4911 tokens 的 slot 优化）
- `MAX_OUTPUT_TOKENS_FOR_SUMMARY = 20000` 预留给 Summary API
- Auto-Compact 触发前 13000 tokens 缓冲 + 连续 3 次失败熔断

**压缩后能力复灌**:
- 重建 FileAttachments（保留工作区读取的文件）
- 恢复 Plans 清单
- 重新声明所有 MCP Server 和 Tool Schema（`getDeferredToolsDeltaAttachment`）

### 10. 组件体系

`src/components/` 按"会话主干 + 平台控制面 + 设计系统 + 长尾功能"组织：

**双中枢**: `Messages`（消息工作台） + `PromptInput`（输入编排器）
**平台控制面**: permissions(51文件) > messages(41) > agents(26) > PromptInput(21) > design-system(16) > mcp(13) > tasks(12)

技术特征:
- 终端虚拟滚动（VirtualMessageList） + OffscreenFreeze
- Sticky prompt（实时推导顶部应显示哪条历史 prompt）
- 消息语义折叠：grouped tool use、collapsed read/search、brief 模式过滤
- Vim 输入与普通输入并存

### 11. 隐藏命令与彩蛋

- **INTERNAL_ONLY_COMMANDS**: 24 个内部命令（`bughunter`/`teleport`/`antTrace` 等），外部构建裁掉
- **89 个 feature() 开关**: `VOICE_MODE`/`BUDDY`/`COORDINATOR_MODE`/`FORK_SUBAGENT` 等
- **Buddy 宠物系统**: 18 种物种、5 级稀有度（权重 60/25/10/4/1）、1% shiny 概率、完整动画和交互
- **Stickers 命令**: 直达 StickerMule 周边页面
- **Undercover 模式**: 公开仓库中自动隐藏内部代号和 AI 身份

## 竞品对比

| 维度 | Claude Code | Codex | Gemini CLI | Aider | Cursor |
|------|------------|-------|------------|-------|--------|
| 产品形态 | 本地 agent 平台 | 多入口统一平台 | 开源 CLI agent | 轻量 pair programming | IDE 主导 |
| 差异化 | memory 分层+权限主干+swarm | 产品面更宽 | 标准功能基线 | 更轻量 | 远程代理更强 |

## 关键源文件索引

### 入口与启动
- `src/entrypoints/cli.tsx` — 入口分流
- `src/main.tsx` — 总控
- `src/entrypoints/init.ts` — Trust 前初始化

### 执行内核
- `src/query.ts` — 主循环
- `src/QueryEngine.ts` — SDK 引擎
- `src/context.ts` — 运行时上下文

### 工具与权限
- `src/Tool.ts` — 工具接口
- `src/tools.ts` — 工具池装配
- `src/utils/permissions/permissionSetup.ts` — 权限规则
- `src/utils/permissions/dangerousPatterns.ts` — 危险模式黑名单

### Memory 体系
- `src/memdir/memdir.ts` — memory 底层
- `src/memdir/findRelevantMemories.ts` — 相关记忆召回
- `src/services/SessionMemory/sessionMemory.ts` — 会话记忆
- `src/tools/AgentTool/agentMemory.ts` — Agent 记忆
- `src/tools/AgentTool/agentMemorySnapshot.ts` — 快照机制

### MCP / 多 Agent
- `src/services/mcp/client.ts` — MCP 客户端
- `src/tools/AgentTool/AgentTool.tsx` — Agent 工具入口
- `src/utils/swarm/backends/registry.ts` — swarm 后端注册
- `src/utils/teammateMailbox.ts` — teammate 通信

### 安全
- `src/utils/sanitization.ts` — Unicode 清洗
- `src/utils/sandbox/sandbox-adapter.ts` — 沙盒适配
- `src/services/teamMemorySync/secretScanner.ts` — 密钥扫描
- `src/services/analytics/index.ts` — 遥测

### UI 组件
- `src/components/Messages.tsx` — 消息工作台
- `src/components/VirtualMessageList.tsx` — 虚拟列表
- `src/components/PromptInput/PromptInput.tsx` — 输入编排
- `src/components/permissions/PermissionRequest.tsx` — 权限审批

### 隐藏 & 彩蛋
- `src/commands.ts` — INTERNAL_ONLY_COMMANDS 定义
- `src/buddy/companion.ts` — buddy 生成逻辑
- `src/buddy/sprites.ts` — 18 种物种 sprite
- `src/buddy/types.ts` — 稀有度/属性/物种定义
- `src/utils/undercover.ts` — undercover 模式
- `src/constants/betas.ts` — beta headers

## 相关链接
- [[claude-code|Claude Code 实体]]
- [[claude-code-architecture|Claude Code 架构与执行内核]]
- [[agent-memory-system|Agent Memory 分层系统]]
- [[permission-security|权限与安全体系]]
- [[tool-call-mechanism|Tool Call 机制]]
- [[mcp-integration|MCP 集成]]
- [[multi-agent-swarm|Multi-Agent / Swarm 协作]]
- [[prompt-management|Prompt 管理系统]]
- [[sandbox-isolation|Sandbox 隔离机制]]
- [[session-transcript-resume|Session/Transcript/Resume 持久化]]
- [[skills-system|Skills 技能系统]]
- [[component-architecture|组件体系]]
- [[context-compaction|Context 上下文管理与 Compact]]
