---
title: "产品遥测与挫败感检测"
tags: [concept, claude-code, telemetry, frustration, analytics, product-instrumentation]
created: 2026-06-13
updated: 2026-06-13
aliases: [挫败感检测, 负面关键词, FrustrationDetection, Telemetry, 产品遥测]
type: concept
sources: [liuup-claude-code-analysis.md]
---

# 产品遥测与挫败感检测

## 一句话总结

Claude Code 包含一套完整的产品遥测体系：从输入级的 `matchesNegativeKeyword()` 轻量挫败感打标，到 Datadog 事件上报，再到 frustration detection → feedback survey → transcript sharing 的产品链路。

## 用户信息收集的五层模型

```
第一层：进入模型的工作上下文（最隐蔽，风险最高）
  - 用户输入、历史对话、工具执行结果、文件代码、Git 状态、CLAUDE.md、内存、图片附件、MCP 结果

第二层：本地持久化存储
  - transcript JSONL、session metadata、agent transcript、配置、OAuth 缓存、memory 文件

第三层：Memory 长期积累
  - 用户偏好/身份/项目事实/会话摘要/agent 角色记忆/团队共享记忆

第四层：Telemetry 遥测数据
  - 行为元数据、哈希指纹、账户标识

第五层：Team Memory 同步与上传
  - 组织级知识同步（含密钥扫描保护）

第六层：用户主动触发的内容上传
  - Transcript 分享、Grove / "帮助改善 Claude"
```

## Telemetry 遥测系统

### 采集字段

| 字段 | 说明 |
|------|------|
| `deviceId` | 设备唯一标识 |
| `sessionId` | 当次会话标识（UUID，每次重启重置） |
| app version / platform / arch | 软件与系统版本 |
| terminal / CI 环境 | 运行环境类型 |
| account UUID / org UUID | 账户与组织标识 |
| subscriptionType / rateLimitTier | 订阅与配额级别 |
| repo remote hash | 远端仓库哈希（非原文） |
| 工具使用事件 | 哪类工具被调用多少次 |
| 文件路径 hash / 内容 hash | 文件哈希指纹（非原文） |
| `is_negative` / `is_keep_going` | 输入情绪标签（来自 userPromptKeywords） |

### PII 类型屏障

```typescript
// src/services/analytics/index.ts
// 命名极长的类型别名，强制开发者思考
export type AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS = never

// 开发者必须写 as 断言才能赋值
// 等于手动签名"我确认这条数据不含代码或文件路径原文"
```

**真实用例**（来自 buildMemoryPrompt()）：
```typescript
logMemoryDirCounts(memoryDir, {
  content_length: t.byteCount,           // 数字，安全
  memory_type: memoryType as AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS,
  // memoryDir（真实文件路径）不能直接传 — 类型检查会失败
})
```

### PII 路由保护

```typescript
// _PROTO_* 前缀的字段是 PII 标记字段
// 只会出现在有权限的 1P 导出渠道（BigQuery 特定列）
// 发送到 Datadog 前必须经过 stripProtoFields() 脱敏
export function stripProtoFields(metadata) {
  // 删除所有 _PROTO_ 开头的字段
}
```

### MCP 工具名脱敏

```typescript
// MCP 工具名可能暴露用户的私有 MCP 服务器配置
export function sanitizeToolNameForAnalytics(toolName) {
  if (toolName.startsWith('mcp__')) {
    return 'mcp_tool'  // 不暴露 server 名称
  }
  return toolName
}
```

### 隐私级别控制

| 级别 | 环境变量 | 关闭内容 |
|------|----------|----------|
| `default` | （无） | 全功能开启 |
| `no-telemetry` | `DISABLE_TELEMETRY` | 关闭 Datadog、1P 事件日志、反馈调查 |
| `essential-traffic` | `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` | 额外关闭自动更新、Grove、Release Notes、Model Capabilities 获取 |

## 负面关键词检测

### matchesNegativeKeyword()

```typescript
// src/utils/userPromptKeywords.ts
export function matchesNegativeKeyword(input: string): boolean {
  const lowerInput = input.toLowerCase()
  const negativePattern =
    /\b(wtf|wth|ffs|omfg|shit(ty|tiest)?|dumbass|horrible|awful|
       piss(ed|ing)? off|piece of (shit|crap|junk)|
       what the (fuck|hell)|fucking? (broken|useless|terrible|awful|horrible)|
       fuck you|screw (this|you)|so frustrating|this sucks|damn it)\b/
  return negativePattern.test(lowerInput)
}
```

**它不是什么**：
- ❌ 不是内容审查器（不阻塞输入）
- ❌ 不是模型行为控制器（不改写 prompt、不降权回答）
- ❌ 不是完整的 frustration detection 系统

**它是什么**：
- ✅ 一个轻量实时布尔判定器
- ✅ 零成本同步计算
- ✅ 输出只进 `logEvent('tengu_input_prompt', { is_negative })`

### matchesKeepGoingKeyword()

```typescript
export function matchesKeepGoingKeyword(input: string): boolean {
  const keepGoingPattern = /\b(keep going|go on)\b/
  return keepGoingPattern.test(lowerInput)
}
```

与负面关键词形成对照：输入意图的轻量标签提取。

### 调用链路

```typescript
// src/utils/processUserInput/processTextPrompt.ts
const isNegative = matchesNegativeKeyword(userPromptText)
const isKeepGoing = matchesKeepGoingKeyword(userPromptText)
logEvent('tengu_input_prompt', {
  is_negative: isNegative,
  is_keep_going: isKeepGoing,
})
// → 继续正常进入 query，不影响后续逻辑
```

**重要细节**：Slash command 也会记录 `tengu_input_prompt` 事件，但**没有** `is_negative` 和 `is_keep_going` 标签（因为 slash command 是结构化命令而非自然语言）。

## Frustration Detection 产品链路

### 整体结构

```
用户输入文本
  → matchesNegativeKeyword()
    → is_negative = true/false
    → logEvent('tengu_input_prompt', { is_negative })
  → 正常进入 query / 会话
  → 更高层 frustration detection
    → 如果识别到用户明显 frustrated
      → FeedbackSurvey / TranscriptSharePrompt
        → submitTranscriptShare(trigger='frustration')
```

### TranscriptShareTrigger 枚举

```typescript
// src/components/FeedbackSurvey/submitTranscriptShare.ts
export type TranscriptShareTrigger =
  | 'bad_feedback_survey'     // 用户反馈"不满意"
  | 'good_feedback_survey'    // 用户反馈"满意"
  | 'frustration'             // 系统检测到挫败感
  | 'memory_survey'           // memory 相关调查
```

`frustration` 是正式枚举值，不是猜测。

### REPL 中的 frustration 集成

```typescript
// src/screens/REPL.tsx
// Frustration detection: show transcript sharing prompt after detecting frustrated messages
const frustrationDetection = useFrustrationDetection(messages, isLoading, hasActivePrompt, ...)

// 检测到挫败感时弹出反馈问卷
{frustrationDetection.state !== 'closed' && <FeedbackSurvey ... />}
```

**注意**：`useFrustrationDetection` 的源码文件在泄露代码中缺失，但其签名 `(messages, isLoading, hasActivePrompt, ...)` 说明它比单个正则复杂得多——很可能还会结合会话消息序列、assistant 输出、是否已有 survey 在显示等多维度判断。

### Insights 分析维度

```typescript
// src/commands/insights.ts
// 满意度标签：
frustrated: 'Frustrated',
dissatisfied: 'Dissatisfied',
likely_satisfied: 'Likely Satisfied',
satisfied: 'Satisfied',
happy: 'Happy',

// 示例： "this is broken", "I give up" → frustrated
```

### Transcript Sharing 上传内容

`submitTranscriptShare()` 上传的数据：
- normalize 后的 transcript
- subagent transcripts
- 原始 JSONL transcript（有大小保护）
- trigger 来源
- version
- platform

说明这不是"点一下不满意"这么简单，而是为了**复盘一整段出问题的会话**。

### 用正则而非模型分类的原因

1. **实时输入路径**：`processTextPrompt()` 处在用户提交 prompt 的主链路上，做模型推理会带来额外延迟、成本、隐私面扩大、结果不稳定
2. **需求只是粗信号**：不需要 NLP 精准分类，只需要"这个输入里是不是明显带有负面情绪词"
3. **成本**：零模型成本、零额外网络请求
4. **稳定**：同样输入总是同样结果

### 设计评价

**优点**：简单、便宜（零模型成本）、足够稳定、方便统计（`is_negative` 适合漏斗分析）

**代价**：召回有限（不命中这些词的抱怨捕获不到）、误报存在（代码/引用中可能出现）、只覆盖英语口语和脏话、不能代替真正的会话级判断

## Grove / "帮助改善 Claude"

`src/components/grove/Grove.tsx` 处理：
- 用户是否看到新 terms / policy notice
- opt-in / opt-out / defer 的交互
- 与 API 的设置同步
- analytics 事件记录

若用户开启此功能，其编码会话和对话可能被用于模型训练与改进，收集范围最广。

## 相关页面
- [[liuup-claude-code-analysis|Claude Code 源码分析（源）]]
- [[claude-code|Claude Code 实体]]
- [[permission-security|权限与安全体系]]
- [[easter-eggs-and-personality|Claude Code 彩蛋与人格化系统]]
