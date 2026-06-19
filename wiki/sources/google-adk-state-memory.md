---
title: "Remember this — Agent State and Memory with ADK"
tags: [source, google, adk, memory, state, agent-framework]
author: "Megan O'Keefe, Amit Maraj (Google)"
created: 2026-06-11
updated: 2026-06-11
type: source
---

# Remember this — Agent State and Memory with ADK

> **核心主题**：Google ADK 的 State（短期会话状态）与 Memory（跨会话长期记忆）体系——从概念模型到 Python 实战。
> **作者**：Megan O'Keefe, Amit Maraj 于 2025-08-01 发布。

## 背景：为什么 State 和 Memory 是 Agent 的核心

Agent 的本质是**有状态的推理循环**——它需要记住对话历史、用户偏好、中间计算结果，才能做出有上下文的决策。ADK 将这一需求拆解为两个层次：

| 维度 | State（短期状态） | Memory（长期记忆） |
|------|------------------|-------------------|
| 生命周期 | 一次 Session 内 | 跨 Session 持久 |
| 作用域 | 当前对话上下文 | 用户/Agent 全局 |
| 存储 | 内存（默认）/ 可持久化 | 外部存储（数据库等） |
| 核心用途 | 对话历史、中间变量、工具调用结果 | 用户画像、学习偏好、历史行为模式 |

## ADK 的 State 模型

### Session 级状态

ADK 中每个 Agent 运行实例绑定一个 `Session`，Session 内部维护了：

- **Conversation History** — 用户输入和 Agent 响应的完整记录
- **App State** — 开发者在 Agent 中自定义的键值对状态（如当前步骤、临时变量）
- **Tool Call Results** — 工具调用的输入和输出

Session 默认存储在内存中，但可以通过配置持久化到后端（Vertex AI Agent Engine 或自定义 SQL 数据库），实现断点续谈。

### State 的生命周期

1. **创建**：用户启动新会话时创建空 Session
2. **演进**：Agent 的每一步推理、工具调用、响应都更新 Session
3. **提交**：Session 中的 State 可以在步骤间传递（提交到下一步）
4. **归档/过期**：Session 可以被保存（persist）或清理（TTL 过期）

关键 API：

```python
# 在 tool 函数中读写 app state
async def save_user_preference(preference: str, state: State) -> str:
    state.app_state["preference"] = preference
    return f"Saved: {preference}"

# 在 agent 回调中访问 session
async def agent_callback(callback_context: CallbackContext):
    session = callback_context.session
    history = session.conversation_history
    app_state = session.state.app_state
```

## ADK 的 Memory 模型

### 跨 Session 记忆

Memory 是在 Session 之外的长期存储层，用于持久化那些**值得记住**的信息。ADK 提供了多种 Memory 实现：

| 存储器 | 适用场景 | 存储后端 |
|--------|---------|---------|
| `InMemoryMemory` | 开发测试 | 内存 |
| `SQLiteMemory` | 单机/轻量部署 | SQLite |
| `PostgresMemory` | 生产级 | PostgreSQL |
| `VertexAiMemory` | 云原生部署 | Vertex AI Agent Engine |

### 记忆的写入与召回

**写入时机**：
- 用户明确让 Agent 记住某事
- Agent 检测到关键信息（用户偏好、重大决策）
- 开发者通过 API 手动触发

**召回机制**：
- 新 Session 启动时自动加载相关记忆
- 基于语义检索（embedding + vector search）召回相关片段
- 支持按用户 ID、Agent ID 过滤

```python
from google.adk.memory import PostgresMemory

# 配置持久化记忆
memory = PostgresMemory(
    table_name="user_memories",
    embedding_dim=768,  # text-embedding-004 维度
    connection_string="postgresql://..."
)

# 在 Agent 中注入 Memory
agent = LlmAgent(
    model="gemini-2.5-flash",
    memory=memory,
    tools=[...]
)
```

## 实战案例：Python Tutor Agent

文章提供了一个完整的 **Python Tutor Agent** 示例，展示了 State 和 Memory 的协同工作。

### 场景

Agent 为用户提供个性化的 Python 教学。它需要：
1. 记住用户的**学习风格**（视觉型/阅读型/实践型）
2. 追踪**学习进度**（已掌握的概念、薄弱环节）
3. 根据**过往表现**动态调整教学策略

### 核心组件

```python
class PythonTutorAgent:
    """个性化 Python 教学 Agent"""

    async def run(self, user_input: str, session: Session) -> str:
        # 1. 从 Memory 中加载用户画像
        profile = await self.memory.recall(
            user_id=session.user_id,
            query=f"learning preferences for {user_input}"
        )

        # 2. 将画像注入当前 Session State
        session.state.app_state["learning_style"] = profile.get("style", "reading")
        session.state.app_state["skill_level"] = profile.get("level", "beginner")
        session.state.app_state["weak_areas"] = profile.get("weaknesses", [])

        # 3. 根据画像调整教学策略
        response = await self.generate_lesson(
            topic=user_input,
            style=session.state.app_state["learning_style"],
            level=session.state.app_state["skill_level"]
        )

        # 4. 更新进度（写入 Memory）
        await self.update_progress(session, user_input, response)
        return response
```

### 教学策略自适应规则（决策框架）

| 学习风格 | 教学内容形式 | 适合的用户信号 |
|---------|-------------|---------------|
| **visual**（视觉型） | 流程图、思维导图、执行过程可视化 | 频繁查看 `print()` 输出，画图辅助理解 |
| **reading**（阅读型） | 代码注释、文档片段、原理讲解 | 喜欢问"为什么"，追根究底 |
| **practice**（实践型） | 编码挑战、调试练习、修改现有代码 | 看代码就想改，动手能力强 |

### Quiz 工作流（Session State 驱动评测）

Agent 支持交互式 Quiz，状态管理的工作流如下：

```
用户请求 Quiz
  → Agent 生成题目
  → 等待用户回答
  → 评估答案，记录到 Session State:
      - correct_count
      - wrong_questions[]  
      - current_streak
  → 连续 3 题正确 → 提升难度（进阶）
  → 连续 2 题错误 → 降低难度（补习）
  → Quiz 结束 → 结果摘要写入 Memory（长期记录）
```

### 状态机：学习阶段的转换

```
[初始评估] → [入门学习] → [基础练习] → [进阶应用] → [项目实战]
     ↑            |            |             |             |
     └────────────┴────────────┴─────────────┴─────────────┘
                    （循环回退机制）
```

当用户在某个阶段连续表现不佳，Agent 会主动回退到前一阶段复习。这个决策逻辑完全由 Session State 驱动——Agent 读取 `app_state["stage"]` 和 `app_state["performance_window"]`（最近 N 次答题记录）来决定下一动作。

## 持久化方案对比

| 方案 | 延迟 | 持久性 | 扩展性 | 适用场景 |
|------|------|--------|--------|---------|
| 内存（默认） | <1ms | 无 | 单进程 | 开发/测试 |
| SQLite | <5ms | 进程级 | 单机 | 个人/小团队 |
| PostgreSQL | 1-10ms | 数据库级 | 可水平扩展 | 生产多用户 |
| Vertex AI Agent Engine | 2-20ms | 云托管 | 自动扩缩 | 企业级 GCP 部署 |

## 最佳实践总结

1. **区分热数据和冷数据**：频繁访问的 Session 状态放在内存，长期画像放在持久化 Memory
2. **显式声明记忆**：不要让 Agent 决定什么该记住——提供显式 API 让用户或开发者控制写入时机
3. **TTL 策略**：短期 Session 设定超时时间（默认 30 分钟无活动过期），长期记忆可手动清理
4. **安全性**：Memory 中的数据需按用户隔离，避免跨用户信息泄露

## 相关来源

- [[wiki/sources/google-adk-agent-development-kit|Agent Development Kit (ADK)]] — ADK 框架全景
- [[wiki/sources/场景智能技术团队-agent-memory-benchmark|Agent Memory Benchmark]] — 记忆系统评估

## 相关概念

- [[概念/Agent-Memory体系|Agent-Memory 体系]] — 记忆系统的理论框架
- [[概念/RAG|RAG]] — 语义检索引擎
- [[概念/Agent架构设计模式|Agent 架构设计模式]] — ADK 中的 Workflow Agent
- [[概念/Agent长任务方法论|Agent 长任务方法论]] — 有状态执行的长任务模式
