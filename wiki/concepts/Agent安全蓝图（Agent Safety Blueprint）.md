---
title: "Agent 安全蓝图（Agent Safety Blueprint）"
tags: [concept, safety, security, prompt-injection, sandboxing, governance, status/seedling]
aliases: [Agent Safety Blueprint, Agent安全, Agent安全蓝图, 智能体安全]
created: 2026-06-13
updated: 2026-06-13
type: concept
sources:
  - azure-agent-factory-safety-blueprint.md
  - anthropic-claude-code-sandboxing.md
  - openai-prompt-injection-defense.md
---

# Agent 安全蓝图（Agent Safety Blueprint）

## 定义

Agent 安全蓝图是从身份、护栏、评估、对抗测试、数据保护、监控和治理多个层面构建可信 AI Agent 的**分层安全架构方法论**。核心原则是：安全不能靠打补丁，而需要从设计之初就嵌入系统。

> "如果可观测性关乎"看见"，那么安全关乎"掌控"。"

## 安全 Agent 的五大特质

| 特质 | 说明 |
|------|------|
| **唯一身份** | 每个 Agent 在生命周期内被识别和追踪 |
| **数据保护内置** | 敏感信息被分类和治理，减少过度共享 |
| **内置控制** | 危害/风险过滤器、威胁缓解、基于事实检查 |
| **对抗评估** | 上线前和整个生产周期中持续进行自动安全评估+对抗性测试 |
| **持续监督** | 遥测连接到企业安全与合规工具，支持调查和响应 |

---

## 三大安全支柱

### 支柱一：身份与权限（Identity & Access）

**身份是安全的基础**。没有身份追踪，就无法知道谁在做什么。

- **Entra Agent ID**（Microsoft）：每个 Agent 分配唯一 Entra ID，可查看租户内所有活跃 Agent，减少影子 Agent
- **最小权限原则**：每个 Agent 只获得完成任务所需的最小权限。如果 Agent 能受限，被攻破后的影响就有限
- **IAM 控制**：为每个 Agent 配置独立的身份和权限管理

### 支柱二：沙箱与隔离（Sandboxing & Isolation）

**即使 Agent 被攻破，也要确保损害可控**。沙箱需要同时具备**文件系统隔离**和**网络隔离**，两者缺一不可。

#### 文件系统隔离
- Agent 只能访问或修改**指定目录**
- 防止被提示注入的 Agent 修改敏感系统文件
- Claude Code 实现：基于 Linux bubblewrap / macOS seatbelt，允许读写当前工作目录，阻止修改外部文件

#### 网络隔离
- Agent 只能连接到**已批准的服务器**
- 防止泄露敏感信息或下载恶意软件
- Claude Code 实现：通过 Unix 域套接字连接到外部代理服务器，代理执行域名限制
- 支持自定义代理规则，对出站流量执行任意策略

#### 凭据安全
- **凭据永远不进入沙箱**（Claude Code on the web）
- 自定义代理服务透明处理所有 Git 交互
- 沙箱内的 Git 客户端使用限域凭据（scoped credential）认证
- 代理验证凭据和 Git 交互内容后，附加正确认证令牌再发往 GitHub

### 支柱三：对抗防御（Adversarial Defense）

提示注入（Prompt Injection）正在从简单的指令覆盖演变为**针对 AI Agent 的社会工程学攻击**。

#### 三方博弈模型

将 AI Agent 视为身处三方博弈中的**客服代表**：
- **雇主**（Agent 的所有者）：需要 Agent 按规则行事
- **Agent**：持续接触可能试图误导它的外部输入
- **外部对手**：通过外部内容植入指令，试图诱导 Agent 执行非用户要求的操作

#### 三层防御体系

| 层级 | 技术 | 说明 |
|------|------|------|
| **L1: 模型层** | 安全对齐训练 | 模型天生拒绝有害指令的能力 |
| **L2: 系统层** | Source-Sink 分析 + Safe URL | 识别"源"（不可信外部内容）和"汇"（危险操作），阻断静默危险操作 |
| **L3: 策略层** | Prompt Shields + 危害过滤器 | 在企业策略层面设置护栏 |

#### Safe URL 缓解策略（OpenAI）

当检测到 Agent 试图将对话中获得的信息传输给第三方时：
1. 向用户展示即将传输的信息并**请求确认**
2. 或直接**阻断传输**并指示 Agent 尝试其他方式

已在 ChatGPT 的 Deep Research、Canvas、Apps 等场景中部署。

#### 跨提示注入分类器（Microsoft Azure AI Foundry）

业界首个跨提示注入分类器——不仅扫描提示文档，还扫描**工具响应、邮件触发器和其他不可信来源**，标记/阻断/中和恶意指令。同时提供：
- 防止不对齐的工具调用
- 高风险操作控制
- 敏感数据丢失防护
- 基于事实检查（Groundedness checks）
- 受保护材料检测

---

## 持续评估与红队测试

### 自动化安全评估

| 能力 | 说明 |
|------|------|
| **危害/风险检查** | 持续评估输出中的有害内容 |
| **Groundedness 评分** | 评估输出是否有事实依据 |
| **受保护材料扫描** | 检测是否包含受版权保护的内容 |
| **对抗测试** | PyRIT 工具包 + Azure AI Red Teaming Agent 大规模模拟对抗提示 |

### 红队测试

- 上线前和整个生产周期中持续运行
- 模拟对抗提示，探测行为漏洞
- 在影响用户之前增强系统韧性
- Accenture 正在测试 Microsoft AI Red Teaming Agent 以验证完整的多 Agent 工作流

---

## 持续监督与治理

### 企业安全工具集成

| 工具 | 能力 |
|------|------|
| **Microsoft Defender** | 提示注入尝试、风险工具调用、异常行为告警 |
| **Microsoft Purview** | 敏感度标签、DLP 策略在 Agent 输出中生效 |
| **Defender XDR** | SOC 团队可与企业告警一起调查事件 |

### 合规对齐

- 将评估结果映射到 **EU AI Act** 和 **NIST AI Risk Management Framework**
- 治理协作工具（Credo AI、Saidot）帮助展示负责任 AI 实践
- 合规检查清单：身份可见性 → 内置控制 → 持续评估 → 数据保护 → 企业监控 → 法规对齐

---

## 六步落地蓝图

```
1. 身份先行 → 分配唯一 Agent ID，建立可见性
2. 内置控制 → Prompt Shields + 危害过滤器 + Groundedness 检查
3. 持续评估 → 上线前+生产周期中持续红队测试
4. 数据保护 → 敏感标签/DLP 策略贯穿 Agent 输出
5. 企业监控 → 遥测流入安全运营中心
6. 法规对齐 → 评估数据映射到 EU AI Act / NIST AI RMF
```

---

## 架构原则对比

| 厂商 | 核心方法 | 关键差异化能力 |
|------|---------|--------------|
| **Microsoft Azure** | 企业安全蓝图 + 平台级护栏 | Entra Agent ID、跨提示注入分类器、Purview/Defender 集成 |
| **Anthropic** | OS 级沙箱隔离 | 文件系统+网络双重隔离、凭据永远不进入沙箱、84% 权限提示缩减 |
| **OpenAI** | 社会工程学防御 + Source-Sink | Safe URL 缓解策略、三方博弈模型、应用沙箱 |

---

## 与知识库的联系

- [[概念/Agent可观测性|Agent 可观测性]] — 安全遥测与可观测性互为补充（看见 + 掌控）
- [[概念/Agent运行框架（Harness）|Agent 运行框架（Harness）]] — Harness/Sandbox 解耦是沙箱安全的基础
- [[概念/Agent架构设计模式|Agent 架构设计模式]] — Guardrails 是一等安全组件
- [[概念/Agent-Skills（Agent技能）|Agent Skills]] — 安装前需安全审计
- [[概念/上下文工程（Context Engineering）|上下文工程]] — Source-Sink 分析的上下文边界
- [[概念/AI产品化三元框架|AI 产品化三元框架]] — 权限维度的安全考量
