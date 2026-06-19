---
title: "权限与安全体系"
tags: [concept, claude-code, security, permission, sandbox, privacy]
created: 2026-06-13
updated: 2026-06-13
aliases: [安全体系, 权限系统, 双闸门架构, 沙盒隔离, 隐私保护]
type: concept
sources: [liuup-claude-code-analysis.md]
---

# 权限与安全体系

## 一句话总结

Claude Code 采用"双闸门架构"（Tool Permission 应用层拦截 + Sandbox 系统级隔离），配合 Unicode 清洗、密钥扫描、危险模式黑名单、遥测隐私隔离等多层防线。

## 双闸门架构总览

```
AI 发出命令
    │
    ▼
┌──────────────────────────────────────────┐
│ 第一道闸：Tool Permission（应用层逻辑拦截） │
│ 文件：permissionSetup.ts                  │
│ 拦截方式：弹出确认提示                      │
└──────────────────────────────────────────┘
    │（通过后）
    ▼
┌──────────────────────────────────────────┐
│ 第二道闸：Sandbox（系统级隔离）             │
│ 文件：sandbox-adapter.ts                  │
│ 隔离方式：内核级 Namespace 隔离             │
└──────────────────────────────────────────┘
    │（最终执行）
    ▼
  受限执行环境
```

## 权限模式分级

| 模式 | 说明 | 适用场景 | 安全级别 |
|------|------|----------|----------|
| `default` | 每次操作前弹出确认 | 日常使用 | ⭐⭐⭐⭐⭐ |
| `acceptEdits` | 自动批准文件编辑，命令仍需确认 | 轻度自动化 | ⭐⭐⭐⭐ |
| `plan` | 只允许规划，不执行任何写操作 | 方案评审 | ⭐⭐⭐⭐⭐ |
| `auto` | 分类器自动判断是否安全 | 高效开发 | ⭐⭐⭐ |
| `bypassPermissions` | 跳过所有权限检查 | CI/CD、测试脚本 | ⚠️ 危险 |

**`bypassPermissions` 的双重保护**：
1. Statsig 远程开关（企业级管控）：`tengu_disable_bypass_permissions_mode`
2. 本地设置禁用：`settings.permissions?.disableBypassPermissionsMode === 'disable'`

## Tool Permission 系统

### Tool 接口的安全相关字段

```typescript
interface Tool {
  isConcurrencySafe(input: unknown): boolean  // 声明是否并发安全
  isReadOnly():   boolean                      // 声明是否只读
  isDestructive(): boolean                     // 声明是否破坏性
  checkPermissions(input: unknown, ctx): PermissionResult
  preparePermissionMatcher(input: unknown): PermissionMatcher
  requiresUserInteraction(): boolean           // 是否需要 UI 交互
}
```

### buildTool() 的默认值策略（fail-closed）

```typescript
export function buildTool<T>(spec: ToolSpec<T>): Tool {
  return {
    isConcurrencySafe: spec.isConcurrencySafe ?? (() => false),  // 默认不并发
    isReadOnly:        spec.isReadOnly        ?? (() => false),   // 默认非只读
    isDestructive:     spec.isDestructive     ?? (() => false),   // 默认非破坏性
    // ...
  }
}
```

框架宁可错杀也不放过：新建工具默认被假定为"有风险的"、"不可并发的"。

### Auto Mode 的危险权限剥离

进入 auto mode 时自动剥离危险权限规则，退出时恢复：
```typescript
// 关键判断：Bash(python:*) 或 Bash(node:*) 等宽泛授权
// 这类规则等于"允许 AI 无限制运行任意 Python/Node 脚本"
export function stripDangerousPermissionsForAutoMode(context) {
  // 临时移除危险规则，保存在 strippedDangerousRules 中
}
export function restoreDangerousPermissions(context) {
  // 退出 auto mode 时恢复
}
```

### 危险 Bash 模式黑名单（`dangerousPatterns.ts`）

```typescript
export const DANGEROUS_BASH_PATTERNS = [
  'python', 'python3', 'node', 'deno', 'ruby', 'perl', 'php',
  'npx', 'bunx', 'npm run', 'yarn run',
  'bash', 'sh', 'zsh', 'fish',
  'eval', 'exec', 'env', 'xargs', 'sudo',
  'ssh',
]
```

这些模式用于检测自动批准模式下是否配置了过于宽泛的 Bash 权限规则。

## Sandbox 沙盒隔离

### 底层引擎

| 操作系统 | 技术 | 原理 |
|----------|------|------|
| Linux / WSL2 | `bubblewrap (bwrap)` + `socat` | 内核 Namespace 隔离 |
| macOS | 原生沙盒框架 | macOS 系统调用沙盒 |

### 四层结构

1. `shouldUseSandbox()` — 决定某条命令是否进沙箱
2. `convertToSandboxRuntimeConfig()` — 把 settings 翻译成 runtime 文件系统和网络限制
3. `bashPermissions.ts` — 揉合沙箱自动放行和显式 deny/ask 规则
4. `Shell.ts` + `cleanupAfterCommand()` — 包进隔离环境 + 宿主机级清理

### 命令是否进沙箱的决策

```typescript
export function shouldUseSandbox(input): boolean {
  if (!SandboxManager.isSandboxingEnabled()) return false
  if (input.dangerouslyDisableSandbox && 
      SandboxManager.areUnsandboxedCommandsAllowed()) return false
  if (!input.command) return false
  if (containsExcludedCommand(input.command)) return false
  return true
}
```

**重要**：`excludedCommands` 是用户便利特性，不是安全边界。真正的安全控制是 permission system 和 sandbox runtime 本身。

### 文件系统保护

内置保护（即使用户配置出错也可自动保护）：
- `~/.claude/settings.json`（主配置不被篡改）
- 当前工作目录的 `.claude/` 设置文件
- `.claude/skills/` 技能目录（技能具有 auto-discovered + auto-loaded + full Claude capabilities 的同等权限级别）

### Git bare repo 逃逸防护

针对已知攻击路径的专门防护：
1. 攻击者在沙箱内创建裸 Git 仓库目录（含 `HEAD` + `objects/` + `refs/`）
2. 注入恶意 `core.fsmonitor` 配置
3. 宿主机无沙箱执行 `git log` 时触发

**防护**：`scrubBareGitRepoFiles()` 在每次沙箱命令后清理残留

### 网络隔离

- 从 `WebFetch(domain:example.com)` 权限规则反推沙箱网络 allowlist
- `allowManagedDomainsOnly` 策略下，临时放行也被封死
- 用户层选项：Yes / Yes and don't ask again / No

### 配置热更新

sandbox config 不是一次性装配：
```typescript
settingsChangeDetector.subscribe(() => {
  const newConfig = convertToSandboxRuntimeConfig(settings)
  BaseSandboxManager.updateConfig(newConfig)
})
```
用户修改配置后无需 CLI 重启即可生效。

## Prompt Injection 防御

### Unicode 隐写攻击防护

```typescript
// src/utils/sanitization.ts
export function partiallySanitizeUnicode(prompt: string): string {
  // Step 1: NFKC 规范化（处理组合字符序列）
  current = current.normalize('NFKC')
  // Step 2: 删除危险 Unicode 分类字符（主防线）
  current = current.replace(/[\p{Cf}\p{Co}\p{Cn}]/gu, '')
  // Step 3: 显式删除已知危险范围（兜底）
  current = current
    .replace(/[​-‏]/g, '')   // 零宽字符
    .replace(/[‪-‮]/g, '')   // 方向性格式字符
    .replace(/[⁦-⁩]/g, '')   // 方向隔离字符
    .replace(/[﻿]/g, '')          // BOM
    .replace(/[-]/g, '')   // 私有使用区
}
```

**递归版本** `recursivelySanitizeUnicode()` 处理 JSON 嵌套结构中的所有字符串字段，应用于所有 MCP 工具返回值。

### CLAUDE.md 的分级信任模型

| 类型 | 路径 | 信任级别 |
|------|------|----------|
| `Managed` | `/etc/claude-code/CLAUDE.md` | 最高（系统管理员） |
| `User` | `~/.claude/CLAUDE.md` | 高 |
| `Project` | `{cwd}/CLAUDE.md`, `{cwd}/.claude/CLAUDE.md` | 中 |
| `Local` | `.claude/rules/*.md` | 最低 |

`@include` 深度限制为 5 层（防 DoS 递归）。

### Trust 建立时序保护

```typescript
export async function main(argv) {
  await init(argv)    // ① Trust 前：只应用安全 env var，不发 telemetry
  // ... 建立 trust ...
  await initializeTelemetryAfterTrust()  // ② Trust 后：才允许完整 env var 和 telemetry
}
```

## 隐私保护设计

### 遥测数据隔离

```typescript
// AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS
// 这是一个"开发者协议类型"：需要 as 断言才能赋值
// 强制开发者确认"这条数据不含代码或文件路径原文"
```

**效果**：普通 `string` 不能直接赋值给遥测元数据字段，必须显式 `as` 转换。

### PII 路由保护

- `_PROTO_*` 前缀字段标记 PII，只出现在有权限的 1P 导出渠道
- 发送到 Datadog 前先 `stripProtoFields()` 脱敏
- MCP 工具名替换为通用标签 `mcp_tool`（不暴露私有 MCP 服务器名）

### 会话 ID 而非用户 ID

```typescript
// 每次进程重启生成新 UUID，不持久化，不关联用户身份
export function getSessionId(): string {
  if (!sessionId) sessionId = randomUUID()
  return sessionId
}
```

### 三种隐私级别

| 级别 | 关闭内容 |
|------|----------|
| `default` | 全功能开启 |
| `no-telemetry` | 关闭 Datadog、1P 事件日志、反馈调查 |
| `essential-traffic` | 额外关闭自动更新、Grove、Release Notes、Model Capabilities 获取 |

## 从用户视角的安全建议

在隐私敏感场景中，最有效的不是"只关 telemetry"，而是：
1. 控制输入上下文（注意哪些文件会进入模型）
2. 关闭 transcript persistence（`cleanupPeriodDays: 0` 或 `--no-session-persistence`）
3. 关闭 auto memory / team memory
4. 禁用非必要网络（`CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC`）
5. 不启用 remote / bridge / transcript share

## 相关页面
- [[liuup-claude-code-analysis|Claude Code 源码分析（源）]]
- [[sandbox-isolation|Sandbox 隔离机制]]
- [[claude-code|Claude Code 实体]]
- [[claude-code-architecture|Claude Code 架构与执行内核]]
