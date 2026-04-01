# 第 4 章：状态管理

> 状态是智能体的"记忆"，本章详细阐述如何设计可预测、可追踪的状态管理系统。

---

## 4.1 状态管理概述

### 4.1.1 为什么状态管理重要

智能体系统有大量需要管理的状态：

```
┌─────────────────────────────────────────────────────────────────┐
│                    状态管理挑战                                  │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  消息历史 ──── 可能无限增长，需要压缩                            │
│                                                                 │
│  任务状态 ──── 多个并发任务，需要追踪                            │
│                                                                 │
│  权限上下文 ── 动态变化，需要同步                                │
│                                                                 │
│  用户配置 ──── 持久化存储，需要加载                              │
│                                                                 │
│  UI 状态 ───── 影响渲染，需要响应式                              │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 4.1.2 设计目标

| 目标 | 说明 | 解决方案 |
|------|------|----------|
| **可预测** | 状态变化可追踪 | 不可变更新 |
| **可调试** | 知道状态何时何地改变 | 单一数据源 + 日志 |
| **可测试** | 状态变化可模拟 | 纯函数更新 |
| **可回溯** | 能回到之前的状态 | 状态快照 |
| **可隔离** | 不同上下文状态隔离 | 子上下文 |

---

## 4.2 状态结构设计

### 4.2.1 AppState 设计

AppState 是应用状态的唯一数据源：

```typescript
/**
 * 应用状态
 *
 * 设计原则：
 * 1. 所有状态集中在这里
 * 2. 使用 DeepImmutable 确保不可变
 * 3. 嵌套结构使用只读类型
 */
type AppState = DeepImmutable<{
  // ========================================
  // 会话信息
  // ========================================

  /** 会话 ID */
  sessionId: string

  /** 会话开始时间 */
  sessionStartTime: number

  // ========================================
  // 消息历史
  // ========================================

  /** 消息列表 */
  messages: readonly Message[]

  // ========================================
  // 任务管理
  // ========================================

  /** 任务状态映射 */
  tasks: ReadonlyMap<TaskId, TaskState>

  // ========================================
  // 权限
  // ========================================

  /** 工具权限上下文 */
  toolPermissionContext: ToolPermissionContext

  // ========================================
  // 配置
  // ========================================

  /** 用户设置 */
  settings: SettingsJson

  /** 详细模式 */
  verbose: boolean

  /** 主循环模型 */
  mainLoopModel: ModelSetting

  // ========================================
  // UI 状态
  // ========================================

  /** 当前展开视图 */
  expandedView: 'none' | 'tasks' | 'teammates'

  /** 简洁模式 */
  isBriefOnly: boolean

  /** 加载器提示 */
  spinnerTip?: string

  // ========================================
  // 远程会话
  // ========================================

  /** 远程会话 URL */
  remoteSessionUrl?: string

  /** 远程连接状态 */
  remoteConnectionStatus: 'connecting' | 'connected' | 'reconnecting' | 'disconnected'

  /** 远程后台任务数 */
  remoteBackgroundTaskCount: number

  // ========================================
  // Bridge 状态
  // ========================================

  /** Bridge 启用 */
  replBridgeEnabled: boolean

  /** Bridge 已连接 */
  replBridgeConnected: boolean

  /** Bridge 会话活跃 */
  replBridgeSessionActive: boolean

  // ... 更多状态
}>
```

### 4.2.2 嵌套状态类型

```typescript
/**
 * 任务状态
 */
type TaskState = DeepImmutable<{
  id: string
  type: TaskType
  status: TaskStatus
  description: string
  toolUseId?: string
  startTime: number
  endTime?: number
  outputFile: string
  outputOffset: number
  notified: boolean
}>

/**
 * 工具权限上下文
 */
type ToolPermissionContext = DeepImmutable<{
  mode: PermissionMode
  additionalWorkingDirectories: Map<string, AdditionalWorkingDirectory>
  alwaysAllowRules: ToolPermissionRulesBySource
  alwaysDenyRules: ToolPermissionRulesBySource
  alwaysAskRules: ToolPermissionRulesBySource
  isBypassPermissionsModeAvailable: boolean
  isAutoModeAvailable?: boolean
  shouldAvoidPermissionPrompts?: boolean
}>

/**
 * 设置
 */
type SettingsJson = DeepImmutable<{
  // API 配置
  apiKey?: string

  // 模型配置
  model?: string

  // 权限配置
  permissions?: {
    allow: string[]
    deny: string[]
  }

  // MCP 配置
  mcpServers?: Record<string, MCPServerConfig>

  // Hooks 配置
  hooks?: {
    PreToolUse?: HookMatcher[]
    PostToolUse?: HookMatcher[]
    // ...
  }

  // ... 更多配置
}>
```

---

## 4.3 不可变更新

### 4.3.1 为什么不可变

```
可变更新的问题：

时间线: ────────►

状态 A ──修改──► 状态 A'（但 A 仍然被引用）
  │
  └─── 组件 1 使用 A，显示旧数据
  └─── 组件 2 使用 A'，显示新数据
  └─── 数据不一致！

不可变更新：

状态 A ──创建──► 状态 B（全新的对象）
  │
  └─── 组件 1 使用 A（不变）
  └─── 组件 2 使用 B（新数据）
  └─── 引用切换，行为可预测
```

### 4.3.2 更新模式

```typescript
/**
 * 状态更新函数类型
 */
type SetAppState = (updater: (prev: AppState) => AppState) => void

/**
 * 基础更新：修改单个字段
 */
function updateField(
  setAppState: SetAppState,
  field: keyof AppState,
  value: AppState[typeof field]
): void {
  setAppState(prev => ({
    ...prev,
    [field]: value,
  }))
}

/**
 * 示例：更新详细模式
 */
function setVerbose(verbose: boolean, setAppState: SetAppState): void {
  setAppState(prev => ({
    ...prev,
    verbose,
  }))
}

/**
 * 嵌套更新：修改嵌套对象
 */
function updateNested(
  setAppState: SetAppState,
  path: string[],  // ['settings', 'model']
  value: unknown
): void {
  setAppState(prev => {
    const result = { ...prev }
    let current: any = result

    for (let i = 0; i < path.length - 1; i++) {
      current[path[i]] = { ...current[path[i]] }
      current = current[path[i]]
    }

    current[path[path.length - 1]] = value
    return result
  })
}

/**
 * 示例：更新模型设置
 */
function setModel(model: string, setAppState: SetAppState): void {
  setAppState(prev => ({
    ...prev,
    settings: {
      ...prev.settings,
      model,
    },
    mainLoopModel: model,
  }))
}

/**
 * 数组更新：添加元素
 */
function addMessage(
  message: Message,
  setAppState: SetAppState
): void {
  setAppState(prev => ({
    ...prev,
    messages: [...prev.messages, message],
  }))
}

/**
 * 数组更新：修改元素
 */
function updateMessage(
  index: number,
  update: Partial<Message>,
  setAppState: SetAppState
): void {
  setAppState(prev => ({
    ...prev,
    messages: prev.messages.map((msg, i) =>
      i === index ? { ...msg, ...update } : msg
    ),
  }))
}

/**
 * Map 更新：添加/修改条目
 */
function updateTask(
  taskId: string,
  update: Partial<TaskState>,
  setAppState: SetAppState
): void {
  setAppState(prev => {
    const newTasks = new Map(prev.tasks)
    const existing = newTasks.get(taskId)

    if (existing) {
      newTasks.set(taskId, { ...existing, ...update })
    }

    return {
      ...prev,
      tasks: newTasks,
    }
  })
}

/**
 * Map 更新：删除条目
 */
function removeTask(
  taskId: string,
  setAppState: SetAppState
): void {
  setAppState(prev => {
    const newTasks = new Map(prev.tasks)
    newTasks.delete(taskId)

    return {
      ...prev,
      tasks: newTasks,
    }
  })
}
```

### 4.3.3 更新辅助库

```typescript
/**
 * 状态更新辅助工具
 */
const StateUpdate = {
  /**
   * 创建简单的字段更新器
   */
  field<K extends keyof AppState>(key: K, value: AppState[K]) {
    return (prev: AppState): AppState => ({
      ...prev,
      [key]: value,
    })
  },

  /**
   * 合并多个更新器
   */
  merge(...updaters: Array<(prev: AppState) => AppState>) {
    return (prev: AppState): AppState =>
      updaters.reduce((acc, updater) => updater(acc), prev)
  },

  /**
   * 条件更新
   */
  when(
    condition: boolean,
    updater: (prev: AppState) => AppState
  ) {
    return (prev: AppState): AppState =>
      condition ? updater(prev) : prev
  },

  /**
   * 批量更新（减少重渲染）
   */
  batch(updates: Partial<AppState>) {
    return (prev: AppState): AppState => ({
      ...prev,
      ...updates,
    })
  },
}

// 使用示例
setAppState(prev =>
  StateUpdate.merge(
    StateUpdate.field('verbose', true),
    StateUpdate.field('spinnerTip', 'Loading...'),
    (p) => ({
      ...p,
      messages: [...p.messages, newMessage],
    })
  )(prev)
)
```

---

## 4.4 上下文隔离

### 4.4.1 为什么需要隔离

```
问题场景：

主会话
  │
  ├── 子 Agent A
  │     │
  │     └── 需要独立的消息历史
  │
  └── 子 Agent B
        │
        └── 需要独立的任务状态

如果没有隔离：
- Agent A 的消息污染主会话
- Agent B 的任务覆盖 Agent A 的任务
- 状态混乱，无法追踪
```

### 4.4.2 上下文设计

```typescript
/**
 * 工具执行上下文
 */
interface ToolUseContext {
  // ========================================
  // 状态访问（只读）
  // ========================================

  /**
   * 获取应用状态
   */
  getAppState(): AppState

  // ========================================
  // 状态更新（受限）
  // ========================================

  /**
   * 更新应用状态
   * 子 Agent 可能被禁止调用
   */
  setAppState: SetAppState

  /**
   * 用于任务管理的状态更新
   * 即使 setAppState 被禁用，这个仍然可用
   */
  setAppStateForTasks?: SetAppState

  // ========================================
  // 消息历史
  // ========================================

  /**
   * 消息列表
   * 子 Agent 有独立的列表
   */
  messages: Message[]

  // ========================================
  // 中止控制
  // ========================================

  /**
   * 中止控制器
   * 每个上下文独立
   */
  abortController: AbortController

  // ========================================
  // 文件缓存
  // ========================================

  /**
   * 文件状态缓存
   * 子 Agent 继承但独立
   */
  readFileState: FileStateCache

  // ========================================
  // 权限
  // ========================================

  /**
   * 工具权限上下文
   */
  toolPermissionContext: ToolPermissionContext

  // ========================================
  // Agent 标识
  // ========================================

  /**
   * Agent ID（仅子 Agent 有）
   */
  agentId?: AgentId

  /**
   * Agent 类型
   */
  agentType?: string
}
```

### 4.4.3 创建子上下文

```typescript
/**
 * 创建子 Agent 上下文
 */
function createSubagentContext(
  parent: ToolUseContext,
  agentId: AgentId,
  agentType: string
): ToolUseContext {
  return {
    // 继承只读能力
    getAppState: parent.getAppState,

    // 禁止修改父状态
    setAppState: () => {
      // 子 Agent 不应该直接修改父状态
    },

    // 保留任务管理能力
    setAppStateForTasks: parent.setAppStateForTasks ?? parent.setAppState,

    // 独立的消息历史
    messages: [],

    // 独立的中止控制
    abortController: new AbortController(),

    // 克隆文件缓存
    readFileState: cloneFileStateCache(parent.readFileState),

    // 继承权限上下文
    toolPermissionContext: parent.toolPermissionContext,

    // 标记 Agent 身份
    agentId,
    agentType,

    // 其他继承
    options: parent.options,
    addNotification: parent.addNotification,
    // ...
  }
}

/**
 * 克隆文件缓存
 */
function cloneFileStateCache(cache: FileStateCache): FileStateCache {
  const newCache = createFileStateCache()
  for (const [key, value] of cache.entries()) {
    newCache.set(key, value)
  }
  return newCache
}
```

### 4.4.4 AsyncLocalStorage 实现

```typescript
import { AsyncLocalStorage } from 'async_hooks'

/**
 * Agent 上下文存储
 */
const agentContextStorage = new AsyncLocalStorage<AgentContext>()

/**
 * Agent 上下文
 */
interface AgentContext {
  agentId: AgentId
  agentType: string
  isSubagent: boolean
  parentAgentId?: AgentId
}

/**
 * 在上下文中运行
 */
function runWithAgentContext<T>(
  context: AgentContext,
  fn: () => T
): T {
  return agentContextStorage.run(context, fn)
}

/**
 * 获取当前上下文
 */
function getAgentContext(): AgentContext | undefined {
  return agentContextStorage.getStore()
}

/**
 * 判断是否为子 Agent
 */
function isSubagent(): boolean {
  return getAgentContext()?.isSubagent ?? false
}

/**
 * 获取当前 Agent ID
 */
function getAgentId(): AgentId | undefined {
  return getAgentContext()?.agentId
}
```

---

## 4.5 状态持久化

### 4.5.1 持久化策略

```
┌─────────────────────────────────────────────────────────────────┐
│                    持久化层次                                    │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Level 1: 会话存储                                              │
│  - 消息历史                                                     │
│  - 任务输出                                                     │
│  - 位置: ~/.claude/session/<id>/                                │
│                                                                 │
│  Level 2: 项目配置                                              │
│  - 权限规则                                                     │
│  - MCP 配置                                                     │
│  - 位置: <project>/.claude/                                     │
│                                                                 │
│  Level 3: 用户配置                                              │
│  - API 密钥                                                     │
│  - 全局设置                                                     │
│  - 位置: ~/.claude/                                             │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 4.5.2 会话存储实现

```typescript
/**
 * 会话存储
 */
class SessionStorage {
  private basePath: string

  constructor(basePath: string = path.join(os.homedir(), '.claude', 'session')) {
    this.basePath = basePath
  }

  /**
   * 保存消息
   */
  async saveMessages(sessionId: string, messages: Message[]): Promise<void> {
    const filePath = this.getMessagesPath(sessionId)
    await fs.ensureDir(path.dirname(filePath))

    // 流式写入，避免内存问题
    const stream = fs.createWriteStream(filePath)

    for (const message of messages) {
      stream.write(JSON.stringify(message) + '\n')
    }

    stream.end()
  }

  /**
   * 加载消息
   */
  async loadMessages(sessionId: string): Promise<Message[]> {
    const filePath = this.getMessagesPath(sessionId)

    if (!await fs.pathExists(filePath)) {
      return []
    }

    const messages: Message[] = []
    const content = await fs.readFile(filePath, 'utf-8')

    for (const line of content.split('\n')) {
      if (line.trim()) {
        messages.push(JSON.parse(line))
      }
    }

    return messages
  }

  /**
   * 保存状态快照
   */
  async saveSnapshot(sessionId: string, state: AppState): Promise<void> {
    const filePath = this.getSnapshotPath(sessionId)
    await fs.writeJson(filePath, {
      timestamp: Date.now(),
      state: this.serializeState(state),
    }, { spaces: 2 })
  }

  /**
   * 加载状态快照
   */
  async loadSnapshot(sessionId: string): Promise<AppState | null> {
    const filePath = this.getSnapshotPath(sessionId)

    if (!await fs.pathExists(filePath)) {
      return null
    }

    const { state } = await fs.readJson(filePath)
    return this.deserializeState(state)
  }

  /**
   * 清理旧会话
   */
  async cleanup(olderThan: Date): Promise<void> {
    const sessions = await fs.readdir(this.basePath)

    for (const session of sessions) {
      const stat = await fs.stat(path.join(this.basePath, session))

      if (stat.mtime < olderThan) {
        await fs.remove(path.join(this.basePath, session))
      }
    }
  }

  private getMessagesPath(sessionId: string): string {
    return path.join(this.basePath, sessionId, 'messages.jsonl')
  }

  private getSnapshotPath(sessionId: string): string {
    return path.join(this.basePath, sessionId, 'snapshot.json')
  }

  private serializeState(state: AppState): SerializedState {
    // 转换 Map 为数组，处理不可序列化字段
    return {
      ...state,
      tasks: Array.from(state.tasks.entries()),
    }
  }

  private deserializeState(serialized: SerializedState): AppState {
    // 恢复 Map，处理不可序列化字段
    return {
      ...serialized,
      tasks: new Map(serialized.tasks),
    } as AppState
  }
}
```

---

## 4.6 状态调试

### 4.6.1 状态变更日志

```typescript
/**
 * 带日志的状态更新器
 */
function createLoggedSetAppState(
  setAppState: SetAppState,
  logger: (message: string) => void
): SetAppState {
  return (updater) => {
    setAppState((prev) => {
      const next = updater(prev)

      // 记录变更
      const changes = diff(prev, next)

      if (Object.keys(changes).length > 0) {
        logger(`State updated: ${JSON.stringify(changes)}`)
      }

      return next
    })
  }
}

/**
 * 简单的 diff 函数
 */
function diff(prev: any, next: any): Record<string, { from: any; to: any }> {
  const result: Record<string, { from: any; to: any }> = {}

  const allKeys = new Set([...Object.keys(prev), ...Object.keys(next)])

  for (const key of allKeys) {
    if (prev[key] !== next[key]) {
      result[key] = {
        from: prev[key],
        to: next[key],
      }
    }
  }

  return result
}
```

### 4.6.2 时间旅行调试

```typescript
/**
 * 状态历史记录器
 */
class StateHistory {
  private history: AppState[] = []
  private maxHistory = 100

  /**
   * 记录状态
   */
  record(state: AppState): void {
    this.history.push(state)

    if (this.history.length > this.maxHistory) {
      this.history.shift()
    }
  }

  /**
   * 回到指定时间点
   */
  goTo(index: number): AppState | null {
    return this.history[index] ?? null
  }

  /**
   * 回到上一步
   */
  back(): AppState | null {
    if (this.history.length < 2) {
      return null
    }

    this.history.pop()
    return this.history[this.history.length - 1] ?? null
  }

  /**
   * 获取历史列表
   */
  getHistory(): AppState[] {
    return [...this.history]
  }
}

/**
 * 带历史的状态管理器
 */
class StateManager {
  private state: AppState
  private listeners: Set<(state: AppState) => void> = new Set()
  private history: StateHistory

  constructor(initialState: AppState) {
    this.state = initialState
    this.history = new StateHistory()
    this.history.record(initialState)
  }

  getState(): AppState {
    return this.state
  }

  setState(updater: (prev: AppState) => AppState): void {
    const next = updater(this.state)
    this.state = next
    this.history.record(next)
    this.notify()
  }

  subscribe(listener: (state: AppState) => void): () => void {
    this.listeners.add(listener)
    return () => this.listeners.delete(listener)
  }

  private notify(): void {
    for (const listener of this.listeners) {
      listener(this.state)
    }
  }
}
```

---

## 4.7 最佳实践

### 4.7.1 状态设计清单

- [ ] 状态是否集中在 AppState？
- [ ] 状态是否不可变？
- [ ] 更新是否使用函数式方式？
- [ ] 子上下文是否正确隔离？
- [ ] 是否有持久化策略？
- [ ] 是否有调试支持？

### 4.7.2 常见错误

```typescript
// ❌ 错误 1：直接修改状态
state.messages.push(newMessage)

// ✅ 正确：创建新状态
setAppState(prev => ({
  ...prev,
  messages: [...prev.messages, newMessage],
}))

// ❌ 错误 2：在子 Agent 中修改父状态
function subagentCode(context: ToolUseContext) {
  context.setAppState(prev => ({ ...prev, someField: 'new' }))
}

// ✅ 正确：子 Agent 通过返回值传递结果
function subagentCode(context: ToolUseContext) {
  // 执行任务
  return { result: '...' }
}

// ❌ 错误 3：状态过于庞大
interface BadAppState {
  allFilesContent: Record<string, string>  // 可能无限增长
}

// ✅ 正确：使用缓存和引用
interface GoodAppState {
  readFileState: FileStateCache  // LRU 缓存
}
```

---

## 4.8 小结

本章详细阐述了状态管理：

1. **状态结构**：AppState 作为唯一数据源
2. **不可变更新**：使用函数式更新，创建新状态
3. **上下文隔离**：子 Agent 有独立但继承的上下文
4. **状态持久化**：分层存储策略
5. **状态调试**：日志和时间旅行

---

**下一章：[第 5 章：任务生命周期](./05-task-lifecycle.md)**