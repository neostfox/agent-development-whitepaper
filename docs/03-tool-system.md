# 第 3 章：工具系统设计

> 工具是智能体的"手和脚"，本章详细阐述如何设计一个可扩展、安全、易用的工具系统。

---

## 3.1 工具系统概述

### 3.1.1 什么是工具

在智能体系统中，**工具（Tool）** 是智能体可以调用的原子操作单元。每个工具实现一个具体的能力：

| 工具 | 能力 | 输入 | 输出 |
|------|------|------|------|
| Read | 读取文件 | 文件路径 | 文件内容 |
| Write | 写入文件 | 路径+内容 | 成功/失败 |
| Edit | 编辑文件 | 路径+旧内容+新内容 | 成功/失败 |
| Bash | 执行命令 | 命令字符串 | 命令输出 |
| Glob | 搜索文件 | 模式 | 文件列表 |

### 3.1.2 工具系统的重要性

工具系统是智能体能力的边界：

```
┌─────────────────────────────────────────────────────────────────┐
│                     工具系统的作用                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  1. 能力边界 ─── 定义智能体能做什么、不能做什么                   │
│                                                                 │
│  2. 安全边界 ─── 通过权限控制保护系统和数据                      │
│                                                                 │
│  3. 扩展机制 ─── 通过添加工具扩展智能体能力                      │
│                                                                 │
│  4. 抽象层 ───── 隐藏实现细节，提供统一接口                      │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 3.1.3 工具系统的设计目标

| 目标 | 说明 | 实现方式 |
|------|------|----------|
| **统一接口** | 所有工具有一致的调用方式 | Tool 接口定义 |
| **类型安全** | 输入输出有类型检查 | Zod Schema |
| **安全可控** | 危险操作需要确认 | 权限检查机制 |
| **可组合** | 工具可以组合使用 | 并发/串行执行 |
| **可扩展** | 容易添加新工具 | 插件机制 |
| **可观测** | 工具调用可追踪 | 日志和遥测 |

---

## 3.2 Tool 接口定义

### 3.2.1 完整接口

```typescript
/**
 * 工具接口 - 所有工具必须实现
 *
 * @typeParam Input - 输入类型，由 Zod Schema 推导
 * @typeParam Output - 输出类型
 * @typeParam Progress - 进度数据类型
 */
interface Tool<
  Input extends AnyObject = AnyObject,
  Output = unknown,
  Progress extends ToolProgressData = ToolProgressData
> {
  // ========================================
  // 元数据
  // ========================================

  /**
   * 工具名称
   * 必须唯一，用于工具查找和日志记录
   */
  name: string

  /**
   * 工具别名
   * 用于向后兼容，当工具重命名时保留旧名称
   */
  aliases?: string[]

  /**
   * 搜索提示
   * 用于 ToolSearch 工具的关键词匹配，3-10 个单词
   */
  searchHint?: string

  // ========================================
  // Schema 定义
  // ========================================

  /**
   * 输入 Schema
   * 使用 Zod 定义，自动验证和类型推导
   */
  inputSchema: Input

  /**
   * 输出 Schema（可选）
   * 用于输出验证
   */
  outputSchema?: z.ZodType<Output>

  /**
   * JSON Schema 格式（可选）
   * 用于 MCP 工具，直接传递 JSON Schema
   */
  inputJSONSchema?: ToolInputJSONSchema

  // ========================================
  // 核心方法
  // ========================================

  /**
   * 执行工具
   *
   * @param input - 工具输入
   * @param context - 执行上下文
   * @param canUseTool - 权限检查函数
   * @param parentMessage - 父消息
   * @param onProgress - 进度回调
   * @returns 工具结果
   */
  call(
    input: z.infer<Input>,
    context: ToolUseContext,
    canUseTool: CanUseToolFn,
    parentMessage: AssistantMessage,
    onProgress?: ToolCallProgress<Progress>
  ): Promise<ToolResult<Output>>

  /**
   * 获取工具描述
   * 用于系统提示中展示工具用途
   */
  description(
    input: z.infer<Input>,
    options: DescriptionOptions
  ): Promise<string>

  /**
   * 用户可见名称
   * 用于 UI 展示
   */
  userFacingName(input: Partial<z.infer<Input>>): string

  // ========================================
  // 安全相关
  // ========================================

  /**
   * 工具是否启用
   */
  isEnabled(): boolean

  /**
   * 是否只读操作
   * 只读操作可以安全并发
   */
  isReadOnly(input: z.infer<Input>): boolean

  /**
   * 是否破坏性操作
   * 破坏性操作需要额外确认
   */
  isDestructive?(input: z.infer<Input>): boolean

  /**
   * 是否并发安全
   * 并发安全的工具可以并行执行
   */
  isConcurrencySafe(input: z.infer<Input>): boolean

  /**
   * 权限检查
   * 返回允许、拒绝或需要确认
   */
  checkPermissions(
    input: z.infer<Input>,
    context: ToolUseContext
  ): Promise<PermissionResult>

  /**
   * 输入验证
   * 在权限检查之前执行，验证输入格式
   */
  validateInput?(
    input: z.infer<Input>,
    context: ToolUseContext
  ): Promise<ValidationResult>

  /**
   * 获取操作路径
   * 用于权限规则匹配
   */
  getPath?(input: z.infer<Input>): string

  // ========================================
  // UI 渲染
  // ========================================

  /**
   * 渲染工具调用消息
   */
  renderToolUseMessage(
    input: Partial<z.infer<Input>>,
    options: RenderOptions
  ): React.ReactNode

  /**
   * 渲染工具结果消息
   */
  renderToolResultMessage?(
    content: Output,
    progressMessages: ProgressMessage<Progress>[],
    options: RenderOptions
  ): React.ReactNode

  /**
   * 渲染进度消息
   */
  renderToolUseProgressMessage?(
    progressMessages: ProgressMessage<Progress>[],
    options: RenderOptions
  ): React.ReactNode

  /**
   * 渲染错误消息
   */
  renderToolUseErrorMessage?(
    result: ToolResultBlockParam['content'],
    options: RenderOptions
  ): React.ReactNode

  /**
   * 渲染拒绝消息
   */
  renderToolUseRejectedMessage?(
    input: z.infer<Input>,
    options: RenderOptions
  ): React.ReactNode

  // ========================================
  // 结果处理
  // ========================================

  /**
   * 将工具结果转换为 API 格式
   */
  mapToolResultToToolResultBlockParam(
    content: Output,
    toolUseID: string
  ): ToolResultBlockParam

  /**
   * 最大结果大小（字符数）
   * 超过此大小的结果会被持久化到文件
   */
  maxResultSizeChars: number

  // ========================================
  // 其他
  // ========================================

  /**
   * 中断行为
   * 用户发送新消息时，当前工具如何处理
   */
  interruptBehavior?(): 'cancel' | 'block'

  /**
   * 是否 MCP 工具
   */
  isMcp?: boolean

  /**
   * 是否延迟加载
   */
  readonly shouldDefer?: boolean

  /**
   * 是否始终加载
   */
  readonly alwaysLoad?: boolean
}
```

### 3.2.2 关键类型定义

```typescript
/**
 * 工具结果
 */
type ToolResult<T> = {
  data: T

  // 额外消息
  newMessages?: Message[]

  // 上下文修改器
  contextModifier?: (context: ToolUseContext) => ToolUseContext

  // MCP 元数据
  mcpMeta?: {
    _meta?: Record<string, unknown>
    structuredContent?: Record<string, unknown>
  }
}

/**
 * 权限结果
 */
type PermissionResult =
  | { behavior: 'allow'; updatedInput?: unknown }
  | { behavior: 'deny'; reason: string }
  | { behavior: 'ask'; message: string }

/**
 * 验证结果
 */
type ValidationResult =
  | { result: true }
  | { result: false; message: string; errorCode: number }

/**
 * 工具执行上下文
 */
interface ToolUseContext {
  // 状态访问
  getAppState(): AppState
  setAppState(updater: (prev: AppState) => AppState): void

  // 消息
  messages: Message[]

  // 中止控制
  abortController: AbortController

  // 文件缓存
  readFileState: FileStateCache

  // 权限上下文
  toolPermissionContext: ToolPermissionContext

  // 工具配置
  options: {
    commands: Command[]
    tools: Tools
    mcpClients: MCPServerConnection[]
    agentDefinitions: AgentDefinitionsResult
    // ...
  }

  // UI 回调
  setToolJSX?: SetToolJSXFn
  addNotification?: (notification: Notification) => void
}
```

---

## 3.3 工具构建器模式

### 3.3.1 为什么需要构建器

直接实现 Tool 接口有几个问题：

1. **容易遗漏方法**：接口方法多，容易忘记实现
2. **默认值不一致**：不同工具的默认值可能不同
3. **代码重复**：相同的安全默认值重复编写

构建器模式解决这些问题：

```typescript
// ❌ 直接实现接口：容易遗漏
const MyTool: Tool = {
  name: 'my_tool',
  inputSchema: z.object({}),
  // 忘记实现 isReadOnly, checkPermissions 等
  // 导致安全问题
}

// ✅ 使用构建器：安全默认值
const MyTool = buildTool({
  name: 'my_tool',
  inputSchema: z.object({}),
  // buildTool 自动填充安全默认值
})
```

### 3.3.2 构建器实现

```typescript
/**
 * 工具默认值
 */
const TOOL_DEFAULTS = {
  // 默认启用
  isEnabled: () => true,

  // 默认不是只读
  isReadOnly: () => false,

  // 默认不是破坏性
  isDestructive: () => false,

  // 默认不安全并发
  isConcurrencySafe: () => false,

  // 默认允许（由权限系统处理）
  checkPermissions: async (input: unknown) => ({
    behavior: 'allow',
    updatedInput: input,
  }),

  // 默认跳过分类器
  toAutoClassifierInput: () => '',

  // 默认使用工具名
  userFacingName: () => '',
}

/**
 * 可默认的方法
 */
type DefaultableToolKeys =
  | 'isEnabled'
  | 'isConcurrencySafe'
  | 'isReadOnly'
  | 'isDestructive'
  | 'checkPermissions'
  | 'toAutoClassifierInput'
  | 'userFacingName'

/**
 * 工具定义（部分方法可选）
 */
type ToolDef<Input, Output, Progress> =
  Omit<Tool<Input, Output, Progress>, DefaultableToolKeys> &
  Partial<Pick<Tool<Input, Output, Progress>, DefaultableToolKeys>>

/**
 * 构建工具
 */
function buildTool<Input, Output, Progress>(
  def: ToolDef<Input, Output, Progress>
): Tool<Input, Output, Progress> {
  return {
    ...TOOL_DEFAULTS,
    userFacingName: () => def.name,
    ...def,
  }
}
```

### 3.3.3 使用示例

```typescript
/**
 * 示例：文件读取工具
 */
const FileReadTool = buildTool({
  // === 元数据 ===
  name: 'Read',
  aliases: ['read', 'cat'],
  searchHint: 'Read file contents with line range support',

  // === Schema ===
  inputSchema: z.object({
    file_path: z.string().describe('The absolute path to the file to read'),
    offset: z.number().optional().describe('The line number to start reading from'),
    limit: z.number().optional().describe('The number of lines to read'),
  }),

  // === 配置 ===
  maxResultSizeChars: Infinity,  // Read 工具不持久化结果

  // === 核心方法 ===
  async call(input, context, canUseTool, parentMessage, onProgress) {
    // 1. 权限检查
    const permission = await canUseTool(input, context)
    if (permission.behavior === 'deny') {
      throw new PermissionDeniedError(permission.reason)
    }

    // 2. 执行读取
    const content = await readFile(input.file_path, {
      offset: input.offset,
      limit: input.limit,
    })

    // 3. 返回结果
    return {
      data: {
        path: input.file_path,
        content,
        lines: content.split('\n').length,
      },
    }
  },

  async description(input) {
    let desc = `Read the contents of ${input.file_path}`
    if (input.offset || input.limit) {
      desc += ` (lines ${input.offset ?? 1}-${(input.offset ?? 1) + (input.limit ?? 'end')})`
    }
    return desc
  },

  // === 安全相关 ===
  isReadOnly: () => true,  // 读取是只读操作
  isConcurrencySafe: () => true,  // 可以安全并发读取

  async checkPermissions(input, context) {
    // 路径检查
    if (!path.isAbsolute(input.file_path)) {
      return {
        behavior: 'deny',
        reason: 'Must use absolute path',
      }
    }

    // 权限规则匹配
    const { toolPermissionContext } = context
    // ... 匹配逻辑

    return { behavior: 'allow' }
  },

  getPath(input) {
    return input.file_path
  },

  // === UI 渲染 ===
  renderToolUseMessage(input) {
    return `Read ${input.file_path}`
  },

  renderToolResultMessage(content) {
    return (
      <FileContentDisplay
        path={content.path}
        content={content.content}
        lines={content.lines}
      />
    )
  },

  // === 结果处理 ===
  mapToolResultToToolResultBlockParam(content, toolUseID) {
    return {
      type: 'tool_result',
      tool_use_id: toolUseID,
      content: content.content,
    }
  },
})
```

---

## 3.4 工具分类与设计

### 3.4.1 按操作类型分类

```
工具分类
│
├── 只读工具（ReadOnly = true）
│   ├── Read ──── 读取文件内容
│   ├── Glob ──── 搜索文件
│   ├── Grep ──── 搜索内容
│   ├── WebFetch - 获取网页
│   └── WebSearch - 搜索网络
│
├── 写入工具（ReadOnly = false, Destructive = false）
│   ├── Write ─── 写入新文件
│   └── TaskCreate - 创建任务
│
├── 编辑工具（ReadOnly = false, Destructive = true）
│   ├── Edit ──── 编辑文件
│   ├── Bash ──── 执行命令（可能破坏性）
│   └── Bash(rm) - 删除文件
│
└── 管理工具
    ├── Agent ───── 启动子 Agent
    ├── TaskUpdate - 更新任务
    └── TaskStop ── 停止任务
```

### 3.4.2 按并发安全性分类

```typescript
/**
 * 并发安全的工具
 * 可以并行执行，不会产生竞争条件
 */
const CONCURRENCY_SAFE_TOOLS = [
  'Read',      // 读取不修改状态
  'Glob',      // 搜索不修改状态
  'Grep',      // 搜索不修改状态
  'WebFetch',  // HTTP 请求独立
  'WebSearch', // 搜索独立
]

/**
 * 并发不安全的工具
 * 需要串行执行，可能产生竞争条件
 */
const CONCURRENCY_UNSAFE_TOOLS = [
  'Write',     // 多个写入可能冲突
  'Edit',      // 编辑依赖文件状态
  'Bash',      // 命令执行可能相互影响
  'Agent',     // Agent 执行复杂
]
```

### 3.4.3 工具设计模式

#### 模式 1：简单工具

适用于单一、原子操作：

```typescript
const GlobTool = buildTool({
  name: 'Glob',
  inputSchema: z.object({
    pattern: z.string(),
    path: z.string().optional(),
  }),

  async call(input) {
    const files = await glob(input.pattern, { cwd: input.path })
    return { data: { files } }
  },

  isReadOnly: () => true,
  isConcurrencySafe: () => true,
})
```

#### 模式 2：有状态工具

适用于需要追踪状态的操作：

```typescript
const BashTool = buildTool({
  name: 'Bash',
  inputSchema: z.object({
    command: z.string(),
    timeout: z.number().optional(),
  }),

  async call(input, context) {
    // 创建任务追踪
    const taskId = generateTaskId('local_bash')

    context.setAppState(prev => ({
      ...prev,
      tasks: new Map(prev.tasks).set(taskId, {
        id: taskId,
        type: 'local_bash',
        status: 'running',
        command: input.command,
      }),
    }))

    try {
      const result = await executeCommand(input.command, input.timeout)

      context.setAppState(prev => ({
        ...prev,
        tasks: new Map(prev.tasks).set(taskId, {
          ...prev.tasks.get(taskId)!,
          status: 'completed',
          result,
        }),
      }))

      return { data: result }
    } catch (error) {
      context.setAppState(prev => ({
        ...prev,
        tasks: new Map(prev.tasks).set(taskId, {
          ...prev.tasks.get(taskId)!,
          status: 'failed',
          error: String(error),
        }),
      }))

      throw error
    }
  },

  isReadOnly: (input) => isReadOnlyCommand(input.command),
  isDestructive: (input) => isDestructiveCommand(input.command),
  isConcurrencySafe: () => false,
})
```

#### 模式 3：组合工具

适用于需要组合多个操作的场景：

```typescript
const EditTool = buildTool({
  name: 'Edit',
  inputSchema: z.object({
    file_path: z.string(),
    old_string: z.string(),
    new_string: z.string(),
  }),

  async call(input, context, canUseTool) {
    // 1. 读取文件
    const readResult = await FileReadTool.call(
      { file_path: input.file_path },
      context,
      canUseTool
    )

    // 2. 验证 old_string 存在
    if (!readResult.data.content.includes(input.old_string)) {
      throw new Error('old_string not found in file')
    }

    // 3. 替换内容
    const newContent = readResult.data.content.replace(
      input.old_string,
      input.new_string
    )

    // 4. 写入文件
    await writeFile(input.file_path, newContent)

    return {
      data: {
        path: input.file_path,
        replaced: input.old_string.length,
      },
    }
  },

  isReadOnly: () => false,
  isDestructive: () => true,
  isConcurrencySafe: () => false,
})
```

#### 模式 4：代理工具

适用于转发到其他系统的场景：

```typescript
const MCPTool = buildTool({
  name: 'mcp__server__tool',
  isMcp: true,

  async call(input, context) {
    // 转发到 MCP 服务器
    const client = getMcpClient(this.mcpInfo.serverName)

    const result = await client.callTool({
      name: this.mcpInfo.toolName,
      arguments: input,
    })

    return {
      data: result.content,
      mcpMeta: {
        _meta: result._meta,
        structuredContent: result.structuredContent,
      },
    }
  },
})
```

---

## 3.5 工具注册与发现

### 3.5.1 工具注册表

```typescript
/**
 * 工具注册表
 */
class ToolRegistry {
  private tools: Map<string, Tool> = new Map()

  /**
   * 注册工具
   */
  register(tool: Tool): void {
    if (this.tools.has(tool.name)) {
      console.warn(`Tool ${tool.name} already registered, overwriting`)
    }

    this.tools.set(tool.name, tool)

    // 注册别名
    for (const alias of tool.aliases ?? []) {
      this.tools.set(alias, tool)
    }
  }

  /**
   * 获取工具
   */
  get(name: string): Tool | undefined {
    return this.tools.get(name)
  }

  /**
   * 列出所有工具
   */
  list(): Tool[] {
    const seen = new Set<string>()
    const result: Tool[] = []

    for (const tool of this.tools.values()) {
      if (!seen.has(tool.name)) {
        seen.add(tool.name)
        result.push(tool)
      }
    }

    return result
  }

  /**
   * 按条件过滤
   */
  filter(predicate: (tool: Tool) => boolean): Tool[] {
    return this.list().filter(predicate)
  }
}
```

### 3.5.2 工具发现

```typescript
/**
 * 根据名称查找工具
 */
function findToolByName(tools: Tools, name: string): Tool | undefined {
  return tools.find(tool =>
    tool.name === name ||
    (tool.aliases?.includes(name) ?? false)
  )
}

/**
 * 根据能力查找工具
 */
function findToolsByCapability(
  tools: Tools,
  capability: 'read' | 'write' | 'execute' | 'search'
): Tool[] {
  return tools.filter(tool => {
    switch (capability) {
      case 'read':
        return tool.isReadOnly({} as any)
      case 'write':
        return !tool.isReadOnly({} as any)
      case 'execute':
        return tool.name === 'Bash'
      case 'search':
        return ['Glob', 'Grep'].includes(tool.name)
    }
  })
}
```

---

## 3.6 工具执行流程

### 3.6.1 完整执行流程

```
用户请求
    │
    ▼
┌─────────────────────────────────────────────────────────────────┐
│ Step 1: 解析工具调用                                            │
│ - 从助手消息中提取 tool_use 块                                  │
│ - 解析工具名称和输入参数                                        │
└─────────────────────────────────────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────────────────────────────────────┐
│ Step 2: 查找工具                                                │
│ - 在注册表中查找工具                                            │
│ - 检查工具是否启用                                              │
└─────────────────────────────────────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────────────────────────────────────┐
│ Step 3: 输入验证                                                │
│ - 使用 Zod Schema 验证输入格式                                  │
│ - 调用 validateInput() 进行业务验证                             │
└─────────────────────────────────────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────────────────────────────────────┐
│ Step 4: 权限检查                                                │
│ - 匹配权限规则                                                  │
│ - 执行 PreToolUse Hooks                                         │
│ - 必要时显示确认对话框                                          │
└─────────────────────────────────────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────────────────────────────────────┐
│ Step 5: 执行工具                                                │
│ - 调用 tool.call()                                              │
│ - 发送进度更新                                                  │
│ - 处理中断                                                      │
└─────────────────────────────────────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────────────────────────────────────┐
│ Step 6: 结果处理                                                │
│ - 检查结果大小，必要时持久化                                    │
│ - 转换为 API 格式                                               │
│ - 执行 PostToolUse Hooks                                        │
└─────────────────────────────────────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────────────────────────────────────┐
│ Step 7: 返回结果                                                │
│ - 构造 tool_result 消息                                         │
│ - 添加到消息历史                                                │
└─────────────────────────────────────────────────────────────────┘
```

### 3.6.2 执行器实现

```typescript
/**
 * 工具执行器
 */
class ToolExecutor {
  /**
   * 执行工具调用
   */
  async execute(
    toolCall: ToolUseBlock,
    context: ToolUseContext
  ): Promise<ToolResultBlockParam> {
    const tool = findToolByName(context.options.tools, toolCall.name)

    if (!tool) {
      return this.createErrorResult(
        toolCall.id,
        `Tool ${toolCall.name} not found`
      )
    }

    try {
      // Step 3: 输入验证
      const input = this.validateInput(tool, toolCall.input)

      // Step 4: 权限检查
      const permission = await this.checkPermissions(tool, input, context)
      if (permission.behavior === 'deny') {
        return this.createErrorResult(
          toolCall.id,
          `Permission denied: ${permission.reason}`
        )
      }

      // Step 5: 执行工具
      const result = await this.executeWithProgress(
        tool,
        input,
        context,
        toolCall
      )

      // Step 6: 结果处理
      return this.processResult(tool, result, toolCall.id)

    } catch (error) {
      return this.createErrorResult(
        toolCall.id,
        this.formatError(error)
      )
    }
  }

  /**
   * 验证输入
   */
  private validateInput(tool: Tool, input: unknown): unknown {
    const result = tool.inputSchema.safeParse(input)

    if (!result.success) {
      throw new ValidationError(
        `Invalid input: ${result.error.message}`
      )
    }

    return result.data
  }

  /**
   * 检查权限
   */
  private async checkPermissions(
    tool: Tool,
    input: unknown,
    context: ToolUseContext
  ): Promise<PermissionResult> {
    // 工具特定权限检查
    const toolPermission = await tool.checkPermissions(input, context)
    if (toolPermission.behavior !== 'ask') {
      return toolPermission
    }

    // 全局权限规则
    const rulePermission = matchPermissionRules(
      tool.name,
      input,
      context.toolPermissionContext
    )
    if (rulePermission.behavior !== 'ask') {
      return rulePermission
    }

    // PreToolUse Hooks
    const hookResult = await executePreToolUseHooks(
      tool.name,
      input,
      context
    )
    if (hookResult?.decision) {
      return {
        behavior: hookResult.decision === 'approve' ? 'allow' : 'deny',
        reason: hookResult.reason,
      }
    }

    // 用户确认
    return await requestUserConfirmation(
      tool.name,
      input,
      context
    )
  }

  /**
   * 带进度执行
   */
  private async executeWithProgress(
    tool: Tool,
    input: unknown,
    context: ToolUseContext,
    toolCall: ToolUseBlock
  ): Promise<ToolResult> {
    // 发送开始通知
    context.addNotification?.({
      type: 'tool_start',
      toolName: tool.name,
      toolUseId: toolCall.id,
    })

    try {
      const result = await tool.call(
        input,
        context,
        this.createCanUseTool(tool, context),
        { uuid: toolCall.id } as AssistantMessage,
        (progress) => {
          // 发送进度更新
          context.addNotification?.({
            type: 'tool_progress',
            toolUseId: toolCall.id,
            data: progress.data,
          })
        }
      )

      // 发送完成通知
      context.addNotification?.({
        type: 'tool_complete',
        toolName: tool.name,
        toolUseId: toolCall.id,
      })

      return result

    } catch (error) {
      // 发送错误通知
      context.addNotification?.({
        type: 'tool_error',
        toolName: tool.name,
        toolUseId: toolCall.id,
        error: String(error),
      })

      throw error
    }
  }

  /**
   * 处理结果
   */
  private processResult(
    tool: Tool,
    result: ToolResult,
    toolUseId: string
  ): ToolResultBlockParam {
    // 检查结果大小
    const resultStr = JSON.stringify(result.data)

    if (resultStr.length > tool.maxResultSizeChars) {
      // 持久化大结果
      const outputPath = getTaskOutputPath(toolUseId)
      fs.writeFileSync(outputPath, resultStr)

      return tool.mapToolResultToToolResultBlockParam(
        {
          type: 'file',
          path: outputPath,
          preview: resultStr.slice(0, 1000),
        } as any,
        toolUseId
      )
    }

    return tool.mapToolResultToToolResultBlockParam(result.data, toolUseId)
  }
}
```

---

## 3.7 工具测试

### 3.7.1 单元测试示例

```typescript
describe('FileReadTool', () => {
  let tool: Tool
  let mockContext: ToolUseContext

  beforeEach(() => {
    tool = FileReadTool
    mockContext = createMockContext()
  })

  describe('inputSchema', () => {
    it('should validate required file_path', () => {
      const result = tool.inputSchema.safeParse({})
      expect(result.success).toBe(false)
    })

    it('should accept valid input', () => {
      const result = tool.inputSchema.safeParse({
        file_path: '/tmp/test.txt',
      })
      expect(result.success).toBe(true)
    })

    it('should accept optional parameters', () => {
      const result = tool.inputSchema.safeParse({
        file_path: '/tmp/test.txt',
        offset: 10,
        limit: 100,
      })
      expect(result.success).toBe(true)
    })
  })

  describe('isReadOnly', () => {
    it('should return true', () => {
      expect(tool.isReadOnly({})).toBe(true)
    })
  })

  describe('isConcurrencySafe', () => {
    it('should return true', () => {
      expect(tool.isConcurrencySafe({})).toBe(true)
    })
  })

  describe('call', () => {
    it('should read file content', async () => {
      // 准备测试文件
      const testFile = '/tmp/test-read.txt'
      await fs.writeFile(testFile, 'Hello, World!')

      const result = await tool.call(
        { file_path: testFile },
        mockContext,
        async () => ({ behavior: 'allow' }),
        {} as any
      )

      expect(result.data.content).toBe('Hello, World!')
      expect(result.data.path).toBe(testFile)
    })

    it('should handle non-existent file', async () => {
      await expect(
        tool.call(
          { file_path: '/nonexistent/file.txt' },
          mockContext,
          async () => ({ behavior: 'allow' }),
          {} as any
        )
      ).rejects.toThrow()
    })
  })
})
```

---

## 3.8 最佳实践

### 3.8.1 工具设计清单

- [ ] 使用 `buildTool` 构建工具
- [ ] 定义完整的 `inputSchema`
- [ ] 实现所有安全方法：`isReadOnly`, `isDestructive`, `isConcurrencySafe`
- [ ] 实现 `checkPermissions`
- [ ] 设置合理的 `maxResultSizeChars`
- [ ] 实现 UI 渲染方法
- [ ] 编写单元测试

### 3.8.2 常见错误

```typescript
// ❌ 错误 1：忘记设置安全方法
const BadTool = buildTool({
  name: 'bad_tool',
  // 默认 isReadOnly = false, isDestructive = false
  // 但实际是破坏性操作
  async call() {
    await deleteAllFiles()  // 危险！
  },
})

// ✅ 正确：明确标记破坏性
const GoodTool = buildTool({
  name: 'good_tool',
  isDestructive: () => true,
  async call() {
    await deleteAllFiles()
  },
})

// ❌ 错误 2：在 call 中硬编码权限检查
const BadTool2 = buildTool({
  async call(input, context) {
    if (!input.path.startsWith('/safe/')) {
      throw new Error('Permission denied')
    }
    // 权限逻辑应该在 checkPermissions 中
  },
})

// ✅ 正确：权限检查在专门方法中
const GoodTool2 = buildTool({
  async checkPermissions(input) {
    if (!input.path.startsWith('/safe/')) {
      return { behavior: 'deny', reason: 'Only /safe/ allowed' }
    }
    return { behavior: 'allow' }
  },
})
```

---

## 3.9 小结

本章详细阐述了工具系统的设计：

1. **Tool 接口**：定义了完整的工具接口，包括元数据、Schema、安全方法、UI 方法
2. **构建器模式**：提供安全默认值，简化工具开发
3. **工具分类**：按操作类型和并发安全性分类
4. **执行流程**：从解析到返回结果的完整流程
5. **最佳实践**：设计清单和常见错误

---

**下一章：[第 4 章：状态管理](./04-state-management.md)**