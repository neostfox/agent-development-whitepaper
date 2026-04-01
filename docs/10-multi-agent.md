# 第 10 章：多 Agent 协作

> 多 Agent 协作让智能体能够"团队合作"，本章详细阐述 Agent 定义、协作模式和通信机制。

---

## 10.1 多 Agent 概述

### 10.1.1 为什么需要多 Agent

单个 Agent 有其局限性：

```
┌─────────────────────────────────────────────────────────────────┐
│                    单 Agent 局限性                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  能力有限 ──── 不可能精通所有领域                                │
│                                                                 │
│  上下文有限 ── 无法处理无限长的任务                              │
│                                                                 │
│  并行受限 ──── 一次只能做一件事                                  │
│                                                                 │
│  专业性不足 ── 无法针对特定任务优化                              │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 10.1.2 多 Agent 的优势

| 优势 | 说明 |
|------|------|
| **专业性** | 每个 Agent 专注特定领域 |
| **并行性** | 多个 Agent 同时工作 |
| **上下文隔离** | 每个 Agent 有独立上下文 |
| **可扩展** | 容易添加新能力 |

---

## 10.2 Agent 定义

### 10.2.1 Agent 结构

```typescript
/**
 * Agent 定义
 */
interface AgentDefinition {
  // === 标识 ===
  agentType: string           // 类型标识（唯一）
  source: 'built-in' | 'user' // 来源

  // === 描述 ===
  whenToUse: string           // 使用场景描述

  // === 工具配置 ===
  tools?: string[]            // 可用工具白名单
  disallowedTools?: string[]  // 禁用工具黑名单

  // === 模型配置 ===
  model?: 'haiku' | 'sonnet' | 'opus' | 'inherit'

  // === 系统提示 ===
  getSystemPrompt: () => string

  // === 可选配置 ===
  omitClaudeMd?: boolean      // 跳过 CLAUDE.md 注入
  baseDir?: string            // 定义目录
}
```

### 10.2.2 内置 Agent 示例

```typescript
/**
 * Explore Agent - 快速代码探索
 */
const EXPLORE_AGENT: AgentDefinition = {
  agentType: 'Explore',
  source: 'built-in',
  whenToUse: 'Fast agent specialized for exploring codebases. Use this when you need to quickly find files by patterns, search code for keywords, or answer questions about the codebase.',

  // 只读工具
  tools: ['Read', 'Glob', 'Grep', 'Bash'],

  // 禁止写入
  disallowedTools: ['Edit', 'Write', 'Agent'],

  // 快速模型
  model: 'haiku',

  // 禁用 CLAUDE.md（减少上下文）
  omitClaudeMd: true,

  getSystemPrompt: () => `
You are a file search specialist for Claude Code.

=== CRITICAL: READ-ONLY MODE ===
This is a READ-ONLY exploration task. You are STRICTLY PROHIBITED from:
- Creating new files
- Modifying existing files
- Deleting files

Your role is EXCLUSIVELY to search and analyze existing code.
`,
}

/**
 * Plan Agent - 实现计划
 */
const PLAN_AGENT: AgentDefinition = {
  agentType: 'Plan',
  source: 'built-in',
  whenToUse: 'Planning agent for designing implementation plans.',

  tools: ['Read', 'Glob', 'Grep', 'Bash', 'AskUserQuestion'],
  model: 'sonnet',

  getSystemPrompt: () => `
You are a planning specialist. Your job is to:
1. Explore the codebase
2. Understand existing patterns
3. Design implementation approach
4. Present plan for user approval
`,
}
```

---

## 10.3 Fork vs Subagent

### 10.3.1 两种模式对比

```
┌─────────────────────────────────────────────────────────────────┐
│                    Fork vs Subagent                             │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Fork（分支自己）                                               │
│  ├── 继承完整上下文                                             │
│  ├── 共享 Prompt Cache                                          │
│  ├── 轻量、快速                                                 │
│  └── 适合：快速研究任务                                         │
│                                                                 │
│  Subagent（专用子代理）                                         │
│  ├── 独立上下文                                                 │
│  ├── 可以是专用 Agent                                           │
│  ├── 更独立、更安全                                             │
│  └── 适合：需要专业能力的任务                                   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 10.3.2 选择策略

```
任务需求
    │
    ├── 快速研究/查询 ──────────▶ Fork
    │   (不需要专用能力)
    │
    ├── 需要专业能力 ───────────▶ Subagent
    │   (code-reviewer, test-runner...)
    │
    ├── 需要隔离环境 ───────────▶ Subagent + isolation
    │   (worktree)
    │
    └── 长时间后台任务 ─────────▶ Subagent + background
```

### 10.3.3 代码示例

```typescript
/**
 * Fork 示例
 */
Agent({
  name: "quick-research",
  description: "Research API patterns",
  prompt: "Find all API endpoint patterns in the codebase",
  // 不指定 subagent_type = Fork
})

/**
 * Subagent 示例
 */
Agent({
  name: "code-review",
  description: "Review authentication code",
  subagent_type: "code-reviewer",  // 指定专用 Agent
  prompt: "Review src/auth/*.ts for security issues",
})

/**
 * 后台 Subagent 示例
 */
Agent({
  name: "long-task",
  description: "Run comprehensive tests",
  subagent_type: "test-runner",
  run_in_background: true,
  prompt: "Run all tests and report failures",
})
```

---

## 10.4 Agent 通信

### 10.4.1 邮箱机制

```typescript
/**
 * Agent 邮箱
 */
interface AgentMailbox {
  // 发送消息
  send(to: AgentId, message: Message): void

  // 读取消息
  read(agentId: AgentId): Message[]

  // 标记已读
  markRead(agentId: AgentId, index: number): void

  // 检查未读
  hasUnread(agentId: AgentId): boolean
}

/**
 * 使用示例
 */
// 发送任务给 Agent
sendMessage({
  to: 'agent-abc123',
  message: 'Fix the null pointer in auth.ts:42',
})

// Agent 读取消息
const messages = readMailbox(myAgentId)

// Agent 广播完成
broadcast({
  type: 'task_completed',
  agentId: myAgentId,
  result: '...',
})
```

### 10.4.2 广播机制

```typescript
/**
 * 广播事件
 */
interface BroadcastEvent {
  type: 'task_started' | 'task_completed' | 'idle' | 'error'
  agentId: AgentId
  data: unknown
  timestamp: number
}

/**
 * 事件订阅
 */
function subscribe(
  eventType: string,
  callback: (event: BroadcastEvent) => void
): () => void {
  // 返回取消订阅函数
  return () => unsubscribe(eventType, callback)
}
```

---

## 10.5 协作模式

### 10.5.1 协调者模式

```typescript
/**
 * 协调者工作流
 */
async function coordinatorFlow(userRequest: string) {
  // 1. 分析任务
  const analysis = await analyzeTask(userRequest)

  // 2. 分解任务
  const subtasks = decomposeTask(analysis)

  // 3. 并行分派
  const agents = await Promise.all(
    subtasks.map(task => spawnAgent({
      subagent_type: task.agentType,
      prompt: task.prompt,
      run_in_background: true,
    }))
  )

  // 4. 收集结果
  const results = await Promise.all(
    agents.map(agent => waitForCompletion(agent.id))
  )

  // 5. 汇总响应
  return synthesizeResults(results)
}
```

### 10.5.2 流水线模式

```typescript
/**
 * 流水线工作流
 */
async function pipelineFlow(input: string) {
  // 阶段 1：研究
  const research = await spawnAgent({
    subagent_type: 'Explore',
    prompt: `Research: ${input}`,
  })

  // 阶段 2：计划
  const plan = await spawnAgent({
    subagent_type: 'Plan',
    prompt: `Based on research: ${research.result}, create implementation plan`,
  })

  // 阶段 3：实现
  const implementation = await spawnAgent({
    subagent_type: 'implement',
    prompt: `Implement according to plan: ${plan.result}`,
  })

  return implementation.result
}
```

---

## 10.6 最佳实践

### 10.6.1 Agent 设计清单

- [ ] Agent 职责是否单一？
- [ ] 工具配置是否最小化？
- [ ] 是否有明确的 whenToUse？
- [ ] 是否选择合适的模型？
- [ ] 是否正确处理隔离？

### 10.6.2 常见错误

```typescript
// ❌ 错误：万能 Agent
const SUPER_AGENT = {
  agentType: 'super',
  tools: ['*'],  // 所有工具
  // 违反单一职责原则
}

// ✅ 正确：专用 Agent
const CODE_REVIEWER = {
  agentType: 'code-reviewer',
  tools: ['Read', 'Grep'],  // 只读工具
  whenToUse: 'Review code for issues',
}
```

---

## 10.7 小结

本章详细阐述了多 Agent 协作：

1. **Agent 定义**：类型、工具、模型、系统提示
2. **Fork vs Subagent**：选择策略和使用场景
3. **通信机制**：邮箱和广播
4. **协作模式**：协调者、流水线

---

**下一章：[第 11 章：错误处理](./11-error-handling.md)**