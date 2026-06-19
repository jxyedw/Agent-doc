---
title: "Agent 可观测性"
tags: [concept, agent, observability, engineering, production, status/evergreen]
aliases: [Agent Observability, Agent 观测, Agent 可观测性]
created: 2026-06-06
updated: 2026-06-10
type: concept
sources:
  - 溪石-llm-agent-troubleshooter.md
  - 苏奕嘉-ai产品化上下文权限责任.md
---

# Agent 可观测性（Agent Observability）

## 定义

Agent 可观测性是让开发者/运维者看到 Agent 内部状态和决策过程的能力。企业不会长期接受一个"黑箱员工"——AI 越像员工，审计、权限和治理就越重要。

## 三大观测维度

### 1. 执行过程日志（Traceability）

每次 Agent 执行创建完整的执行轨迹：

```
原始输入 → LLM 思考链 → 工具选择 → 工具调用参数 → 
工具返回结果 → LLM 下一轮思考 → 最终输出 → 验收结果
```

**最佳实践**（来自 Troubleshooter）：按阶段编号文件系统日志，每个阶段独立文件：
```
00_RECEIVED.log → 01_START.log → 03_LLM_SYSTEM_PROMPT.log → 
04_LLM_USER_PROMPT.log → 05_LLM_CALL.log → 06_工具调用.log → 
07_LLM_FINAL.log → 08_VALIDATION.log → 09_CONCLUSION.log
```

每次排查在文件系统中创建独立目录（按事件 ID），LoggerInterceptor 和 ToolInterceptor 记录所有 LLM 输入/输出和工具调用/返回：

```
logs/evt-20260514153012345-001/
├── raw_alert.txt              # 原始告警消息
├── 00_RECEIVED.log            # 接入记录
├── 01_INVESTIGATION_START.log
├── 03_LLM_SYSTEM_PROMPT.log   # 系统指令
├── 04_LLM_USER_PROMPT.log     # 告警信息
├── 05_LLM_CALL_1.log          # 第1次 LLM 调用
├── 06_工具调用：日志分析.log   # 日志分析工具结果
├── 07_LLM_CALL_2.log          # 第2次 LLM 调用
├── 08_工具调用：指标查询.log
├── 09_LLM_FINAL_RESPONSE.log  # 最终结论
├── 10_VALIDATION_START.log
├── 11_VALIDATION_PASS.log
└── 12_CONCLUSION.log
```

这种有序编号设计让排查过程一目了然，运维人员可以随时查看任一阶段的原始数据。

### 2. 实时状态追踪（Progress）

- 内存中维护当前阶段、策略描述、已用时间
- EventProgressTracker 在内存中维护每个事件的实时状态（当前阶段、当前策略描述）
- 前端通过 3 秒轮询获取进度更新
- 关键指标：当前阶段、剩余步骤、预计完成时间

### 3. 质量保障（Quality Assurance）

#### 四层幻觉控制体系

| 层级 | 方法 | 代价 |
|------|------|------|
| 规则校验 | 格式、必需章节检查 | 零 LLM 调用 |
| 独立验收 Agent | 内容质量审查 | 一次 LLM 调用 |
| 多工具交叉验证 | 工具间结果互证 | 设计时约束 |
| 重试机制 | 反馈后修正 | 有限次 LLM 调用 |

#### 3.1 规则格式校验（零 LLM 调用）

第一轮检查不调用 LLM，毫秒级完成。检查 5 个必要章节是否存在，以及指标表格格式是否规范。

```typescript
private ValidationResult checkFormat(String conclusion, boolean hasMetricsQuery) {
    // 检查 5 个必要章节
    for (String[] keywords : REQUIRED_SECTIONS) {
        if (containsSection(conclusion, keyword)) found = true;
        else missingItems.add("缺少章节「" + keywords[0] + "」");
    }
    // 如果调用过 queryMetrics，必须有指标表格
    if (hasMetricsQuery && !METRIC_TABLE_PATTERN.matcher(conclusion).find()) {
        missingItems.add("缺少指标数据表格");
    }
}
```

#### 3.2 独立验收 Agent（内容质量审查）

在规则校验通过后，由独立的 Validation Agent 做语义级审查，检查项包括：
- **结论是否明确** — 是否有清晰的核心判断
- **核心判定是否合理** — 判断是否基于工具证据而非推测
- **根因是否有工具证据** — 每个根因结论必须对应至少一个工具调用结果
- **建议是否可执行** — 处置建议是否具体到可操作

#### 3.3 多工具交叉验证

不同工具的返回结果必须相互印证才能形成结论：
- **queryLogs 与 queryTrace 交叉** — 日志中的异常栈是否与调用链中的超时节点匹配
- **queryLogs 与 queryMetrics 交叉** — 错误日志时间点是否与指标异常时间窗口一致
- **时间线一致性校验** — 各工具返回的时间戳必须形成一致的时序叙事

#### 3.4 重试机制

- **格式问题** — 不消耗重试配额，LLM 几乎无需重新思考即可修复
- **内容问题**（如根因不明确、证据不足）— 最多重试 2 次
- **验收 Agent 异常时**（如 LLM 调用失败）— 宽容通过，避免因验收环节故障阻塞整个排查流程

重试流程：
```typescript
// 验收循环：最多 2 次 LLM 内容重试
for (int attempt = 0; attempt <= maxRetries + 2; attempt++) {
    AssistantMessage response = agent.call(currentPrompt);

    // 结论验收
    ValidationResult validation = conclusionValidationAgent
            .validate(responseText, metricsQueried, eventId);

    if (validation.isPassed()) break;  // 通过，结束

    // 不通过：将反馈注入 prompt，要求 LLM 修正
    currentPrompt = buildRetryPrompt(feedback, responseText);
}
```

### 4. 指纹与知识匹配系统

为加速已知问题的排查，Troubleshooter 实现了 5 维度指纹系统：

| 维度 | 来源 | 说明 |
|------|------|------|
| 服务名 | 告警消息 | 发生告警的服务 |
| 告警类型 | 告警消息 | OOM / 超时 / 错误率等 |
| 错误模式 | 告警消息 | 错误信息的模式化摘要 |
| 指标名 | 告警消息 | 关联的监控指标 |
| 错误摘要 | LLM 结论 | AI 排查后的根因摘要 |

**匹配流程**：
1. 提取 5 维度特征
2. 生成 32 位 MD5 指纹
3. 在知识库中检索相似记录
4. 匹配成功则直接复用历史结论，跳过 AI 排查
5. 新排查结论经运维确认后存入知识库

知识库匹配在秒级完成，对已知问题的排查几乎零延迟。在后续迭代中计划升级为向量语义检索，实现语义级相似问题匹配。

## Troubleshooter 架构深度解析

Troubleshooter 是得物技术基于 Spring AI Alibaba 构建的 LLM Agent 告警排查系统，它将传统的 10-30 分钟人工排查压缩到 4.4 分钟中位数。下面详细解析其工程实现。

### 框架选型：Spring AI Alibaba

选择 Spring AI Alibaba 而非自建 ReAct 循环，核心考量是**省事**——框架已内置推理循环、工具拦截器、模型拦截器，开箱可用：

- **ReactAgent** — 内置经典的 ReAct 推理循环：LLM 思考 → 选择工具 → 执行工具 → 观察结果 → 继续思考 → 输出结论
- **@Tool 注解** — 方法级别的工具暴露，Java 生态原生集成
- **模型/工具拦截器链** — 方便插入日志、监控、超时等横切关注点
- **Spring Boot 生态** — 配置管理、依赖注入、AOP 全部复用

### SupervisorAgent 架构

很多人以为"AI 排查"就是构造一个 Prompt 丢给大模型。但实际中，LLM 无法凭空知道服务当前 QPS 是多少、错误日志写了什么、调用链哪个环节超时了——它需要工具。

SupervisorAgent 是排查的编排核心，一个带有 4 个 @Tool 方法的 Spring Bean，由 ReactAgent 框架驱动：

```typescript
@Component
public class SupervisorAgent {
    // 四个 @Tool 方法，暴露给 ReactAgent 框架
    @Tool(description = "查询并分析应用日志，返回排查摘要")
    public String queryLogs(String serviceName, Integer minutes, ...) { ... }

    @Tool(description = "查询服务监控指标（QPS/RT/错误率/CPU/内存/GC）")
    public String queryMetrics(String serviceName, String metricTypes, ...) { ... }

    @Tool(description = "通过 traceId 查询分布式调用链详情")
    public String queryTrace(String traceId) { ... }

    @Tool(description = "无 traceId 时，通过接口路径查询错误日志并提取 traceId")
    public String queryEndpointErrors(String serviceName, String endpoint, ...) { ... }

    // 执行排查的核心方法
    public InvestigationResult investigate(TroubleEvent event) {
        // 1. 动态构建 instruction（策略匹配 or 兜底策略）
        String dynamicInstruction = buildDynamicInstruction(event);

        // 2. 构建 ReAct Agent
        ReactAgent agent = ReactAgent.builder()
                .name("supervisor")
                .model(selectedModel)
                .systemPrompt(dynamicInstruction)
                .methodTools(this)   // 四个 @Tool 方法作为可用工具
                .build();

        // 3. 验收循环：最多 2 次 LLM 内容重试
        for (int attempt = 0; attempt <= maxRetries + 2; attempt++) {
            AssistantMessage response = agent.call(currentPrompt);

            // 结论验收
            ValidationResult validation = conclusionValidationAgent
                    .validate(responseText, metricsQueried, eventId);

            if (validation.isPassed()) break;  // 通过，结束

            // 不通过：将反馈注入 prompt，要求 LLM 修正
            currentPrompt = buildRetryPrompt(feedback, responseText);
        }

        return InvestigationResult.complete(responseText, suggestion);
    }
}
```

### 四个排查工具的设计哲学

#### 工具一：queryLogs——日志查询与分析

日志是排查的第一入口。设计要点：

- 通过 WebSocket 连接日志平台，按优先级分批查询

```
查询优先级: traceId > exceptionName > endpoint > keywords
```

- 每批结果经过 LLM 异步分析，最后汇总所有批次的结论
- **LogDeduplicator** 日志去重：防止同一请求的多条日志重复占据分析窗口
- 优先级设计确保最精确的查询方式最先执行，减少不必要的数据传输

#### 工具二：queryMetrics——监控指标查询

支持 10 个监控维度的指标查询：

| 维度 | 说明 |
|------|------|
| qps | 每秒请求数 |
| rt | 平均响应时间 |
| errorRate | 错误率 |
| containerCpu | 容器 CPU 使用率 |
| containerMemory | 容器内存使用率 |
| percentileRt | 百分位响应时间（P99/P95） |
| gcCount | GC 次数 |
| gcRt | GC 耗时 |
| qpstop10 | QPS Top 10 接口 |
| rttop10 | RT Top 10 接口 |

**LLM 自主决策维度**：LLM 可以根据告警类型自主决定查询哪些维度。例如：
- OOM 告警 → 自动选择 qps, rt, containerCpu, containerMemory, gcCount, gcRt 全维度
- 接口 RT 突增 → 关注 qps, rt, percentileRt, rttop10

**MetricService 多环境适配**：不同环境（csprd/oa/pre/t1）提供可插拔实现。APM 查询参数中环境代码不同——生产环境用 `csprd-proxy`，测试环境用 `t1-proxy`。

#### 工具三：queryTrace——分布式链路追踪

当告警携带 traceId 时使用此工具：

1. 直接查询 APM 获取 Span 树
2. 渲染为格式化文本交给 LLM 分析
3. 能识别出哪个下游依赖变慢、哪个环节抛出异常

Span 树渲染是关键技术难点——需要将复杂的嵌套调用链转换成 LLM 可理解的文本结构，保持层级关系同时去除噪声。

#### 工具四：queryEndpointErrors——接口错误排查

当没有 traceId 但有明确接口路径时使用：

1. 查询该接口的错误日志
2. 通过正则提取所有 traceId
3. 逐个 traceId 分析调用链

**重要的防护逻辑**：当 endpoint 为根路径 `"/"` 时，拒绝执行——匹配所有请求的查询不具备排查意义，且会触发大量不必要的 API 调用。

### 动态策略组装

不同服务、不同告警类型的排查思路差异很大。例如：
- **OOM 告警** → 关注 GC 指标和堆内存
- **接口超时** → 关注 QPS 突变和下游依赖延迟
- **错误率飙升** → 关注错误日志分布和版本变更

策略匹配机制：

```
instruction = ROLE + strategy(service_name, alert_type) + OUTPUT_FORMAT
```

- 按 `(service_name, alert_type)` 从数据库精确匹配排查策略
- 未匹配时使用内置兜底策略
- 运维人员可以通过前端页面在线编辑策略内容，无需改代码
- 策略存储在数据库中，支持热更新

### 工具超时隔离

外部系统（日志平台、APM）不一定稳定，单个工具的超时不能拖垮整个排查流程。

每个工具调用通过 ToolExecutor 包装，用独立线程池 + Future.get(timeout) 实现超时控制：

```typescript
public ToolResult executeWithTimeout(Tool tool, Map<String, Object> parameters) {
    Future<ToolResult> future = executor.submit(() -> tool.execute(parameters));
    try {
        return future.get(tool.getTimeoutSeconds(), TimeUnit.SECONDS);
    } catch (TimeoutException e) {
        future.cancel(true);
        return ToolResult.timedOut("工具执行超时");
    } catch (ExecutionException e) {
        return ToolResult.failed("工具执行失败: " + e.getCause().getMessage());
    }
}
```

**优雅降级**：
- 超时时返回降级消息（如"指标查询超时，继续使用已有信息进行排查"）
- LLM 会基于已有证据继续推进
- 不会因单个工具超时导致整个排查流程中断

### AI 权限安全

企业级 Agent 的安全边界设计：

- **排查 Agent 仅拥有只读权限**，不涉及任何变更操作（修改配置、重启服务、回滚代码等）
- 所有优化建议仅为**文本输出**，需人工二次确认后方可执行
- Agent **无法访问数据库**、无法调用写接口、无法修改运行中的系统配置
- 写操作完全由运维人员确认后执行，Agent 只负责分析和建议

### 环境统一映射

告警信息中的环境标识五花八门：「xxprd」「生产」「prd」「xxprd-proxy」等实际上指的都是生产环境。而且日志平台和 APM 平台的环境代码还不一样。

通过 EnvironmentProperties 集中管理 5 套环境的别名映射：

```makefile
troubleshooter:
  envs:
    - aliases: [xxprd, xxprd-proxy, prd, 生产, xx石, xx石生产]
      logEnv: XXPRD
      metricEnv: xxprd-proxy
    - aliases: [xxtest, test, 测试, T1]
      logEnv: XXTEST
      metricEnv: t1-proxy
    # ... 预发等
```

**关键设计原则**：
- 支持精确匹配 + 包含匹配
- 在 tool 方法中直接使用告警事件中的环境字段
- **不让 LLM 自行映射环境名称**——避免 LLM "翻译"环境名时出错

### Round-Robin 多 Key

LLM 网关有频率限制，单个 API Key 在高频调用下会被限流。

RoundRobinChatModel 实现：

- 支持配置多个 API Key
- 按 **事件 ID 哈希取模** 固定分配 Key
- 同一个排查过程中的所有 LLM 调用使用 **同一个 Key**，避免上下文切换带来的不一致性

## 真实排查案例：效率网关超时

下面以一次生产环境网关超时告警为例，完整展示 Troubleshooter 的排查过程。

**告警信息**：
```makefile
服务名: 效率网关
告警类型: 效率网关业务应用30s内接口异常告警
错误信息: 效率网关业务应用30s内接口异常告警，持续0分钟
严重级别: P4
环境: 生产环境
接口路径: /xxxx-admin/daemon/api/xxxx/xxxx/list
TraceID: 无（告警未携带 traceId）
告警时间: 2026-04-23 18:10:36
```

**AI 排查过程**：SupervisorAgent 在 4 分钟内完成了 3 次工具调用 + 1 轮验收修正：

1. **queryEndpointErrors** 查询接口错误日志 → 提取到 traceId
2. **queryLogs** 分析日志 → 发现 gorm-v2 数据库慢查询
3. **queryTrace** 调用链分析 → 确认 99% 耗时在 gorm-v2
4. 第 1 次验收未通过 → 缺失必填字段，要求补全
5. 第 2 次验收通过 → LLM 补充了结构化字段

**AI 最终排查结论**：
```markdown
排查结论：本次告警系 舆情管理端 服务底层 gorm-v2 数据库查询严重阻塞
引发 效率网关 30 秒硬性超时，经排查确认为特定多条件过滤场景下的偶发性
慢查询导致的链路中断。

紧急程度：观察
判定依据：告警窗口（30分钟）内仅触发 2 次 ERROR，服务整体 QPS/RT/错误率
指标均处于正常静默状态，属偶发个案。

置信度：高
依据：分布式调用链完整还原了 99% 耗时集中于 gorm-v2 组件，网关超时堆栈、
响应式流中断机制与业务端多状态过滤 SQL 高度吻合。

根因：舆情管理端 接口 /api/xxx/xxx/list 在处理 upgrade_quality_status IN (0,1,2,3,5)
多条件过滤 + 分页查询时，底层 gorm-v2 数据库组件执行严重阻塞，耗时 29.99s，
超过 效率网关 30s 超时阈值，触发 TimeoutException。

影响范围：
- 前端页面（public-xxx-system-fe）的舆情升级列表查询功能
- 30 分钟内 2 次请求失败
- 未引发级联故障，整体服务正常

处置建议：
1. 排查 舆情管理端 该接口的慢查询日志，确认多条件组合过滤是否缺失复合索引
2. 检查 效率网关该路由的 timeout 参数配置，补充 fallback 降级
3. 评估多状态组合查询的业务合理性，考虑异步查询或分批拉取
```

**效果对比**：整个排查过程从告警接入到输出结论耗时约 4 分钟（工具调用总计 88s + LLM 推理 + 验收）。如果人工排查，需依次登录 APM 查链路、看监控、翻日志，保守估计 10-20 分钟。

## 性能数据

Troubleshooter 上线后（2026-04-21 至 2026-05-14）的运行数据：

| 指标 | 数值 |
|------|------|
| 中位数排查耗时 | **4.4 分钟**（人工基准：~20 分钟） |
| 覆盖服务数 | 11 个服务 |
| 覆盖告警类型 | 10+ 种告警类型 |
| **验收首次通过率** | ~60% |
| **验收二次通过率** | ~38% |
| **验收耗尽兜底率** | ~2% |

验收通过率数据揭示了 LLM 输出质量的分布：约 60% 的排查结论一次即通过质量验收；约 38% 需要一次修正后通过；仅约 2% 经过两次重试仍未通过，进入兜底流程（可能涉及人工介入）。

## 后续迭代方向

当前版本按优先级规划的未来改进：

1. **多 Agent 并行排查** — 日志查询和指标查询可以并行执行，进一步缩短耗时
2. **指纹知识库增强** — 实现已知问题的秒级匹配和复用
3. **跨服务关联分析** — 识别级联故障和依赖链影响
4. **自动处置能力** — 从"排查+建议"升级到"排查+自动修复"（当前版本为只读安全策略）
5. **向量语义检索** — 实现语义级相似问题检索，超越当前的 MD5 精确匹配

## 设计哲学总结

Troubleshooter 的核心设计原则可以概括为：

- **安全优先** — Agent 只有只读权限，不信任 LLM 的环境名判断
- **鲁棒优先** — 工具超时不断流、格式校验不耗 LLM、验收异常不阻塞
- **用户可见** — 每一步都有日志、每个阶段都可追踪
- **持续沉淀** — 每次排查结论经过确认后进入知识库，系统越用越智能

## AgentOps 体系

详见 [[wiki/sources/aws-agentops-operationalize|AgentOps: Operationalize Agentic AI at Scale]]（AWS AgentOps 完整方法论）。

路径 7（[[概念/AI产品化三元框架|AI 产品化三元框架]]）定义了完整的 Agent 管理需求：

- **Agent 身份管理** — 谁创建的，有什么权限
- **工具权限控制** — 能调用什么、不能调用什么
- **任务日志审计** — 每一步都有迹可循
- **成本监控** — token 消耗、API 调用量
- **效果评估** — 任务完成率、用户满意度
- **异常告警** — 越权行为、异常模式

## 与知识库的联系

- [[概念/AI产品化三元框架|AI 产品化三元框架]] — AgentOps 是路径 7 的核心
- [[概念/Agent长任务方法论|Agent 长任务方法论]] — 可观测性是长任务治理的基础设施
- [[概念/信息分层模型|信息分层模型]] — 日志分层记录体现了信息分层思想
- [[概念/Evidence-Chain|Evidence Chain（证据链）]] — 多工具交叉验证是证据链的实践
- [[概念/Task-Ledger|Task Ledger（任务台账）]] — 排查事件追踪类似任务台账
- [[概念/Compact|Compact]] — 日志压缩和长期存储
- [[概念/Agent架构设计模式|Agent 架构设计模式]] — Bedrock Trace、OpenAI Tracing、ADK Dev UI 均为可观测性的框架级实现
- [[概念/渐进式确定性|渐进式确定性]] — 幻觉控制体系从规则校验到重试机制，逐步提升确定性
- [[概念/反思循环|Reflection（反思循环）]] — 验收 Agent 和重试机制体现了反思循环的工程实践
