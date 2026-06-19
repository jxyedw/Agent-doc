---
title: "RAG 全链路技术详解"
tags: [source, rag, ai, engineering]
author: "驰海"
team: "淘天集团–天猫品牌行业架构团队"
url: "https://mp.weixin.qq.com/s/aA2PFaabKNlDq96jhAdDkQ"
created: 2026-06-06
updated: 2026-06-06
type: source
---

# RAG 全链路技术详解

> **核心主题**：从实战角度拆解 RAG 全链路的核心能力，涵盖从文档加载到评估的完整技术栈。
> **目标读者**：Agent 开发者、RAG 系统架构师、AI 应用工程师。
> **强调原则**："可测、可调、可信赖"的工程化 RAG 实践。

## 核心架构：RAG 全链路

```
文档加载 → 智能切分 → 索引构建 → 检索优化 → 生成调优 → 评估闭环
                                         ↓
                                   Graph RAG（进阶）
```

## 关键要点

### 1. 文档加载与切分
- **多格式适配**：PDF、Word、HTML、扫描件 OCR 等
- **元数据提取**：文件名、页码、标题、章节层级
- **Meta-Chunking**：基于 PPL（困惑度）曲线的智能语义切分，检测语义边界 + 语义补全 + 摘要增强
  - 核心洞察：PPL 飙升点 = 潜在的切分边界

### 2. 索引构建（Embedding）
- 详解了从 Tokenization → Self-Attention → Pooling → 归一化的完整向量化流程
- 常用模型对比表（qwen-text-embedding-v4, BGE, etc.）

### 3. 检索优化（核心亮点）
| 技术 | 本质 | 解决什么问题 |
|---|---|---|
| **Query 改写** | 优化原始查询 | 指代消解、纠错、术语对齐 |
| **多查询生成** | 1个问题→多个变体 | 提升召回率 |
| **HyDE** | 问题→假答案→搜真内容 | 非对称检索（问题vs文档的语义鸿沟） |
| **Doc2Query** | 文档块→生成可能的问题→索引 | 离线优化检索，不影响实时响应 |
| **标签过滤** | 语义+标签双重筛选 | 过滤"语义接近但事实不符"的噪音 |
| **ReRank** | Cross-Encoder 精确重排 | 解决"看着像但答非所问" |

### 4. 生成调优
- Prompt 设计：强约束指令、内容分隔标记、分类型模板
- 模型调参：seed、temperature、presence_penalty、max_tokens 的实际意义
- SFT 微调：训练模型学会"根据资料回答"和"资料不足时拒绝回答"

### 5. Graph RAG（进阶）
- 传统 RAG 的局限性：多跳推理弱、缺乏全局理解
- Graph RAG 方案：提取实体→关系→构建知识图谱→社区检测→结构化检索
- 代表性框架：Microsoft GraphRAG、LlamaIndex、LightRAG

### 6. Ragas 评估体系
- 指导思想：用 LLM 评估 LLM（LLM-as-a-Judge）
- **检索维度**：Context Precision（精度）、Context Recall（召回率）
- **生成维度**：Faithfulness（忠实度）、Answer Relevancy（相关性）、Noise Sensitivity（噪声敏感度）
- **测试集自动生成**：基于知识图谱 + 场景参数（人设、风格、长度）自动构造评测问题

## 关联的概念

- [[概念/RAG|RAG（检索增强生成）]] — 本文的核心主题
- [[概念/Meta-Chunking|Meta-Chunking（智能语义切分）]] — 文档切分的核心技术
- [[概念/HyDE|HyDE & Doc2Query]] — 检索增强的关键技术
- [[概念/Graph-RAG|Graph RAG（图增强检索）]] — 进阶 RAG 方案
- [[概念/Ragas|Ragas（RAG 评估框架）]] — 自动化评测体系
- [[概念/信息分层模型|信息分层模型]] — RAG 的知识库层设计参考
- [[概念/Agent长任务方法论|Agent 长任务方法论]] — RAG 是 Agent 的核心能力之一

## 关联的实体

- [[驰海]] — 本文作者，来自天猫品牌行业架构团队
- [[天猫品牌行业架构团队]] — 淘天集团的 AI Agent 架构团队
