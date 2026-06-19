---
title: "Sandbox 隔离机制"
tags: [concept, claude-code, sandbox, security, isolation, bwrap]
created: 2026-06-13
updated: 2026-06-13
aliases: [沙盒隔离, Sandbox机制, 沙箱]
type: concept
sources: [liuup-claude-code-analysis.md]
---

# Sandbox 隔离机制

## 一句话总结

Sandbox 不是"调用前包一层 bwrap"那么简单，而是一个四层结构：路由决策 → 配置翻译 → 权限联动 → 执行隔离 + 残留清理，与 Bash 执行链路深度耦合。

## 整体流程

```
模型生成 BashTool 调用
  → shouldUseSandbox()       # 路由决策
  → bashPermissions.checkSandboxAutoAllow()   # 权限联动
  → Shell.ts + SandboxManager.wrapWithSandbox()   # 执行隔离
  → sandbox-runtime / bwrap / macOS runtime   # 系统执行
  → cleanupAfterCommand() + scrubBareGitRepoFiles()   # 残留清理
```

## 四层结构详解

### 第一层：shouldUseSandbox() — 路由决策

```typescript
export function shouldUseSandbox(input) {
  if (!SandboxManager.isSandboxingEnabled()) return false
  if (input.dangerouslyDisableSandbox && 
      SandboxManager.areUnsandboxedCommandsAllowed()) return false
  if (!input.command) return false
  if (containsExcludedCommand(input.command)) return false
  return true
}
```

**重要**：`excludedCommands` 是用户便利特性，不是安全边界。真正的安全控制是 permission system 和 sandbox runtime 本身。

### 第二层：convertToSandboxRuntimeConfig() — 配置翻译

不是简单字段映射，而是**语义翻译**：

1. `permissions` 和 `sandbox.*` 两套配置都被纳入 runtime config
2. 运行时有一批**内置初始规则**（不完全以用户配置为准）
3. 路径分两套语义：
   - `permissions.allow = ["Edit(/foo)"]` — `/foo` 相对 settings 根目录
   - `sandbox.filesystem.allowWrite = ["/foo"]` — `/foo` 才是真正绝对路径

**网络规则反推**：
```typescript
// 从 WebFetch(domain:example.com) 权限规则 → 沙箱网络 allowlist
// 上层工具权限和底层网络隔离保持一致
```

**allowManagedDomainsOnly 策略**：
- 一旦开启，sandbox 的网络放行只能来自 managed/policy source
- 用户交互层的"临时允许"也被封死

### 第三层：bashPermissions — 权限联动

```typescript
// autoAllowBashIfSandboxed 不是无脑放行
// 只有在三重条件下才进入自动放行分支：
// 1. sandbox 已启用
// 2. autoAllowBashIfSandboxed 已开启
// 3. 当前命令确实会进沙箱
```

自动放行前仍然尊重：
- 显式 deny 规则（检查完整命令和 compound command 的每个 subcommand）
- 显式 ask 规则

### 第四层：Shell.ts + cleanupAfterCommand() — 执行和清理

**执行隔离**：
```typescript
// bash 工具只负责判断，Shell.ts 负责真正包成沙箱内命令
if (shouldUseSandbox) {
  commandString = await SandboxManager.wrapWithSandbox(commandString, ...)
}
```

**残留清理** — 针对真实攻击路径的补丁：

1. **settings 文件保护**：`~/.claude/settings.json`、`.claude/skills` 强制 denyWrite
   ```typescript
   // Skills have the same privilege level
   // (auto-discovered, auto-loaded, full Claude capabilities)
   ```

2. **Git bare repo 清理**：
   ```typescript
   // SECURITY: Git's is_git_directory() treats cwd as a bare repo if it has
   // HEAD + objects/ + refs/. An attacker planting these (plus a config with
   // core.fsmonitor) escapes the sandbox when Claude's unsandboxed git runs.
   function scrubBareGitRepoFiles() {
     // 命令执行后清理：HEAD、objects/、refs/、hooks、config
   }
   ```

## 底层引擎

| 操作系统 | 技术 | 原理 |
|----------|------|------|
| Linux / WSL2 | `bubblewrap (bwrap)` + `socat` | 内核 Namespace 隔离 |
| macOS | 原生沙盒框架 | macOS 系统调用沙盒 |

## isSandboxingEnabled() 的条件链

```typescript
function isSandboxingEnabled() {
  if (!isSupportedPlatform()) return false
  if (checkDependencies().errors.length > 0) return false
  if (!isPlatformInEnabledList()) return false
  return getSandboxEnabledSetting()
}
```

"settings 写了 `sandbox.enabled: true`" 和 "实际正在沙箱模式运行"不是同一概念。

## failIfUnavailable — 严格安全模式

- 默认：sandbox 不可用时可以退化
- 开启 `failIfUnavailable`：sandbox 从"增强安全"升为"必须条件"

## 配置热更新

```typescript
settingsChangeDetector.subscribe(() => {
  const newConfig = convertToSandboxRuntimeConfig(settings)
  BaseSandboxManager.updateConfig(newConfig)
})
```

用户修改配置后无需 CLI 重启即可生效，沙盒内存中的配置实时同步。

## 和 Permission System 的耦合

sandbox 配置不仅影响"Bash 是否被隔离"，还反向影响应用层的 path permission 判断：
```typescript
if (isPathInSandboxWriteAllowlist(resolvedPath)) {
  return { allowed: true, reason: 'Path is in sandbox write allowlist' }
}
```

用户已在 sandbox 配置中明确允许的路径，不再需要额外弹 permission prompt。

## 设计评价

- **不是** Docker 式"黑箱容器"——而是围绕 Bash 执行链构建的策略型隔离层
- **不是**唯一安全边界——sandbox 负责 OS 级隔离，permission system 负责应用层规则表达，两者互相补位
- 完整攻击链视角：执行前构造限制 → 执行中 runtime 隔离 → 执行后宿主机清理

## 相关页面
- [[liuup-claude-code-analysis|Claude Code 源码分析（源）]]
- [[permission-security|权限与安全体系]]
- [[claude-code-architecture|Claude Code 架构与执行内核]]
