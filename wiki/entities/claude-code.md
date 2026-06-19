---
title: "Claude Code"
tags: [entity, claude-code, anthropic, coding-agent, ai-tool]
created: 2026-06-13
updated: 2026-06-13
aliases: [ClaudeCode, claude-code, Anthropic的CLI工具]
type: entity
sources: [liuup-claude-code-analysis.md]
---

# Claude Code

## 概述

Anthropic 开发的本地代码 Agent 平台，采用"CLI 引导层 → TUI/REPL 交互层 → Query/Agent 执行内核 → Tool/Permission 层 → Memory/Persistence 层 → MCP/Remote/Swarm 扩展层"的六层分层结构。

本质不是"命令行聊天工具"，而是**面向代码工作流的本地 agent 平台**。

## 核心特征

1. **统一的执行内核** — `query()` 异步生成器，REPL/SDK/subagent/bridge 所有形态共用
2. **文件化、分层的 memory 系统** — Auto/Session/Agent/Team 四层记忆全部以 Markdown 文件存储
3. **local-first 但可扩展** — 从纯本地到 remote/bridge/swarm 多 agent 协作

## 技术栈

- **语言**: TypeScript（1902 源文件，513,237 行代码）
- **UI 框架**: Ink (React for Terminal)
- **运行时**: Node.js（部分针对 Bun 优化）
- **沙箱引擎**: Linux bwrap / macOS 原生沙盒
- **协议**: MCP (Model Context Protocol)

## 事件背景

2026年3月31日，安全研究者 Chaofan Shou 发现 Anthropic 发布到 npm 的 Claude Code 包中未删除 source map 文件，导致完整 TypeScript 源码泄露。该次泄露催生了 [liuup/claude-code-analysis](https://github.com/liuup/claude-code-analysis) 分析仓库。

## 多入口系统

| 入口 | 职责 | 关键文件 |
|------|------|----------|
| CLI 分流 | 快路径（version/dump-prompt）提前退出 | `entrypoints/cli.tsx` |
| 主启动器 | 系统编排中心 | `main.tsx` |
| SDK | 无 UI 执行引擎 | `QueryEngine.ts` |
| MCP Server | 对外暴露能力 | `entrypoints/mcp.ts` |
| Bridge | 远程会话桥接 | `bridge/bridgeMain.ts` |

## 安全架构

- **双闸门架构**: Tool Permission（应用层）+ Sandbox（系统层）
- **权限模式分级**: default / acceptEdits / plan / auto / bypassPermissions
- **Unicode 隐写防护**: NFKC + 正则清洗（循环最多 10 次）
- **密钥扫描**: 30+ 种凭据模式（Team Memory 上传前扫描）
- **危险模式黑名单**: python/node/bash/eval/sudo/ssh 等

## 关键机制一览

| 机制 | 一句话描述 |
|------|------------|
| [[agent-memory-system\|Memory 分层]] | 四层文件化记忆系统（Auto/Session/Agent/Team） |
| [[tool-call-mechanism\|Tool Call]] | 多层 Runtime Pipeline（schema→hooks→permission→执行） |
| [[mcp-integration\|MCP 集成]] | 四种传输协议、OAuth 认证、认证雪崩防护 |
| [[multi-agent-swarm\|Multi-Agent]] | 三种并存模型（subagent/coordinator/swarm） |
| [[prompt-management\|Prompt 管理]] | 6 层拼装、section 缓存、可观测 |
| [[sandbox-isolation\|Sandbox]] | 四层隔离结构 + Git bare repo 逃逸防护 |
| [[session-transcript-resume\|持久化]] | append-only JSONL + 远端 ingress + resume 修复流水线 |
| [[skills-system\|Skills]] | Markdown + YAML + 内嵌 Shell，低门槛扩展 |
| [[context-compaction\|Context 管理]] | 自动压缩 + 能力复灌 + 熔断保护 |
| [[component-architecture\|组件体系]] | Messages + PromptInput 双中枢，50+ 组件族 |

## 竞品定位

与 Codex、Gemini CLI、Aider、Cursor 相比，Claude Code 的真正差异化优势：
1. 统一的 query/agent/tool/permission 内核
2. 文件化、可审计、分层的 memory 系统
3. local-first 但能平滑扩展到 remote/bridge/swarm

## 隐藏能力

- **24 个 INTERNAL_ONLY_COMMANDS**: bughunter/teleport/antTrace 等，外部构建裁剪
- **89 个 feature() 编译期开关**: VOICE_MODE / BUDDY / COORDINATOR_MODE / FORK_SUBAGENT / ULTRAPLAN 等
- **Buddy 宠物系统**: 18 种物种、5 级稀有度（权重 60/25/10/4/1）、1% shiny 概率、完整动画和交互
- **Clawd 点击互动**: Logo 可点击触发跳跃/张望动画
- **Undercover 模式**: 公开仓库中自动隐藏内部代号和 AI 身份
- **Stickers 命令**: 直达 StickerMule 周边页面
- **Beta Headers**: context-1m / web-search / fast-mode / advisor-tool / afk-mode 等已进入工程接线

## 隐私注意事项

- 模型上下文包含源码/命令输出/文件内容（最大信息泄漏面）
- 本地 transcript 默认持久化（可通过 `cleanupPeriodDays: 0` 关闭）
- memory 系统自动构建"长期协作画像"（可单独关闭）
- Telemetry 上报行为元数据和哈希指纹（可通过 `DISABLE_TELEMETRY` 关闭）
- 最有效的隐私保护：控制输入上下文 + 关闭非必要持久化和网络

## 相关页面
- [[liuup-claude-code-analysis|Claude Code 源码分析（源）]]
- [[claude-code-architecture|Claude Code 架构与执行内核]]
- [[agent-memory-system|Agent Memory 分层系统]]
- [[permission-security|权限与安全体系]]
- [[easter-eggs-and-personality|Claude Code 彩蛋与人格化系统]]
- [[frustration-detection|产品遥测与挫败感检测]]
