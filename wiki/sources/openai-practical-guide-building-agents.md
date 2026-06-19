---
title: "A Practical Guide to Building AI Agents"
tags: [source, openai, agent, orchestration, guardrails]
author: "OpenAI"
url: "https://openai.com/business/guides-and-resources/a-practical-guide-to-building-ai-agents/"
created: 2026-06-06
updated: 2026-06-07
type: source
---

# A Practical Guide to Building AI Agents

> **核心主题**：OpenAI 的实用 Agent 构建指南，覆盖 Agent 设计基础、编排模式（单 Agent vs 多 Agent）、Guardrails 和工具设计。
> **目标读者**：Agent 开发者、产品经理、工程团队。

## Agent 核心三要素

1. **Model** — 驱动推理和决策的 LLM
2. **Tools** — Agent 可用的外部函数或 API
3. **Instructions** — 定义 Agent 行为的指南和护栏

## 模型选择策略

- 先用最强模型建立性能基线
- 然后尝试换用小模型看能否达标
- **不要过早限制 Agent 能力**

## 工具三大类

| 类型 | 作用 | 例子 |
|------|------|------|
| **Data** | 获取上下文和信息 | 查数据库、读 PDF、搜索网页 |
| **Action** | 与系统交互执行操作 | 发邮件、更新 CRM、转接工单 |
| **Orchestration** | Agent 作为其他 Agent 的工具 | 退款 Agent、研究 Agent、写作 Agent |

## 编排模式

### 单 Agent 系统
- 用工具增量扩展能力
- 保持可控复杂度
- 使用 Prompt Template 替代大量独立 Prompt

### 多 Agent 系统

| 模式 | 说明 | 适用场景 |
|------|------|---------|
| **Manager（管理者）** | 中央 Agent 通过工具调用协调多个专业 Agent | 需要统一控制 |
| **Decentralized（去中心化）** | Agent 之间通过 Handoff 交接执行权 | 客服分流、专业 Agent 接力 |

### 何时拆分多 Agent
- **复杂逻辑**：Prompt 中条件分支过多
- **工具过载**：相似工具超过 10 个且 LLM 选择困难

## Guardrails（护栏）

分层防御体系：
1. **Relevance Classifier** — 检查是否在范围内
2. **Safety Classifier** — 检测越狱/Prompt 注入
3. **PII Filter** — 防止个人信息泄露
4. **Moderation** — 标记有害内容
5. **Tool Safeguards** — 按风险等级（低/中/高）管控工具调用
6. **Rules-based** — 黑名单/长度限制/正则
7. **Output Validation** — 品牌一致性检查

## 人工介入（Human-in-the-Loop）

- **超出失败阈值**：多次重试后转人工
- **高风险操作**：退款、取消订单等触发人工审核

## 关联的概念

- [[概念/Agent架构设计模式|Agent 架构设计模式]] — Manager/Decentralized 模式
- [[概念/Agent长任务方法论|Agent 长任务方法论]] — 单 Agent 增量扩展策略与长任务治理
- [[概念/Agent可观测性|Agent 可观测性]] — Guardrails 作为可观测性的一部分
- [[概念/AI产品化三元框架|AI 产品化三元框架]] — Guardrails 对应"责任"维度
- [[概念/语义层|语义层]] — Data Tools 需要语义层支持
