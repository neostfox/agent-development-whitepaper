# 第 5 章：任务生命周期

> 任务是智能体异步工作的单元，本章详细阐述任务从创建到完成的完整生命周期。

---

## 5.1 任务概述

### 5.1.1 什么是任务

**任务（Task）** 是智能体系统中异步执行的工作单元。任务可以是一个简单的 Shell 命令，也可以是一个复杂的 Agent 执行流程。

```
任务类型示例：

┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│  local_bash     │     │  local_agent    │     │  remote_agent   │
│                 │     │                 │     │                 │
│  $ npm test     │     │  子 Agent 执行   │     │  远程 CCR 执行  │
│  $ git status   │     │  专用 Agent     │     │  分布式任务     │
└─────────────────┘     └─────────────────┘     └─────────────────┘
```

### 5.1.2 为什么需要任务抽象

| 问题 | 解决方案 |
|------|----------|
| 异步执行 | 任务提供异步执行框架 |
| 状态追踪 | 任务有明确的状态机 |
| 资源管理 | 任务有清理机制 |
| 用户通知 | 任务完成时通知用户 |
| 并发控制 | 任务可以并发或串行 |

---

## 5.2 任务状态机

### 5.2.1 状态定义

```typescript
/**
 * 任务状态
 */
type TaskStatus =
  | 'pending'    // 等待执行
  | 'running'    // 正在执行
  | 'completed'  // 成功完成
  | 'failed'     // 执行失败
  | 'killed'     // 被用户终止

/**
 * 是否为终态
 */
function isTerminalTaskStatus(status: TaskStatus): boolean {
  return status === 'completed' || status === 'failed' || status === 'killed'
}
```

### 5.2.2 状态转换图

```
                    ┌──────────┐
         ┌─────────│ pending  │─────────┐
         │         └──────────┘         │
         │              │               │
         │              │ start()       │
         │              ▼               │
         │         ┌──────────┐         │
         │         │ running  │         │
         │         └────┬─────┘         │
         │              │               │
    cancel()    ┌───────┴───────┐   timeout()
    (pending)   │               │   (running)
         │      │               │      │
         │   success()     fail()      │
         │      │               │      │
         │      ▼               ▼      ▼
         │ ┌──────────┐   ┌──────────┐
         │ │completed │   │  failed  │
         │ └──────────┘   └──────────┘
         │      ▲               ▲
         │      │               │
         └──────┴───────────────┘
                    kill()
              (any non-terminal)
```

### 5.2.3 状态转换规则

```typescript
/**
 * 状态转换表
 */
const STATE_TRANSITIONS: Record<TaskStatus, TaskStatus[]> = {
  pending: ['running', 'killed'],
  running: ['completed', 'failed', 'killed'],
  completed: [],  // 终态，不可转换
  failed: [],     // 终态，不可转换
  killed: [],     // 终态，不可转换
}

/**
 * 检查状态转换是否合法
 */
function canTransition(from: TaskStatus, to: TaskStatus): boolean {
  return STATE_TRANSITIONS[from]?.includes(to) ?? false
}

/**
 * 执行状态转换
 */
function transition(
  task: TaskState,
  newStatus: TaskStatus
): TaskState | null {
  if (!canTransition(task.status, newStatus)) {
    console.warn(`Invalid transition: ${task.status} -> ${newStatus}`)
    return null
  }

  return {
    ...task,
    status: newStatus,
    endTime: isTerminalTaskStatus(newStatus) ? Date.now() : undefined,
  }
}
```

---

## 5.3 任务定义

### 5.3.1 任务类型

```typescript
/**
 * 任务类型
 */
type TaskType =
  | 'local_bash'           // 本地 Shell 命令
  | 'local_agent'          // 本地 Agent
  | 'remote_agent'         // 远程 Agent
  | 'in_process_teammate'  // 协作 Agent
  | 'local_workflow'       // 本地工作流
  | 'monitor_mcp'          // MCP 监控
  | 'dream'                // 后台任务

/**
 * 任务类型特性
 */
const TASK_TYPE_FEATURES: Record<TaskType, {
  canRunInBackground: boolean
  supportsProgress: boolean
  needsIsolation: boolean
}> = {
  local_bash: {
    canRunInBackground: true,
    supportsProgress: true,
    needsIsolation: false,
  },
  local_agent: {
    canRunInBackground: true,
    supportsProgress: true,
    needsIsolation: true,
  },
  remote_agent: {
    canRunInBackground: true,
    supportsProgress: true,
    needsIsolation: true,
  },
  in_process_teammate: {
    canRunInBackground: false,
    supportsProgress: true,
    needsIsolation: false,
  },
  // ...
}
```

### 5.3.2 任务状态结构

```typescript
/**
 * 任务状态基类
 */
type TaskStateBase = {
  /** 任务 ID */
  id: string

  /** 任务类型 */
  type: TaskType

  /** 当前状态 */
  status: TaskStatus

  /** 描述 */
  description: string

  /** 关联的工具调用 ID */
  toolUseId?: string

  /** 开始时间 */
  startTime: number

  /** 结束时间 */
  endTime?: number

  /** 暂停时间（累计） */
  totalPausedMs?: number

  /** 输出文件路径 */
  outputFile: string

  /** 输出偏移量 */
  outputOffset: number

  /** 是否已通知用户 */
  notified: boolean
}

/**
 * Shell 任务状态
 */
type LocalShellTaskState = TaskStateBase & {
  type: 'local_bash'
  command: string
  pid?: number
  exitCode?: number
  stdout?: string
  stderr?: string
}

/**
 * Agent 任务状态
 */
type LocalAgentTaskState = TaskStateBase & {
  type: 'local_agent'
  agentType: string
  prompt: string
  model: string
  tokenUsage?: Usage
}
```

### 5.3.3 任务接口

```typescript
/**
 * 任务接口
 */
interface Task {
  /** 任务名称 */
  name: string

  /** 任务类型 */
  type: TaskType

  /**
   * 终止任务
   */
  kill(taskId: string, setAppState: SetAppState): Promise<void>
}

/**
 * 任务句柄
 */
type TaskHandle = {
  taskId: string
  cleanup?: () => void
}
```

---

## 5.4 任务 ID 生成

### 5.4.1 ID 设计

```typescript
/**
 * 任务 ID 前缀
 *
 * 前缀帮助快速识别任务类型
 */
const TASK_ID_PREFIXES: Record<TaskType, string> = {
  local_bash: 'b',
  local_agent: 'a',
  remote_agent: 'r',
  in_process_teammate: 't',
  local_workflow: 'w',
  monitor_mcp: 'm',
  dream: 'd',
}

/**
 * 安全字母表
 *
 * 使用小写字母和数字，避免大小写混淆
 * 36^8 ≈ 2.8 万亿种组合，足以抵抗暴力攻击
 */
const TASK_ID_ALPHABET = '0123456789abcdefghijklmnopqrstuvwxyz'
```

### 5.4.2 ID 生成器

```typescript
import { randomBytes } from 'crypto'

/**
 * 生成任务 ID
 *
 * 格式: <类型前缀><8位随机字符>
 * 示例: b3k7m2p9, a1b2c3d4
 */
function generateTaskId(type: TaskType): string {
  const prefix = TASK_ID_PREFIXES[type] ?? 'x'
  const bytes = randomBytes(8)
  let id = prefix

  for (let i = 0; i < 8; i++) {
    id += TASK_ID_ALPHABET[bytes[i]! % TASK_ID_ALPHABET.length]
  }

  return id
}

// 示例输出
// generateTaskId('local_bash')    → 'b3k7m2p9'
// generateTaskId('local_agent')   → 'a1b2c3d4'
// generateTaskId('remote_agent')  → 'r9x8y7z6'
```

### 5.4.3 ID 解析

```typescript
/**
 * 从任务 ID 解析类型
 */
function getTaskTypeFromId(taskId: string): TaskType | null {
  const prefix = taskId[0]

  for (const [type, p] of Object.entries(TASK_ID_PREFIXES)) {
    if (p === prefix) {
      return type as TaskType
    }
  }

  return null
}

/**
 * 验证任务 ID 格式
 */
function isValidTaskId(taskId: string): boolean {
  if (taskId.length !== 9) return false

  const prefix = taskId[0]
  const suffix = taskId.slice(1)

  // 检查前缀是否有效
  if (!Object.values(TASK_ID_PREFIXES).includes(prefix)) {
    return false
  }

  // 检查后缀是否只包含安全字符
  for (const char of suffix) {
    if (!TASK_ID_ALPHABET.includes(char)) {
      return false
    }
  }

  return true
}
```

---

## 5.5 任务输出管理

### 5.5.1 输出持久化

```typescript
/**
 * 任务输出目录
 */
const TASK_OUTPUT_DIR = '.claude/task-outputs/'

/**
 * 获取任务输出文件路径
 */
function getTaskOutputPath(taskId: string): string {
  return path.join(TASK_OUTPUT_DIR, `${taskId}.jsonl`)
}

/**
 * 写入任务输出
 */
async function writeTaskOutput(
  taskId: string,
  output: unknown
): Promise<void> {
  const filePath = getTaskOutputPath(taskId)
  await fs.ensureDir(path.dirname(filePath))

  // 追加写入
  await fs.appendFile(filePath, JSON.stringify(output) + '\n')
}

/**
 * 读取任务输出
 */
async function readTaskOutput(
  taskId: string,
  offset: number = 0
): Promise<unknown[]> {
  const filePath = getTaskOutputPath(taskId)

  if (!await fs.pathExists(filePath)) {
    return []
  }

  const content = await fs.readFile(filePath, 'utf-8')
  const lines = content.split('\n').filter(Boolean)

  return lines.slice(offset).map(line => JSON.parse(line))
}
```

### 5.5.2 输出截断

```typescript
/**
 * 最大输出大小
 */
const MAX_OUTPUT_SIZE = 100_000  // 字符数

/**
 * 处理大输出
 */
async function handleLargeOutput(
  taskId: string,
  output: string
): Promise<{ type: 'inline' | 'file'; content: string; path?: string }> {
  if (output.length <= MAX_OUTPUT_SIZE) {
    return { type: 'inline', content: output }
  }

  // 写入文件
  const filePath = getTaskOutputPath(taskId)
  await fs.writeFile(filePath, output)

  // 返回预览
  return {
    type: 'file',
    content: output.slice(0, 1000) + '\n... (truncated)',
    path: filePath,
  }
}
```

---

## 5.6 任务生命周期管理

### 5.6.1 创建任务

```typescript
/**
 * 创建任务状态
 */
function createTaskStateBase(
  id: string,
  type: TaskType,
  description: string,
  toolUseId?: string
): TaskStateBase {
  return {
    id,
    type,
    status: 'pending',
    description,
    toolUseId,
    startTime: Date.now(),
    outputFile: getTaskOutputPath(id),
    outputOffset: 0,
    notified: false,
  }
}

/**
 * 注册任务
 */
function registerTask(
  task: TaskState,
  setAppState: SetAppState
): void {
  setAppState(prev => {
    const newTasks = new Map(prev.tasks)
    newTasks.set(task.id, task)

    return {
      ...prev,
      tasks: newTasks,
    }
  })
}
```

### 5.6.2 启动任务

```typescript
/**
 * 启动任务
 */
function startTask(
  taskId: string,
  setAppState: SetAppState
): boolean {
  let success = false

  setAppState(prev => {
    const task = prev.tasks.get(taskId)
    if (!task || !canTransition(task.status, 'running')) {
      return prev
    }

    const newTasks = new Map(prev.tasks)
    newTasks.set(taskId, {
      ...task,
      status: 'running',
    })

    success = true
    return { ...prev, tasks: newTasks }
  })

  return success
}
```

### 5.6.3 完成任务

```typescript
/**
 * 完成任务（成功）
 */
function completeTask(
  taskId: string,
  result: unknown,
  setAppState: SetAppState
): void {
  setAppState(prev => {
    const task = prev.tasks.get(taskId)
    if (!task || !canTransition(task.status, 'completed')) {
      return prev
    }

    const newTasks = new Map(prev.tasks)
    newTasks.set(taskId, {
      ...task,
      status: 'completed',
      endTime: Date.now(),
    })

    return { ...prev, tasks: newTasks }
  })
}

/**
 * 失败任务
 */
function failTask(
  taskId: string,
  error: Error,
  setAppState: SetAppState
): void {
  setAppState(prev => {
    const task = prev.tasks.get(taskId)
    if (!task || !canTransition(task.status, 'failed')) {
      return prev
    }

    const newTasks = new Map(prev.tasks)
    newTasks.set(taskId, {
      ...task,
      status: 'failed',
      endTime: Date.now(),
      error: error.message,
    })

    return { ...prev, tasks: newTasks }
  })
}
```

### 5.6.4 终止任务

```typescript
/**
 * 终止任务
 */
async function killTask(
  taskId: string,
  setAppState: SetAppState
): Promise<void> {
  const task = getTask(taskId)

  if (!task || isTerminalTaskStatus(task.status)) {
    return
  }

  // 执行类型特定的清理
  const taskHandler = getTaskHandler(task.type)
  await taskHandler.kill(taskId, setAppState)

  // 更新状态
  setAppState(prev => {
    const newTasks = new Map(prev.tasks)
    newTasks.set(taskId, {
      ...prev.tasks.get(taskId)!,
      status: 'killed',
      endTime: Date.now(),
    })

    return { ...prev, tasks: newTasks }
  })
}
```

### 5.6.5 清理任务

```typescript
/**
 * 清理已完成的任务
 */
function cleanupCompletedTasks(
  setAppState: SetAppState,
  maxAge: number = 24 * 60 * 60 * 1000  // 24 小时
): void {
  const now = Date.now()

  setAppState(prev => {
    const newTasks = new Map(prev.tasks)

    for (const [id, task] of newTasks) {
      if (
        isTerminalTaskStatus(task.status) &&
        task.endTime &&
        now - task.endTime > maxAge
      ) {
        newTasks.delete(id)

        // 删除输出文件
        fs.remove(task.outputFile).catch(() => {})
      }
    }

    return { ...prev, tasks: newTasks }
  })
}
```

---

## 5.7 任务进度追踪

### 5.7.1 进度更新

```typescript
/**
 * 进度数据类型
 */
type TaskProgress = {
  type: 'progress'
  message: string
  percentage?: number
  timestamp: number
}

/**
 * 创建进度追踪器
 */
function createProgressTracker(
  taskId: string,
  setAppState: SetAppState
) {
  let lastUpdate = 0

  return {
    update(progress: Partial<TaskProgress>): void {
      const now = Date.now()

      // 节流：最多每 100ms 更新一次
      if (now - lastUpdate < 100) {
        return
      }

      lastUpdate = now

      // 发送进度事件
      writeTaskOutput(taskId, {
        type: 'progress',
        timestamp: now,
        ...progress,
      })
    },

    complete(): void {
      this.update({ type: 'progress', message: 'Completed' })
    },
  }
}
```

### 5.7.2 进度通知

```typescript
/**
 * 进度通知
 */
interface ProgressNotification {
  taskId: string
  type: 'started' | 'progress' | 'completed' | 'failed'
  message?: string
  percentage?: number
}

/**
 * 通知进度更新
 */
function notifyProgress(
  taskId: string,
  progress: ProgressNotification,
  addNotification: (notif: Notification) => void
): void {
  addNotification({
    type: 'task_progress',
    taskId,
    data: progress,
    timestamp: Date.now(),
  })
}
```

---

## 5.8 最佳实践

### 5.8.1 任务设计清单

- [ ] 任务是否有明确的类型？
- [ ] 状态转换是否符合规则？
- [ ] 是否有超时机制？
- [ ] 是否有清理机制？
- [ ] 进度更新是否节流？
- [ ] 输出是否持久化？

### 5.8.2 常见错误

```typescript
// ❌ 错误 1：忘记清理任务
async function runTask() {
  const task = createTask()
  // 执行后没有清理
}

// ✅ 正确：注册清理函数
async function runTask() {
  const task = createTask()
  try {
    await execute(task)
  } finally {
    cleanupTask(task.id)
  }
}

// ❌ 错误 2：无限期运行的任务
async function runTask() {
  await longRunningOperation()  // 没有超时
}

// ✅ 正确：设置超时
async function runTask() {
  await Promise.race([
    longRunningOperation(),
    sleep(30000).then(() => { throw new TimeoutError() })
  ])
}
```

---

## 5.9 小结

本章详细阐述了任务生命周期：

1. **状态机**：pending → running → completed/failed/killed
2. **任务类型**：local_bash, local_agent, remote_agent 等
3. **ID 生成**：带前缀的安全随机 ID
4. **输出管理**：持久化和截断策略
5. **生命周期管理**：创建、启动、完成、终止、清理

---

**下一章：[第 6 章：权限系统](./06-permission-system.md)**