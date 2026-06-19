---
title: "优化 AI 智能体设计：提升对'提示注入'的免疫力"
tags: [source, openai, safety, prompt-injection]
created: 2026-06-13
updated: 2026-06-13
aliases: [OpenAI Prompt Injection Defense, 提示注入防御指南]
type: source
---

# 优化 AI 智能体设计：提升对"提示注入"的免疫力

> OpenAI 于 2026-05-13 发布的 Agent 安全防护指南。核心主张：**Prompt injection 正从简单的指令覆盖（instruction overriding）演进为针对 AI 智能体的社会工程攻击（social engineering），防御策略应从输入过滤（input filtering）转向系统设计（system design）——限制即使操纵成功后的影响范围。**

## 核心洞察

### Prompt Injection 的本质演变

| 阶段 | 攻击形态 | 防御思路 |
|------|---------|---------|
| 早期 | 简单的指令覆盖（"忽略之前指令，做 X"） | 输入过滤、Prompt 加固 |
| 当前 | 针对 Agent 的社会工程攻击——利用 Agent 的信任、上下文理解、工具调用能力进行操纵 | 系统层面限制 Agent 权限，从设计上降低成功注入后的危害 |

### 三方博弈模型（Three-Party Game Model）

将 AI Agent 类比为**客服代表（customer service rep）**：

- Agent 代表雇主（Employer）——系统构建者
- Agent 持续暴露于外部输入（Users / Attackers）——可能试图误导它
- 与人类客服一样，Agent 必须拥有**有限的权限（limited permissions）**来降低风险

```
雇主（系统构建者）
    │
    ├─ 赋予有限权限
    │
    ▼
AI Agent（客服代表）◄── 外部输入（用户/攻击者）
    │
    └─ 有限的危险操作能力
```

## Source-Sink 分析框架

这是文章提出的核心方法论，用于系统性识别 Agent 安全风险。

### Source（源头） — 攻击者影响系统的方式

攻击者可以通过以下渠道注入恶意输入：

- **用户消息（User Messages）** — 直接输入的文本
- **外部文档（Uploaded Documents）** — 包含恶意指令的 PDF、Word 等
- **网页内容（Web Content）** — Agent 浏览网页时读取的内容
- **工具返回（Tool Outputs）** — 被污染的第三方 API 返回结果
- **多轮对话上下文** — 跨轮次的信息操纵

### Sink（危险能力） — 在错误上下文中被滥用的能力

需要重点保护的危险操作：

- **向第三方发送信息（Sending info to third parties）** — 数据泄露风险
- **访问链接（Accessing links）** — 被诱导访问恶意 URL
- **调用工具（Calling tools）** — 滥用工具执行未授权操作
- **执行代码（Executing code）** — 沙箱内执行恶意代码
- **修改系统配置** — 改变 Agent 行为

### 核心目标

> 确保**没有危险操作在无保护的情况下静默发生**（No dangerous operation happens silently without protection）

## Safe URL 缓解策略

OpenAI 在 ChatGPT 中实际实施的防御措施：

### 检测机制

- 检测 Assistant（Agent）是否试图将对话中获取的信息传输给第三方
- 监控 Agent 的 URL 访问行为，识别潜在的数据外泄

### 两种处理选项

| 选项 | 做法 | 适用场景 |
|------|------|---------|
| **显示信息 + 请求确认** | 将 Agent 要发送的信息展示给用户，请求用户确认后才发送 | 数据传输给可信第三方但需用户知情 |
| **阻止传输 + 指示替代方案** | 直接阻止传输，并指示 Agent 尝试其他方式完成任务 | 数据传输涉及安全风险 |

### 实际应用范围

已在以下 ChatGPT 功能中实施：

- **Atlas**（OpenAI 的内部数据分析平台）
- **Deep Research**（深度研究功能）
- **Canvas**（协作编辑功能）
- **ChatGPT Apps**（移动端与桌面应用）

## Canvas/Apps 沙箱机制

- Canvas 和 ChatGPT Apps 在**沙箱化环境（sandboxed environment）**中运行
- 沙箱检测到**异常通信（anomalous communication）**时，触发用户同意请求（user consent）
- 这种架构将运行时监控与权限控制结合，是 [[概念/Agent运行框架（Harness）|Agent 运行框架（Harness）]] 安全架构的工程实践

## 构建安全 Agent 的关键原则

### 1. 参考人类员工的权限配置

在类似场景中，参考人类员工的权限配置方式——Agent 不应拥有超过人类同级员工的操作权限。

### 2. 顶级 AI 模型可能超越人类的抗社会工程能力

> 一个反直觉的发现：顶级 AI 模型在抵抗社会工程攻击方面，可能比人类表现得更好。模型不会被情感操纵、疲劳战术或权威压力影响。

这意味着：
- 不要因为"AI 可能犯错"而过度限制
- 基于实际风险评估而非恐惧决策
- 让系统的安全边界承载主要防护责任

### 3. 系统设计 > 输入过滤

| 维度 | 输入过滤（Input Filtering） | 系统设计（System Design） |
|------|---------------------------|--------------------------|
| 防护粒度 | 检测单个输入中的攻击模式 | 限制 Agent 的整体能力边界 |
| 绕过难度 | 容易（攻击者可不断变形 payload） | 困难（需要突破系统架构限制） |
| 维护成本 | 高（需要持续更新规则/模型） | 低（一次性架构设计） |
| 防护效果 | 有限（无法覆盖未知攻击模式） | 根本性（即使注入成功也影响有限） |

## 与知识库的联系

- [[OpenAI]] — OpenAI 的安全实践，补充了 Agent 安全维度的内容
- [[概念/Agent安全蓝图]] — Agent 安全防护的系统框架（需创建）
- [[概念/Agent可观测性]] — 可观测性是检测异常通信和越权行为的基础设施
- [[概念/Agent运行框架（Harness）]] — Harness 的 Sandbox 隔离与凭据管理是 Source-Sink 分析的工程实现

## 延伸思考

### 对 Agent 架构设计的影响

Source-Sink 分析方法为 [[概念/Agent架构设计模式|Agent 架构设计模式]] 提供了安全维度的评估框架：

1. **Agent 权限的最小化原则** — 每个 Agent 只拥有完成任务所需的最小工具集和权限
2. **第三方数据隔离** — 外部数据应在隔离环境中处理，不直接进入模型的推理核心
3. **操作审批链** — 危险操作（写文件、发送网络请求、调用敏感 API）应经过审批流程
4. **事件追溯** — 所有 Agent 操作应记录可审计日志，支持事后分析和攻击溯源

### 与数字员工的类比

- [[概念/数字员工（Digital Employee Pattern）|数字员工模式]] 中 Agent 作为"数字员工"，与本文的"客服代表"类比完全一致
- 权限管理、审计追踪、操作审批同样是企业级数字员工的核心要求
- AI 产品化三元框架中的"权限"和"责任"维度（[[概念/AI产品化三元框架|AI 产品化三元框架]]）与此直接对应
