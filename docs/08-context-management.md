# 第 8 章：上下文管理

> 上下文是智能体的"工作记忆"，本章详细阐述如何管理有限的上下文窗口。

---

## 8.1 上下文管理概述

### 8.1.1 挑战

大语言模型有上下文窗口限制：

| 模型 | 上下文限制 |
|------|-----------|
| Claude 3.5 Sonnet | 200K tokens |
| Claude 3 Opus | 200K tokens |
| Claude 3.5 Haiku | 200K tokens |

智能体对话可能无限增长，必须管理上下文。

### 8.1.2 策略

```
┌─────────────────────────────────────────────────────────────────┐
│                    上下文管理策略                               │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  1. 监控 ──── 实时追踪 Token 使用量                             │
│                                                                 │
│  2. 预算 ──── 分配 Token 给不同部分                             │
│                                                                 │
│  3. 压缩 ──── 自动压缩历史消息                                  │
│                                                                 │
│  4. 缓存 ──── 缓存文件内容避免重复读取                          │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 8.2 Token 预算

### 8.2.1 预算分配

```typescript
/**
 * 上下文预算
 */
interface ContextBudget {
  systemPrompt: number   // 系统提示
  tools: number          // 工具定义
  history: number        // 历史消息
  response: number       // 响应空间
}

/**
 * 默认预算
 */
const DEFAULT_BUDGET: ContextBudget = {
  systemPrompt: 20000,   // ~20K
  tools: 10000,          // ~10K
  history: 150000,       // ~150K (留空间给响应)
  response: 4096,        // 最小响应空间
}

/**
 * 计算可用预算
 */
function calculateAvailableBudget(
  totalLimit: number,
  budget: ContextBudget
): number {
  return totalLimit - budget.systemPrompt - budget.tools - budget.response
}
```

### 8.2.2 Token 计数

```typescript
/**
 * Token 计数器
 */
async function countTokens(
  messages: Message[],
  model: string
): Promise<number> {
  // 使用模型特定的分词器
  const encoder = getEncoder(model)

  let total = 0

  for (const message of messages) {
    total += await countMessageTokens(message, encoder)
  }

  return total
}

/**
 * 计算消息 Token
 */
async function countMessageTokens(
  message: Message,
  encoder: TokenEncoder
): Promise<number> {
  // 基础开销
  let count = 4  // 每条消息约 4 tokens 开销

  switch (message.type) {
    case 'user':
      for (const block of message.content) {
        count += await countContentBlockTokens(block, encoder)
      }
      break

    case 'assistant':
      for (const block of message.message.content) {
        count += await countContentBlockTokens(block, encoder)
      }
      break

    case 'system':
      count += encoder.encode(message.content).length
      break
  }

  return count
}
```

---

## 8.3 自动压缩

### 8.3.1 压缩触发

```typescript
/**
 * 压缩配置
 */
interface CompactConfig {
  // 触发阈值（使用率）
  triggerThreshold: number  // 默认 0.8 (80%)

  // 保留最近消息数
  keepRecent: number  // 默认 10

  // 是否启用自动压缩
  autoCompact: boolean
}

/**
 * 检查是否需要压缩
 */
function shouldCompact(
  currentTokens: number,
  maxTokens: number,
  config: CompactConfig
): boolean {
  if (!config.autoCompact) return false

  const usage = currentTokens / maxTokens
  return usage >= config.triggerThreshold
}
```

### 8.3.2 压缩流程

```typescript
/**
 * 压缩会话历史
 */
async function compactConversation(
  messages: Message[],
  config: CompactConfig
): Promise<Message[]> {
  const result: Message[] = []

  // 1. 分类消息
  const systemMessages = messages.filter(m => m.type === 'system')
  const userMessages = messages.filter(m => m.type === 'user')
  const assistantMessages = messages.filter(m => m.type === 'assistant')

  // 2. 保留系统消息
  result.push(...systemMessages)

  // 3. 保留最近消息
  const recentMessages = messages.slice(-config.keepRecent)

  // 4. 压缩中间消息
  const middleMessages = messages.slice(
    systemMessages.length,
    -config.keepRecent
  )

  if (middleMessages.length > 0) {
    const summary = await generateSummary(middleMessages)

    result.push({
      type: 'system',
      uuid: randomUUID(),
      timestamp: new Date().toISOString(),
      level: 'info',
      content: `[Conversation Summary]\n${summary}`,
    })
  }

  // 5. 添加压缩边界
  result.push(createCompactBoundaryMessage())

  // 6. 添加最近消息
  result.push(...recentMessages)

  return result
}

/**
 * 生成摘要
 */
async function generateSummary(messages: Message[]): Promise<string> {
  // 使用 LLM 生成摘要
  const response = await api.messages.create({
    model: 'claude-3-haiku-20240307',  // 使用快速模型
    max_tokens: 1000,
    messages: [{
      role: 'user',
      content: `Summarize the following conversation concisely:

${messages.map(m => formatMessage(m)).join('\n\n')}`,
    }],
  })

  return response.content[0].text
}
```

---

## 8.4 文件缓存

### 8.4.1 缓存设计

```typescript
/**
 * 文件状态缓存
 */
interface FileStateCache {
  get(path: string): CachedFileState | undefined
  set(path: string, state: CachedFileState): void
  has(path: string): boolean
  delete(path: string): void
  clear(): void
}

/**
 * 缓存条目
 */
interface CachedFileState {
  content: string
  hash: string
  readAt: number
  size: number
}

/**
 * 创建 LRU 缓存
 */
function createFileStateCache(maxSize: number = 100): FileStateCache {
  const cache = new LRUCache<string, CachedFileState>({
    max: maxSize,
  })

  return {
    get: (path) => cache.get(path),
    set: (path, state) => cache.set(path, state),
    has: (path) => cache.has(path),
    delete: (path) => cache.delete(path),
    clear: () => cache.clear(),
  }
}
```

### 8.4.2 带缓存的文件读取

```typescript
/**
 * 带缓存的文件读取
 */
async function readFileWithCache(
  path: string,
  cache: FileStateCache
): Promise<string> {
  // 检查缓存
  const cached = cache.get(path)

  if (cached) {
    // 检查文件是否变更
    const currentHash = await hashFile(path)

    if (currentHash === cached.hash) {
      return cached.content
    }
  }

  // 读取文件
  const content = await fs.readFile(path, 'utf-8')
  const hash = await hashContent(content)

  // 更新缓存
  cache.set(path, {
    content,
    hash,
    readAt: Date.now(),
    size: content.length,
  })

  return content
}
```

---

## 8.5 最佳实践

### 8.5.1 上下文管理清单

- [ ] 是否监控 Token 使用量？
- [ ] 是否设置 Token 预算？
- [ ] 是否实现自动压缩？
- [ ] 是否使用文件缓存？
- [ ] 大文件是否截断？

### 8.5.2 常见错误

```typescript
// ❌ 错误：无限追加消息
state.messages.push(newMessage)

// ✅ 正确：检查预算后追加
if (countTokens(state.messages) > budget) {
  state.messages = await compact(state.messages)
}
state.messages.push(newMessage)

// ❌ 错误：重复读取同一文件
for (const path of paths) {
  const content = await fs.readFile(path)
}

// ✅ 正确：使用缓存
for (const path of paths) {
  const content = await readFileWithCache(path, cache)
}
```

---

## 8.6 小结

本章详细阐述了上下文管理：

1. **Token 预算**：分配和管理 Token 配额
2. **自动压缩**：触发条件、压缩流程、摘要生成
3. **文件缓存**：LRU 缓存、变更检测

---

**下一章：[第 9 章：Hooks 系统](./09-hooks-system.md)**