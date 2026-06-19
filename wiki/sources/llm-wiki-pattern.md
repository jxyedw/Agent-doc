---
title: "LLM Wiki — A Pattern for Building Personal Knowledge Bases"
tags: [source, knowledge-management, ai]
author: "Unknown (community idea)"
url: ""
created: 2026-06-06
updated: 2026-06-06
type: source
---

# LLM Wiki — A Pattern for Building Personal Knowledge Bases

> **核心思想**: 不要每次都从原始文档重新检索，而是让 LLM **持续构建和维护一个持久的维基**——一个结构化的、相互链接的 Markdown 文件集合，位于你和原始资料之间。

## 核心主张 Core Thesis

传统 RAG（检索增强生成）在查询时才去原始文档中搜索，而 LLM Wiki 的方法论是：**知识被编译一次，然后持续保持最新**，而不是每次查询都重新推导。

关键区别：**维基是一个持久的、不断累积的产物。** 交叉引用已经存在，矛盾已经被标记，综合反映已经读过的所有内容。

## 关键要点 Key Takeaways

1. **三层架构**: 原始资料（不可变）→ 维基（LLM 生成维护）→ Schema（配置文件）
2. **三大操作**: Ingest（摄入）→ Query（查询）→ Lint（健康检查）
3. **两个核心文件**: `index.md`（内容目录）和 `log.md`（时间线日志）
4. **人机分工**: 人类负责策展、引导、提问；LLM 负责所有"记账"工作——摘要、交叉引用、归档
5. **答案也可以入库**: 好的问答结果应该作为新页面归档到维基中，让探索也持续累积

## 引用的实体与概念

- [[Vannevar Bush]] — Memex 概念的提出者，本文受其启发
- [[Memex]] — 1945 年提出的个人知识存储愿景
- [[概念/LLM-Wiki-Pattern|LLM Wiki Pattern]] — 本文描述的核心模式

## 值得进一步探索

- Obsidian Web Clipper 的具体工作流
- qmd 搜索引擎的集成
- 如何将 Marp 幻灯片纳入 Wiki 产出格式
- Dataview 在大型 Wiki 中的实际表现
- 与 Zettelkasten 方法的对比
