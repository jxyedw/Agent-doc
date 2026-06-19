---
title: "Agent Memory 分层系统"
tags: [concept, claude-code, memory, agent-memory, auto-memory, session-memory, team-memory]
created: 2026-06-13
updated: 2026-06-13
aliases: [记忆系统, Memory分层, AutoMemory, SessionMemory, AgentMemory, TeamMemory]
type: concept
sources: [liuup-claude-code-analysis.md]
---

# Agent Memory 分层系统

## 一句话总结

这不是一个单库，而是四层文件化记忆系统：Auto Memory（长期协作）、Session Memory（当前会话摘要）、Agent Memory（某类 agent 专属）、Team Memory（团队共享），全部以 Markdown 文件存储。

## 总体架构

```
会话 transcript / 当前 query
  ├→ Auto Memory 提取
  │    ├→ MEMORY.md 索引
  │    ├→ topic memories/*.md
  │    └→ relevant recall 选出少量文件回灌本轮
  │
  ├→ Session Memory
  │    └→ 当前会话摘要 markdown
  │
  ├→ Agent Memory
  │    ├→ user scope
  │    ├→ project scope
  │    └→ local scope
  │         └→ 在 agent system prompt 中直接注入
  │
  └→ Team Memory
       └→ 团队同步的共享记忆

另外还有:
  └→ Agent Memory Snapshot
       ├→ 初始化本地 agent memory
       └→ 提示本地记忆有新版 snapshot 可同步
```

## 底层存储模型：文件夹 + MEMORY.md 索引

**关键常量**（来自 `src/memdir/memdir.ts`）：
- `ENTRYPOINT_NAME = 'MEMORY.md'`
- `MAX_ENTRYPOINT_LINES = 200`
- `MAX_ENTRYPOINT_BYTES = 25_000`

每条 memory 单独一个 markdown 文件，`MEMORY.md` 只维护索引链接和一行描述。agent 在 prompt 中默认只看到 `MEMORY.md`，需要细节时再去读具体文件。

**硬截断保护**：
```typescript
// truncateEntrypointContent() 在构建 prompt 时调用
// 将 MEMORY.md 限制在 200 行 / 25KB
// 超出时在末尾追加 WARNING 标记
```

## Auto Memory — 通用持久记忆层

**存储位置**（优先级从高到低）：
1. `CLAUDE_COWORK_MEMORY_PATH_OVERRIDE`
2. `settings.json` 的 `autoMemoryDirectory`
3. `<memoryBase>/projects/<sanitized-git-root>/memory/`

其中 `memoryBase` = `CLAUDE_CODE_REMOTE_MEMORY_DIR` 或 `~/.claude`

**开关控制**（`isAutoMemoryEnabled()` 优先级）：
1. `CLAUDE_CODE_DISABLE_AUTO_MEMORY`
2. `CLAUDE_CODE_SIMPLE`（--bare 模式）
3. remote 模式无持久目录
4. `settings.autoMemoryEnabled`
5. 默认开启

**目标**：沉淀长期有效的信息 — 用户偏好、项目外部上下文、非代码知识、跨会话协作约束。

## Relevant Memory Recall — 不是全塞 prompt

`findRelevantMemories()` 的工作方式：
```
memoryDir → scanMemoryFiles() → 过滤已展示的 → formatMemoryManifest() → sideQuery(轻量模型) → 最多选 5 个
```

**设计要点**：
- 选的是文件名，不是整段正文
- 选择器只看 header/manifest
- `MEMORY.md` 本身已单独注入 system prompt
- `alreadySurfaced` 过滤已展示过的 memory，避免每轮选中同一批

## Session Memory — 当前会话摘要

**触发阈值**（`src/services/SessionMemory/sessionMemoryUtils.ts`）：
- `minimumMessageTokensToInit = 10000` — 会话短时不启用
- `minimumTokensBetweenUpdate = 5000` — 已有摘要后也非每轮更新
- `toolCallsBetweenUpdates = 3` — 工具调用次数参与判断

**存储权限**：目录 `0o700`，文件 `0o600`（只有属主可读写）

**更新方式**：后台 forked subagent
- `registerPostSamplingHook` 触发
- 创建权限为 `0o600` 的文件
- subagent 只有 `FileEditTool`，且只能操作精确路径（`input.file_path === memoryPath`）
- 连 `FileReadTool` 和 `FileWriteTool` 都被 deny

**`shouldExtractMemory()` 的判定逻辑**：
```typescript
// token 阈值始终必要
// 在自然断点（无 tool_use）或双阈值（token + toolCall）都满足时才触发
const shouldExtract =
  (hasMetTokenThreshold && hasMetToolCallThreshold) ||
  (hasMetTokenThreshold && !hasToolCallsInLastTurn)
```

## Agent Memory — 和 agent 绑定的持久记忆

**三种 scope**：
| Scope | 路径 | 用途 |
|-------|------|------|
| `user` | `<memoryBase>/agent-memory/<agentType>/` | 跨项目复用的 agent 记忆 |
| `project` | `<cwd>/.claude/agent-memory/<agentType>/` | 当前项目内共享 |
| `local` | `<cwd>/.claude/agent-memory-local/<agentType>/` | 当前机器/挂载环境 |

**目录路径清洗**：`:` 替换为 `-`（插件命名空间如 `my-plugin:my-agent`）

**agent 定义自动注入**：
```typescript
if (isAutoMemoryEnabled() && parsed.memory) {
  // 1. 自动把 memory prompt 拼接到 agent system prompt 后面
  // 2. 自动把 FileWriteTool / FileEditTool / FileReadTool 注入工具列表
}
```

**`loadAgentMemoryPrompt()` 做的事**：
1. 根据 scope 生成 scopeNote（指导 agent 应该写多通用或多具体）
2. 算出 memoryDir
3. fire-and-forget `ensureMemoryDirExists()`（不阻塞同步 prompt 构造路径）
4. `buildMemoryPrompt()` 复用整套 memdir 规则

### Agent Memory Snapshot — 可分发记忆资产

**目录**：`<cwd>/.claude/agent-memory-snapshots/<agentType>/`

**关键文件**：
- `snapshot.json` — 记录 `updatedAt`
- `.snapshot-synced.json` — 记录本地同步时间点

**三种状态**：
- `none` — 项目里没有 snapshot
- `initialize` — 本地 memory 目录为空（首次初始化）
- `prompt-update` — snapshot 版本更新（提示升级）

**作用**：把 agent memory 从"运行时副产物"提升为"可分发的角色资产"——项目可以下发 agent 的初始记忆结构、积累的协作经验、更新版本。

## Team Memory — 团队共享知识

特点：pull/push + watcher + checksum + optimistic locking + path validation + **密钥扫描**（30+ 种凭据模式）

上传不是代码仓库本体，而是团队 memory 目录中的知识条目（含项目流程、内网知识、运维路径等）。

### 密钥扫描细节（`secretScanner.ts`）
- 扫描 AWS/Anthropic/GitHub/OpenAI/Stripe/Shopify/Slack/npm/PyPI 等 30+ 种凭据
- **扫描结果不返回命中文本** — 只返回"哪条规则命中了"
- **Redact 而非拒绝** — 可替换为 `[REDACTED]`
- Anthropic 自家密钥通过字符串拼接 `['sk', 'ant', 'api'].join('-')` 运行时构造，防打包泄露

## Memory Compaction — 上下文自动压缩

当对话过长时，系统通过 `compact` 机制打薄上下文：

1. **预处理**：`stripImagesFromMessages()` 和 `stripReinjectedAttachments()` 去除图像和冗长附件
2. **SM 直挂**：若已有 Session Memory，直接读取最新摘要作为断点（不额外调用 API）
3. **精确裁切**：`calculateMessagesToKeepIndex()` 从后向前保留下限 token（默认 10K-40K）
4. **防面条并发**：`adjustIndexToPreserveAPIInvariants()` 确保不切在 tool_use/tool_result 链中间
5. **能力复灌**：`createPostCompactFileAttachments()` + `getDeferredToolsDeltaAttachment()` 重新声明文件、Plans、MCP/Tool Schema

## 四层记忆分工总结

| 层级 | 解决问题 | 关键特征 |
|------|----------|----------|
| Auto Memory | 用户/项目长期协作信息沉淀 | 全局持久基座，默认开启 |
| Relevant Recall | 本轮只召回相关 memory | 轻量检索器（非向量库），最多 5 个 |
| Session Memory | 长会话摘要与 compact 稳定 | 沙箱 subagent，0o600 权限 |
| Agent Memory | 某类 agent 长期专属记忆 | 三种 scope，snapshot 可分发 |
| Team Memory | 团队共享知识同步 | pull/push/watcher/密钥扫描 |

## 与 agent runtime 的耦合点

Agent Memory 在 runtime 内而非之外：

1. **agent 定义阶段** — `memory` 字段直接影响解析结果
2. **system prompt 构造阶段** — memory prompt 直接拼到 agent 的 system prompt 后面
3. **tool 能力阶段** — 自动获得文件读写编辑能力
4. **snapshot 生命周期** — 加载时检查初始化或更新

## 设计评价

**优点**：透明（文件可检查编辑）、作用域清晰（三层 scope）、检索成本可控、agent 能真正"成长"、可分发

**代价**：需治理（错误记忆持续污染）、路径权限逻辑变复杂、prompt 构造更重（MEMORY.md 每次参与）、依赖模型遵守写入规范

## 相关页面
- [[liuup-claude-code-analysis|Claude Code 源码分析（源）]]
- [[claude-code|Claude Code 实体]]
- [[claude-code-architecture|Claude Code 架构与执行内核]]
- [[context-compaction|Context 上下文管理与 Compact]]
