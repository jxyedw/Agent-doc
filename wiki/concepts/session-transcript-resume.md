---
title: "Session / Transcript / Resume 持久化"
tags: [concept, claude-code, session, transcript, resume, persistence, storage]
created: 2026-06-13
updated: 2026-06-13
aliases: [会话持久化, Transcript机制, Resume机制, SessionStorage]
type: concept
sources: [liuup-claude-code-analysis.md]
---

# Session / Transcript / Resume 持久化

## 一句话总结

Claude Code 的会话不是"内存里聊完就算"，而是实现成**以 JSONL 为底层介质、支持 metadata 尾部重挂、支持 sidechain、支持 remote ingress、支持恢复修复与运行时接管的会话日志系统**。写入层尽量简单（只追加），恢复层承担所有复杂性。

## 分层结构

```
一、主 transcript
   - 每个 session 一个 .jsonl 文件
   - user / assistant / attachment / system 以 append-only 写入

二、附加元数据条目
   - summary / custom-title / tag / agent-setting / mode / worktree-state / pr-link
   - 与正文同样写进 transcript，但按类型恢复

三、subagent sidechain transcript
   - 每个 agent 独立 .jsonl
   - 用于 fork / teammate / subagent 恢复

四、远端 ingress 副本
   - 主 transcript 的远端 append 链
   - 用于 hydrate 和跨进程恢复

五、resume 恢复流水线
   - 读取 JSONL → 修复链路 → 恢复 metadata → 重建会话图
```

## 写入模型：append-only JSONL 事件流

### 哪些算 transcript message

```typescript
export function isTranscriptMessage(entry) {
  return entry.type === 'user' || entry.type === 'assistant' ||
         entry.type === 'attachment' || entry.type === 'system'
}
// progress 不是 transcript message，不能进入 parentUuid 主链
```

**设计目标**：
- 保留真正影响上下文重建的消息
- 把高频 UI 状态从持久化层排除

### batch flush 批量写入

```typescript
// 不是每来一条就同步 writeFile
// 先进入内存队列，再批量 flush
private async drainWriteQueue() {
  for (const [filePath, queue] of this.writeQueues) {
    const batch = queue.splice(0)  // 一批取走
    let content = ''
    for (const { entry } of batch) content += jsonStringify(entry) + '\n'
    await this.appendToFile(filePath, content)
  }
}
```

文件权限：`0o600`，目录权限 `0o700`。

### appendEntry() 分流器

```typescript
// metadata（summary/title/tag/mode/worktree）→ 主 transcript
// content-replacement → 主或 sidechain
// transcript message → 主或 sidechain

// 主链去重：同一 UUID 只写一次（防止 resume 重复和远端 409 冲突）
// sidechain 保真：允许继承消息重复出现（保证 fork/subagent 上下文完整）
// 远端只跟主链走
```

## 元数据持久化

**关键设计**：metadata 不是独立数据库，而是"同日志写入 + 周期性重挂到尾部"。

**为什么要重挂**：
- 完整恢复 = 读全量内容
- lite 列表读取 = 只读头尾 64KB 窗口
- 如果 title/tag 太早写入，会被后面的对话"挤出 tail window"
- 所以必须反复重挂到 EOF

```typescript
function reAppendSessionMetadata(skipTitleRefresh = false) {
  tail = readFileTailSync(sessionFile)
  refreshTitleAndTagFromTail(tail)  // 先吸收外部 SDK 改过的新值
  append(last-prompt, custom-title, tag, agent-name, mode, worktree-state, pr-link)
}
```

**adoptResumedSessionFile()**：resume 后立刻把"当前持久化目标"绑定到旧 transcript，使后续 metadata 重挂有落点。

## 远端 ingress 副本

```typescript
// 远端不是上传整个文件，而是 append 链
// 每次 PUT 一条 entry
// 用 Last-Uuid 做乐观并发控制
// 服务端返回 409 → 吸收头部最新 UUID 后重试
```

**远端要求串行**：每个 session 建一条顺序执行队列，避免并发写造成链头竞争。

**hydrate**：从远端拉回 transcript 写入本地文件。

## 读取优化：分层读取

### lite 列表读取

```typescript
const LITE_READ_BUF_SIZE = 65536  // 只读头尾 64KB
// 从中提取: first prompt, custom title, tag, 其他轻量元数据
```

`extractFirstPromptFromHead()` 跳过：tool_result / isMeta / compact summary / `<command-name>` 包装

### 大文件加载优化

```typescript
if (size > SKIP_PRECOMPACT_THRESHOLD) {
  // 只在文件级扫描 compact boundary
  // boundary 之前的废弃历史尽量裁掉
  // 但单独保留 boundary 前的 metadata 行
  const scan = await readTranscriptForLoad(filePath, size)
  buf = scan.postBoundaryBuf
  metadataLines = await scanPreBoundaryMetadata(filePath, scan.boundaryStartOffset)
}
```

## Resume 恢复流水线

### loadTranscriptFile() — 重建会话图

不是单纯"把 JSONL 解析成数组"，而是：
1. 按 entry type 分流到不同 Map
2. 把旧版 progress 链桥接掉
3. 应用 compact / preserved segment / snip 修复
4. 收集 file history、attribution、content replacement、context collapse
5. 重新计算 leaf UUID

### 链路修复

**applySnipRemovals()**：
- 某段消息被 snip 掉后，幸存消息的 `parentUuid` 可能指向已删除消息
- 沿着被删消息的 `parentUuid` 向前走，找到仍存在的祖先，重新挂接

**buildConversationChain()**：
- 不只是简单回溯，还会 `recoverOrphanedParallelToolResults()`
- assistant 一次输出多个并行 tool_use，streaming 时拆成多个消息
- 单纯按单 parent 链逆推只会保留一支，必须补兄弟节点

**checkResumeConsistency()**：
- 拿最新 checkpoint 的 `messageCount` 和恢复出的 chain 长度做比较
- 监控"写入时显示的会话"和"恢复后读出来的会话"是否发生漂移

### loadConversationForResume()

```
resolveSource → 加载完整 log → resolveSessionId
→ copyPlanForResume + copyFileHistoryForResume
→ checkResumeConsistency → restoreSkillStateFromMessages
→ deserializeMessagesWithInterruptDetection
→ processSessionStartHooks('resume')
→ 返回 messages + turnInterruptionState + fileHistory + ...
```

### UI Resume — 重新接回 REPL

```
loadConversationForResume(log)
→ switchSession() + renameRecording() + resetSessionFilePointer()
→ restoreAgentFromSession() + restoreSessionMetadata() + restoreWorktreeForResume()
→ adoptResumedSessionFile() + restoreContextCollapse()
→ render(<REPL initialMessages={...} />)
```

`/resume` 本质上是**运行时状态接管**，不是"把旧 transcript 打开看看"。

## 设计评价

**优点**：写入简单（append-only 崩溃后易保留证据）、大文件有 lite reader、resume 具备较强兼容能力（能修复旧版 progress/snip/parallel tool result/interrupted turn）

**代价**：读取路径明显比写入路径复杂、transcript 已是带修复规则的图结构、compact/sidechain/content replacement 让恢复链路更难维护

## 相关页面
- [[liuup-claude-code-analysis|Claude Code 源码分析（源）]]
- [[claude-code-architecture|Claude Code 架构与执行内核]]
- [[agent-memory-system|Agent Memory 分层系统]]
