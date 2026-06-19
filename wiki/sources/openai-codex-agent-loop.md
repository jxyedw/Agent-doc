---
title: "深入解析 Codex 智能体循环"
tags: [source, openai, codex, agent-architecture]
author: "Michael Bolin (OpenAI)"
url: "https://openai.com/zh-Hans-CN/index/unrolling-the-codex-agent-loop/"
created: 2026-06-10
updated: 2026-06-10
type: source
---

# 深入解析 Codex 智能体循环

> **作者**: Michael Bolin (OpenAI)
> **来源**: [OpenAI Engineering Blog](https://openai.com/zh-Hans-CN/index/unrolling-the-codex-agent-loop/)

## 核心主张 Core Thesis

Codex Agent Loop 是基于 Responses API 构建的核心智能体运行逻辑，通过精心的提示构建、缓存管理和压缩策略，使智能体能够在有限上下文窗口内高效运行长对话。

## 关键要点 Key Takeaways

### 智能体循环核心流程
- **输入** → **推理**（模型采样）→ **工具调用** → **观察结果** → **循环** → **响应**
- Agent Loop 中一轮推理可能包含数百次工具调用
- 对话轮次（Turn）累积时，提示长度持续增长

### Responses API 三字段
1. **instructions** — 系统/开发者消息（优先级最高）
2. **tools** — 工具定义列表（Codex 内置工具 + Responses API 工具 + MCP 工具）
3. **input** — 文本、图像或文件输入列表

### Prompt 构建细节
- 最终提示结构：system message → tools（服务器控制）→ instructions（客户端控制）→ input
- Codex 在 input 中额外插入：
  1. role=developer: 沙盒权限描述
  2. role=developer: config.toml 中的 developer_instructions
  3. role=user: AGENTS.md / AGENTS.override.md / Skills 聚合指令
  4. role=user: 当前环境上下文（cwd, shell）

### 提示缓存策略
- **精确前缀匹配** — 旧提示是新提示的精确前缀（有意为之）
- **缓存命中效果** — 采样开销从 O(n²) 降为 O(n)
- **缓存未命中原因**：tools 变更、模型变更、沙盒配置变化、MCP 工具顺序变化
- 设计原则：配置变化通过追加新消息而非修改旧消息来维持缓存命中

### Compaction（压缩）
- **手动** — `/compact` 命令，用自定义指令查询 Responses API 生成摘要
- **自动** — `/responses/compact` 端点，超过 `auto_compact_limit` 时自动触发
- 压缩后 input 包含特殊 `type=compaction` 项目 + `encrypted_content`（不解密的模型理解）

### ZDR（零数据保留）
- Codex 不使用 `previous_response_id` 保持请求无状态
- 支持 OpenAI ZDR 配置：OpenAI 保存解密密钥但不保存用户数据
- 加密的 `encrypted_content` 可在服务器端解密

## 引用的实体与 Concepts & Concepts

- [[概念/Agent运行框架（Harness）|Agent 运行框架（Harness）]] — Codex Agent Loop 是 Harness 的核心实现
- [[wiki/entities/Codex|Codex]] — 本文详细介绍 Codex CLI 的智能体循环原理
- [[概念/Compact|Compact（上下文压缩）]] — 本文系统讲解了手动与自动 Compaction 机制
- [[概念/Agent架构设计模式|Agent 架构设计模式]] — Codex Agent Loop 是 Agent 设计模式的具体实现

## 矛盾与疑问 Contradictions & Questions

- 不使用 `previous_response_id` 的代价是 JSON 负载二次增长，实际网络传输开销是否显著？
- 自动 Compaction 的触发阈值如何设定？是否存在过早压缩丢失上下文或过晚压缩耗尽上下文的最优平衡点？
- 缓存未命中后重新计算的绝对开销是多少？

## 值得进一步探索 Further Exploration

- Codex 的沙盒模型实现细节（链接文章）
- Responses API 的流式事件类型完整列表
- MCP 工具动态变更对缓存策略的持续性影响
