---
title: "Building Multi-Tenant Agents with Amazon Bedrock AgentCore"
tags: [source, aws, multi-tenant, saas, architecture]
created: 2026-06-13
updated: 2026-06-13
type: source
aliases: [AWS 多租户 Agent 架构指南, Bedrock Multi-Tenant Agents]
---

# Building Multi-Tenant Agents with Amazon Bedrock AgentCore

> AWS Blog 系列（Part 1 of Series），2026-05-22。全面阐述如何基于 Amazon Bedrock AgentCore 构建生产级多租户 Agent 架构，覆盖 10 大设计考量与 3 种部署模型。

> AWS 博客系列（第一部分），2026 年 5 月 22 日。系统性地讲解如何在 [[Amazon Bedrock AgentCore]] 之上构建生产级多租户 Agent 系统，涵盖 10 项设计考量与 3 种部署模型。

---

## 概要 Summary

本文是 AWS"多租户 Agent"系列的开篇，核心贡献在于给出了一个**完整的决策框架**：从 Agent Runtime、模型、工作流、RAG、身份与权限、记忆、可观测性、成本、Guardrails 等 10 个维度，分别给出每个维度的设计选项与选型建议，再以 3 种部署模型（Silo / Pool / Bridge）将这些选型打包为可落地的架构蓝图。

This is the opening of AWS's "Multi-Tenant Agent" series. Its core contribution is a **complete decision framework**: across 10 design dimensions (Agent Runtime, models, workflows, RAG, identity & permissions, memory, observability, cost, guardrails), it presents options and recommendation criteria for each, then packages them into 3 deployable architecture blueprints (Silo / Pool / Bridge).

---

## 十大设计考量 10 Design Considerations

### 1. Agent Runtime — Dedicated vs Shared

AgentCore 使用**会话隔离的微 VM（microVM）**，每个会话运行在独立的微 VM 中，无需承担完整虚拟机成本。决策因素：性能隔离要求 vs 资源效率。

AgentCore uses **session-isolated microVM** — each session runs in its own microVM without full VM cost. Decision factor: performance isolation vs resource efficiency.

### 2. Models — Shared vs Tier-specific vs Fine-tuned

- **Shared（共享）**：所有租户共用同一个基础模型 — 适合 MVP 和低成本场景
- **Tier-specific（按层级）**：不同订阅层级使用不同模型（如标准层用 Claude Sonnet，企业层用 Claude Opus）— 推荐的折中方案
- **Fine-tuned（微调）**：为特定租户或领域微调专属模型 — 适用于高度专业化的场景
- 建议策略：从共享模型起步，按需升级为层级化部署，特定需求再走向微调

Start shared, tier-specific for flexibility, fine-tuned for specialized needs.

### 3. Workflows — Silo / Pool / Bridge 模式

三种工作流隔离模式，详见下方部署模型章节。

### 4. Multi-Tenant RAG

- **Silo（独立向量库）**：每个租户独占一个向量数据库实例 — 最强隔离性但成本最高
- **Pool（共享 + 元数据过滤）**：所有租户共享一个向量库，检索时通过 tenant_id 元数据字段过滤 — 成本最优但需注意元数据注入攻击风险

Silo (dedicated vector DB) vs Pool (shared + metadata filtering).

### 5. Tenant Context & Act-on-Behalf

**JWT 编码三层上下文**：Security Context（安全上下文）+ Tenant Context（租户上下文）+ Request Context（请求上下文）。

**Impersonation vs Act-on-Behalf**：
- **Impersonation（模拟）**：Agent 完全模拟用户身份操作（对用户透明，审计日志中操作者为 Agent 而非用户，**不推荐**）
- **Act-on-Behalf（代行，推荐）**：Agent 以独立身份运行但代表用户行事，审计日志中明确记录"Agent X 代表 User Y 执行了操作 Z"

技术基础：**OAuth 2.0 RFC 8693 Token Exchange**，支持 Agent 获取受限代行令牌。

Three encoded contexts in JWT (Security + Tenant + Request). Impersonation vs Act-on-Behalf (recommended). OAuth 2.0 RFC 8693 token exchange.

### 6. Fine-Grained Access Control

四层控制途径：
- **Policy（Cedar 策略语言）**：AWS 原生细粒度策略引擎
- **MCP Server Filtering**：按租户过滤 Agent 可调用的 MCP 工具
- **Gateway Interceptors**：前置网关拦截器进行请求级鉴权
- **ABAC（基于属性的访问控制）**：通过 tenant_id、user_role 等属性动态控制

Policy (Cedar), MCP server filtering, Gateway interceptors, ABAC.

### 7. Memory — 五级层级命名空间隔离

AgentCore Memory 支持 **5 级层级命名空间**，天然支持多租户隔离：

```
Global → Strategy → Tenant → User → Session
```

每级命名空间下的记忆数据仅供当前层级可见，租户间的记忆天然隔离。

5-level hierarchical namespace isolation: Global → Strategy → Tenant → User → Session.

### 8. Agent Identity / Trust / Discovery

三个概念的**重要区分**（见下方专题分析）。

### 9. Cost Tracking

通过 **tenant-tagged 指标**和 **OpenTelemetry** 实现按租户的成本分摊与用量追踪。每个 Agent 调用携带租户标签，在 CloudWatch / 第三方观测平台中聚合。

Tenant-tagged metrics, OpenTelemetry.

### 10. Guardrails — 三层执行点

AWS Bedrock Guardrails 在三个执行点实施多租户策略：

1. **Pre-input（输入前）**：拒绝跨租户注入、拒绝异常租户 ID
2. **Post-output（输出后）**：防止模型泄露其他租户数据
3. **Per-tenant / Per-tier（按租户/层级）**：不同的过滤阈值、不同的敏感词库

Three enforcement points: pre-input, post-output, per-tenant/tier.

---

## 三种部署模型 Three Deployment Models

### Silo 模式

- **架构**：每个租户拥有独立的 Agent Runtime + Gateway + Memory + 数据存储
- **隔离性**：最强 — IAM 边界 + VPC 隔离 + 存储隔离
- **适用场景**：金融、医疗等强合规行业；高价值大客户
- **优点**：完全故障隔离、安全边界清晰、可独立升级
- **缺点**：资源效率低、运维成本高、难以快速扩容

Dedicated runtime/gateway/memory/data per tenant, strongest isolation, IAM boundaries.

### Pool 模式

- **架构**：所有租户共享 Agent Runtime + Gateway + Memory，通过 JWT Tenant Context 和命名空间隔离
- **隔离性**：逻辑隔离 — 依赖数据平面的身份与权限机制
- **适用场景**：中小规模 SaaS；成本敏感的通用场景
- **优点**：资源利用率高、运维简化、弹性好
- **缺点**：安全边界弱于 Silo、"吵闹邻居"问题（性能相互影响）

Shared runtime/gateway/memory, JWT tenant context, namespace-based isolation.

### Bridge（混合）模式

多种变体，例如：
- **Siloed Gateway + Pooled Runtime**：网关层隔离（每个租户独立网关端点），运行层共享
- **Pooled Gateway + Siloed Data**：网关共享，但关键数据存储保持独立
- **分层混合**：高价值租户使用 Silo，标准租户使用 Pool

Multiple variations (e.g., siloed gateway + pooled runtime, pooled gateway + siloed data).

---

## Agent Identity vs Trust vs Discovery 的重要区分

| 概念 | 含义 | 技术实现 |
|------|------|---------|
| **Identity（身份）** | "这个 Agent 是谁？" | **AgentCore Identity**（Workload Identity）— Agent 的自身数字身份，用于认证与授权 |
| **Trust（信任）** | "我该不该信任这个 Agent？" | **ANS v2（IETF Draft）** — Agent 信任声明规范，3 个信任层级：Bronze（基础）/ Silver（中等）/ Gold（最高）|
| **Discovery（发现）** | "我如何找到正确的 Agent？" | **AWS Agent Registry** — 集中式 Agent 注册中心，按元数据检索，支持多 Agent 编排 |

> **Identity（身份）**："这个 Agent 是谁？" — Workload Identity via AgentCore Identity
> **Trust（信任）**："我该不该信任这个 Agent？" — ANS v2 IETF Draft, 3 tiers (Bronze/Silver/Gold)
> **Discovery（发现）**："我如何找到正确的 Agent？" — AWS Agent Registry, centralized catalog

---

## 架构图源 Architecture Diagrams

本文章的完整架构图和请求流程图需参考原始文章（AWS Blog, 2026-05-22），包含：
- Silo 模式的独立部署拓扑与端到端请求链路
- Pool 模式的共享部署拓扑与 JWT 上下文传递流程
- Bridge 模式的多种混合变体拓扑

Refer to the original article for full architecture diagrams and request flow charts.

---

## 关联概念 Related Concepts

- [[Amazon Bedrock AgentCore]] — 本架构的底层 Agent 平台
- [[概念/Agent可观测性|Agent 可观测性]] — OpenTelemetry 与 Tenant-tagged Cost Tracking 的可观测性实践
- [[概念/Agent安全蓝图（Agent Safety Blueprint）|Agent 安全蓝图]] — 多租户场景下的身份、隔离与 Guardrails 安全架构
- [[概念/Agent架构设计模式|Agent 架构设计模式]] — Silo/Pool/Bridge 模式是 Agent 架构设计在 SaaS 场景的具体实现
- [[概念/Agent-Memory体系|Agent-Memory 体系]] — AgentCore Memory 的五层级命名空间隔离机制
