---
title: "用 LLM Agent 重构告警排查流程｜得物技术"
tags: [source, agent, troubleshooting, react, engineering, production]
author: "溪石"
team: "得物技术"
url: "https://mp.weixin.qq.com/s/AZ-np48XJLM1QO5NJ_YiVA"
created: 2026-06-06
updated: 2026-06-06
type: source
---

# 用 LLM Agent 重构告警排查流程

> **核心主题**：用 LLM Agent 自动完成告警的数据采集、根因分析和处置建议生成。上线后中位数排查耗时从 20 分钟降到 4.4 分钟。
> **目标读者**：Agent 工程开发者、运维平台团队、AI 落地实践者。

## 系统架构

```
告警接入 → 指纹生成 → 知识匹配 → AI 排查(SupervisorAgent) → 结论验收 → 报告推送 → 知识沉淀
```

**技术栈**：Spring AI Alibaba（ReAct Agent 框架）、多平台数据源（日志/APM/链路追踪）

## 核心设计模式

### SupervisorAgent + 四工具

四个 `@Tool` 暴露给 ReAct 循环：
1. **queryLogs** — 日志查询与分析（按优先级分批查询 + LLM 异步分析 + 日志去重）
2. **queryMetrics** — 10 维度监控指标（QPS/RT/错误率/CPU/内存/GC 等）
3. **queryTrace** — 分布式链路追踪（Span 树 → 格式化文本 → LLM 分析）
4. **queryEndpointErrors** — 无 traceId 时的接口错误排查

### 动态策略组装

按 `(service_name, alert_type)` 从数据库匹配排查策略，未匹配则用兜底策略。运维可在线编辑，无需改代码。

### 工具超时隔离

独立线程池 + `Future.get(timeout)` 实现超时控制。超时返回降级消息，LLM 基于已有证据继续推进。

### 幻觉控制四层体系

| 层级 | 方法 | 特点 |
|------|------|------|
| 1. 规则格式校验 | 检查必要章节和指标表格格式 | 零 LLM 调用，毫秒级 |
| 2. 独立验收 Agent | 检查结论明确性、证据充分性 | LLM 判质量 |
| 3. 多轮交叉验证 | queryLogs↔queryTrace、queryLogs↔queryMetrics 互证 | 工具结果相互印证 |
| 4. 重试机制 | 格式问题不消耗配额，内容最多重试 2 次 | 容错设计 |

### 可观测性

- **文件系统日志**：每次排查创建独立目录，按阶段记录 LLM 输入/输出和工具调用/返回
- **内存进度追踪**：3 秒轮询展示当前阶段和策略描述

## 关键效果

- 中位数排查耗时：20 min → **4.4 min**
- 验收首次通过率：60%；二次通过率：38%；兜底率：2%

## 关联的概念

- [[概念/Agent长任务方法论|Agent 长任务方法论]] — 本文的 SupervisorAgent 是长任务编排的实践
- [[概念/信息分层模型|信息分层模型]] — 日志分层记录体现了信息分层思想
- [[概念/Evidence-Chain|Evidence Chain（证据链）]] — 多工具交叉验证就是证据链实践
- [[概念/RAG|RAG（检索增强生成）]] — 知识匹配模块使用了 RAG 思路
- [[概念/Agent可观测性|Agent 可观测性]] — 文件系统日志+进度追踪的实践
- [[概念/Task-Ledger|Task Ledger（任务台账）]] — 排查事件追踪类似任务台账
- [[概念/Compact|Compact（上下文压缩）]] — 指纹知识库本质是 Compact 机制

## 关联的实体

- [[溪石]] — 本文作者
- [[得物技术]] — 作者所属团队
