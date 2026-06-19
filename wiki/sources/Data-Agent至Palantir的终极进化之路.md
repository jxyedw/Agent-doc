---
title: "Data Agent 至 Palantir 的终极进化之路"
tags: [source, data-agent, ontology, palantir, evolution]
author: "苏奕嘉"
url: "https://mp.weixin.qq.com/s/C1Z2x1eHDf3M5sJ7qtHeLA"
created: 2026-06-06
updated: 2026-06-06
type: source
---

# Data Agent 至 Palantir 的终极进化之路

> **核心论点**：NL2LF2SQL（Data Agent）不仅是 Palantir 模式的子集，更是构建本体论的必经之路——Data Agent 是 Palantir 的"幼年期"。
> **目标读者**：Data Agent 开发者、技术负责人、数据产品团队。

## 核心主张

### Data Agent = Read-Only Static Ontology

从集合论角度：
- **Data Agent (NL2LF)** = Data + Logic = 只读的、静态的本体论
- **Palantir (AIP)** = Data + Logic + Action + State = 可读写的、动态的、可交互的本体论

**结论：Data Agent 是 Palantir 的"幼年期"。**

### 三级火箭进化路径

```
Level 1：账房先生（The Accountant）
  核心技术栈：NL2LF + Semantic Layer + OLAP
  核心目标：感知（Perception）— 看清现状，定义标准
  能力：回答"过去发生了什么"和"为什么发生"
  对应 Palantir：感知层

Level 2：经营参谋（The Advisor）
  核心技术栈：WebResearch + RAG + Vector DB
  核心目标：认知（Cognition）— 引入外部上下文
  能力：结合内部数据+外部信息给出洞察
  对应 Palantir：认知层

Level 3：战场指挥官（The Commander）
  核心技术栈：Action API + Simulation Model + Closed Loop
  核心目标：决策与执行（Decision & Action）
  能力：写回数据、调用 API、模拟推演、改变世界
  对应 Palantir：执行层
```

### 三级火箭的映射：你的系统就是 Palantir

| 你的组件 | 对应 Palantir 的概念 |
|---|---|
| 语义层 | Object Type |
| 知识图谱 / 对象关系 | Link |
| API 工具 | Action |
| 预测模型 | Simulation |

### "特洛伊木马"策略

1. **降低认知门槛**：NL2LF 做敲门砖，先解决"看数"问题获取信任
2. **规避数据黑洞**：按需治理，老板问什么指标就治什么指标
3. **培养人机习惯**：先帮用户查数（L1）→ 找资料（L2）→ 自动执行（L3），渐进建立信任

## 关联的概念

- [[概念/Data-Agent进化路径|Data Agent 进化路径（三级火箭）]] — 本文的核心模型
- [[概念/本体化语义层|本体化语义层]] — 姊妹篇，AI 数据基建的底层架构
- [[概念/本体论|本体论（Business Ontology）]] — Palantir 和 Data Agent 共同的理论基础
- [[概念/语义层|语义层（Semantic Layer）]] — Level 1 的核心组件
- [[概念/RAG|RAG（检索增强生成）]] — Level 2 的核心组件
- [[概念/Graph-RAG|Graph RAG]] — 本体关系建模的技术支撑
- [[概念/Agent长任务方法论|Agent 长任务方法论]] — Level 3 的任务编排参考

## 关联的实体

- [[苏奕嘉]] — 本文作者
- [[亿问 Data Agent]] — 文中提及的产品
