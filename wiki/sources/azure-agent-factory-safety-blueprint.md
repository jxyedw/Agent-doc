---
title: "Agent Factory: Creating a blueprint for safe and secure AI agents"
tags: [source, azure, microsoft, safety, security]
author: "Yina Arenas"
url: "https://azure.microsoft.com/en-us/blog/agent-factory-creating-a-blueprint-for-safe-and-secure-ai-agents/"
created: 2026-06-13
updated: 2026-06-13
type: source
---

# Agent Factory: Creating a blueprint for safe and secure AI agents

> **核心论点**：Trust（信任）是企业 AI 落地的终极挑战。答案不是零散的 patchwork fixes，而是分层的 blueprint。
> **来源**：Microsoft Azure，作者 Yina Arenas，2025-09-18

## 核心主张：Five Qualities of Safe/Secure Agents

AI agent 的安全不能靠打补丁来解决，需要在架构层面内置五大品质：

1. **Unique identity** — 每个 agent 都必须有唯一身份，做到可知可追踪
2. **Data protection by design** — 敏感信息从设计阶段即进行分类和治理
3. **Built-in controls** — 内置 harm/risk filters、threat mitigations、groundedness checks
4. **Evaluated against threats** — 自动化 safety evaluations + adversarial prompts 持续测试
5. **Continuous oversight** — Telemetry 接入企业安全工具链，实现持续监控

### Shift Left 趋势

安全正在从发布前的"最后一关"向左迁移到 developer workflow 中——开发阶段即嵌入安全检查和评估。

## Microsoft Azure AI Foundry 安全能力体系

### Identity Layer — Entra Agent ID

- 每个 agent 获得唯一的 Entra ID（Microsoft Entra ID 身份）
- 企业可以查看所有活跃 agent 的完整清单
- 消除 shadow agents（未被管控的隐藏 agent）

### Agent Controls — 跨 Prompt Injection 防护

- **行业首创**的 cross-prompt injection classifier：扫描 tool responses、email triggers、untrusted sources
- 控制 misaligned tool calls（工具调用偏离意图）
- 阻止 high risk actions（高危操作）
- 防范 sensitive data loss（敏感数据泄露）
- 覆盖 agent 运行时各种输入输出通路

### Risk & Safety Evaluations

评估能力涵盖三大维度：

| 评估类型 | 说明 |
|---|---|
| Harm/risk checks | 评估生成内容是否包含危害性 |
| Groundedness scoring | 检查回答是否基于给定上下文（幻觉检测） |
| Protected material scans | 检测是否输出受版权保护内容 |

**红队工具链**：
- Azure AI Red Teaming Agent — 自动化对抗性攻击
- PyRIT（Python Risk Identification Tool）— 开源红队框架，支持自定义攻击策略

### Data Control

- Bring Your Own（BYO）Azure resources：企业可自管 file storage、search index、conversation history
- 所有数据留在 tenant boundary（租户边界）内，不会泄露给模型提供商或其他租户

### Network Isolation

- 自定义 private network（VNet）+ subnet delegation
- 流量不经过公共互联网

### Microsoft Purview 集成

- Sensitivity labels（敏感度标签）在 agent outputs 中自动继承
- DLP（Data Loss Prevention）策略在 agent 生成内容中生效
- Compliance Manager 对接 EU AI Act、NIST AI RMF 等监管框架

### Microsoft Defender 集成

- 对 prompt injection attempts、risky tool calls 生成安全告警
- 告警流式汇入 Defender XDR，供 SOC（安全运营中心）统一调查

### Governance 生态合作伙伴

| 合作伙伴 | 能力 |
|---|---|
| Credo AI | 将 eval results 映射到合规框架 |
| Saidot | 治理层可视化、风险报告、合规映射 |

## 6-Step Blueprint（实施路线图）

```
Step 1: Identity First         ── Entra Agent IDs
Step 2: Built-in Controls      ── Prompt Shields, Content Filters
Step 3: Continuous Evaluation  ── Red Teaming Agent + PyRIT
Step 4: Protect Sensitive Data ── Purview Labels / DLP
Step 5: Enterprise Monitoring  ── Defender XDR
Step 6: Governance to Reg      ── 连接评估结果与合规框架
```

这是从身份识别到底层监控再到合规治理的端到端路径。企业可以按顺序逐步落地，每一层依赖前一层建立的基础。

## 决策框架：何时需要哪层能力？

| 场景 | 关键能力层 | 优先级 |
|---|---|---|
| 开发测试阶段 agent 未接入合规 | Step 1 Identity | 最高 |
| agent 可能被用户注入恶意指令 | Step 2 Controls | 高 |
| 需要上生产但不确定幻觉风险 | Step 3 Evaluation | 高 |
| 处理客户 PII / 内部文档 | Step 4 Data Protection | 高 |
| SOC 需要统一监控告警 | Step 5 Monitoring | 中 |
| 面临 EU AI Act 等监管审计 | Step 6 Governance | 视法规要求 |

## 客户实践

- **EY（安永）**：使用 leaderboards + evaluations 衡量 agent 质量
- **Accenture（埃森哲）**：测试 Azure AI Red Teaming Agent，验证对抗性攻击防御

## 关联的概念

- [[概念/Agent安全蓝图|Agent 安全蓝图]] — 本文提出的六步蓝图为该页面的核心素材（新页面，需创建）
- [[概念/Agent可观测性|Agent 可观测性]] — Step 5 Monitoring 依赖的可观测性基础设施
- [[概念/Agent架构设计模式|Agent 架构设计模式]] — 安全蓝图是 Agent 架构的重要组成部分

## 关联的实体

- [[Yina Arenas]] — 本文作者，Microsoft Azure 产品团队
- [[Microsoft Azure]] — 文中安全能力的平台提供方
- [[Microsoft Purview]] — 数据治理与合规套件
- [[Microsoft Defender]] — 安全监控与 XDR 产品
- [[EY|安永（EY）]] — 实践案例客户
- [[Accenture|埃森哲（Accenture）]] — 实践案例客户
