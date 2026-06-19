---
title: "Skills 技能系统"
tags: [concept, claude-code, skills, extension, markdown, shell-embed]
created: 2026-06-13
updated: 2026-06-13
aliases: [技能系统, Skill机制, Skills扩展, 条件技能]
type: concept
sources: [liuup-claude-code-analysis.md]
---

# Skills 技能系统

## 一句话总结

Skills 是 Claude Code 的核心扩展机制，核心是把 **Markdown 文件 + YAML 元数据 + 可选的 Bash 脚本** 三者结合，低门槛地为 AI 注入领域能力。

## 三种来源

| 类型 | 来源 | `loadedFrom` 值 |
|------|------|-----------------|
| **File-based** | 本地 `.claude/skills/` 目录及其变体 | `'skills'` / `'commands_DEPRECATED'` |
| **Bundled** | 源码内硬编码，由构建流程打包 | `'bundled'` |
| **MCP Skills** | 来自 MCP Server 的工具能力 | `'mcp'` |

## 技能发现：getSkillDirCommands()

```typescript
// 并行扫描所有来源，结果 memoize 缓存
const [managedSkills, userSkills, projectSkills, additionalSkills, legacyCommands] =
  await Promise.all([
    loadSkillsFromSkillsDir(managedSkillsDir, 'policySettings'),  // 策略级
    loadSkillsFromSkillsDir(userSkillsDir, 'userSettings'),       // 用户级
    Promise.all(projectSkillsDirs.map(dir => ...)),               // 项目级（多目录）
    Promise.all(additionalDirs.map(dir => ...)),                  // --add-dir
    loadSkillsFromCommandsDir(cwd),                               // 旧版
  ])

// 合并后 inode 级去重（防止软链接重复加载）
return deduplicateByRealpath([...managed, ...user, ...project, ...additional, ...legacy])
```

## 技能解析：YAML Frontmatter 字段

每个 `SKILL.md` 文件的 frontmatter 通过 `parseSkillFrontmatterFields()` 解析：

| 字段 | 类型 | 说明 |
|------|------|------|
| `name` | string | 技能名称 |
| `description` | string \| string[] | 技能描述 |
| `when_to_use` | string | 何时使用 |
| `allowed_tools` | string[] | 允许调用的工具 |
| `model` | string | 绑定的模型 |
| `effort` | `'low' \| 'medium' \| 'high'` | 任务估时 |
| `user_invocable` | boolean | false = 仅供模型内部调用，不出现在 REPL 命令列表 |
| **`paths`** | string[] | **条件技能触发路径（核心魔法）** |
| `version` | string | 版本号 |
| `context` | `'inline' \| 'fork'` | 执行上下文 |
| `agent` | string | 绑定到指定 agent 类型 |
| `shell` | `'bash' \| 'powershell'` | Shell 类型 |

### paths 字段 — 条件技能的核心魔法

声明了 `paths` 的技能是**条件技能（Conditional Skill）**——当用户操作或修改了匹配该 glob pattern 的文件时，技能自动激活并注入上下文。这是一种精准触发的 Hook 订阅模式。

## 技能实例化：createSkillCommand()

```typescript
export function createSkillCommand({ skillName, markdownContent, ... }): Command {
  return {
    type: 'prompt',
    name: skillName,
    paths,           // 条件触发路径
    isHidden: !userInvocable,

    async getPromptForCommand(args, toolUseContext) {
      let finalContent = markdownContent

      // 1. 展开 CLI 参数占位符
      finalContent = substituteArguments(finalContent, args)

      // 2. 展开内置变量
      finalContent = finalContent.replace(/\${CLAUDE_SKILL_DIR}/g, skillDir)
      finalContent = finalContent.replace(/\${CLAUDE_SESSION_ID}/g, sessionId)

      // 3. 执行 prompt 内嵌 Shell（仅受信任来源）
      if (loadedFrom !== 'mcp') {
        finalContent = await executeShellCommandsInPrompt(finalContent, ...)
      }

      return [{ type: 'text', text: finalContent }]
    },
  }
}
```

## 内嵌 Shell 执行：executeShellCommandsInPrompt()

这是 Skills 系统最精妙的功能：Markdown 内容里可以嵌入 Shell 命令，这些命令在技能被调用前先在宿主机执行，输出结果替换回 Markdown 正文。

### 语法

```markdown
---
name: git-status-helper
---

当前分支信息：
!`git log --oneline -5`

未提交的变更：
!`git status --short`
```

两种语法：`!\`command\``（内联）和 ` ```! \ncommand\n``` `（代码块）

### 安全切断

```typescript
// 来自 MCP Server 的技能不会执行内嵌 Shell
// 防止恶意远程服务器通过 MCP 注入 RCE（远程代码执行）
if (loadedFrom !== 'mcp') {
  finalContent = await executeShellCommandsInPrompt(...)
}
```

同时，所有命令执行前都走 `hasPermissionsToUseTool()`，遵从同一套权限体系。

## 技能加载全流程

```
用户/项目目录/.claude/skills/<skill-name>/SKILL.md
  → getSkillDirCommands(cwd)             并行扫描所有目录，memoize
  → loadSkillsFromSkillsDir(basePath)     读取目录，筛选 SKILL.md
  → parseFrontmatter(content)             解析 YAML
  → parseSkillFrontmatterFields(fm)       提取 name/paths/model/effort
  → createSkillCommand(fields)            实例化为 Command 对象
  → （用户调用 /<skill-name> 或模型自主选择）
    → substituteArguments()               展开参数
    → 展开 ${CLAUDE_SKILL_DIR}            内置变量替换
    → executeShellCommandsInPrompt()      执行嵌入 Shell（仅受信任来源）
  → 返回给模型的最终 Prompt（含实时系统状态）
```

## 设计总结

| 特性 | 实现方式 |
|------|----------|
| 低门槛扩展 | Markdown + YAML，无需编写 TypeScript |
| 实时系统上下文 | `!\`command\`` 内嵌 Shell，prompt 携带真实环境信息 |
| 条件精准触发 | `paths` 字段订阅文件变更 Hook，避免认知过载 |
| 安全隔离 | MCP 来源跳过 Shell 执行，所有命令走统一权限系统 |
| 可组合 | File-based / Bundled / MCP 三种来源统一为 `Command` 对象 |

## 相关页面
- [[liuup-claude-code-analysis|Claude Code 源码分析（源）]]
- [[claude-code-architecture|Claude Code 架构与执行内核]]
- [[tool-call-mechanism|Tool Call 机制]]
- [[mcp-integration|MCP 集成]]
