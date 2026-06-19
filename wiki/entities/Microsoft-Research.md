---
title: "Microsoft Research"
tags: [entity, organization, research]
created: 2026-06-11
updated: 2026-06-11
aliases: [微软研究院, MSR]
type: entity
sources:
  - microsoft-corpgen.md
  - microsoft-plugmem.md
---

# Microsoft Research

> Microsoft Research（微软研究院）是 Microsoft 的研究机构，在 AI Agent 领域贡献了多项重要成果，包括 CORPGEN 数字员工框架和 PlugMem 通用记忆模块。

## 相关项目与成果

### CORPGEN — 数字员工框架

- **问题**: 现有 Agent 基准测试一次只测一个任务，真实工作环境需要同时管理数十个相互依赖的任务
- **核心概念**: 数字员工（Digital Employees）— 具有持久身份、角色专长、真实工作日程的 LLM Agent
- **架构组成**: 层级规划 + 隔离子 Agent + 分层记忆（Mem0）+ 自适应摘要 + 经验学习
- **关键结果**: 在 46 个并发任务下完成率比基线高 3.5 倍（15.2% vs 4.3%）
- **合作方**: Office of the CTO + Microsoft AI Development Accelerator Program (MAIDAP)
- **使用开源组件**: UFO2（计算机控制）、Mem0（记忆）

### PlugMem — 通用记忆模块

- **问题**: 给 Agent 更多记忆反而降低效率——原始日志混入无关内容
- **核心方法**: 将交互历史转换为结构化的命题知识（事实）+ 规范性知识（可复用技能）→ 知识记忆图
- **关键设计**: 任务无关（Task-Agnostic），可附加到任何类型 Agent
- **架构**: 三组件——结构化（Structure）、检索（Retrieval）、推理（Reasoning）
- **评估**: 在长对话 QA、多文章事实查找、网页浏览决策三个基准上一致优于通用检索和专用记忆系统
- **论文**: "PlugMem: A Task-Agnostic Plugin Memory Module for LLM Agents"
- **代码**: [GitHub - TIMAN-group/PlugMem](https://github.com/TIMAN-group/PlugMem)

## 相关来源

- [[wiki/sources/microsoft-corpgen|CORPGEN advances AI agents for real work]]
- [[wiki/sources/microsoft-plugmem|PlugMem — A single memory system adaptable across AI agent tasks]]

## 相关概念

- [[概念/Agent-Memory体系|Agent-Memory 体系]] — PlugMem 是任务无关记忆模块，CORPGEN 使用 Mem0 实现语义记忆
- [[概念/Agent架构设计模式|Agent 架构设计模式]] — CORPGEN 引入数字员工架构模式
- [[概念/上下文工程|上下文工程]] — 自适应摘要与结构化笔记是上下文工程实践
- [[概念/RAG|RAG]] — PlugMem 将交互转换为知识单元的本质与 RAG 互补
