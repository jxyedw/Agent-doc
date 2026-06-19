---
title: "Effective harnesses for long-running agents"
tags: [source, anthropic, agent-architecture]
author: "Justin Young (Anthropic)"
url: "https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents"
created: 2026-06-10
updated: 2026-06-10
type: source
---

# Effective harnesses for long-running agents

> **作者**: Justin Young (Anthropic)
> **来源**: [Anthropic Engineering Blog](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)

## 核心主张 Core Thesis

长周期 Agent 的核心挑战是跨上下文窗口持续工作。通过双代理（Initializer Agent + Coding Agent）方案，配合结构化的特征清单、增量推进和端到端测试，可以使 Agent 在多个上下文窗口中持续做出有效增量。

## 关键要点 Key Takeaways

### 双代理方案
- **Initializer Agent** — 首次运行设置环境：创建 init.sh 脚本、claude-progress.txt 日志文件、初始化 Git 仓库
- **Coding Agent** — 每次增量推进：读取进度文件、选择一个 Feature 实现、提交 Git Commit + Progress Update

### 特征清单（Feature List）
- JSON 格式，包含 200+ features（以 claude.ai clone 为例）
- 每个 Feature 有 category、description、steps、passes（初始为 false）
- 明确指令：`"It is unacceptable to remove or edit tests because this could lead to missing or buggy functionality."`

### 增量进度
- 每次只做一个 Feature
- 结束会话时：提交带描述的 Git Commit + 写入 Progress Update
- 通过 Git 回滚坏代码变更，恢复工作状态

### 测试策略
- Puppeteer MCP 工具做端到端浏览器自动化测试
- Claude 可以截图识别 bug，但存在局限性（如无法看到浏览器原生 alert 弹窗）

### 每会话启动流程
1. `pwd` 确认目录
2. 读取 Git Logs 和 Progress Files
3. 读取 Feature List，选择优先级最高的未完成 Feature
4. 运行 `init.sh` 启动开发服务器
5. 运行基础端到端测试确保代码未破损
6. 开始实现 Feature

### 四种失败模式及解决方案

| 问题 | 解决方案 |
|------|---------|
| Claude 过早宣布项目完成 | Initializer 设置 Feature List JSON，Coding Agent 每次只选一个做 |
| Claude 留下带 bug 或未记录进度的环境 | 初始 Git 仓库 + Progress 文件；每会话以 Commit + Update 结束 |
| Claude 过早标记 Feature 完成 | 要求自验证所有 Feature，只有经过谨慎测试才标记为 passing |
| Claude 花费时间学习如何运行应用 | Initializer 编写 init.sh，每会话从读取 init.sh 开始 |

## 引用的实体与概念 Entities & Concepts

- [[概念/Agent运行框架（Harness）|Agent 运行框架（Harness）]] — 本文核心主题，Harness 设计的具体实践
- [[wiki/entities/Anthropic|Anthropic]] — Claude Agent SDK 与此研究出自同一团队
- [[概念/Compact|Compact（上下文压缩）]] — 与长周期任务的背景关系
- [[概念/Agent长任务方法论|Agent 长任务方法论]] — 与 Feature List + Progress Update 方法互补

## 矛盾与疑问 Contradictions & Questions

- 双代理方案与多 Agent 架构（专用测试 Agent、QA Agent、代码清理 Agent）的效果对比尚不明确
- 本文主要优化全栈 Web 开发，是否能推广到科学研究、金融建模等其他领域？
- 200+ 特征的 JSON 清单在更大规模项目中的维护成本

## 值得进一步探索 Further Exploration

- 单通用 Agent 与多专用 Agent 架构的性能对比
- 将 Feature List 方法推广到非软件开发领域
