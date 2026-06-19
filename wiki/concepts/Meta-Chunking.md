---
title: "Meta-Chunking（智能语义切分）"
tags: [concept, rag, nlp, engineering, status/seedling]
aliases: [语义切分, PPL切分, Meta Chunking]
created: 2026-06-06
updated: 2026-06-10
type: concept
sources:
  - RAG全链路技术详解.md
---

# Meta-Chunking（智能语义切分）

> 论文：**Meta-Chunking: Learning Text Segmentation and Semantic Completion via Logical Perception**

## 定义

一种基于 **PPL（困惑度）曲线** 的智能文档切分方法。不同于固定长度或规则切分，Meta-Chunking 通过感知文本的**语义边界和逻辑完整性**来决定切分位置。

## 原理

核心直觉：语言模型在看到一段文本时，如果内容逻辑连贯，PPL 会较低；如果内容出现主题跳跃或逻辑断层，PPL 会突然升高。

**PPL 飙升点 = 潜在的切分边界。**

**PPL 信息论定义**：

PPL（Perplexity，困惑度）衡量语言模型预测序列的能力，计算公式为：

$$
PPL(x_i) = \exp\left(-\frac{1}{K} \sum_{k=1}^{K} \log P(t_{ik} | \mathbf{t}_{<i}, t_{i1}, \ldots, t_{i(k-1)})\right)
$$

其中：
- $x_i$ 表示第 $i$ 个句子
- $K$ 表示 $x_i$ 中的 token 数
- $t_{ik}$ 表示 $x_i$ 中的第 $k$ 个 token
- $\mathbf{t}_{<i}$ 表示所有位于 $x_i$ 之前的 token
- 通过遍历所有句子得到一条随文本流动的 PPL 曲线

## 实现步骤

1. **句子切分**：将文档按标点切分为句子序列 (x₁, x₂, ..., xₙ)
2. **PPL 计算**：用轻量 LM（如 Qwen2）计算每个句子相对前面内容的 PPL
3. **边界检测**：在 PPL 曲线的局部极大值处标记切分点
4. **语义补全**：对切分后的每个 chunk，补充丢失的前提/背景信息
5. **摘要增强**：为每个 chunk 生成一句话的全局增强摘要（融合全局补充 + 局部摘要）

### 极长文档预处理

对于 LLM 难以一次性完全处理的极长文档，采用 embedding 模型对每个 trunk 进行向量化，识别出与当前 trunk 相近的其他 trunk，帮助后续推理丢失信息时精准定位补充来源。

## 为什么要语义补全

文本切分必然导致上下文断裂，产生**语义鸿沟**。Meta-Chunking 的三步修复：

```
检测丢失信息 → 筛选真实缺失 → 生成补全内容并融合进文本块
```

## 为什么需要摘要增强

- **局部摘要**：概括该 chunk 的核心观点
- **全局补充摘要**：利用全局信息补偿因切分丢失的话语背景
- **融合**：两者合并为一句"增强摘要"，帮助检索时更精准定位

## 与其他切分方式的对比

| 方式 | 粒度 | 语义感知 | 实现复杂度 |
|---|---|---|---|
| 固定长度切分 | 统一 | 无 | 低 |
| 递归切分 | 按分隔符层级 | 弱 | 低 |
| 语义切分（LLM） | 动态 | 强 | 高 |
| **Meta-Chunking** | **动态** | **强（可量化）** | **中** |

## 相关概念

- [[概念/RAG|RAG（检索增强生成）]] — 所属体系
- [[概念/HyDE|HyDE & Doc2Query]] — 检索阶段相关技术
