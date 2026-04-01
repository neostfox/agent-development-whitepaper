# 第 13 章：检查清单与最佳实践

> 本章汇总所有章节的关键要点，提供完整的检查清单和最佳实践指南。

---

## 13.1 完整检查清单

### 13.1.1 架构检查

- [ ] 是否遵循分层架构？
- [ ] 每层职责是否单一？
- [ ] 依赖是否单向（上层依赖下层）？
- [ ] 模块边界是否清晰？
- [ ] 是否避免循环依赖？

### 13.1.2 工具系统检查

- [ ] 是否使用 `buildTool` 构建工具？
- [ ] 输入是否用 Zod Schema 验证？
- [ ] 是否实现了 `isReadOnly`？
- [ ] 是否实现了 `isDestructive`？
- [ ] 是否实现了 `isConcurrencySafe`？
- [ ] 是否实现了 `checkPermissions`？
- [ ] 是否实现了 UI 渲染方法？
- [ ] 是否设置了 `maxResultSizeChars`？

### 13.1.3 状态管理检查

- [ ] 状态是否集中在 AppState？
- [ ] 状态是否不可变？
- [ ] 更新是否使用函数式方式？
- [ ] 子上下文是否正确隔离？
- [ ] 是否有持久化策略？
- [ ] 是否有调试支持？

### 13.1.4 任务生命周期检查

- [ ] 任务是否有明确的类型？
- [ ] 状态转换是否符合规则？
- [ ] 是否有超时机制？
- [ ] 是否有清理机制？
- [ ] 进度更新是否节流？
- [ ] 输出是否持久化？

### 13.1.5 权限系统检查

- [ ] 是否实现多层权限检查？
- [ ] 默认是否安全（拒绝）？
- [ ] 是否支持权限规则？
- [ ] 是否记录权限决策？
- [ ] 用户确认是否清晰？

### 13.1.6 消息处理检查

- [ ] 每条消息是否有唯一 UUID？
- [ ] 是否有时间戳？
- [ ] 是否正确处理删除（墓碑）？
- [ ] UI-only 消息是否正确过滤？
- [ ] 大消息是否截断或持久化？

### 13.1.7 上下文管理检查

- [ ] 是否监控 Token 使用量？
- [ ] 是否设置 Token 预算？
- [ ] 是否实现自动压缩？
- [ ] 是否使用文件缓存？
- [ ] 大文件是否截断？

### 13.1.8 Hooks 系统检查

- [ ] Hook 是否幂等（可重复执行）？
- [ ] 是否有超时设置？
- [ ] 是否处理错误（不阻塞主流程）？
- [ ] 输出格式是否正确？

### 13.1.9 多 Agent 协作检查

- [ ] Agent 职责是否单一？
- [ ] 工具配置是否最小化？
- [ ] 是否有明确的 whenToUse？
- [ ] 是否选择合适的模型？
- [ ] 是否正确处理隔离？

### 13.1.10 错误处理检查

- [ ] 是否有明确的错误类型体系？
- [ ] 是否正确分类错误？
- [ ] 是否实现重试策略？
- [ ] 错误消息是否用户友好？
- [ ] 是否安全上报错误？

### 13.1.11 性能优化检查

- [ ] 是否使用懒加载？
- [ ] 是否使用 Prompt Cache？
- [ ] 是否正确标记并发安全？
- [ ] 是否截断大结果？
- [ ] 是否使用流式响应？

---

## 13.2 设计原则速查卡

```
┌──────────────────────────────────────────────────────────────────┐
│                     智能体开发十原则                             │
├──────────────────────────────────────────────────────────────────┤
│                                                                  │
│  1. Schema-first                                                │
│     先定义数据结构，再写业务逻辑                                  │
│                                                                  │
│  2. 安全默认值                                                   │
│     isReadOnly=false, isConcurrencySafe=false                   │
│                                                                  │
│  3. 分层解耦                                                     │
│     Presentation → Session → Tools → Services → State           │
│                                                                  │
│  4. 单一数据源                                                   │
│     AppState 集中管理，不可变更新                                │
│                                                                  │
│  5. 事件驱动                                                     │
│     全生命周期可扩展                                              │
│                                                                  │
│  6. 渐进式权限                                                   │
│     验证 → 规则 → Hooks → 用户确认                               │
│                                                                  │
│  7. 上下文隔离                                                   │
│     子 Agent 继承但独立                                          │
│                                                                  │
│  8. 错误分类                                                     │
│     区分可重试与不可重试                                         │
│                                                                  │
│  9. 性能优先                                                     │
│     懒加载、缓存、并发                                            │
│                                                                  │
│  10. 可观测性                                                    │
│      结构化日志、遥测数据                                         │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
```

---

## 13.3 常见反模式

### 13.3.1 架构反模式

```typescript
// ❌ 反模式：下层依赖上层
class State {
  updateUI() {
    renderComponent(<UI />)  // State 不应知道 UI
  }
}

// ✅ 正确模式：通过回调
class State {
  private onChange: (() => void) | null = null

  setOnChange(cb: () => void) {
    this.onChange = cb
  }

  update() {
    this.onChange?.()
  }
}
```

### 13.3.2 工具反模式

```typescript
// ❌ 反模式：忘记设置安全方法
const BadTool = buildTool({
  name: 'bad_tool',
  async call() {
    await dangerousOperation()
  },
  // 忘记 isDestructive = true
})

// ✅ 正确模式
const GoodTool = buildTool({
  name: 'good_tool',
  isDestructive: () => true,
  async call() {
    await dangerousOperation()
  },
})
```

### 13.3.3 状态反模式

```typescript
// ❌ 反模式：直接修改状态
state.messages.push(newMessage)

// ✅ 正确模式：不可变更新
setAppState(prev => ({
  ...prev,
  messages: [...prev.messages, newMessage],
}))
```

### 13.3.4 错误处理反模式

```typescript
// ❌ 反模式：所有错误都重试
try {
  await apiCall()
} catch (e) {
  await retry()  // 认证错误也重试
}

// ✅ 正确模式：分类处理
try {
  await apiCall()
} catch (e) {
  const kind = classifyError(e)
  if (kind === 'network' || kind === 'timeout') {
    await retry()
  } else {
    throw e
  }
}
```

---

## 13.4 快速参考

### 13.4.1 工具开发模板

```typescript
const MyTool = buildTool({
  name: 'my_tool',

  inputSchema: z.object({
    // 定义输入
  }),

  maxResultSizeChars: 10000,

  async call(input, context) {
    // 1. 权限检查
    // 2. 执行逻辑
    // 3. 返回结果
  },

  async description(input) {
    return `Description for ${input}`
  },

  isReadOnly: () => false,
  isDestructive: () => false,
  isConcurrencySafe: () => false,

  async checkPermissions(input, context) {
    return { behavior: 'allow' }
  },

  renderToolUseMessage(input) {
    return `Using my_tool`
  },

  mapToolResultToToolResultBlockParam(content, id) {
    return { type: 'tool_result', tool_use_id: id, content: JSON.stringify(content) }
  },
})
```

### 13.4.2 任务创建模板

```typescript
// 创建任务
const taskId = generateTaskId('local_bash')
const task = createTaskStateBase(taskId, 'local_bash', 'Description')

registerTask(task, setAppState)

try {
  startTask(taskId, setAppState)

  // 执行任务
  const result = await executeTask()

  completeTask(taskId, result, setAppState)
} catch (e) {
  failTask(taskId, e, setAppState)
}
```

### 13.4.3 权限检查模板

```typescript
async function checkPermission(
  input: Input,
  context: ToolUseContext
): Promise<PermissionResult> {
  // 1. 输入验证
  if (!isValid(input)) {
    return { behavior: 'deny', reason: 'Invalid input' }
  }

  // 2. 规则匹配
  const ruleResult = matchRules(input, context)
  if (ruleResult.behavior !== 'ask') {
    return ruleResult
  }

  // 3. 需要用户确认
  return {
    behavior: 'ask',
    message: 'Confirm this operation?',
  }
}
```

---

## 13.5 总结

本白皮书系统性地总结了智能体开发的设计原则和最佳实践：

### 第一部分：基础概念
- **第 1 章**：建立整体认知框架，定义五大设计哲学
- **第 2 章**：五层架构模型，依赖管理，模块边界

### 第二部分：核心系统
- **第 3 章**：Tool 接口，构建器模式，执行流程
- **第 4 章**：AppState 设计，不可变更新，上下文隔离
- **第 5 章**：状态机，任务类型，生命周期管理
- **第 6 章**：权限模式，四层检查，规则匹配

### 第三部分：数据与通信
- **第 7 章**：消息类型，标准化，生命周期
- **第 8 章**：Token 预算，自动压缩，缓存策略
- **第 9 章**：事件类型，Hook 配置，执行流程

### 第四部分：协作与容错
- **第 10 章**：Agent 定义，Fork vs Subagent，通信机制
- **第 11 章**：错误类型，分类重试，安全上报

### 第五部分：生产优化
- **第 12 章**：懒加载，缓存，并发，Token 优化
- **第 13 章**：完整检查清单，最佳实践

---

## 附录

### A. 术语表

| 术语 | 定义 |
|------|------|
| **Tool** | 智能体可调用的原子操作单元 |
| **Hook** | 生命周期事件监听器 |
| **Task** | 异步执行的工作单元 |
| **Agent** | 具有特定能力的子智能体 |
| **Fork** | 继承上下文的轻量子 Agent |
| **Subagent** | 独立上下文的专用 Agent |
| **Context** | 执行环境状态 |
| **Permission Mode** | 控制工具执行权限的模式 |
| **Compact** | 压缩历史消息以节省上下文 |
| **Prompt Cache** | 缓存系统提示以减少 Token 消耗 |

### B. 参考资料

- [Claude Code Documentation](https://docs.anthropic.com/claude/docs)
- [Model Context Protocol](https://modelcontextprotocol.io/)
- [Zod Documentation](https://zod.dev/)

---

*白皮书版本: 1.0.0*
*最后更新: 2026-04-01*
*基于 Claude Code 源码分析*