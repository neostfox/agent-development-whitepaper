# 第 7 章：消息处理

> 消息是智能体交流的基本单位，本章详细阐述消息类型、标准化流程和生命周期管理。

---

## 7.1 消息概述

### 7.1.1 消息的作用

在智能体系统中，消息承载了所有信息交换：

- **用户输入** → UserMessage
- **AI 响应** → AssistantMessage
- **系统通知** → SystemMessage
- **文件附件** → AttachmentMessage
- **执行进度** → ProgressMessage

### 7.1.2 设计原则

| 原则 | 说明 |
|------|------|
| **类型明确** | 每种消息有明确的类型标识 |
| **可追溯** | 每条消息有唯一 ID 和时间戳 |
| **不可变** | 消息创建后不应被修改 |
| **可序列化** | 消息可以持久化和传输 |

---

## 7.2 消息类型体系

### 7.2.1 类型定义

```typescript
/**
 * 消息联合类型
 */
type Message =
  | UserMessage
  | AssistantMessage
  | SystemMessage
  | AttachmentMessage
  | ProgressMessage<ToolProgressData>
  | TombstoneMessage

/**
 * 用户消息
 */
type UserMessage = {
  type: 'user'
  uuid: string
  timestamp: string
  content: ContentBlock[]
  source?: 'user' | 'hook' | 'system'
  toolUseResult?: string
}

/**
 * 助手消息
 */
type AssistantMessage = {
  type: 'assistant'
  uuid: string
  timestamp: string
  message: {
    role: 'assistant'
    content: ContentBlock[]
    model?: string
    usage?: Usage
    stop_reason?: string
  }
}

/**
 * 系统消息
 */
type SystemMessage = {
  type: 'system'
  uuid: string
  timestamp: string
  level: 'info' | 'warning' | 'error'
  content: string
}

/**
 * 附件消息
 */
type AttachmentMessage = {
  type: 'attachment'
  uuid: string
  timestamp: string
  attachment: Attachment
}

/**
 * 进度消息
 */
type ProgressMessage<T = ToolProgressData> = {
  type: 'progress'
  uuid: string
  timestamp: string
  toolUseID: string
  data: T
}

/**
 * 墓碑消息（标记已删除）
 */
type TombstoneMessage = {
  type: 'tombstone'
  uuid: string
  originalUuid: string
  timestamp: string
}
```

### 7.2.2 内容块类型

```typescript
/**
 * 内容块
 */
type ContentBlock =
  | TextBlock
  | ImageBlock
  | ToolUseBlock
  | ToolResultBlock
  | ThinkingBlock

type TextBlock = {
  type: 'text'
  text: string
}

type ImageBlock = {
  type: 'image'
  source: {
    type: 'base64' | 'url'
    media_type: string
    data: string
  }
}

type ToolUseBlock = {
  type: 'tool_use'
  id: string
  name: string
  input: Record<string, unknown>
}

type ToolResultBlock = {
  type: 'tool_result'
  tool_use_id: string
  content: string | ContentBlock[]
  is_error?: boolean
}

type ThinkingBlock = {
  type: 'thinking'
  thinking: string
}
```

---

## 7.3 消息标准化

### 7.3.1 创建消息

```typescript
/**
 * 创建用户消息
 */
function createUserMessage(options: {
  content: ContentBlock[]
  source?: 'user' | 'hook' | 'system'
  toolUseResult?: string
}): UserMessage {
  return {
    type: 'user',
    uuid: randomUUID(),
    timestamp: new Date().toISOString(),
    content: options.content,
    source: options.source ?? 'user',
    toolUseResult: options.toolUseResult,
  }
}

/**
 * 创建助手消息
 */
function createAssistantMessage(
  response: APIResponse
): AssistantMessage {
  return {
    type: 'assistant',
    uuid: randomUUID(),
    timestamp: new Date().toISOString(),
    message: {
      role: 'assistant',
      content: response.content,
      model: response.model,
      usage: response.usage,
      stop_reason: response.stop_reason,
    },
  }
}

/**
 * 创建系统消息
 */
function createSystemMessage(
  level: 'info' | 'warning' | 'error',
  content: string
): SystemMessage {
  return {
    type: 'system',
    uuid: randomUUID(),
    timestamp: new Date().toISOString(),
    level,
    content,
  }
}
```

### 7.3.2 标准化为 API 格式

```typescript
/**
 * 标准化消息为 API 格式
 */
function normalizeMessagesForAPI(
  messages: Message[]
): APIMessage[] {
  return messages
    .filter(msg => !isUIOnlyMessage(msg))
    .filter(msg => msg.type !== 'tombstone')
    .map(msg => {
      switch (msg.type) {
        case 'user':
          return {
            role: 'user',
            content: msg.content,
          }

        case 'assistant':
          return msg.message

        case 'system':
          return {
            role: 'user',
            content: [{
              type: 'text',
              text: `[System] ${msg.content}`,
            }],
          }

        case 'attachment':
          return {
            role: 'user',
            content: [msg.attachment],
          }

        default:
          throw new Error(`Unknown message type: ${(msg as any).type}`)
      }
    })
}

/**
 * 判断是否为 UI-only 消息
 */
function isUIOnlyMessage(msg: Message): boolean {
  if (msg.type === 'progress') return true
  if (msg.type === 'system' && msg.level === 'info') return true
  return false
}
```

---

## 7.4 消息生命周期

### 7.4.1 添加消息

```typescript
/**
 * 添加消息到历史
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
```

### 7.4.2 删除消息

```typescript
/**
 * 删除消息（使用墓碑）
 */
function deleteMessage(
  uuid: string,
  setAppState: SetAppState
): void {
  const tombstone: TombstoneMessage = {
    type: 'tombstone',
    uuid: randomUUID(),
    originalUuid: uuid,
    timestamp: new Date().toISOString(),
  }

  setAppState(prev => ({
    ...prev,
    messages: [...prev.messages, tombstone],
  }))
}
```

### 7.4.3 更新消息

```typescript
/**
 * 更新消息（创建新版本）
 */
function updateMessage(
  uuid: string,
  update: Partial<Message>,
  setAppState: SetAppState
): void {
  setAppState(prev => ({
    ...prev,
    messages: prev.messages.map(msg =>
      msg.uuid === uuid ? { ...msg, ...update } : msg
    ),
  }))
}
```

---

## 7.5 消息持久化

### 7.5.1 存储格式

```
~/.claude/session/<session-id>/
├── messages.jsonl       # 消息历史
├── snapshot.json        # 状态快照
└── metadata.json        # 会话元数据
```

### 7.5.2 流式写入

```typescript
/**
 * 流式写入消息
 */
async function appendMessage(
  sessionId: string,
  message: Message
): Promise<void> {
  const filePath = getSessionMessagesPath(sessionId)
  await fs.appendFile(filePath, JSON.stringify(message) + '\n')
}

/**
 * 批量读取消息
 */
async function readMessages(sessionId: string): Promise<Message[]> {
  const filePath = getSessionMessagesPath(sessionId)

  if (!await fs.pathExists(filePath)) {
    return []
  }

  const content = await fs.readFile(filePath, 'utf-8')
  const lines = content.split('\n').filter(Boolean)

  return lines.map(line => JSON.parse(line))
}
```

---

## 7.6 最佳实践

### 7.6.1 消息设计清单

- [ ] 每条消息是否有唯一 UUID？
- [ ] 是否有时间戳？
- [ ] 是否正确处理删除（墓碑）？
- [ ] UI-only 消息是否正确过滤？
- [ ] 大消息是否截断或持久化？

### 7.6.2 常见错误

```typescript
// ❌ 错误：直接修改消息
state.messages[0].content = 'new content'

// ✅ 正确：创建新消息
setAppState(prev => ({
  ...prev,
  messages: prev.messages.map((msg, i) =>
    i === 0 ? { ...msg, content: 'new content' } : msg
  ),
}))

// ❌ 错误：不使用墓碑删除
state.messages = state.messages.filter(m => m.uuid !== id)

// ✅ 正确：使用墓碑标记
addTombstoneMessage(id, setAppState)
```

---

## 7.7 小结

本章详细阐述了消息处理：

1. **消息类型**：User, Assistant, System, Attachment, Progress, Tombstone
2. **标准化**：创建、转换为 API 格式
3. **生命周期**：添加、删除、更新
4. **持久化**：流式写入、批量读取

---

**下一章：[第 8 章：上下文管理](./08-context-management.md)**