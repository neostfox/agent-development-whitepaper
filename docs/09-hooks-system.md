# 第 9 章：Hooks 系统

> Hooks 是智能体的"扩展能力"，本章详细阐述如何设计可扩展的事件驱动系统。

---

## 9.1 Hooks 概述

### 9.1.1 什么是 Hooks

**Hooks** 是在智能体生命周期特定事件上执行的用户自定义脚本。它们允许用户注入自定义逻辑，扩展系统行为。

```
┌─────────────────────────────────────────────────────────────────┐
│                    Hooks 的作用                                 │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  自定义验证 ─── 在工具执行前检查自定义条件                       │
│                                                                 │
│  自动化响应 ─── 在事件发生时自动执行操作                         │
│                                                                 │
│  日志记录 ─── 记录所有工具调用                                   │
│                                                                 │
│  通知发送 ─── 发送通知到外部系统                                 │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 9.1.2 设计目标

| 目标 | 说明 |
|------|------|
| **事件驱动** | 基于生命周期事件触发 |
| **可配置** | 用户可配置执行的脚本 |
| **可短路** | Hook 可以阻止操作执行 |
| **可修改** | Hook 可以修改工具输入 |
| **异步支持** | 支持同步和异步执行 |

---

## 9.2 事件类型

### 9.2.1 事件分类

```typescript
/**
 * Hook 事件类型
 */
type HookEvent =

  // === 工具生命周期 ===
  | 'PreToolUse'         // 工具调用前
  | 'PostToolUse'        // 工具调用后（成功）
  | 'PostToolUseFailure' // 工具调用后（失败）
  | 'PermissionRequest'  // 权限请求
  | 'PermissionDenied'   // 权限拒绝

  // === 会话生命周期 ===
  | 'SessionStart'       // 会话开始
  | 'SessionEnd'         // 会话结束
  | 'PreCompact'         // 压缩前
  | 'PostCompact'        // 压缩后

  // === Agent 生命周期 ===
  | 'SubagentStart'      // 子 Agent 启动
  | 'SubagentStop'       // 子 Agent 停止
  | 'TeammateIdle'       // 协作 Agent 空闲

  // === 任务生命周期 ===
  | 'TaskCreated'        // 任务创建
  | 'TaskCompleted'      // 任务完成

  // === 用户交互 ===
  | 'UserPromptSubmit'   // 用户提交
  | 'Stop'               // 停止请求
  | 'StopFailure'        // 停止失败

  // === 配置变更 ===
  | 'ConfigChange'       // 配置变更
  | 'CwdChanged'         // 工作目录变更
  | 'FileChanged'        // 文件变更
  | 'InstructionsLoaded' // 指令加载
```

### 9.2.2 事件时序

```
会话生命周期：
SessionStart ──────────────────────────────────────────► SessionEnd
     │                                                        │
     ├── UserPromptSubmit                                     │
     │        │                                               │
     │        ▼                                               │
     │   PreToolUse ──► 工具执行 ──► PostToolUse              │
     │        │                    │                          │
     │        │                    ├── PostToolUseFailure     │
     │        │                    │                          │
     │        ▼                    ▼                          │
     │   PermissionRequest ──► PermissionDenied               │
     │                                                        │
     ├── PreCompact ──► 压缩 ──► PostCompact                  │
     │                                                        │
     ├── SubagentStart ──► SubagentStop                       │
     │                                                        │
     ├── TaskCreated ──► TaskCompleted                        │
     │                                                        │
     └────────────────────────────────────────────────────────┘
```

---

## 9.3 Hook 配置

### 9.3.1 配置格式

```typescript
/**
 * Hook 匹配器
 */
interface HookMatcher {
  // 事件类型
  event: HookEvent | HookEvent[]

  // 匹配条件
  matchers?: {
    toolName?: string | string[]
    toolInput?: Record<string, unknown>
  }

  // 执行命令
  command: string | string[]

  // 超时（毫秒）
  timeout?: number
}

/**
 * 配置示例
 */
const hooks: HookMatcher[] = [
  {
    event: 'PreToolUse',
    matchers: { toolName: 'Bash' },
    command: '/path/to/validate-bash.sh',
    timeout: 5000,
  },
  {
    event: 'PostToolUse',
    matchers: { toolName: ['Edit', 'Write'] },
    command: '/path/to/run-linter.sh',
  },
  {
    event: 'SessionEnd',
    command: '/path/to/cleanup.sh',
  },
]
```

### 9.3.2 配置文件

```json
// .claude/settings.json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "command": "/scripts/validate-bash.sh"
      }
    ],
    "PostToolUse": [
      {
        "matcher": "Edit",
        "command": "npm run lint --fix"
      }
    ],
    "SessionEnd": [
      {
        "command": "/scripts/cleanup.sh"
      }
    ]
  }
}
```

---

## 9.4 Hook 输入输出

### 9.4.1 输入格式

```typescript
/**
 * Hook 输入
 */
interface HookInput {
  // 事件类型
  event: HookEvent

  // 会话信息
  sessionId: string
  timestamp: string

  // 工具信息（可选）
  toolName?: string
  toolInput?: unknown
  toolResult?: unknown

  // 错误信息（可选）
  error?: {
    message: string
    stack?: string
  }

  // 权限信息（可选）
  permissionDecision?: 'allow' | 'deny'
  permissionReason?: string
}

/**
 * 输入传递方式
 *
 * 方式 1：环境变量（小型数据）
 * HOOK_EVENT=PreToolUse
 * HOOK_TOOL_NAME=Bash
 * HOOK_TOOL_INPUT={"command":"ls"}
 *
 * 方式 2：标准输入（大型数据）
 * echo '{"event":"PreToolUse",...}' | ./hook.sh
 *
 * 方式 3：临时文件（超大数据）
 * HOOK_INPUT_FILE=/tmp/hook-input-xxx.json
 */
```

### 9.4.2 输出格式

```typescript
/**
 * Hook 输出
 */
type HookOutput =
  | SyncHookOutput
  | AsyncHookOutput

interface SyncHookOutput {
  // 决策（可短路）
  decision?: 'approve' | 'reject' | 'block'

  // 原因
  reason?: string

  // 修改后的输入
  updatedInput?: unknown

  // 显示消息
  message?: string

  // 阻止后续 Hooks
  stopFurtherHooks?: boolean
}

interface AsyncHookOutput extends SyncHookOutput {
  // 异步通知
  notify?: {
    type: 'toast' | 'log' | 'alert'
    message: string
  }
}

/**
 * 输出示例
 */
// 批准操作
{
  "decision": "approve"
}

// 拒绝操作
{
  "decision": "reject",
  "reason": "Dangerous command detected"
}

// 修改输入
{
  "updatedInput": {
    "command": "ls -la",
    "timeout": 30000
  }
}

// 显示消息并继续
{
  "message": "Running validation..."
}
```

---

## 9.5 Hook 执行流程

### 9.5.1 执行器

```typescript
/**
 * Hook 执行器
 */
class HookExecutor {
  /**
   * 执行 Hooks
   */
  async execute(
    event: HookEvent,
    input: HookInput,
    hooks: HookMatcher[]
  ): Promise<HookOutput | null> {
    // 1. 过滤匹配的 Hooks
    const matchedHooks = hooks.filter(h =>
      this.matches(h, event, input)
    )

    // 2. 按顺序执行
    for (const hook of matchedHooks) {
      const output = await this.executeOne(hook, input)

      // 3. 处理短路
      if (output?.decision) {
        if (output.decision === 'reject') {
          return output
        }
        if (output.decision === 'approve' && output.stopFurtherHooks) {
          return output
        }
      }

      // 4. 更新输入
      if (output?.updatedInput) {
        input.toolInput = output.updatedInput
      }
    }

    return null
  }

  /**
   * 执行单个 Hook
   */
  private async executeOne(
    hook: HookMatcher,
    input: HookInput
  ): Promise<HookOutput | null> {
    try {
      // 准备环境
      const env = this.prepareEnv(input)

      // 准备输入
      const stdin = JSON.stringify(input)

      // 执行命令
      const result = await execWithTimeout(
        hook.command,
        {
          env: { ...process.env, ...env },
          input: stdin,
          timeout: hook.timeout ?? 60000,
        }
      )

      // 解析输出
      if (result.stdout) {
        return JSON.parse(result.stdout)
      }

      return null

    } catch (error) {
      // 记录错误但继续执行
      console.error(`Hook failed: ${error}`)
      return null
    }
  }

  /**
   * 检查是否匹配
   */
  private matches(
    hook: HookMatcher,
    event: HookEvent,
    input: HookInput
  ): boolean {
    // 检查事件
    if (Array.isArray(hook.event)) {
      if (!hook.event.includes(event)) return false
    } else {
      if (hook.event !== event) return false
    }

    // 检查匹配条件
    if (hook.matchers?.toolName) {
      const names = Array.isArray(hook.matchers.toolName)
        ? hook.matchers.toolName
        : [hook.matchers.toolName]

      if (!names.includes(input.toolName ?? '')) {
        return false
      }
    }

    return true
  }
}
```

---

## 9.6 最佳实践

### 9.6.1 Hook 设计清单

- [ ] Hook 是否幂等（可重复执行）？
- [ ] 是否有超时设置？
- [ ] 是否处理错误（不阻塞主流程）？
- [ ] 输出格式是否正确？

### 9.6.2 常见错误

```bash
# ❌ 错误：无限执行的 Hook
#!/bin/bash
while true; do
  sleep 1
done

# ✅ 正确：快速返回
#!/bin/bash
if [[ "$TOOL_INPUT" == *"rm -rf"* ]]; then
  echo '{"decision":"reject","reason":"Dangerous command"}'
  exit 0
fi
echo '{"decision":"approve"}'

# ❌ 错误：不处理错误
#!/bin/bash
cat /nonexistent/file

# ✅ 正确：错误处理
#!/bin/bash
if ! cat /some/file 2>/dev/null; then
  echo '{"message":"File not found, skipping"}'
  exit 0
fi
```

---

## 9.7 小结

本章详细阐述了 Hooks 系统：

1. **事件类型**：工具、会话、Agent、任务生命周期事件
2. **配置格式**：事件、匹配器、命令、超时
3. **输入输出**：结构化数据传递
4. **执行流程**：匹配、执行、短路处理

---

**下一章：[第 10 章：多 Agent 协作](./10-multi-agent.md)**