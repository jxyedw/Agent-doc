---
title: "Tool Call 机制"
tags: [concept, claude-code, tool-call, tool-execution, runtime-pipeline]
created: 2026-06-13
updated: 2026-06-13
aliases: [工具调用, ToolPipeline, 工具执行, runTools]
type: concept
sources: [liuup-claude-code-analysis.md]
---

# Tool Call 机制

## 一句话总结

工具调用不是"模型直接调函数"，而是被拆成多层 Runtime Pipeline：schema 校验 → 语义校验 → PreToolUse hooks → Permission 判定 → 执行 → 结果回流。

## 总链路

```
模型输出 assistant message（含 tool_use blocks）
  → query.ts 收集
  → toolOrchestration.ts 按并发安全性分批
  → toolExecution.ts 逐个执行
     ├ 1. Zod schema 校验
     ├ 2. validateInput() 语义校验
     ├ 3. Backfill 隐式派生依赖
     ├ 4. Pre-tool hooks
     ├ 5. Permission: allow / deny / ask
     ├ 6. tool.call()
     └ 7. 生成 tool_result / attachment / progress
  → 规范化为 user-side tool_result messages
  → 下一轮 API 调用回流
```

## Tool 接口：工具统一协议

`Tool` 接口远不止 `call()` 一个函数，涵盖：

**能力描述**: `name`, `description()`, `prompt()`, `searchHint`
**输入输出**: `inputSchema`, `outputSchema`, `mapToolResultToToolResultBlockParam()`
**安全属性**: `isConcurrencySafe()`, `isReadOnly()`, `isDestructive()`, `checkPermissions()`, `preparePermissionMatcher()`
**语义校验**: `validateInput()`
**UI 表现**: `renderToolUseMessage()`, `renderToolResultMessage()`, `renderToolUseRejectedMessage()`, `renderToolUseErrorMessage()`
**运行控制**: `interruptBehavior()`, `requiresUserInteraction()`, `backfillObservableInput()`

### ToolUseContext — 执行时上下文总线

- 当前工具池与权限上下文
- app state 与 MCP clients / resources
- 文件缓存、abortController、当前消息序列

## 工具池组装

### `getAllBaseTools()` — 内建工具总表

始终存在的基础工具 + Feature Flag 条件启用 + Ant 内部用户专属

### `assembleToolPool()` — 原生与 MCP 融合

```typescript
// 合并、排序、去重（内建工具优先）
// MCP 工具和内建工具使用相同 Tool 接口
return uniqBy(
  [...builtInTools].sort(byName).concat(allowedMcpTools.sort(byName)),
  'name',
)
```

**关键**：一旦内建工具与 MCP 工具同名，内建优先，防止恶意 MCP 工具冒充系统工具。

## 调度层：并发分批执行

### `partitionToolCalls()` 分组策略

不安全的工具打断并发批次：
```
[A(Read), B(Read), C(Write), D(Read)]
→ 批次1: [A, B] 并发
→ 批次2: [C] 串行
→ 批次3: [D] 串行
```

### 延迟应用 contextModifier

并发批次中，contextModifier（工具返回的上下文修改）被押后收集，批次收口后依次应用，防止竞态污染。

## Streaming Tool Executor — 边收边跑

在特定高速流式场景下，不等全部 Assistant Content 接收完就启动工具调度：

状态流转：`queued → executing → completed → yielded`

1. 并发安全工具 → Zod schema 解析通过立刻启动
2. 不安全工具 → 排队等候独占权
3. 某并行工具抛错 → 中断（Cancel）未完兄弟节点

## 执行主干：runToolUse()

六步处理链路：

1. **Zod schema 校验** — `tool.inputSchema.safeParse`，失败时把异常栈返回给 LLM 纠正
2. **独立语义校验** — `validateInput()`，检查新旧字符串是否相等、黑名单目录等
3. **Backfill 隐式派生依赖** — 向输入注入 `expandPath()` 等钩子供安全审查
4. **PreToolUse Hooks** — 顺序触发前置拦截，可修改 input 结构
5. **Permission 判定** — `allow | deny | ask` 汇总
6. **tool.call()** — 真正执行

## 具体案例：FileEditTool

`FileEditTool` 内部涵盖：
- UNC 文件锁验证
- 超大实体阻断保护
- 团队 Secret Key 匹配防泄漏
- 错误细化到 `did you mean ...?` 提示补漏

## 具体案例：AskUserQuestionTool

```typescript
// 配置: shouldDefer = true, requiresUserInteraction = true, isReadOnly = true
// 模型通过 Tool 调用向用户发送提问表单
// 返回值就是用户在界面上敲下的字
```

Tool 不一定是后端机器代码操作 —— 用户交互本身也被包装成 Tool。

## 设计特点总结

1. **管线代理模式 (Pipeline)** — 多层管线包装，具备前置拦截和语义补偿
2. **Transcript 是唯一交互真理** — 所有 JS 运行结果化为 Transcript 对话流文本
3. **安全内置于底层接口** — 从 `buildTool()` 开始约束读写权限和并发限制

## 相关页面
- [[liuup-claude-code-analysis|Claude Code 源码分析（源）]]
- [[claude-code-architecture|Claude Code 架构与执行内核]]
- [[permission-security|权限与安全体系]]
- [[mcp-integration|MCP 集成]]
