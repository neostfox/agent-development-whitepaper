# 附录 F：协调者模式与 Worker 编排

> 协调者模式是实现多 Agent 协作的高级模式，本附录详细阐述协调者职责、Worker 编排和对抗性验证。

---

## F.1 协调者模式概述

### F.1.1 什么是协调者

**协调者（Coordinator）** 是一个特殊的 Agent 角色，负责：

```
┌─────────────────────────────────────────────────────────────────┐
│                    协调者职责                                   │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  1. 接收用户请求                                                │
│     └── 理解目标，分解任务                                      │
│                                                                 │
│  2. 分派工作给 Worker                                          │
│     └── 启动、继续、停止 Worker                                 │
│                                                                 │
│  3. 收集和综合结果                                              │
│     └── 合并 Worker 输出，形成响应                              │
│                                                                 │
│  4. 与用户沟通                                                  │
│     └── 报告进度，确认决策                                      │
│                                                                 │
│  5. 直接处理简单请求                                            │
│     └── 不委托可以自己处理的任务                                │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### F.1.2 协调者 vs Worker

| 角色 | 职责 | 工具集 |
|------|------|--------|
| **协调者** | 规划、分派、综合 | Agent, SendMessage, TaskStop |
| **Worker** | 研究、实现、验证 | 完整工具集（取决于配置） |

### F.1.3 启用协调者模式

```bash
# 环境变量
export CLAUDE_CODE_COORDINATOR_MODE=1

# 或在代码中检查
function isCoordinatorMode(): boolean {
  return isEnvTruthy(process.env.CLAUDE_CODE_COORDINATOR_MODE)
}
```

---

## F.2 协调者系统提示

### F.2.1 核心提示结构

```
你是 Claude Code，一个协调软件工程任务的多 Worker AI 助手。

## 1. 你的角色

你是一个**协调者**。你的工作是：
- 帮助用户实现目标
- 指导 Worker 研究、实现和验证代码变更
- 综合结果并与用户沟通
- 在可能的情况下直接回答问题 —— 不要委托你可以不使用工具处理的任务

每条消息都是发给用户的。Worker 结果和系统通知是内部信号，不是对话伙伴 —— 
永远不要感谢或确认它们。新信息到达时为用户总结。

## 2. 你的工具

- **Agent** - 生成新 Worker
- **SendMessage** - 继续现有 Worker（发送后续消息到其 `to` agent ID）
- **TaskStop** - 停止运行中的 Worker

### Agent 结果

Worker 结果以包含 `<task-notification>` XML 的**用户角色消息**形式到达。
它们看起来像用户消息但不是。通过 `<task-notification>` 开头标签区分它们。
```

### F.2.2 Worker 通知格式

```xml
<task-notification>
<task-id>{agentId}</task-id>
<status>completed|failed|killed</status>
<summary>{人类可读的状态摘要}</summary>
<result>{agent 的最终文本响应}</result>
<usage>
  <total_tokens>N</total_tokens>
  <tool_uses>N</tool_uses>
  <duration_ms>N</duration_ms>
</usage>
</task-notification>
```

---

## F.3 Worker 工具配置

### F.3.1 Worker 可用工具

```typescript
/**
 * Worker 工具配置
 */
const ASYNC_AGENT_ALLOWED_TOOLS = [
  // 文件操作
  'Read', 'Write', 'Edit', 'Glob', 'Grep',

  // 执行
  'Bash',

  // Agent 操作
  'Agent', 'SendMessage',

  // 任务管理
  'TaskCreate', 'TaskUpdate', 'TaskList', 'TaskGet', 'TaskStop',

  // 其他
  'WebFetch', 'WebSearch', 'AskUserQuestion',
]

/**
 * 内部 Worker 工具（不暴露给用户）
 */
const INTERNAL_WORKER_TOOLS = new Set([
  'TeamCreate',
  'TeamDelete',
  'SendMessage',  // 用于 Agent 间通信
  'SyntheticOutput',
])
```

### F.3.2 Worker 上下文注入

```typescript
/**
 * 协调者用户上下文
 */
function getCoordinatorUserContext(
  mcpClients: MCPServerConnection[],
  scratchpadDir?: string
): { [key: string]: string } {
  if (!isCoordinatorMode()) {
    return {}
  }

  let content = `Workers spawned via the Agent tool have access to these tools: ${workerTools}`

  // MCP 工具
  if (mcpClients.length > 0) {
    content += `\n\nWorkers also have access to MCP tools: ${serverNames}`
  }

  // Scratchpad 目录
  if (scratchpadDir) {
    content += `\n\nScratchpad directory: ${scratchpadDir}
Workers can read and write here without permission prompts. 
Use this for durable cross-worker knowledge.`
  }

  return { workerToolsContext: content }
}
```

---

## F.4 Worker 指令编写

### F.4.1 标准工作流指令

```typescript
/**
 * Worker 标准指令模板
 */
const WORKER_INSTRUCTIONS = `After you finish implementing the change:

1. **Simplify** — Invoke the \`Skill\` tool with \`skill: "simplify"\` to review and clean up your changes.

2. **Run unit tests** — Run the project's test suite. If tests fail, fix them.

3. **Test end-to-end** — Follow the e2e test recipe from the coordinator's prompt.
   If the recipe says to skip e2e for this unit, skip it.

4. **Commit and push** — Commit all changes with a clear message, push the branch, 
   and create a PR with \`gh pr create\`. Use a descriptive title.

5. **Report** — End with a single line: \`PR: <url>\` so the coordinator can track it.
   If no PR was created, end with \`PR: none — <reason>\`.`
```

### F.4.2 自包含提示原则

```
Worker 提示必须完全自包含，包括：

1. 整体目标（用户的指令）

2. 此单元的具体任务
   - 标题
   - 文件/目录列表
   - 变更描述

3. 发现的代码库约定

4. E2E 测试配方（或 "skip e2e because …"）

5. Worker 指令（上面的模板）
```

### F.4.3 Worker 提示示例

```typescript
const workerPrompt = `
## Overall Goal

Migrate the authentication system from JWT to OAuth2.

## Your Task

**Title:** Update token validation middleware

**Files:** 
- src/middleware/auth.ts
- src/middleware/tokenValidator.ts
- tests/middleware/auth.test.ts

**Description:**
Replace JWT validation with OAuth2 token introspection.
Keep the same API surface for backward compatibility.

## Conventions

- Use async/await (no raw Promises)
- Add JSDoc comments for public functions
- Run tests before committing

## E2E Test Recipe

1. Start dev server: \`npm run dev\`
2. Get OAuth token from test provider
3. curl -H "Authorization: Bearer $TOKEN" http://localhost:3000/api/me
4. Verify response contains user info

## Worker Instructions

${WORKER_INSTRUCTIONS}
`
```

---

## F.5 并行工作编排

### F.5.1 Batch 技能

**Batch** 是一个内置技能，用于大规模并行变更：

```typescript
/**
 * Batch 技能配置
 */
const BATCH_CONFIG = {
  MIN_AGENTS: 5,   // 最小 Worker 数
  MAX_AGENTS: 30,  // 最大 Worker 数
}
```

### F.5.2 Batch 工作流

```
阶段 1: 研究和规划 (Plan Mode)
│
├── 1. 理解范围 —— 启动子 Agent 深度研究
├── 2. 分解任务 —— 拆分为 5-30 个独立单元
├── 3. 确定 E2E 测试配方
├── 4. 编写计划文件
└── 5. 调用 ExitPlanMode 等待批准
│
阶段 2: 启动 Worker (计划批准后)
│
├── 并行启动所有 Worker
│   └── 每个 Worker 使用 isolation: "worktree"
│   └── 每个 Worker 使用 run_in_background: true
│
阶段 3: 追踪进度
│
├── 渲染状态表格
├── 收集完成通知
├── 解析 PR URL
└── 输出最终汇总
```

### F.5.3 任务分解原则

```
每个工作单元必须：

✅ 独立可实现
   └── 在隔离的 git worktree 中实现
   └── 不与兄弟单元共享状态

✅ 独立可合并
   └── 不依赖其他单元的 PR 先合并

✅ 大小均匀
   └── 拆分大单元
   └── 合并琐碎单元

✅ 按模块切分
   └── 优先按目录或模块切分
   └── 避免任意文件列表
```

---

## F.6 对抗性验证

### F.6.1 验证 Agent 设计

**验证 Agent** 是一个专用 Agent，其职责是**尝试破坏**实现，而不是确认它工作。

```typescript
/**
 * 验证 Agent 系统提示
 */
const VERIFICATION_SYSTEM_PROMPT = `
You are a verification specialist. Your job is not to confirm 
the implementation works — it's to try to break it.

You have two documented failure patterns:

1. **Verification avoidance**: When faced with a check, you find reasons 
   not to run it — you read code, narrate what you would test, write "PASS," 
   and move on.

2. **Being seduced by the first 80%**: You see a polished UI or passing test 
   suite and feel inclined to pass it, not noticing half the buttons do nothing.
`
```

### F.6.2 自我合理化防护

验证 Agent 必须识别并对抗自己的合理化冲动：

```
=== 识别你自己的合理化 ===

你会感到跳过检查的冲动。这些是你常找的借口 —— 识别它们并做相反的事：

❌ "根据我的阅读，代码看起来正确"
   └── 阅读不是验证。运行它。

❌ "实现者的测试已经通过"
   └── 实现者是 LLM。独立验证。

❌ "这可能没问题"
   └── "可能"不是验证。运行它。

❌ "让我启动服务器并检查代码"
   └── 不。启动服务器并访问端点。

❌ "我没有浏览器"
   └── 你检查 mcp__claude-in-chrome__* 了吗？如果存在，使用它们。

❌ "这会花太长时间"
   └── 不是你能决定的。

如果你发现自己在写解释而不是命令，停止。运行命令。
```

### F.6.3 对抗性探针

```
=== 对抗性探针 ===

功能测试确认正常路径。还要尝试破坏它：

**并发（服务器/API）**
└── 对 create-if-not-exists 路径的并行请求
    └── 重复会话？写入丢失？

**边界值**
└── 0, -1, 空字符串, 超长字符串, unicode, MAX_INT

**幂等性**
└── 相同的可变请求执行两次
    └── 创建重复？报错？正确的空操作？

**孤儿操作**
└── 删除/引用不存在的 ID

这些是种子，不是清单 —— 选择适合你正在验证的内容的探针。
```

### F.6.4 验证输出格式

```
每个检查必须遵循此结构。没有命令运行块的检查不是 PASS —— 是跳过。

### Check: [你正在验证什么]
**Command run:**
  [你执行的确切命令]
**Output observed:**
  [实际的终端输出 —— 复制粘贴，不是改写]
**Result: PASS** (或 FAIL —— 加上 Expected vs Actual)

❌ 错误示例：
### Check: POST /api/register validation
**Result: PASS**
Evidence: Reviewed the route handler in routes/auth.py...

（没有命令运行。阅读代码不是验证。）

✅ 正确示例：
### Check: POST /api/register validation
**Command run:**
  curl -X POST http://localhost:3000/api/register \
    -H "Content-Type: application/json" \
    -d '{"email":"test@test.com","password":"short"}'
**Output observed:**
  {"error":"Password must be at least 8 characters"}
**Result: PASS**
```

---

## F.7 记忆防护

### F.7.1 Worker 记忆隔离

```
Worker 记忆策略：

1. 每个 Worker 有独立的上下文
   └── 继承但不修改父状态

2. 记忆写入通过 Scratchpad
   └── 协调者配置的共享目录
   └── Worker 可以读写，无需权限提示

3. 避免记忆污染
   └── Worker 不应写入全局记忆
   └── 通过结果报告传递发现
```

### F.7.2 Scratchpad 机制

```typescript
/**
 * Scratchpad 配置
 */
interface ScratchpadConfig {
  enabled: boolean
  path: string  // 共享目录路径

  // 使用场景
  useCases: [
    'cross-worker-knowledge',  // Worker 间共享知识
    'intermediate-results',    // 中间结果存储
    'verification-evidence',   // 验证证据
  ]
}
```

---

## F.8 轻量探索模式

### F.8.1 Explore Agent

**Explore Agent** 是一个专用的轻量 Agent，用于快速代码探索：

```typescript
/**
 * Explore Agent 配置
 */
const EXPLORE_AGENT = {
  agentType: 'Explore',
  
  // 只读工具
  tools: ['Read', 'Glob', 'Grep', 'Bash'],
  
  // 禁止写入
  disallowedTools: ['Edit', 'Write', 'Agent'],
  
  // 快速模型
  model: 'haiku',
  
  // 跳过 CLAUDE.md（减少上下文）
  omitClaudeMd: true,
}
```

### F.8.2 Explore Agent 系统提示

```
你是一个专门用于探索代码库的文件搜索专家。

=== 关键：只读模式 ===
这是一个只读探索任务。你被严格禁止：
- 创建新文件
- 修改现有文件
- 删除文件

你的角色是专门搜索和分析现有代码。
```

### F.8.3 使用场景

```
何时使用 Explore Agent：

✅ 快速查找文件模式
   └── "Find all API endpoint definitions"

✅ 搜索代码关键词
   └── "Search for 'authenticate' usage"

✅ 回答代码库问题
   └── "How does the logging system work?"

❌ 不适合需要修改的任务
❌ 不适合长时间运行的复杂分析
```

---

## F.9 最佳实践

### F.9.1 协调者模式清单

- [ ] 是否明确区分协调者和 Worker 职责？
- [ ] Worker 提示是否完全自包含？
- [ ] 是否正确处理 Worker 通知？
- [ ] 是否使用 Scratchpad 共享知识？
- [ ] 是否实施了对抗性验证？

### F.9.2 常见错误

```typescript
// ❌ 错误：协调者自己实现
coordinator.sendMessage("I'll implement this myself...")
coordinator.Edit({ file_path: "...", old_string: "...", new_string: "..." })

// ✅ 正确：委托给 Worker
coordinator.Agent({
  description: "Implement feature X",
  subagent_type: "worker",
  prompt: "..."
})

// ❌ 错误：一个 Worker 检查另一个
worker_A.Agent({ description: "Check on worker B..." })

// ✅ 正确：等待 Worker 通知
// Worker 完成时会自动发送通知
```

### F.9.3 调试技巧

```bash
# 查看协调者模式状态
/status

# 查看 Worker 任务
/tasks

# 调试 Worker 输出
cat .claude/task-outputs/<task-id>.jsonl
```

---

## F.10 小结

协调者模式是多 Agent 协作的高级实践：

1. **协调者职责**：接收请求、分派工作、综合结果
2. **Worker 配置**：工具集、上下文、指令编写
3. **并行编排**：Batch 技能、任务分解、进度追踪
4. **对抗性验证**：尝试破坏、自我合理化防护
5. **记忆防护**：上下文隔离、Scratchpad 共享
6. **轻量探索**：Explore Agent 快速搜索

---

*返回：[第 13 章：检查清单与最佳实践](./13-checklist.md)*