# 第 12 章：性能优化

> 性能是智能体系统的基础，本章详细阐述如何优化响应速度、内存使用和 Token 消耗。

---

## 12.1 性能优化概述

### 12.1.1 性能指标

```
┌─────────────────────────────────────────────────────────────────┐
│                    性能指标                                     │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  响应延迟 ──── 用户输入到首字输出的时间                         │
│                                                                 │
│  Token 消耗 ── 每次请求的 Token 数量                            │
│                                                                 │
│  内存使用 ──── 进程占用的内存                                   │
│                                                                 │
│  吞吐量 ────── 单位时间处理的请求数                              │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 12.1.2 优化策略

| 策略 | 目标 | 技术 |
|------|------|------|
| **懒加载** | 减少启动时间 | 按需加载模块 |
| **缓存** | 减少重复计算 | LRU Cache、Prompt Cache |
| **并发** | 提高吞吐量 | Promise.all、Worker |
| **流式** | 降低延迟 | Streaming API |
| **压缩** | 减少 Token | 上下文压缩 |

---

## 12.2 懒加载

### 12.2.1 模块懒加载

```typescript
/**
 * 特性开关控制加载
 */
const proactiveModule = feature('PROACTIVE')
  ? require('../proactive/index.js')
  : null

/**
 * 编译时消除
 * Bun 会在构建时移除 feature() 返回 false 的代码块
 */
if (feature('COORDINATOR_MODE')) {
  // 这段代码在非 COORDINATOR_MODE 构建中会被移除
  initializeCoordinator()
}
```

### 12.2.2 Schema 懒加载

```typescript
/**
 * 懒加载 Schema
 */
function lazySchema<T>(factory: () => ZodSchema<T>): () => ZodSchema<T> {
  let cached: ZodSchema<T> | null = null

  return () => {
    if (!cached) {
      cached = factory()
    }
    return cached
  }
}

/**
 * 使用示例
 */
const inputSchema = lazySchema(() => z.object({
  // 复杂 schema 定义
  command: z.string(),
  args: z.array(z.string()),
  env: z.record(z.string(), z.string()).optional(),
}))
```

---

## 12.3 缓存策略

### 12.3.1 Prompt Cache

```typescript
/**
 * 可缓存的内容块
 */
const cacheableBlocks = blocks.slice(0, boundaryIndex)

const apiRequest = {
  model: 'claude-3-5-sonnet-20241022',
  messages: messages,
  system: [
    {
      type: 'text',
      text: systemPrompt,
      cache_control: { type: 'ephemeral' }
    }
  ]
}
```

### 12.3.2 文件缓存

```typescript
/**
 * LRU 文件缓存
 */
const fileCache = new LRUCache<string, CachedFileState>({
  max: 100,        // 最多缓存 100 个文件
  maxAge: 5 * 60_000,  // 5 分钟过期
})

/**
 * 带缓存的文件读取
 */
async function readFileWithCache(path: string): Promise<string> {
  const cached = fileCache.get(path)

  if (cached) {
    const currentHash = await hashFile(path)
    if (currentHash === cached.hash) {
      return cached.content
    }
  }

  const content = await fs.readFile(path, 'utf-8')
  const hash = await hashContent(content)

  fileCache.set(path, { content, hash })

  return content
}
```

---

## 12.4 并发控制

### 12.4.1 工具并发

```typescript
/**
 * 并发执行工具
 */
async function executeTools(toolCalls: ToolCall[]): Promise<ToolResult[]> {
  // 分类：并发安全 vs 串行
  const [safe, unsafe] = partition(toolCalls, t => {
    const tool = getTool(t.name)
    return tool.isConcurrencySafe(t.input)
  })

  // 并发执行安全工具
  const safeResults = await Promise.all(
    safe.map(t => executeOneTool(t))
  )

  // 串行执行不安全工具
  const unsafeResults = []
  for (const t of unsafe) {
    unsafeResults.push(await executeOneTool(t))
  }

  return [...safeResults, ...unsafeResults]
}
```

### 12.4.2 并发限制

```typescript
/**
 * 并发池
 */
async function pool<T, R>(
  items: T[],
  concurrency: number,
  fn: (item: T) => Promise<R>
): Promise<R[]> {
  const results: R[] = []
  const executing: Promise<void>[] = []

  for (const item of items) {
    const promise = fn(item).then(result => {
      results.push(result)
    })

    executing.push(promise)

    if (executing.length >= concurrency) {
      await Promise.race(executing)
      executing.splice(
        executing.findIndex(p => p === promise),
        1
      )
    }
  }

  await Promise.all(executing)
  return results
}
```

---

## 12.5 Token 优化

### 12.5.1 结果截断

```typescript
/**
 * 截断工具结果
 */
function truncateResult(
  result: string,
  maxLength: number
): { content: string; truncated: boolean } {
  if (result.length <= maxLength) {
    return { content: result, truncated: false }
  }

  return {
    content: result.slice(0, maxLength) + '\n... (truncated)',
    truncated: true,
  }
}
```

### 12.5.2 短错误堆栈

```typescript
/**
 * 短错误堆栈（减少 Token）
 */
function shortErrorStack(e: unknown, maxFrames = 5): string {
  if (!(e instanceof Error)) return String(e)
  if (!e.stack) return e.message

  const lines = e.stack.split('\n')
  const header = lines[0]!
  const frames = lines.slice(1).filter(l => l.trim().startsWith('at '))

  if (frames.length <= maxFrames) {
    return e.stack
  }

  return [header, ...frames.slice(0, maxFrames)].join('\n')
}
```

---

## 12.6 最佳实践

### 12.6.1 性能优化清单

- [ ] 是否使用懒加载？
- [ ] 是否使用 Prompt Cache？
- [ ] 是否正确标记并发安全？
- [ ] 是否截断大结果？
- [ ] 是否使用流式响应？

### 12.6.2 常见错误

```typescript
// ❌ 错误：串行执行可并发的操作
for (const file of files) {
  await readFile(file)
}

// ✅ 正确：并发执行
await Promise.all(files.map(f => readFile(f)))

// ❌ 错误：不使用缓存
async function getConfig() {
  return JSON.parse(await fs.readFile('config.json'))
}

// ✅ 正确：使用缓存
let cachedConfig: Config | null = null
async function getConfig() {
  if (!cachedConfig) {
    cachedConfig = JSON.parse(await fs.readFile('config.json'))
  }
  return cachedConfig
}
```

---

## 12.7 小结

本章详细阐述了性能优化：

1. **懒加载**：按需加载模块和 Schema
2. **缓存**：Prompt Cache、文件缓存
3. **并发**：安全工具并发执行
4. **Token 优化**：结果截断、短错误堆栈

---

**下一章：[第 13 章：检查清单与最佳实践](./13-checklist.md)**