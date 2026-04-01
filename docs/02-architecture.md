# 第 2 章：架构设计原则

> 本章详细阐述智能体系统的分层架构设计，帮助读者理解如何组织复杂系统。

---

## 2.1 为什么架构设计重要

### 2.1.1 复杂性挑战

智能体系统天然具有高复杂性：

| 复杂性来源 | 说明 | 示例 |
|------------|------|------|
| **状态复杂性** | 多种状态需要协调管理 | 消息历史、权限、配置、任务 |
| **交互复杂性** | 多种交互方式并存 | CLI、API、Hooks、Agent 间通信 |
| **扩展复杂性** | 需要支持用户自定义 | 自定义工具、Agent、Hooks |
| **容错复杂性** | 需要优雅处理各种错误 | 网络错误、权限拒绝、用户中断 |

### 2.1.2 架构设计的目标

好的架构设计应该实现：

```
┌─────────────────────────────────────────────────────────────────┐
│                      架构设计目标                                │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  可理解性 ──── 新人能快速理解系统结构                            │
│      │                                                          │
│      ▼                                                          │
│  可测试性 ──── 每个组件可独立测试                                │
│      │                                                          │
│      ▼                                                          │
│  可扩展性 ──── 新功能可轻松添加                                  │
│      │                                                          │
│      ▼                                                          │
│  可维护性 ──── 修改不会引入意外问题                              │
│      │                                                          │
│      ▼                                                          │
│  可靠性 ────── 系统行为可预测                                    │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 2.2 分层架构详解

### 2.2.1 五层架构模型

Claude Code 采用五层架构模型：

```
┌─────────────────────────────────────────────────────────────────┐
│                    Layer 5: Presentation                        │
│                                                                 │
│    职责：用户交互、终端渲染、输入处理                            │
│    组件：CLI、REPL、UI Components                                │
│    特点：面向用户，处理显示和输入                                │
│                                                                 │
├─────────────────────────────────────────────────────────────────┤
│                    Layer 4: Session                             │
│                                                                 │
│    职责：会话生命周期管理、消息流控制                            │
│    组件：QueryEngine、Conversation                               │
│    特点：协调工具执行，管理对话状态                              │
│                                                                 │
├─────────────────────────────────────────────────────────────────┤
│                    Layer 3: Tool                                │
│                                                                 │
│    职责：单一功能执行、工具注册和调用                            │
│    组件：Tool Registry、45+ 独立工具                            │
│    特点：原子操作，可组合                                        │
│                                                                 │
├─────────────────────────────────────────────────────────────────┤
│                    Layer 2: Service                             │
│                                                                 │
│    职责：通用业务能力、跨工具复用                                │
│    组件：Analytics、Auth、Storage、MCP                          │
│    特点：无状态服务，可被多层调用                                │
│                                                                 │
├─────────────────────────────────────────────────────────────────┤
│                    Layer 1: State                               │
│                                                                 │
│    职责：状态存储、上下文管理、缓存                              │
│    组件：AppState Store、File Cache、Context                    │
│    特点：单一数据源，不可变更新                                  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 2.2.2 各层详细说明

#### Layer 1: State（状态层）

**职责：** 管理系统的所有状态数据。

**核心组件：**

```typescript
// AppState - 应用状态
interface AppState {
  messages: Message[]
  tasks: Map<TaskId, TaskState>
  settings: SettingsJson
  toolPermissionContext: ToolPermissionContext
  // ... 其他状态
}

// FileStateCache - 文件缓存
interface FileStateCache {
  get(path: string): CachedFileState | undefined
  set(path: string, state: CachedFileState): void
}

// Context - 执行上下文
interface ToolUseContext {
  getAppState(): AppState
  setAppState(updater: (prev: AppState) => AppState): void
  messages: Message[]
  abortController: AbortController
}
```

**设计原则：**

- 单一数据源：所有状态集中在 AppState
- 不可变更新：通过函数更新，不直接修改
- 隔离访问：通过 Context 暴露有限的访问能力

**代码示例：**

```typescript
// ✅ 正确：通过更新函数修改状态
function addMessage(message: Message, setAppState: SetAppState) {
  setAppState(prev => ({
    ...prev,
    messages: [...prev.messages, message],
  }))
}

// ❌ 错误：直接修改状态
function addMessageBad(message: Message, state: AppState) {
  state.messages.push(message)  // 违反不可变性
}
```

#### Layer 2: Service（服务层）

**职责：** 提供可复用的业务能力。

**核心服务：**

| 服务 | 职责 | 使用者 |
|------|------|--------|
| **Analytics** | 事件日志、遥测数据 | 所有层 |
| **Auth** | 认证、授权、令牌管理 | Session, Tools |
| **Storage** | 文件存储、会话持久化 | Session, Tools |
| **MCP** | 外部工具集成 | Tools |
| **Compact** | 上下文压缩 | Session |
| **Settings** | 配置管理 | 所有层 |

**设计原则：**

- 无状态：服务本身不持有状态
- 单一职责：每个服务做一件事
- 可替换：服务可被实现替换

**代码示例：**

```typescript
// 服务定义
interface AnalyticsService {
  logEvent(eventName: string, metadata: Record<string, unknown>): void
  logEventAsync(eventName: string, metadata: Record<string, unknown>): Promise<void>
}

// 服务实现
class AnalyticsServiceImpl implements AnalyticsService {
  private sink: AnalyticsSink | null = null
  private queue: QueuedEvent[] = []

  attachSink(sink: AnalyticsSink): void {
    this.sink = sink
    this.drainQueue()
  }

  logEvent(eventName: string, metadata: Record<string, unknown>): void {
    if (!this.sink) {
      this.queue.push({ eventName, metadata, async: false })
      return
    }
    this.sink.logEvent(eventName, metadata)
  }

  private drainQueue(): void {
    if (!this.sink) return

    for (const event of this.queue) {
      this.sink.logEvent(event.eventName, event.metadata)
    }
    this.queue = []
  }
}
```

#### Layer 3: Tool（工具层）

**职责：** 实现具体的操作能力。

**工具接口：**

```typescript
interface Tool<Input, Output> {
  // 元数据
  name: string
  aliases?: string[]

  // Schema
  inputSchema: ZodSchema<Input>
  outputSchema?: ZodSchema<Output>

  // 核心方法
  call(input: Input, context: ToolUseContext): Promise<ToolResult<Output>>
  description(input: Input): Promise<string>

  // 安全
  isReadOnly(input: Input): boolean
  isDestructive?(input: Input): boolean
  isConcurrencySafe(input: Input): boolean
  checkPermissions(input: Input, context: ToolUseContext): Promise<PermissionResult>

  // UI
  renderToolUseMessage(input: Input): ReactNode
  renderToolResultMessage(output: Output): ReactNode
}
```

**工具分类：**

```
工具分类
├── 文件操作
│   ├── Read    - 读取文件
│   ├── Write   - 写入文件
│   ├── Edit    - 编辑文件
│   └── Glob    - 搜索文件
├── 代码搜索
│   └── Grep    - 搜索内容
├── 命令执行
│   └── Bash    - 执行 Shell 命令
├── Agent 操作
│   ├── Agent   - 启动子 Agent
│   └── SendMessage - 发送消息
├── 任务管理
│   ├── TaskCreate - 创建任务
│   ├── TaskUpdate - 更新任务
│   └── TaskList   - 列出任务
└── 其他
    ├── WebFetch  - 获取网页
    └── WebSearch - 搜索网络
```

#### Layer 4: Session（会话层）

**职责：** 管理会话生命周期和消息流。

**核心组件：**

```typescript
// QueryEngine - 查询引擎
class QueryEngine {
  private messages: Message[]
  private config: QueryEngineConfig

  // 提交用户消息
  async submitMessage(message: UserMessage): Promise<void>

  // 处理助手响应
  private async processResponse(response: AssistantMessage): Promise<void>

  // 执行工具调用
  private async executeTools(toolCalls: ToolUseBlock[]): Promise<ToolResult[]>
}

// Conversation - 对话管理
interface Conversation {
  id: string
  messages: Message[]
  createdAt: Date
  updatedAt: Date
}
```

**会话生命周期：**

```
┌─────────────┐
│   Created   │ ─── 会话创建
└──────┬──────┘
       │
       ▼
┌─────────────┐
│   Active    │ ─── 接收消息、执行工具
└──────┬──────┘
       │
       ▼
┌─────────────┐
│  Compacting │ ─── 上下文压缩（可选）
└──────┬──────┘
       │
       ▼
┌─────────────┐
│   Ended     │ ─── 会话结束
└─────────────┘
```

#### Layer 5: Presentation（展示层）

**职责：** 处理用户交互和界面渲染。

**核心组件：**

```typescript
// REPL - 交互式命令行
interface REPL {
  // 启动
  start(): Promise<void>

  // 处理输入
  handleInput(input: string): Promise<void>

  // 渲染输出
  renderOutput(message: Message): void
}

// UI Components - UI 组件
interface UIComponents {
  MessageList: React.FC<{ messages: Message[] }>
  ToolUseMessage: React.FC<{ tool: Tool; input: unknown }>
  ToolResultMessage: React.FC<{ tool: Tool; output: unknown }>
  Spinner: React.FC<{ mode: SpinnerMode }>
  PromptInput: React.FC<{ onSubmit: (input: string) => void }>
}
```

### 2.2.3 层间通信

**通信规则：**

```
┌─────────────────────────────────────────────────────────────────┐
│                      层间通信规则                                │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ✅ 允许：上层调用下层                                           │
│     Presentation → Session → Tools → Services → State          │
│                                                                 │
│  ✅ 允许：同层互相调用                                           │
│     Tools ←→ Tools (工具组合)                                   │
│     Services ←→ Services (服务组合)                             │
│                                                                 │
│  ❌ 禁止：下层调用上层                                           │
│     State ❌→ Tools                                             │
│     Services ❌→ Session                                        │
│                                                                 │
│  ✅ 允许：通过事件/回调反向通知                                   │
│     State → (事件) → Presentation                               │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

**代码示例：**

```typescript
// ✅ 正确：上层调用下层
// Presentation 层调用 Session 层
async function handleUserInput(input: string, engine: QueryEngine) {
  const message = createUserMessage({ content: input })
  await engine.submitMessage(message)
}

// ❌ 错误：下层调用上层
// State 层不应该知道 Presentation 层的存在
class BadState {
  updateUI() {
    // 直接操作 UI - 违反分层原则
    renderComponent(<MessageList />)
  }
}

// ✅ 正确：通过回调反向通知
class GoodState {
  private onChange: (() => void) | null = null

  setOnChange(callback: () => void) {
    this.onChange = callback
  }

  update() {
    // ... 状态更新
    this.onChange?.()  // 通知上层
  }
}
```

---

## 2.3 依赖管理

### 2.3.1 依赖方向原则

**核心原则：依赖永远指向更稳定的层。**

```
稳定性：  低 ──────────────────────────────► 高
          │                                   │
          ▼                                   ▼
     Presentation → Session → Tools → Services → State
          │                                   │
          变化频繁                           变化较少
```

**为什么这样设计：**

- State 层最稳定，变化最少
- Presentation 层最不稳定，经常变化
- 依赖指向稳定层，减少修改的影响范围

### 2.3.2 依赖注入

**问题：** 如何在保持分层的同时，让下层获得上层的能力？

**解决方案：** 依赖注入

```typescript
// 定义接口
interface Logger {
  log(message: string): void
}

// 下层依赖接口，不依赖具体实现
class Tool {
  constructor(private logger: Logger) {}

  execute() {
    this.logger.log('Tool executed')
  }
}

// 上层提供实现
class ConsoleLogger implements Logger {
  log(message: string) {
    console.log(message)
  }
}

// 注入依赖
const logger = new ConsoleLogger()
const tool = new Tool(logger)
```

**Claude Code 中的依赖注入：**

```typescript
// Context 就是依赖注入的容器
interface ToolUseContext {
  // 注入的能力
  getAppState: () => AppState
  setAppState: (updater: (prev: AppState) => AppState) => void
  addNotification: (notification: Notification) => void
  // ...
}

// 工具通过 context 获得能力
async function toolCall(input: Input, context: ToolUseContext) {
  // 读取状态
  const state = context.getAppState()

  // 更新状态
  context.setAppState(prev => ({
    ...prev,
    // ...
  }))

  // 发送通知
  context.addNotification({
    type: 'info',
    message: 'Operation completed',
  })
}
```

### 2.3.3 循环依赖问题

**问题：** 循环依赖导致代码难以理解和维护。

```typescript
// ❌ 反模式：循环依赖
// A.ts
import { B } from './B'
export class A {
  b = new B()
}

// B.ts
import { A } from './A'
export class B {
  a = new A()  // 循环依赖！
}
```

**解决方案：**

1. **提取公共模块**

```typescript
// common.ts
export interface IShared {
  // 公共接口
}

// A.ts
import { IShared } from './common'
export class A implements IShared {
  // ...
}

// B.ts
import { IShared } from './common'
export class B {
  constructor(private shared: IShared) {}
}
```

2. **使用事件机制**

```typescript
// A.ts
export class A {
  private listeners: (() => void)[] = []

  onEvent(callback: () => void) {
    this.listeners.push(callback)
  }

  trigger() {
    this.listeners.forEach(cb => cb())
  }
}

// B.ts
import { A } from './A'
export class B {
  constructor(a: A) {
    a.onEvent(() => this.handleEvent())
  }

  handleEvent() {
    // ...
  }
}
```

3. **使用依赖注入**

```typescript
// 容器管理依赖
class Container {
  private a: A
  private b: B

  constructor() {
    this.a = new A()
    this.b = new B(this.a)  // 单向依赖
  }
}
```

---

## 2.4 模块边界设计

### 2.4.1 模块划分原则

**单一职责原则（SRP）：** 一个模块只做一件事。

```
┌─────────────────────────────────────────────────────────────────┐
│                      模块划分示例                                │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ❌ 错误：一个模块做多件事                                       │
│  ┌─────────────────────────────────────┐                        │
│  │         FileManager                 │                        │
│  │  - 读取文件                          │                        │
│  │  - 写入文件                          │                        │
│  │  - 搜索文件                          │                        │
│  │  - 压缩文件                          │                        │
│  │  - 加密文件                          │                        │
│  │  - ...                              │                        │
│  └─────────────────────────────────────┘                        │
│                                                                 │
│  ✅ 正确：每个模块做一件事                                       │
│  ┌────────────┐ ┌────────────┐ ┌────────────┐                   │
│  │ FileReader │ │ FileWriter │ │ FileSearch │                   │
│  │ - 读取     │ │ - 写入     │ │ - 搜索     │                   │
│  │ - 缓存     │ │ - 备份     │ │ - 过滤     │                   │
│  └────────────┘ └────────────┘ └────────────┘                   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 2.4.2 接口隔离原则（ISP）

**原则：** 不应该强迫客户依赖它不使用的方法。

```typescript
// ❌ 错误：胖接口
interface FileOperations {
  read(path: string): string
  write(path: string, content: string): void
  delete(path: string): void
  encrypt(path: string): void
  compress(path: string): void
}

// 问题：只需要读取的模块被迫依赖所有方法
class FileReader {
  constructor(private ops: FileOperations) {}
  // 只用 read，但被迫依赖 write, delete, encrypt, compress
}

// ✅ 正确：接口隔离
interface Reader {
  read(path: string): string
}

interface Writer {
  write(path: string, content: string): void
}

interface Deleter {
  delete(path: string): void
}

// 只需要读取的模块
class FileReader {
  constructor(private reader: Reader) {}
  // 只依赖 read 方法
}

// 需要读写的模块
class FileProcessor {
  constructor(
    private reader: Reader,
    private writer: Writer
  ) {}
  // 只依赖 read 和 write 方法
}
```

### 2.4.3 模块通信边界

**模块间通信应该通过明确的接口：**

```typescript
// 定义模块接口
interface ToolModule {
  getTools(): Tool[]
  executeTool(name: string, input: unknown): Promise<unknown>
}

// 定义模块实现
class FileToolModule implements ToolModule {
  private tools: Map<string, Tool> = new Map()

  constructor() {
    this.tools.set('Read', new ReadTool())
    this.tools.set('Write', new WriteTool())
    this.tools.set('Edit', new EditTool())
  }

  getTools(): Tool[] {
    return Array.from(this.tools.values())
  }

  async executeTool(name: string, input: unknown): Promise<unknown> {
    const tool = this.tools.get(name)
    if (!tool) {
      throw new Error(`Tool ${name} not found`)
    }
    return tool.call(input, this.createContext())
  }

  private createContext(): ToolUseContext {
    // 创建模块内的上下文
  }
}
```

---

## 2.5 架构演进

### 2.5.1 架构演进原则

架构不是一成不变的，需要随着需求变化而演进：

```
阶段 1：单体架构
├── 适合：早期验证、团队小、需求不确定
└── 特点：简单直接、快速迭代

阶段 2：模块化架构
├── 适合：功能增多、团队扩大
└── 特点：模块边界清晰、职责分离

阶段 3：分层架构
├── 适合：复杂度增加、需要扩展性
└── 特点：依赖单向、易于测试

阶段 4：微服务/插件架构
├── 适合：规模很大、需要独立部署
└── 特点：服务独立、灵活扩展
```

### 2.5.2 架构决策记录（ADR）

每个重要的架构决策都应该记录：

```markdown
# ADR-001: 采用五层架构

## 背景
系统复杂度增加，需要清晰的架构边界。

## 决策
采用五层架构：Presentation → Session → Tools → Services → State

## 理由
1. 单向依赖降低复杂度
2. 每层职责清晰
3. 易于测试和维护

## 后果
- 正面：代码更易理解，修改影响范围可控
- 负面：需要更多代码，可能增加性能开销

## 替代方案
- 三层架构：不够清晰
- 微服务：过于复杂
```

---

## 2.6 小结

本章详细阐述了智能体系统的架构设计：

1. **五层架构模型**：State → Services → Tools → Session → Presentation
2. **依赖管理**：单向依赖、依赖注入、避免循环依赖
3. **模块边界**：单一职责、接口隔离、明确边界
4. **架构演进**：从简单到复杂，持续演进

**架构设计的核心思想：**
> 好的架构让简单的事情保持简单，让复杂的事情变得可能。

---

**下一章：[第 3 章：工具系统设计](./03-tool-system.md)**