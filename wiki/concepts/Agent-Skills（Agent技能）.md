---
title: "Agent Skills（Agent 技能）"
tags: [concept, agent, skills, anthropic, progressive-disclosure, status/seedling]
aliases: [Agent Skills, Agent技能, SKILL.md, 知识技能包]
created: 2026-06-11
updated: 2026-06-11
type: concept
sources:
  - anthropic-agent-skills.md
---

# Agent Skills（Agent 技能）

## 定义

Agent Skills 是 Anthropic 提出的 **开放标准**（2025年12月发布），用于向通用 Agent 注入领域专长的模块化方案。一个 Skill 是一个包含 `SKILL.md` 文件的目录，内含指令、脚本和资源，Agent 可以动态发现和加载。

> "构建 Skill 就像为新员工准备入职指南。"

## 核心设计：渐进式披露（Progressive Disclosure）

Agent Skills 的核心设计原则是 **渐进式披露**——信息只在需要时加载到上下文窗口。分为三个层级：

```
Level 1: name + description
    ↓ SKILL.md 被判断为相关时
Level 2: SKILL.md 完整内容
    ↓ 遇到文件中提到的特定场景时
Level 3+: 附带的补充文件（reference.md, forms.md 等）
```

### 层级详解

**Level 1 — 元数据层**（始终在系统提示中）：
- SKILL.md 的 YAML frontmatter 包含 `name` 和 `description`
- Agent 启动时将所有已安装 Skill 的名称和描述预加载到系统提示
- 足够让 Agent 知道**什么时候**应该使用这个 Skill

**Level 2 — 核心内容层**（条件加载）：
- Agent 判断当前任务相关时，读取完整的 `SKILL.md` 正文
- 包含具体的指令、最佳实践、工作流程

**Level 3+ — 深度内容层**（按需加载）：
- 当 Skill 复杂度增加，补充文件（如 `reference.md`、`forms.md`）由 `SKILL.md` 引用
- Agent 只在遇到特定场景时才读取补充文件
- 示例：PDF Skill 的 `forms.md` — 只在需要填写表单时读取

## SKILL.md 格式

```yaml
---
name: pdf-skill
description: "Expert guidance for working with PDF files, including form filling, text extraction, and document analysis."
---

# PDF Skill

[具体指令...]

## 相关文件

- [[reference.md]] — PDF 格式参考
- [[forms.md]] — 表单填写指南
```

### 与代码执行结合

Skill 可以包含预先编写的脚本：

```
pdf-skill/
├── SKILL.md
├── reference.md
├── forms.md
└── extract_form_fields.py   # Python 脚本，Agent 可执行
```

- LLM 擅长很多任务，但排序、精确计算等操作更适合**传统代码执行**
- Code 是**确定性的**，结果一致且可重复
- Agent 运行脚本时无需将脚本或 PDF 加载到上下文

## 开发生命周期

1. **从评估开始** — 在代表性任务上观察 Agent 在哪些地方需要额外上下文
2. **增量构建** — 先写核心 `SKILL.md`，按需分拆
3. **从 Claude 的视角思考** — 监控 Claude 如何使用 Skill，关注 `name` 和 `description` 是否精确
4. **与 Claude 迭代** — 让 Claude 自己捕获成功方法和常见错误写入 Skill
5. **安全性审计** — 只安装可信来源的 Skill，审计代码依赖和外部网络连接

## 安全注意事项

- 恶意 Skill 可能引入漏洞或指示 Claude 泄露数据
- 安装前审计：检查文件内容、代码依赖、图片/脚本等捆绑资源
- 注意指示 Claude 连接外部不受信任网络的指令

## 平台支持

Agent Skills 在以下平台得到支持：
- Claude.ai
- Claude Code
- Claude Agent SDK
- Claude Developer Platform

## 未来方向

- 支持 Skill 的完整生命周期：创建、编辑、发现、分享、使用
- Skill 与 MCP Server 互补——MCP 提供工具连接，Skill 教 Agent 如何使用工具完成复杂工作流
- 最终目标：**Agent 能自主创建、编辑和评估 Skill**，将自己的行为模式编码为可复用能力

## 与知识库的联系

- [[概念/上下文工程（Context Engineering）|上下文工程]] — Skill 是上下文工程中"结构化笔记"的标准化实现
- [[概念/Agent架构设计模式|Agent 架构设计模式]] — Skill 是 Agent 的工具扩展机制
- [[概念/Agent运行框架（Harness）|Agent 运行框架（Harness）]] — Skill 在 Agent Loop 中按需加载
- [[概念/Compact|Compact]] — Skill 的渐进式披露与 Compaction 互补
- [[entities/Anthropic|Anthropic]] — Skills 的创造者和推广者
