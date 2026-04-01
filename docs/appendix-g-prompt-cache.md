# 附录 G：Prompt 缓存与上下文优化

> Prompt 缓存是降低延迟和成本的关键技术，本附录详细阐述缓存机制、上下文压缩策略和 Token 优化。

---

## G.1 Prompt 缓存概述

### G.1.1 为什么需要缓存

```
┌─────────────────────────────────────────────────────────────────┐
│                    缓存的价值                                   │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  降低延迟                                                       │
│  ├── 缓存命中：~100ms                                           │
│  └── 缓存未命中：~2-10s                                         │
│                                                                 │
│  降低成本                                                       │
│  ├── 缓存写入：正常价格                                         │
│  └── 缓存读取：10% 价格                                         │
│                                                                 │
│  提升体验                                                       │
│  └── 响应更快，交互更流畅                                       │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### G.1.2 缓存键组成

```typescript
/**
 * API 缓存键由以下部分组成
 *
 * 所有这些必须匹配才能命中缓存
 */
type CacheKey = {
  // 1. 系统提示
  systemPrompt: SystemPrompt

  // 2. 工具定义
  tools: Tool[]

  // 3. 模型
  model: string

  // 4. 消息前缀
  messages: Message[]

  // 5. Thinking 配置
  thinkingConfig: {
    type: 'enabled' | 'disabled'
    budget_tokens?: number
  }
}
```

---

## G.2 缓存安全参数

### G.2.1 CacheSafeParams 类型

```typescript
/**
 * Fork Agent 必须与父请求共享的缓存关键参数
 */
type CacheSafeParams = {
  /** 系统提示 - 必须与父请求匹配才能命中缓存 */
  systemPrompt: SystemPrompt

  /** 用户上下文 - 前置到消息，影响缓存 */
  userContext: { [k: string]: string }

  /** 系统上下文 - 追加到系统提示，影响缓存 */
  systemContext: { [k: string]: string }

  /** 工具使用上下文（包含工具、模型等） */
  toolUseContext: ToolUseContext

  /** Fork 上下文消息 - 用于共享缓存 */
  forkContextMessages: Message[]
}
```

### G.2.2 缓存参数保存与复用

```typescript
// 全局槽位，用于存储最近的缓存安全参数
let lastCacheSafeParams: CacheSafeParams | null = null

/**
 * 保存缓存安全参数
 */
function saveCacheSafeParams(params: CacheSafeParams | null): void {
  lastCacheSafeParams = params
}

/**
 * 获取最近的缓存安全参数
 */
function getLastCacheSafeParams(): CacheSafeParams | null {
  return lastCacheSafeParams
}

/**
 * 使用场景：
 * 后续 Fork（如 promptSuggestion、postTurnSummary）可以共享主循环的缓存
 */
```

---

## G.3 Fork 缓存共享

### G.3.1 Fork Agent 设计原则

```typescript
/**
 * Fork Agent 的缓存优化
 *
 * 为了共享父 Agent 的缓存：
 * 1. 使用完全相同的系统提示字节
 * 2. 使用完全相同的工具池
 * 3. 使用相同的模型
 * 4. 使用相同的消息前缀
 */
const FORK_AGENT = {
  agentType: 'fork',
  
  // 使用父 Agent 的确切工具池
  tools: ['*'],
  useExactTools: true,
  
  // 继承父 Agent 的模型
  model: 'inherit',
  
  // 权限冒泡到父终端
  permissionMode: 'bubble',
  
  // 系统提示：使用父 Agent 已渲染的字节
  // 通过 toolUseContext.renderedSystemPrompt 传递
}
```

### G.3.2 避免 Fork 递归

```typescript
/**
 * 防止递归 Fork
 *
 * Fork 子 Agent 保留 Agent 工具在工具池中（为了缓存一致性）
 * 所以在调用时检测 Fork 标签来拒绝嵌套 Fork
 */
function isInForkChild(messages: Message[]): boolean {
  return messages.some(m => {
    if (m.type !== 'user') return false
    const content = m.message.content
    if (!Array.isArray(content)) return false
    return content.some(
      block =>
        block.type === 'text' &&
        block.text.includes(`<fork-boilerplate>`)
    )
  })
}
```

### G.3.3 Fork 消息构建

```typescript
/**
 * 构建 Fork 消息
 *
 * 为了缓存共享，所有 Fork 子 Agent 必须产生字节完全相同的 API 请求前缀
 */
function buildForkedMessages(
  parentMessages: Message[],
  directive: string
): Message[] {
  // 1. 保留完整的父助手消息（所有 tool_use 块、thinking、text）
  // 2. 用占位符替换 tool_result（所有 Fork 子 Agent 相同）
  // 3. 添加 Fork 指令

  const FORK_PLACEHOLDER_RESULT = 'Fork started — processing in background'

  // ... 构建逻辑
}
```

---

## G.4 缓存破坏检测

### G.4.1 检测机制

```typescript
/**
 * 缓存破坏检测
 *
 * 追踪请求之间的变化，识别缓存失效原因
 */
type PreviousState = {
  systemHash: number           // 系统提示哈希
  toolsHash: number            // 工具哈希
  cacheControlHash: number     // cache_control 哈希
  toolNames: string[]          // 工具名称列表
  perToolHashes: Record<string, number>  // 每个工具的 Schema 哈希
  model: string                // 模型
  fastMode: boolean            // 快速模式
  globalCacheStrategy: string  // 全局缓存策略
  betas: string[]              // Beta 头列表
  callCount: number            // 调用次数
  prevCacheReadTokens: number | null  // 上次缓存读取 Token
}

type PendingChanges = {
  systemPromptChanged: boolean
  toolSchemasChanged: boolean
  modelChanged: boolean
  fastModeChanged: boolean
  cacheControlChanged: boolean
  // ...
}
```

### G.4.2 变化检测

```typescript
/**
 * 检测缓存破坏原因
 */
function detectCacheBreak(
  prevState: PreviousState,
  currentState: PreviousState
): PendingChanges {
  return {
    systemPromptChanged: prevState.systemHash !== currentState.systemHash,
    toolSchemasChanged: prevState.toolsHash !== currentState.toolsHash,
    modelChanged: prevState.model !== currentState.model,
    fastModeChanged: prevState.fastMode !== currentState.fastMode,
    cacheControlChanged: prevState.cacheControlHash !== currentState.cacheControlHash,
    // ...
  }
}
```

---

## G.5 上下文压缩

### G.5.1 压缩触发条件

```typescript
/**
 * 自动压缩配置
 */
interface AutoCompactConfig {
  // 触发阈值（上下文使用率）
  triggerThreshold: number  // 默认 0.8 (80%)

  // 保留最近消息数
  keepRecent: number  // 默认 10

  // 是否启用
  enabled: boolean
}
```

### G.5.2 压缩流程

```
检测到压缩条件
    │
    ▼
┌─────────────────────────────────────────────────────────────────┐
│                    执行压缩                                     │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  1. 分类消息                                                    │
│     ├── 系统消息（保留）                                        │
│     ├── 用户消息                                                │
│     └── 助手消息                                                │
│                                                                 │
│  2. 保留最近 N 条消息                                           │
│                                                                 │
│  3. 压缩中间消息                                                │
│     └── 使用 LLM 生成摘要                                      │
│                                                                 │
│  4. 构建压缩结果                                                │
│     ├── 系统消息                                                │
│     ├── 摘要消息                                                │
│     ├── 压缩边界标记                                            │
│     └── 最近消息                                                │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### G.5.3 微压缩 (MicroCompact)

```typescript
/**
 * 微压缩：更轻量的压缩策略
 *
 * 不调用 LLM，直接截断或替换
 */
function microCompact(messages: Message[]): Message[] {
  // 1. 识别可压缩内容
  //    - 重复的系统提醒
  //    - 过长的工具结果
  //    - 已处理的进度消息

  // 2. 替换或移除
  //    - 工具结果 → 摘要或占位符
  //    - 系统提醒 → 合并或移除

  // 3. 返回压缩后的消息
}
```

---

## G.6 工具结果存储

### G.6.1 大结果持久化

```typescript
/**
 * 工具结果大小限制
 */
const MAX_IN_MEMORY_RESULT = 100_000  // 字符数

/**
 * 处理大工具结果
 */
async function handleToolResult(
  result: string,
  toolName: string,
  taskId: string
): Promise<{ content: string; path?: string }> {
  if (result.length <= MAX_IN_MEMORY_RESULT) {
    return { content: result }
  }

  // 写入文件
  const outputPath = getTaskOutputPath(taskId)
  await fs.writeFile(outputPath, result)

  return {
    content: `[Output saved to ${outputPath}]\nPreview: ${result.slice(0, 1000)}...`,
    path: outputPath,
  }
}
```

### G.6.2 内容替换策略

```typescript
/**
 * 内容替换状态
 */
interface ContentReplacementState {
  // 已替换内容的追踪
  replacements: Map<string, {
    originalLength: number
    replacement: string
    timestamp: number
  }>

  // 预算追踪
  totalSaved: number
}
```

---

## G.7 实时上下文加载

### G.7.1 懒加载策略

```typescript
/**
 * 工具延迟加载
 *
 * 大型工具 Schema 不立即发送，而是延迟加载
 */
interface ToolDeferralConfig {
  // 是否启用延迟加载
  enabled: boolean

  // 工具搜索工具名称
  toolSearchName: string

  // 始终加载的工具（不延迟）
  alwaysLoad: string[]  // ['Read', 'Edit', 'Bash']
}

/**
 * 延迟加载流程
 */
// 初始请求只包含核心工具
const initialTools = tools.filter(t => t.alwaysLoad)

// 当模型需要其他工具时，调用 ToolSearch
// ToolSearch 返回工具 Schema，然后模型可以调用该工具
```

### G.7.2 文件缓存

```typescript
/**
 * 文件状态缓存
 *
 * 避免重复读取相同文件
 */
interface FileStateCache {
  get(path: string): CachedFileState | undefined
  set(path: string, state: CachedFileState): void
}

interface CachedFileState {
  content: string
  hash: string      // 用于检测变更
  readAt: number    // 读取时间
  size: number      // 文件大小
}

/**
 * 带缓存的文件读取
 */
async function readFileWithCache(
  path: string,
  cache: FileStateCache
): Promise<string> {
  const cached = cache.get(path)

  if (cached) {
    // 检查文件是否变更
    const currentHash = await hashFile(path)
    if (currentHash === cached.hash) {
      return cached.content
    }
  }

  // 读取并缓存
  const content = await fs.readFile(path, 'utf-8')
  const hash = await hashContent(content)
  cache.set(path, { content, hash, readAt: Date.now(), size: content.length })

  return content
}
```

---

## G.8 最佳实践

### G.8.1 缓存优化清单

- [ ] 系统提示是否稳定？
- [ ] 工具定义是否一致？
- [ ] Fork 是否复用缓存参数？
- [ ] 是否设置了 cache_control？
- [ ] 是否实现了上下文压缩？

### G.8.2 常见错误

```typescript
// ❌ 错误：每次请求重新生成系统提示
const systemPrompt = await generateSystemPrompt()  // 可能每次不同

// ✅ 正确：复用缓存的系统提示
const systemPrompt = getRenderedSystemPrompt()

// ❌ 错误：Fork 使用不同的模型
Agent({ model: 'haiku', ... })  // 会破坏缓存

// ✅ 正确：Fork 继承父模型
Agent({ model: 'inherit', ... })

// ❌ 错误：不设置 cache_control
{ type: 'text', text: systemPrompt }

// ✅ 正确：设置 cache_control
{ type: 'text', text: systemPrompt, cache_control: { type: 'ephemeral' } }
```

---

## G.9 小结

Prompt 缓存与上下文优化的核心：

1. **缓存键组成**：系统提示、工具、模型、消息、Thinking 配置
2. **缓存安全参数**：Fork 必须共享父请求参数
3. **缓存破坏检测**：追踪变化，识别原因
4. **上下文压缩**：自动触发、摘要生成、微压缩
5. **工具结果存储**：大结果持久化、内容替换
6. **实时加载**：延迟加载、文件缓存

---

*返回：[第 13 章：检查清单与最佳实践](./13-checklist.md)*