---
title: "Making Claude Code more secure and autonomous with sandboxing"
tags: [source, anthropic, sandboxing, security, claude-code]
author: "David Dworken & Oliver Weller-Davies (Anthropic)"
url: "https://www.anthropic.com/engineering/claude-code-sandboxing"
created: 2026-06-13
updated: 2026-06-13
type: source
---

# Making Claude Code more secure and autonomous with sandboxing

> **作者**: David Dworken & Oliver Weller-Davies (Anthropic)
> **来源**: [Anthropic Engineering Blog](https://www.anthropic.com/engineering/claude-code-sandboxing)

## 核心问题：Approval Fatigue

Claude Code 最初基于 **Permission 模型** 运行——Agent 默认只读，每次需要修改时都请求用户批准。这种"被问太多"导致用户的**批准疲劳（approval fatigue）**——用户开始机械性地点击"允许"，削弱了权限模型本身的安全价值。

## 定量数据

- Sandboxing 安全减少 permission prompt 次数达 **84%**

## Sandboxing 方案

基于 **OS 级原语**构建沙箱（Linux: bubblewrap, macOS: seatbelt），两道安全边界：

### 1. Filesystem Isolation（文件系统隔离）

- 仅允许 Agent 访问/修改**指定目录**
- 防止被 Prompt Injection 攻陷的 Claude 修改系统敏感文件（如 SSH 密钥、配置文件）

### 2. Network Isolation（网络隔离）

- 仅允许连接到**白名单服务**
- 防止敏感信息外泄或下载恶意软件

> **核心原则**：有效的沙箱需要**同时具备**文件系统隔离和网络隔离。没有网络隔离，被攻陷的 Agent 可以窃取 SSH 密钥外传；没有文件系统隔离，被攻陷的 Agent 可以逃逸沙箱获取网络访问权限。

## 两大新功能

### Feature 1：Sandboxed bash tool（沙箱 bash 工具）

- 新的 **Sandbox Runtime**，以 Beta 研究预览 + **Open Source** 形式提供
- 可精确定义 Agent 能够访问的目录和网络主机
- **零额外开销**——无需启动和管理容器
- **沙箱内**：Claude 可**完全自主运行**，无需用户批准
- **沙箱外**：用户会被通知并选择是否允许
- **Proxy 服务器**：执行域名白名单 + 处理用户确认流程
- **高度可配置**：逐一指定允许/禁止的文件路径和域名
- **自定义规则**：Proxy 支持在出流量上施加自定义安全规则，进一步提升安全性

### Feature 2：Claude Code on the web（云端 Claude Code）

- 运行在云端隔离**沙箱**中
- **敏感凭据永不进入沙箱**
- **自定义 Proxy 服务**透明处理所有 Git 交互：
  - 沙箱内的 Git 客户端使用**受限凭据**进行身份认证
  - Proxy **验证凭据 + Git 交互内容**，在发送到 GitHub 之前附加正确的认证 Token
- 即使 Agent 被 Prompt Injection 攻陷，用户仍然安全

## 核心设计原则

即使 Prompt Injection 攻击成功，沙箱也能**完全隔离**攻击的影响。被攻陷的 Claude Code 无法窃取 SSH 密钥，也无法向攻击者的服务器回传数据。

## 开源地址

<https://github.com/anthropic-experimental/sandbox-runtime>

## 关联实体与概念

- [[Anthropic]] — 文章所属公司，Claude Code 和 Sandbox Runtime 开发者
- [[概念/Agent安全蓝图]] — Agent 安全架构的核心实践（待创建）
- [[概念/Agent运行框架（Harness）]] — Sandbox 作为 Harness 基础设施层的关键组件
- [[概念/Agent可观测性]] — Permission 模型与审计日志的可观测性维度
