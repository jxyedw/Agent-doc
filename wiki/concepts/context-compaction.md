---
title: "Context 上下文管理与 Auto-Compact"
tags: [concept, claude-code, context, compact, auto-compact, token-management]
created: 2026-06-13
updated: 2026-06-13
aliases: [上下文管理, 自动压缩, AutoCompact, Context窗口, Token管理]
type: concept
sources: [liuup-claude-code-analysis.md]
---

# Context 上下文管理与 Auto-Compact

## 一句话总结

Claude Code 构建了一整套复杂的上下文监控、预测和自动压缩机制，不是简单地"超过截断点就丢弃历史"——它预留 Summary 空间、动态触发压缩、在压缩后完整复灌能力和状态，且有熔断和降级保护。

## 上下文额度分配

### 动态 Context 窗口边界

```typescript
const MODEL_CONTEXT_WINDOW_DEFAULT = 200_000  // Claude 3 系默认
// 百万级上下文通过模型名 [1m] 标记识别
function has1mContext(model) { return /\[1m\]/i.test(model) }
```

**预留 Summary 空间**：
```typescript
const MAX_OUTPUT_TOKENS_FOR_SUMMARY = 20_000

// 有效可用窗口 = 总窗口 - 预留 Summary 空间
export function getEffectiveContextWindowSize(model) {
  const reserved = Math.min(getMaxOutputTokensForModel(model), MAX_OUTPUT_TOKENS_FOR_SUMMARY)
  // 支持环境变量 CLAUDE_CODE_AUTO_COMPACT_WINDOW 硬覆盖
  return contextWindow - reserved
}
```

### Max Output Tokens 的效率优化

**关键数据**：
```typescript
// BQ p99 output = 4,911 tokens
// 32k/64k 默认会 over-reserve 8-16× slot capacity
// 启用 cap 后，<1% 的请求触达限制；触达时一次干净重试到 64k
export const CAPPED_DEFAULT_MAX_TOKENS = 8_000
export const ESCALATED_MAX_TOKENS = 64_000
```

**设计意图**：虽然模型支持更高输出，但实际分析表明 p99 输出约 4911 tokens。卡在 8000 可极大节约 API 层的 Slot 预约开销。

## Auto-Compact 触发策略

```typescript
export async function autoCompactIfNeeded(messages, toolUseContext, ...) {
  // 熔断器：连续 3 次失败后完全停发该会话的 autocompact
  if (tracking.consecutiveFailures >= MAX_CONSECUTIVE_AUTOCOMPACT_FAILURES) {
    return { wasCompacted: false }
  }

  const shouldCompact = await shouldAutoCompact(messages, model, querySource)

  if (!shouldCompact) return { wasCompacted: false }

  try {
    const result = await compactConversation(messages, toolUseContext, ...)
    return { wasCompacted: true, compactionResult, consecutiveFailures: 0 }
  } catch (error) {
    return { wasCompacted: false, consecutiveFailures: nextFailures }
  }
}
```

**双重保证**：
1. **缓冲界限**：上下文快满时前置 `13_000` tokens 触发缩减
2. **熔断机制**：连续 3 次失败后不再徒劳压缩（每天省约 250K 次死锁 API 调用）

## 压缩流程：compactConversation()

### 四种压缩策略

| 策略 | 触发条件 | 核心文件 |
|------|----------|----------|
| 手动 compact | 用户执行 `/compact` | `compact.ts` |
| 自动 compact | Token 超过阈值 | `autoCompact.ts` |
| Session Memory compact | 有 Session Memory 文件时 | `sessionMemoryCompact.ts` |
| Micro compact | 轻量缩减（实验性） | `reactiveCompact.ts` |

### 完整流程

```
1. 预处理：stripImagesFromMessages + stripReinjectedAttachments
   → 防止摘要请求本身超 Token 上限 (PTL)

2. 执行 PreCompact hooks（可自定义压缩策略）

3. 尝试 Session Memory 直接充当摘要
   → 避免额外 API 调用（如果有 SM 文件）

4. 调用模型生成摘要
   → Forked Agent 执行，借用主对话的 Prompt Cache
   → 测试证明省掉每次压缩所需的极大头部填充 Token 开销

5. PTL 重试保护
   → 若摘要请求也超限：truncateHeadForPTLRetry() 一次剥掉 20%
   → 最后的"救命稻草"，有损但能解救被锁死的会话
```

### Session Memory Compact 的精妙设计

**关键函数**：`trySessionMemoryCompaction()` → `calculateMessagesToKeepIndex()` → `adjustIndexToPreserveAPIInvariants()`

若已开启 Session Memory：
- **不额外调用 API** 给模型总结大意
- 直接读取后台 subagent 最新沉淀的 SM 文件充当摘要
- `calculateMessagesToKeepIndex()` 从后向前留足下限 Token（默认 10K-40K）
- `adjustIndexToPreserveAPIInvariants()` 防御性地处理**面条并发问题**：
  - 如果截断位置落在 `tool_use/tool_result` 执行链中间
  - 或碰到和 Assistant 共享 `message.id` 的 Thinking 流
  - → 强制向头部平移 Index 合包这些记录
  - → 绝不切出非法的孤立 `tool_result`，规避 Anthropic 严格的 API 校验报错

### 压缩后能力复灌

被丢弃的消息变成 `SystemCompactBoundaryMessage` + 指向 Summary 的短消息。但这会丢掉之前注册的 Tool Schemas 和 MCP 远程工具列表。

**重建机制**（`buildPostCompactMessages()`）：
1. **文件附件**：`createPostCompactFileAttachments()` — 恢复刚刚通过 FileReadTool 查看的文件
2. **Plans 清单**：`createPlanAttachmentIfNeeded()`
3. **能力声明**：`getDeferredToolsDeltaAttachment()` — 重新全量声明当前所有 MCP Server 和 Tool Schema

> 模型醒来后的第一回合：虽然前世细节没有了，但当前的技能蓝图依然齐装满员。

## Prompt Cache 复用

```typescript
// Forked Agent 借用主对话上下文的 Prompt Cache
// 2026年1月测试证明这个借用机制能省掉每次压缩所需的极大头部填充 Token 开销
const promptCacheSharingEnabled = getFeatureValue_CACHED_MAY_BE_STALE(
  'tengu_compact_cache_prefix', true
)
```

## 关键数据汇总

| 指标 | 值 | 说明 |
|------|-----|------|
| 默认上下文窗口 | 200K | Claude 3 系默认值 |
| 百万级上下文 | `[1m]` 模型名标记 |
| Summary 预留 | 20K tokens | 确保压缩请求有空间 |
| 默认 max_tokens | 8K | 基于 p99 4,911 tokens 的 slot 优化 |
| 升级 max_tokens | 64K | 触达 cap 后的重试值 |
| Auto-Compact 缓冲 | 13K tokens | 上下文快满时提前触发 |
| 熔断阈值 | 连续 3 次 | 每天省 ~250K 次死锁 API 调用 |
| 最低保留原文 | 10K-40K | 根据配置保留 |
| PTL 回退 | 每次剥 20% | 最后防线，有损 |
| Compact 重试上限 | 多次 | `truncateHeadForPTLRetry` 剥洋葱 |

## 相关页面
- [[liuup-claude-code-analysis|Claude Code 源码分析（源）]]
- [[agent-memory-system|Agent Memory 分层系统]]
- [[claude-code-architecture|Claude Code 架构与执行内核]]
- [[session-transcript-resume|Session/Transcript/Resume 持久化]]
