---
title: "Prompt 管理系统"
tags: [concept, claude-code, prompt, system-prompt, prompt-cache, prompt-orchestration]
created: 2026-06-13
updated: 2026-06-13
aliases: [Prompt管理, SystemPrompt, PromptRuntime, Prompt缓存]
type: concept
sources: [liuup-claude-code-analysis.md]
---

# Prompt 管理系统

## 一句话总结

Claude Code 的 prompt 不是一段固定字符串，而是**一套分层拼装、可缓存、可覆盖、可观测的 prompt runtime**，支持六层结构、section 级缓存、SYSTEM_PROMPT_DYNAMIC_BOUNDARY 缓存策略、专项 prompt 协议。

## 六层 Prompt 结构

```
1. 默认主系统提示        src/constants/prompts.ts
2. 有效 system prompt    src/utils/systemPrompt.ts（优先级合成）
3. 运行时上下文注入      src/context.ts（CLAUDE.md, date, git status）
4. 启动期附加指令        src/main.tsx（--system-prompt, --append-prompt）
5. 缓存与失效管理        src/constants/systemPromptSections.ts
6. 专项 prompt 家族      compact / session memory / extract memories
```

## 默认 System Prompt 的生成

`getSystemPrompt()` 返回的不是字符串而是**字符串数组**——每个 section 可单独缓存、插拔、统计 token。

### 静态主干 + 动态段

```typescript
return [
  getSimpleIntroSection(),          // 身份声明
  getSimpleSystemSection(),         // 基础规则
  getSimpleDoingTasksSection(),     // coding agent 工作规则
  getActionsSection(),              // 行为说明
  getUsingYourToolsSection(tools),  // 工具使用
  getSimpleToneAndStyleSection(),   // 语气风格
  getOutputEfficiencySection(),     // 输出效率
  ...(shouldUseGlobalCacheScope() ? [SYSTEM_PROMPT_DYNAMIC_BOUNDARY] : []),
  ...resolvedDynamicSections,       // 运行态 section
]
```

**动态段包括**：session_guidance / memory / ant_model_override / env_info_simple / language / output_style / mcp_instructions / scratchpad / frc / summarize_tool_results

### SYSTEM_PROMPT_DYNAMIC_BOUNDARY

```
'__SYSTEM_PROMPT_DYNAMIC_BOUNDARY__'
// 不是给模型看的，是给缓存系统看的
// boundary 之前尽可能稳定，之后允许 session 级变化
```

## 有效 system prompt 组装器

`buildEffectiveSystemPrompt()` 优先级明确：

```typescript
// 优先级（高→低）：
// 0. overrideSystemPrompt → 完全替代
// 1. coordinator mode prompt
// 2. agent system prompt → 甚至在普通模式下取代默认 prompt
// 3. customSystemPrompt → 直接替代，不是 append
// 4. defaultSystemPrompt
// + appendSystemPrompt 总是追加到最后
```

**关键区别**：
- `customSystemPrompt` **不会** append 到默认 prompt 后面，而是直接替代
- `appendSystemPrompt` 不管前面是什么来源，基本都被挂到最后
- agent prompt 在普通模式下甚至会取代默认 prompt，这是很强的角色切换

## 运行时上下文注入

### getUserContext()

```typescript
// 不是 prompts.ts 里写死的一段模板
// 是运行时扫描、读取、拼接后作为 user context 注入
const claudeMd = getClaudeMds(filterInjectedMemoryFiles(await getMemoryFiles()))
return {
  claudeMd,                              // CLAUDE.md 内容
  currentDate: "Today's date is ...",    // 当前日期
}
```

### getSystemContext()

```typescript
return {
  gitStatus,            // git 状态快照
  cacheBreaker?,        // 缓存破坏注入（BREAK_CACHE_COMMAND feature）
}
```

## Prompt 缓存工程

### section 级缓存

```typescript
// 默认 section 都应该缓存
export function systemPromptSection(name, compute) {
  return { name, compute, cacheBreak: false }
}

// 如果你要让某段 prompt 每轮重算，必须显式声明
export function DANGEROUS_uncachedSystemPromptSection(name, compute, _reason) {
  return { name, compute, cacheBreak: true }
}
```

### 缓存解析

```typescript
resolveSystemPromptSections() {
  // 已缓存且无 cacheBreak → 直接返回缓存的 section 结果
  // 否则 → 重新 compute() 并更新缓存
}
```

### 缓存失效时机

`clearSystemPromptSections()` 在以下情况下被调用：
- `/clear` conversation
- `/compact` conversation
- enter/exit worktree
- resume/restore session

## 专项 Prompt 家族

### compact prompt

```typescript
const NO_TOOLS_PREAMBLE = `CRITICAL: Respond with TEXT ONLY. Do NOT call any tools.
- Do NOT use Read, Bash, Grep, Glob, Edit, Write, or ANY other tool.
- Your entire response must be plain text: <analysis> then <summary>.`
```

### session memory prompt

```typescript
// 要求只用 Edit 工具更新 notes 文件
// NEVER modify, delete, or add section headers
// NEVER modify or delete the italic _section description_ lines
// ONLY update the actual content that appears BELOW ...
```

### memory extraction prompt

```typescript
// 可用工具只有 Read / Grep / Glob / 只读 Bash / Edit / Write
// 不允许 MCP、Agent、可写 Bash
// 要先并行读，再并行写
// 禁止再去读源码验证
```

## 可观测性

### dump-prompts

拦截 API 请求，把 init data / system update / user messages / responses 写到：
```
~/.claude/dump-prompts/<session-or-agent-id>.jsonl
```

### /context 统计 section token

```typescript
// 把 effective system prompt 拆成 named entries
// 逐段计算 token 消耗
// 能回答：哪一段最贵？哪些段应该继续缓存？
```

## 设计评价

**优点**：可组合（多来源并行演进）、可缓存（section + boundary）、可扩展（新增 section/addendum）、可调试（export/dump）、可协议化（后台任务被做成了单任务协议）

**代价**：理解门槛高（只看 prompts.ts 会漏）、覆盖关系复杂（override/custom/agent/append/proactive/coordinator 组合绕）、调试难点前移、行为依赖 mode

## 相关页面
- [[liuup-claude-code-analysis|Claude Code 源码分析（源）]]
- [[claude-code-architecture|Claude Code 架构与执行内核]]
- [[agent-memory-system|Agent Memory 分层系统]]
- [[context-compaction|Context 上下文管理与 Compact]]
