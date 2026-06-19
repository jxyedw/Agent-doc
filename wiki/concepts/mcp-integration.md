---
title: "MCP 集成"
tags: [concept, claude-code, mcp, model-context-protocol, integration]
created: 2026-06-13
updated: 2026-06-13
aliases: [MCP技术实现, MCP协议, ModelContextProtocol]
type: concept
sources: [liuup-claude-code-analysis.md]
---

# MCP 集成

## 一句话总结

Claude Code 对 MCP（Model Context Protocol）做了深度集成，支持四种传输协议、完整 OAuth 认证体系、并发安全管理和认证雪崩防护，既能作为 MCP client 消费外部能力，也能作为 MCP server 对外暴露能力。

## 工具命名规则

所有 MCP 工具统一命名：
```
mcp__${serverName}__${toolName}
// 示例: mcp__filesystem__read_file, mcp__puppeteer__screenshot
```

## 四种传输协议

| 类型 | 适用场景 | 底层传输 |
|------|----------|----------|
| `stdio` | 本地进程（最常用） | `StdioClientTransport` |
| `sse` / `sse-ide` | 远程 HTTP 长连接 | `SSEClientTransport` + OAuth |
| `ws` / `ws-ide` | 长久 WebSocket 通道（IDE集成） | `WebSocketTransport` |
| `http` / `streamable-http` | HTTP + claude.ai 代理 | `StreamableHTTPClientTransport` |

## 连接管理：connectToServer()

使用 `memoize` 包装，同一 server 配置只建一次连接。

传输层选择：
- `sse` 类型 → `SSEClientTransport` + `ClaudeAuthProvider` + Step-up 检测
- `ws` 类型 → `WebSocketTransport`
- `http` 类型 → `StreamableHTTPClientTransport` + claude.ai 代理
- 默认 → `StdioClientTransport`（本地命令启动）

## 关键工程常量

### MAX_MCP_DESCRIPTION_LENGTH = 2048

```typescript
// OpenAPI-generated MCP servers have been observed dumping 15-60KB
// of endpoint docs into tool.description; this caps the p95 tail without losing the intent.
const MAX_MCP_DESCRIPTION_LENGTH = 2048
```

防止来自 OpenAPI 衍生 MCP 服务的超长文档塞满模型的 Context Window。

## 并发连接控制

```typescript
// 本地连接：默认 3 个并发
getMcpServerConnectionBatchSize() → 3

// 远程连接：默认 20 个并发（网络 IO 并发价值更高）
getRemoteMcpServerConnectionBatchSize() → 20
```

通过 `pMap(servers, connectToServer, { concurrency: batchSize })` 控制。

## 认证雪崩防护

**问题**：一个 Token 失效后，100 个并发工具调用同时发现 401/403，全部发起 Token 刷新 → 认证雪崩。

**方案**：本地文件缓存 `~/.claude/mcp-needs-auth-cache.json`

```typescript
// 15 分钟 TTL：一个 Server 认证失败后，后续 15 分钟内所有调用直接短路
// 返回 needs-auth，不消耗额外 Token 和网络请求
const MCP_AUTH_CACHE_TTL_MS = 15 * 60 * 1000
```

**实现细节**：
- 读取使用 Promise memoize，避免并发读重复 `fs.readFile`
- 写入异步不阻塞调用方

## 超时控制

```typescript
export function wrapFetchWithTimeout(baseFetch) {
  // GET 请求不加超时（SSE 是长连接）
  // 使用 setTimeout 而非 AbortSignal.timeout()
  // 原因：AbortSignal.timeout() 在 Bun 中内存泄漏（每请求 ~2.4KB）
}
```

## Session 过期检测与重连

```typescript
// MCP 规范：Session 过期时返回 HTTP 404 + JSON-RPC 错误码 -32001
export function isMcpSessionExpiredError(error): boolean {
  return error.code === 404 && (
    error.message.includes('"code":-32001')
  )
}
```

清除连接缓存（`connectToServer.cache.clear()`）并重新建立。

## IDE 工具白名单

```typescript
const ALLOWED_IDE_TOOLS = [
  'mcp__ide__getDiagnostics',
  'mcp__ide__getOpenEditorFiles',
  // ... 仅少数高权限工具
]

function isIncludedMcpTool(tool): boolean {
  // non-IDE 工具全部允许；IDE 工具只允许白名单内的
  return !tool.name.startsWith('mcp__ide__') || ALLOWED_IDE_TOOLS.includes(tool.name)
}
```

## claude.ai 代理

```typescript
export function createClaudeAiProxyFetch(innerFetch): FetchLike {
  // 若 claude.ai 返回 401（Token 过期），主动触发 OAuth Refresh 后重试
}
```

HTTP MCP 连接无需用户手动重新登录。

## 工具池集成

MCP 工具通过 `assembleToolPool()` 与内建工具合并为统一工具池，对模型而言来源透明：
```
内建工具优先 → MCP 工具白名单过滤 → 排序 → 去重（同名的内建胜出）
```

## 总结关键数据

| 机制 | 实现要点 | 关键数字 |
|------|----------|----------|
| 连接建立 | memoize + 4 种传输协议 | 同一 server 只连一次 |
| 描述截断 | 防上下文爆炸 | 2048 字符上限 |
| 并发控制 | pMap 限并发 | 本地 3 / 远程 20 |
| 认证雪崩防护 | 文件缓存短路 | 15 分钟 TTL |
| Session 重连 | HTTP 404 + -32001 检测 | 自动清缓存重连 |

## 相关页面
- [[liuup-claude-code-analysis|Claude Code 源码分析（源）]]
- [[claude-code-architecture|Claude Code 架构与执行内核]]
- [[tool-call-mechanism|Tool Call 机制]]
- [[permission-security|权限与安全体系]]
