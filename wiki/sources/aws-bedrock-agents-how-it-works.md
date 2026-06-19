---
title: "How Amazon Bedrock Agents Works"
tags: [source, aws, bedrock, enterprise, platform]
author: "Amazon Web Services"
url: "https://docs.aws.amazon.com/bedrock/latest/userguide/agents-how.html"
created: 2026-06-06
updated: 2026-06-07
type: source
---

# How Amazon Bedrock Agents Works

> **核心主题**：Amazon Bedrock Agents 的企业级 Agent 平台架构——构建时配置到运行时执行的完整生命周期。
> **目标读者**：企业 Agent 平台架构师、AWS 用户。

## 构建时配置

Agent 由以下组件构成：

1. **Foundation Model** — 选择基模
2. **Instructions** — 行为指令
3. **Action Groups** — OpenAPI Schema + Lambda 函数定义可执行操作
4. **Knowledge Bases** — 关联知识库用于 RAG
5. **Prompt Templates** — 4 个基础模板（预处理/编排/知识库/后处理），均可自定义

## 运行时三阶段

```
用户输入 → 1. 预处理 → 2. 编排（迭代循环） → 3. 后处理 → 响应
```

### 编排循环详细流程
1. LLM 解释输入生成 **rationale**（推理逻辑）
2. 预测需要调用的 Action 或查询的知识库
3. 执行 Action（调用 Lambda）或查询知识库
4. 生成 **observation**（观察结果）
5. 用 observation 增强 Prompt → 再次调用 LLM → 判断是否继续迭代

## Trace 机制

运行时可以开启 **trace**，跟踪每一步的：
- Agent 的推理逻辑（rationale）
- 执行的操作（action）
- 知识库查询结果（observation）
- 完整的 Prompt 和 LLM 输出

## 关联的概念

- [[概念/Agent架构设计模式|Agent 架构设计模式]] — Bedrock 的编排循环是 ReAct 模式的企业级实现
- [[概念/Agent可观测性|Agent 可观测性]] — Trace 机制是可观测性的标杆实现
- [[概念/RAG|RAG（检索增强生成）]] — Knowledge Bases 集成
- [[概念/Agent长任务方法论|Agent 长任务方法论]] — 编排循环与 Task/Evidence 管理
- [[概念/AI产品化三元框架|AI 产品化三元框架]] — Action Groups 对应"权限"维度，Trace 对应"责任"维度
