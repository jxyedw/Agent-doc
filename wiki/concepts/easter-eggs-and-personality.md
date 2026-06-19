---
title: "Claude Code 彩蛋与人格化系统"
tags: [concept, claude-code, easter-egg, buddy, companion, personality, undercover]
created: 2026-06-13
updated: 2026-06-13
aliases: [彩蛋系统, Buddy, 宠物系统, Companion, 人格化设计, Undercover, Clawd]
type: concept
sources: [liuup-claude-code-analysis.md]
---

# Claude Code 彩蛋与人格化系统

## 一句话总结

Claude Code 包含一层产品化得非常完整的品牌人格化能力和工程化彩蛋体系，从 18 种可收集宠物的 buddy 系统、可点击互动的 Clawd logo、直达周边商城的 /stickers 命令，到面向内部安全规范的 undercover 模式，体现了极强的产品文化。

## Buddy / Companion 宠物系统

### 定位

Buddy 不是一句玩笑，而是一套完整的人格化子系统，在输入框旁边渲染一个小生物。

关键代码入口：
- `src/buddy/prompt.ts` — 告诉主模型输入框旁有小生物，不要替它说话
- `src/buddy/companion.ts` — 生成逻辑（bones + soul 分离）
- `src/buddy/types.ts` — 物种/稀有度/属性定义
- `src/buddy/CompanionSprite.tsx` — 渲染组件
- `src/buddy/sprites.ts` — 所有物种的 ASCII art 和窄终端 face

### 可收集物种（共 18 种）

```
duck（鸭子）  goose（鹅）  blob（史莱姆）  cat（猫）
dragon（龙）  octopus（章鱼）  owl（猫头鹰）  penguin（企鹅）
turtle（龟）  snail（蜗牛）  ghost（幽灵）  axolotl（蝾螈）
capybara（水豚）  cactus（仙人掌）  robot（机器人）  rabbit（兔子）
mushroom（蘑菇）  chonk（胖猫）
```

**敏感物种名保护**：有些名称会撞上"模型代号 canary"，代码故意用 `String.fromCharCode` 动态构造全部 species 字符串，避免字面量进入 bundle。

### 稀有度系统

| 稀有度 | 权重 | 说明 |
|--------|------|------|
| `common` | 60% | 普通，不戴帽子 |
| `uncommon` | 25% | 会从帽子池抽一顶 |
| `rare` | 10% | 从帽子池抽一顶 |
| `epic` | 4% | 从帽子池抽一顶 |
| `legendary` | 1% | 从帽子池抽一顶 |
| `shiny` | 1%（独立概率） | 独立于稀有度的特殊外观 |

### 生成逻辑：bones + soul 分离

**Bones（骨架）** — 确定性，由用户 ID 哈希生成：
```typescript
// companionUserId() 优先取 oauthAccount.accountUuid → userID → 'anon'
// 用 userId + "friend-2026-401" 做哈希种子
// 喂给 seeded PRNG mulberry32() 按固定顺序 roll 出：
// 稀有度 → 物种 → 眼型 → 帽子 → shiny → 属性
// Bones never persist — 每次从种子重新推导
```

**Soul（灵魂）** — 模型生成，包含 `name`（名字）和 `personality`（性格）：
```typescript
// 持久化时只存 soul + hatchedAt
// 读取时用用户 ID 重新滚出 bones
// 用户不能靠手改配置把自己伪造成 legendary
```

### 眼睛种类（6 种）

`·`（点） / `✦`（星） / `×`（叉） / `◉`（实心圆） / `@`（圈） / `°`（度符号）

### 帽子种类（8 种）

`none`(无) / `crown`(皇冠) / `tophat`(礼帽) / `propeller`(螺旋桨) / `halo`(光环) / `wizard`(巫师帽) / `beanie`(无檐帽) / `tinyduck`(小鸭子)

### 属性系统

五项属性：`DEBUGGING` / `PATIENCE` / `CHAOS` / `WISDOM` / `SNARK`

**规则**：一项峰值、一项短板、三项散点；稀有度抬高属性地板。

### 动画与交互

**CompanionSprite.tsx** 渲染逻辑：
- **宽终端**：完整 ASCII sprite + 500ms tick idle/fidget/blink 动画序列
- **窄终端**：退化到单行 `face + name/quip` 模式（每种 species 有不同的单行脸谱设计）
- **Pet 互动**：被摸头时 ~2.5 秒爱心上浮动画
- **说话气泡**：约 10 秒后消失，最后 3 秒 fade
- **全屏模式**：气泡浮到右下角 overlay 层
- **滚动时**：用户滚动 transcript 时自动关闭气泡，避免挡住内容

### 上线时间线

- **2026年4月1日-7日**（teaser window）：未 hatch 的用户启动时弹彩虹色 `/buddy` 提示，持续 15 秒
- **2026年4月起**：`isBuddyLive()` 返回 true，视为正式上线
- 输入框对 `/buddy` 关键字做彩虹高亮
- Footer 中选中 companion 后回车直接提交 `/buddy`

### 状态管理

`AppStateStore` 记录：
- `companionPetAt` — 上次 `/buddy pet` 的时间戳
- `companionHatchedAt` — hatch 时间
- `friend observer (src/buddy/observer.ts)` — 每轮 query 结束后调用 `fireCompanionObserver()`

**注意**：`src/buddy/observer.ts` 和 `commands/buddy/index.js` 在泄露代码中缺失，因此 buddy 的具体 reaction prompt 和 `/buddy` 命令的完整实现无法完全复原。

### 单行脸谱设计（窄终端）

每种 species 有不同的窄终端 face：
- `duck` / `goose`: `(${eye}>`
- `cat`: `=${eye}ω${eye}=`
- `dragon`: `<${eye}~${eye}>`
- `octopus`: `~(${eye}${eye})~`
- `axolotl`: `}${eye}.${eye}{`
- `robot`: `[${eye}${eye}]`

## Clawd — 可点击互动的 Logo

`LogoV2` 中的 `Clawd` 不是静态 logo（`src/components/LogoV2/AnimatedClawd.tsx`）：
- 点击触发动画
- 动作包括：蹲下跳跃挥手（crouch-jump wave）/ 左右张望（look-around）

## /stickers — 直接通向周边页面

```typescript
// 打开 https://www.stickermule.com/claudecode
// 团队把实体周边当成产品体系的一部分接入了命令界面
```

## Guest Passes / 访客通行证

`src/components/LogoV2/GuestPassesUpsell.tsx`：
- 检查 guest passes 资格缓存
- 控制 upsell 展示次数
- 展示 "3 guest passes at /passes" 或 "Share Claude Code and earn... extra usage"

## Undercover 模式

`src/utils/undercover.ts` — 面向内部安全的工程化设计：

在公开 / 开源仓库里，内部版会默认进入 undercover 模式：
- 自动加安全说明
- 避免 commit message 或 PR 泄露：内部代号、版本号、项目名、Slack 频道、短链
- 甚至明确禁止写"Claude Code"或暴露自己是 AI

## Hidden Commands & Feature Flags

### INTERNAL_ONLY_COMMANDS（24 个）

构建时从外部产物中裁剪的专属命令：

```
backfillSessions, breakCache, bughunter, commit, commitPushPr,
ctx_viz, goodClaude, issue, initVerifiers, mockLimits,
bridgeKick, version (internal), resetLimits, onboarding, share,
summary, teleport, antTrace, perfIssue, env, oauthRefresh,
debugToolCall, agentsPlatform, autofixPr
```

### 隐藏命令

- `heapdump` — Dump JS heap to ~/Desktop，`isHidden: true`
- `rate-limit-options` — "Hidden from help - only used internally"
- `output-style` — 已废弃但仍保留隐藏入口
- `thinkback-play` — "Hidden command that just plays the animation"，由 thinkback skill 在生成结束后调用

### 纯 stub 占位命令

很多命令目录只有一行 `export default { isEnabled: () => false, isHidden: true, name: 'stub' }`：
`good-claude`, `share`, `summary`, `onboarding`, `bughunter`, `oauth-refresh`, `ctx_viz`, `teleport`, `break-cache`, `ant-trace`, `backfill-sessions`, `issue`, `autofix-pr`, `perf-issue`

### Feature() 编译期开关（89 个）

按子系统分类：

**交互与产品能力**: `VOICE_MODE`, `BUDDY`, `BRIDGE_MODE`, `TERMINAL_PANEL`, `QUICK_SEARCH`

**Agent / 协作**: `FORK_SUBAGENT`, `COORDINATOR_MODE`, `TEAMMEM`, `AGENT_MEMORY_SNAPSHOT`

**Memory / Compact**: `EXTRACT_MEMORIES`, `REACTIVE_COMPACT`, `CACHED_MICROCOMPACT`

**平台扩展**: `WORKFLOW_SCRIPTS`, `MCP_RICH_OUTPUT`, `MCP_SKILLS`, `WEB_BROWSER_TOOL`

**内部产品线**: `KAIROS`, `KAIROS_BRIEF`, `KAIROS_DREAM`, `KAIROS_GITHUB_WEBHOOKS`

**实验与观测**: `PERFETTO_TRACING`, `ENHANCED_TELEMETRY_BETA`, `SLOW_OPERATION_LOGGING`

**激进/内部**: `ULTRAPLAN`, `TORCH`, `LODESTONE`, `CHICAGO_MCP`

### Beta Headers（已知能力）

`src/constants/betas.ts` 列出了进入工程接线阶段的 beta 能力：
- `context-1m-2025-08-07` — 百万级上下文
- `web-search-2025-03-05` — 网页搜索
- `fast-mode-2026-02-01` — 快速模式
- `token-efficient-tools-2026-03-28` — Token 高效工具
- `advisor-tool-2026-03-01` — 顾问工具
- `afk-mode-2026-01-31` — 离开模式
- `cli-internal-2026-02-09` — CLI 内部

## 相关页面
- [[liuup-claude-code-analysis|Claude Code 源码分析（源）]]
- [[claude-code|Claude Code 实体]]
- [[component-architecture|组件体系（TUI 工作台）]]
