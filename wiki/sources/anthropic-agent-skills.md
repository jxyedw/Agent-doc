---
title: "Equipping Agents for the Real World with Agent Skills"
tags: [source, anthropic, agent-skills, agent, skills, development]
author: "Barry Zhang, Keith Lazuka, Mahesh Murag (Anthropic)"
created: 2026-06-11
updated: 2026-06-11
type: source
---

# Equipping Agents for the Real World with Agent Skills

> **核心主题**：Anthropic 提出 Agent Skills 开放标准——将指令、脚本和资源组织为结构化的技能目录，Agent 可在运行时动态发现和按需加载。类比为新员工准备入职指南，Skills 让 LLM 零样本就能接入复杂工具和领域知识。
> **目标读者**：Agent 开发者、平台工程师、工具构建者。
> **发布背景**：2025 年 12 月 18 日作为开放标准发布（agentskills.io）。

## Agent Skills 的概念

**核心类比**：Skills 就像为新员工准备的**入职指南（onboarding guide）**——将完成特定任务所需的指令、脚本、资源文件组织成一个结构化的文件夹。Agent 可以像人类查阅 SOP 一样，在需要时按需加载对应的 Skill。

```mermaid
flowchart LR
    subgraph "Agent 启动"
        A[加载所有 Skill 的<br/>name + description]
    end
    subgraph "运行时"
        B[Agent 判断当前任务<br/>需要哪个 Skill]
        C[加载完整 Skill.md]
        D[按需加载子文件]
    end
    A --> B --> C --> D
```

## Skills 的解剖

### 目录结构

每个 Skill 是一个标准目录，包含一个 `SKILL.md` 文件（必需）以及任意数量的辅助文件（可选）：

```
skills/
├── pdf-processing/          # Skill 目录
│   ├── SKILL.md             # 主定义文件（必需）
│   ├── reference.md         # 辅助参考文件（可选）
│   └── forms.md             # 表单处理说明（可选）
├── code-review/             # 另一个 Skill
│   ├── SKILL.md
│   └── guidelines.md
└── data-analysis/
    ├── SKILL.md
    └── extract.py           # 预编写脚本（可选）
```

### SKILL.md 的 YAML Frontmatter

**必需字段**：
- `name` — 技能名称
- `description` — 技能描述（Agent 用此判断何时调用该技能）

**示例**：
```yaml
---
name: pdf-processing
description: "Extract and process text from PDF documents, fill PDF forms, and convert PDF to markdown"
---
```

### 渐进式披露（Progressive Disclosure）——三个层级

| 层级 | 内容 | 何时加载 | 作用 |
|------|------|---------|------|
| **Level 1** | Skill 的 `name` + `description` | Agent 启动时始终在 system prompt 中 | 让 Claude 知道"存在这个能力"以及"何时使用" |
| **Level 2** | 完整 `SKILL.md` 主体内容 | 当 Agent 判断该 Skill 与当前任务相关时 | 提供具体指令和操作指南 |
| **Level 3+** | 辅助文件（SKILL.md 中按名称引用的文件） | 仅在执行到特定子任务时按需加载 | 保持核心文件精简，降低一次性加载成本 |

**设计哲学**：与 Context Engineering 的 just-in-time 策略完全一致——只在需要的时候加载需要的内容。

## 实战示例：PDF Skill

PDF 处理 Skill 的 SKILL.md 引用 `reference.md`（API 参考文档）和 `forms.md`（表单填写指南）。表单填写说明放在独立的 `forms.md` 中，而非直接塞进 `SKILL.md`，这保证了核心文件的精炼性和可维护性。

Agent 的处理流程：
1. 启动时：看到 `pdf-processing` 的 name+description，知道 PDF 处理能力可用
2. 遇到 PDF 时：加载完整 SKILL.md，获取处理步骤
3. 发现要填表时：再按需加载 `forms.md` 中的具体指导

## Skills 与代码执行（Code Execution）

Skills 可以包含**预编写的脚本**（如 Python 脚本），这是 Skills 的一个重要能力：

```python
# 示例：PDF 表单字段提取脚本（skills/pdf-processing/extract.py）
import PyPDF2

def extract_form_fields(pdf_path):
    """提取 PDF 表单字段名称和类型"""
    reader = PyPDF2.PdfReader(pdf_path)
    fields = reader.get_fields()
    return {name: field.field_type for name, field in fields.items()}
```

**关键优势**：
- Agent 运行预写脚本，无需将 PDF 内容加载到 context window 中
- 脚本执行是**确定性**的（deterministic）——结果一致、可重复
- 代码逻辑是**可靠**的（consistent）——不依赖模型推理结果

## 开发指南

### 1. 从评估开始（Start with Evaluation）

不要预先猜测需要哪些 Skills。应当先观察 Agent 的实际表现：
- 识别**能力缺口**（gaps）：Agent 在哪类任务上表现不佳
- 定位**失败模式**（failure modes）：重复出现的错误是什么
- 然后**增量构建**（build incrementally）：针对最突出的缺口创建 Skill

### 2. 结构化以支撑规模（Structure for Scale）

- 拆分内容（split content）：一个 Skill 只解决一个问题域
- 保持 Context 互斥（mutually exclusive contexts）：不同 Skill 之间的指令不要重叠
- 避免"万能 Skill"——那会丧失渐进披露的优势

### 3. 从 Claude 的视角思考（Think from Claude's Perspective）

- 监控使用情况（monitor usage）：哪些 Skill 最常用？哪些从不触发？
- 迭代优化（iterate based on observations）：根据实际行为调整 Skill 的内容和边界
- **用 Claude 自身来迭代**：让 Claude 将运行中发现的新的有效方法和常见错误捕获到 Skills 中

### 4. 迭代循环

```
评估 → 观察失败模式 → 创建/修改 Skill → 观察效果 → 继续迭代
                                  ↑
                    让 Claude 帮助捕获痛点
```

## 安全注意事项

| 威胁 | 说明 | 防护 |
|------|------|------|
| **恶意的 Skill** | 包含恶意指令或后门脚本 | 只从可信来源安装 |
| **代码依赖隐患** | Skill 中的脚本依赖外部库 | 审计所有代码依赖 |
| **外部连接** | Skill 可能触发外部网络请求 | 审计外部网络连接 |

**核心原则**：将 Skill 视为可执行代码来对待——安装前必须审查内容，尤其是涉及代码执行的部分。

## 生态系统与未来

### 当前支持范围

| 平台 | 状态 |
|------|------|
| Claude.ai | 已支持 |
| Claude Code | 已支持 |
| Claude Agent SDK | 已支持 |
| Claude Developer Platform | 已支持 |
| agentskills.io | 开放标准发布站点 |

### 未来方向

Anthropic 期望未来 Agent 能够**自主创建、编辑和评估 Skills**——即 Agent 自己通过实践总结方法、编写 SKILL.md、验证效果。这将形成一个正反馈循环：

```
Agent 执行任务
  → 发现有效的新方法或常见失败模式
  → 自动创建/更新 Skill
  → 下次执行时自动应用
  → 持续提升能力
```

## 关联的实体与概念

- [[Anthropic]] — Anthropic 提出 Skills 标准并推动生态
- [[上下文工程]] — Skills 的渐进披露（Level 1/2/3+）是 Context Engineering 的 just-in-time 策略在工具层的具体实现
- [[概念/Agent运行框架（Harness）|Agent 运行框架（Harness）]] — Harness 负责在启动时将 Level 1 信息注入 system prompt，在运行时按需加载 Level 2/3 内容；Skills 需要 Harness 提供上下文管理能力来支撑渐进披露
- [[Agent Skills]] — Skills 作为独立概念的方法论总结

## 与相关来源的关联

- [[wiki/sources/anthropic-context-engineering|Effective Context Engineering for AI Agents]] — Skills 的渐进披露是 Context Engineering 的 just-in-time 策略的典型应用
- [[wiki/sources/anthropic-building-effective-agents|Building Effective AI Agents]] — Skills 使 Agent 能根据动态路由选择加载不同能力模块
- [[wiki/sources/anthropic-effective-harnesses|Effective Harnesses for Long-Running Agents]] — Harness 是 Skills 能够正常工作的基础设施（管理 Level 1→2→3 的渐进披露流程）
