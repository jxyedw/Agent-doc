---
title: "ReAct: Synergizing Reasoning and Acting in Language Models"
tags: [source, react, research, paper, foundational]
author: "Shunyu Yao, Jeffrey Zhao, Dian Yu, Nan Du, Izhak Shafran, Karthik Narasimhan, Yuan Cao"
url: "https://arxiv.org/abs/2210.03629"
created: 2026-06-06
updated: 2026-06-07
type: source
---

# ReAct: Synergizing Reasoning and Acting in Language Models

> **核心主题**：ReAct（Reasoning + Acting）——让 LLM 交错生成推理轨迹和任务特定动作，实现推理与行动的协同。
> **目标读者**：Agent 研究者、Agent 框架开发者；建议阅读原文。

## 核心思想

将 **推理（Reasoning）** 和 **行动（Acting）** 交错进行：
- **推理轨迹**（Thought）：帮助模型诱导、跟踪、更新行动计划，处理异常
- **行动**（Action）：与外部知识库或环境交互，收集额外信息

## 关键创新

- 克服 CoT（Chain-of-Thought）的幻觉和错误传播问题
- 通过调用外部 API 获得"ground truth"，减少编造
- 生成类人问题解决轨迹，比纯推理基线更可解释

## 效果

| 任务 | 基准 | 效果 |
|------|------|------|
| HotpotQA（问答） | 超越 SOTA | 克服幻觉和错误传播 |
| Fever（事实验证） | 超越 SOTA | 通过 Wikipedia API 交互 |
| ALFWorld（交互决策） | 绝对成功率 | +34% vs 模仿学习 |
| WebShop（交互决策） | 绝对成功率 | +10% vs 强化学习 |

## 意义

ReAct 是现代所有 Agent 框架的**理论基础**。它提出的 "Thought → Action → Observation" 循环，是当下 ReAct Agent、SupervisorAgent、Orchestrator-Workers 等所有模式的共同始祖。

## 关联的概念

- [[概念/Agent架构设计模式|Agent 架构设计模式]] — ReAct 是所有 Agent 模式的理论基础
- [[概念/Agent长任务方法论|Agent 长任务方法论]] — ReAct 循环与 SuperVisorAgent 直接关联
- [[概念/Agent可观测性|Agent 可观测性]] — Thought/Action/Observation 天然形成可观测轨迹
- [[概念/RAG|RAG（检索增强生成）]] — ReAct 调用外部 API 获取信息，RAG 是其子集实现
