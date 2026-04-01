# 附录 E：Bridge 与远程会话

> Bridge 系统让智能体能够支持远程会话和多设备协同，本附录详细阐述远程连接、会话同步和状态管理。

---

## E.1 Bridge 概述

### E.1.1 什么是 Bridge

**Bridge** 是 Claude Code 的远程连接机制，允许：

- 从浏览器 (claude.ai) 控制 CLI
- 多设备会话同步
- 后台任务持续运行
- 远程会话管理

```
┌─────────────────────────────────────────────────────────────────┐
│                    Bridge 架构                                  │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  claude.ai (浏览器)                                             │
│       │                                                         │
│       │ WebSocket / SSE                                        │
│       ▼                                                         │
│  ┌─────────────────────────────────────────┐                   │
│  │           Cloud Relay                   │                   │
│  │         (会话协调服务)                   │                   │
│  └─────────────────────────────────────────┘                   │
│       │                                                         │
│       │ 轮询 / WebSocket                                        │
│       ▼                                                         │
│  ┌─────────────────────────────────────────┐                   │
│  │         Claude Code CLI                 │                   │
│  │       (本地运行)                         │                   │
│  │                                         │                   │
│  │  • Bridge 客户端                        │                   │
│  │  • 会话管理器                           │                   │
│  │  • 状态同步器                           │                   │
│  └─────────────────────────────────────────┘                   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### E.1.2 Bridge 模式

| 模式 | 说明 | 使用场景 |
|------|------|----------|
| **Outbound Only** | 只发送事件，不接收控制 | 状态监控 |
| **Full Bridge** | 双向通信 | 远程控制 |
| **Remote Daemon** | CLI 作为守护进程 | 后台任务 |

---

## E.2 Bridge 配置

### E.2.1 启用 Bridge

```typescript
/**
 * Bridge 状态
 */
type BridgeState = {
  // 配置状态
  replBridgeEnabled: boolean      // 用户启用
  replBridgeExplicit: boolean     // 显式启用（vs 配置驱动）

  // 连接状态
  replBridgeConnected: boolean    // 已注册环境
  replBridgeSessionActive: boolean // WebSocket 已连接

  // 连接信息
  replBridgeConnectUrl?: string   // 连接 URL
  replBridgeSessionUrl?: string   // 会话 URL
  replBridgeEnvironmentId?: string // 环境 ID
}
```

### E.2.2 配置方式

```bash
# 通过配置文件
# ~/.claude/settings.json
{
  "bridge": {
    "enabled": true
  }
}

# 通过命令行
claude --bridge

# 通过斜杠命令
/remote-control
```

---

## E.3 会话同步

### E.3.1 事件流

```
CLI 事件
    │
    ▼
┌─────────────────────────────────────────────────────────────────┐
│                    事件类型                                     │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  消息事件                                                       │
│  ├── user_message        用户消息                              │
│  ├── assistant_message   助手消息                              │
│  ├── tool_use            工具调用                              │
│  └── tool_result         工具结果                              │
│                                                                 │
│  状态事件                                                       │
│  ├── session_started     会话开始                              │
│  ├── session_ended       会话结束                              │
│  ├── task_started        任务开始                              │
│  └── task_completed      任务完成                              │
│                                                                 │
│  通知事件                                                       │
│  ├── notification        系统通知                              │
│  └── error               错误通知                              │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
    │
    ▼
发送到云端中继
    │
    ▼
推送到连接的客户端
```

### E.3.2 事件格式

```typescript
/**
 * Bridge 事件
 */
type BridgeEvent = {
  type: string
  sessionId: string
  timestamp: number
  data: unknown
}

/**
 * 消息事件
 */
type MessageEvent = BridgeEvent & {
  type: 'user_message' | 'assistant_message'
  data: {
    uuid: string
    content: ContentBlock[]
  }
}

/**
 * 任务事件
 */
type TaskEvent = BridgeEvent & {
  type: 'task_started' | 'task_completed' | 'task_notification'
  data: {
    taskId: string
    taskType: string
    description: string
    status: TaskStatus
  }
}
```

---

## E.4 远程控制

### E.4.1 控制流程

```
claude.ai 用户输入
    │
    ▼
云端中继接收
    │
    ▼
推送到 CLI
    │
    ▼
CLI 处理输入
    │
    ├── 权限检查
    │
    ├── 执行工具
    │
    └── 返回结果
    │
    ▼
结果同步回云端
    │
    ▼
更新 claude.ai UI
```

### E.4.2 权限控制

```typescript
/**
 * 远程控制权限
 */
type RemotePermission = {
  // 允许的操作
  allowedActions: (
    | 'send_message'
    | 'view_history'
    | 'stop_task'
    | 'approve_permission'
  )[]

  // 禁止的操作
  deniedActions: string[]

  // 是否需要确认
  requireConfirmation: boolean
}

/**
 * 检查远程权限
 */
function checkRemotePermission(
  action: string,
  permissions: RemotePermission
): boolean {
  if (permissions.deniedActions.includes(action)) {
    return false
  }

  if (permissions.allowedActions.includes(action)) {
    return true
  }

  return false
}
```

---

## E.5 后台会话

### E.5.1 Daemon 模式

```bash
# 启动远程守护进程
claude --remote

# 守护进程在后台运行
# - 监听云端指令
# - 执行后台任务
# - 持续同步状态
```

### E.5.2 后台任务追踪

```typescript
/**
 * 后台任务状态
 */
type RemoteBackgroundTask = {
  taskId: string
  taskType: string
  status: 'running' | 'completed' | 'failed'
  startTime: number
  endTime?: number
  output?: string
}

/**
 * 后台任务计数
 */
// AppState 中的字段
remoteBackgroundTaskCount: number
```

---

## E.6 连接管理

### E.6.1 连接状态机

```
┌──────────────┐
│  connecting  │
└──────┬───────┘
       │
       ▼
┌──────────────┐     ┌──────────────┐
│  connected   │────▶│ reconnecting │
└──────┬───────┘     └──────┬───────┘
       │                    │
       │                    │
       ▼                    ▼
┌──────────────┐     ┌──────────────┐
│ disconnected │◀────│   (retry)    │
└──────────────┘     └──────────────┘
```

### E.6.2 重连策略

```typescript
/**
 * 重连配置
 */
const RECONNECT_CONFIG = {
  maxAttempts: 5,
  baseDelay: 1000,    // 1 秒
  maxDelay: 30000,    // 30 秒
  backoffMultiplier: 2,
}

/**
 * 重连逻辑
 */
async function handleReconnect(
  attempt: number,
  config: typeof RECONNECT_CONFIG
): Promise<void> {
  if (attempt >= config.maxAttempts) {
    setConnectionStatus('disconnected')
    return
  }

  const delay = Math.min(
    config.baseDelay * Math.pow(config.backoffMultiplier, attempt),
    config.maxDelay
  )

  await sleep(delay)

  try {
    await connect()
    setConnectionStatus('connected')
  } catch (e) {
    await handleReconnect(attempt + 1, config)
  }
}
```

---

## E.7 最佳实践

### E.7.1 Bridge 使用清单

- [ ] 是否正确配置了认证？
- [ ] 是否处理了断连重连？
- [ ] 后台任务是否有超时？
- [ ] 是否限制了敏感操作？
- [ ] 是否记录了远程操作日志？

### E.7.2 安全建议

```typescript
// ✅ 正确：限制远程操作
const REMOTE_ALLOWED_TOOLS = [
  'Read', 'Glob', 'Grep',  // 只读操作
  // 'Edit', 'Bash',  // 需要额外确认
]

// 检查远程操作权限
if (isRemoteSession() && !REMOTE_ALLOWED_TOOLS.includes(toolName)) {
  return {
    behavior: 'ask',
    message: 'This operation requires confirmation for remote sessions',
  }
}
```

### E.7.3 调试技巧

```bash
# 查看 Bridge 状态
/status

# 启用 Bridge 调试
export CLAUDE_DEBUG_BRIDGE=1

# 查看连接详情
claude --bridge --verbose
```

---

## E.8 小结

Bridge 系统是远程协作的关键：

1. **连接模式**：Outbound Only, Full Bridge, Remote Daemon
2. **事件同步**：消息、状态、通知事件
3. **远程控制**：权限控制、操作确认
4. **后台会话**：Daemon 模式、任务追踪
5. **连接管理**：状态机、重连策略

---

*返回：[第 13 章：检查清单与最佳实践](./13-checklist.md)*