---
title: "Ragas（RAG 评估框架）"
tags: [concept, rag, evaluation, engineering, status/seedling]
aliases: [RAG评估, 自动化评测, LLM-as-a-Judge, Ragas Framework]
created: 2026-06-06
updated: 2026-06-10
type: concept
sources:
  - RAG全链路技术详解.md
---

# Ragas（RAG 评估框架）

## 定义

Ragas（Retrieval Augmented Generation Assessment）是一个广受欢迎的 **RAG 系统自动化评估工具**。核心理念是 **用 LLM 来评估 LLM（LLM-as-a-Judge）**，通过一系列自动化指标衡量 RAG 系统的性能。

## 评估指标体系

Ragas 将 RAG 评估拆解为两个维度，共 **5 个核心指标**：

```
RAG 评估
├── 检索维度 (Retrieval)
│   ├── Context Precision (上下文精度) — 相关 chunks 是否排在前面
│   └── Context Recall (上下文召回率) — 所有相关内容是否被召回
│
└── 生成维度 (Generation)
    ├── Faithfulness (忠实度) — 回答是否基于检索到的上下文
    ├── Answer Relevancy (答案相关性) — 回答是否贴合用户问题
    └── Noise Sensitivity (噪声敏感度)
        ├── Relevant — 被相关文档中的冗余信息带偏的程度
        └── Irrelevant — 被不相关文档干扰的程度
```

### 各指标详解

**Context Precision（精度）**
- 关注：检索到的内容**对不对**
- 计算：相关 chunk 排在前面的比例
- 输入：user_input, reference, retrieved_contexts

**Context Recall（召回率）**
- 关注：该找到的是否都找到了，**不遗漏**
- 计算：参考答案中的事实点（claims）有多少能从检索结果中找到出处
- 输入：user_input, reference, retrieved_contexts

**Faithfulness（忠实度）**
- 关注：生成的回答是否**忠于参考材料**
- 计算：回答中的 claims 有多少能被 retrieved_contexts 支撑
- 输入：user_input, response, retrieved_contexts

**Answer Relevancy（相关性）**
- 关注：回答与用户问题的**匹配程度**
- 计算：基于回答反向生成 N 个合成问题 → 与原问题的余弦相似度取平均
- 输入：user_input, response

**Noise Sensitivity（噪声敏感度）**
- 关注：系统被无关信息带偏的程度（越低越好）
- 分类：相关上下文噪声 / 不相关上下文噪声
- 输入：user_input, reference, response, retrieved_contexts

**详细计算方法**：
1. 将生成回答分解为若干陈述点（Claims）
2. 对每个 Claim，判断其基于标准答案（Ground Truth）是否正确
3. 判断该 Claim 是否可以归因于检索到的相关/不相关上下文
4. 统计：
   - **相关噪声**：虽然文档相关，但包含参考答案不需要的冗余信息，考察 LLM 能否精准提炼
   - **不相关噪声**：文档完全不相关，考察 LLM 能否有效过滤不被带偏
5. 理想情况：回答中的所有陈述都应由检索到的相关上下文支撑，不引入无关信息

## 评测集自动生成

Ragas 的一个强大功能：**自动生成测试集**，不需要人工标注。

### 生成流程

```
知识图谱构建 → 场景生成 → 查询合成 → 测试集产出
```

### 查询分类

| 维度 | 类型 | 示例 |
|---|---|---|
| 跳数 | 单跳 (Single-Hop) | "相对论是哪一年发表的？" |
| | 多跳 (Multi-Hop) | "哪位科学家影响了爱因斯坦？" |
| 抽象度 | 具体 (Specific) | "···的价格是多少？" |
| | 抽象 (Abstract) | "···如何改变了我们的理解？" |

### 场景参数

测试集中的每个场景是以下参数的组合：
- **节点 (Nodes)**：基于知识图谱中的哪些节点
- **查询长度 (Query Length)**：短/中/长
- **查询风格 (Query Style)**：网络搜索式 / 聊天对话式
- **人设 (Persona)**：提问者的角色（高级工程师、初级工程师等）

### 信息提取器（Extractors）

系统使用不同的提取器从每个文档节点中提取信息，用于构建节点之间的关联：

| 类型 | 方式 | 说明 |
|------|------|------|
| **基于 LLM** | 调用大模型提取 | 灵活、适应性强，适合复杂语义 |
| **基于规则**（NERExtractor） | 预定义命名实体识别规则 | 轻量、高效，适合固定模式 |

### 关系构建器（Relationship Builder）

基于提取出的信息构建各文档节点间的关系，支持自定义：

| # | 类型 | 做法 | 适用场景 |
|---|------|------|---------|
| 1 | **语义相似度** | 用 Embedding 模型将 Node 向量化，计算余弦相似度 | 通用，默认方案 |
| 2 | **基于实体** | 两个 Node 包含相同实体则建立关联 | 有明确命名实体的文档 |
| 3 | **层级/结构** | 记录文档切分时各 trunk 的相邻/主子关系 | 结构化文档（章节、段落） |
| 4 | **关键词/关键短语** | 用 Keyphrase Extractor 提取高频词或核心短语 | 纯技术文档（无明确实体） |

### 查询合成器（Query Synthesizer）

场景生成后，通过查询合成器生成最终的测试题目。支持**内置**和**自定义**两种方式。

**内置合成器示例**（EntityQuerySynthesizer）：

```python
from dataclasses import dataclass
from ragas.testset.synthesizers.base_query import QuerySynthesizer

@dataclass
class EntityQuerySynthesizer(QuerySynthesizer):
    async def _generate_scenarios(self, n, knowledge_graph, callbacks):
        """
        不调用 LLM 写问题，只在知识图谱中寻找有关系的节点，
        决定 n 道题分别用哪些节点作为素材，并贴上风格/人设标签。
        """
        return scenarios

    async def _generate_sample(self, scenario, callbacks):
        """
        根据 Scenario（含节点文本、人设、风格等）：
        1. 将文本和要求塞进 Prompt
        2. 调用 LLM 生成问题与标准答案
        """
        return SingleTurnSample(user_input=query,
                                reference_contexts=contexts,
                                reference=reference)
```

**可定制性**：
- 可直接使用内置的 Query Synthesizer（如 EntityQuerySynthesizer）
- 也可自定义 Query Synthesizer 以覆盖特定场景的生成逻辑
- 人设、查询长度、查询风格等参数均可灵活组合

## 相关概念

- [[概念/RAG|RAG（检索增强生成）]] — 被评估的对象
- [[概念/Graph-RAG|Graph RAG]] — Ragas 测试集生成依赖知识图谱
- [[概念/Evidence-Chain|Evidence Chain（证据链）]] — Ragas 的 Faithfulness 指标与 evidence chain 理念一致
- [[概念/Agent长任务方法论|Agent 长任务方法论]] — 评估是工程化闭环的关键一环
