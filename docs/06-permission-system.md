# 第 6 章：权限系统

> 权限系统是智能体的"安全边界"，本章详细阐述如何设计和实现安全、灵活的权限控制机制。

---

## 6.1 权限系统概述

### 6.1.1 为什么权限系统重要

智能体具有自主执行能力，如果没有权限控制：

```
风险场景：

1. 文件操作
   - 删除重要配置文件
   - 修改系统关键文件
   - 读取敏感信息（密钥、密码）

2. 命令执行
   - 执行 rm -rf /
   - 安装恶意软件
   - 访问内网资源

3. 网络访问
   - 发送敏感数据到外部服务器
   - 访问未授权的 API
```

### 6.1.2 设计目标

| 目标 | 说明 |
|------|------|
| **安全默认** | 未知操作默认拒绝 |
| **渐进确认** | 从规则到交互逐步确认 |
| **可扩展** | 支持自定义规则和 Hooks |
| **可审计** | 记录所有权限决策 |
| **用户友好** | 清晰的提示和选项 |

---

## 6.2 权限模式

### 6.2.1 模式定义

```typescript
/**
 * 权限模式
 */
type PermissionMode =
  | 'default'            // 默认模式：每次询问
  | 'plan'               // 计划模式：批量批准
  | 'acceptEdits'        // 自动接受编辑
  | 'bypassPermissions'  // 跳过所有检查（危险！）
  | 'dontAsk'            // 自动拒绝未允许的操作
  | 'auto'               // 智能自动模式（基于分类器）

/**
 * 外部可用模式（不包含 ant-only 的 auto）
 */
type ExternalPermissionMode =
  | 'default'
  | 'plan'
  | 'acceptEdits'
  | 'bypassPermissions'
  | 'dontAsk'
```

### 6.2.2 模式特性

```typescript
/**
 * 权限模式配置
 */
const PERMISSION_MODE_CONFIG: Record<PermissionMode, {
  title: string
  shortTitle: string
  symbol: string
  color: 'text' | 'planMode' | 'autoAccept' | 'error' | 'warning'
  description: string
}> = {
  default: {
    title: 'Default',
    shortTitle: 'Default',
    symbol: '',
    color: 'text',
    description: 'Ask for confirmation on every operation',
  },
  plan: {
    title: 'Plan Mode',
    shortTitle: 'Plan',
    symbol: '⏸',
    color: 'planMode',
    description: 'Review and approve plans before execution',
  },
  acceptEdits: {
    title: 'Accept Edits',
    shortTitle: 'Accept',
    symbol: '⏵⏵',
    color: 'autoAccept',
    description: 'Automatically accept file edits',
  },
  bypassPermissions: {
    title: 'Bypass Permissions',
    shortTitle: 'Bypass',
    symbol: '⚠',
    color: 'error',
    description: 'Skip all permission checks (dangerous!)',
  },
  dontAsk: {
    title: "Don't Ask",
    shortTitle: 'DontAsk',
    symbol: '⏵⏵',
    color: 'error',
    description: 'Auto-deny operations not explicitly allowed',
  },
  auto: {
    title: 'Auto Mode',
    shortTitle: 'Auto',
    symbol: '⏵⏵',
    color: 'warning',
    description: 'Intelligent auto-approval based on classifier',
  },
}
```

### 6.2.3 模式选择指南

```
┌─────────────────────────────────────────────────────────────────┐
│                    权限模式选择                                  │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  我想要什么？                                                    │
│       │                                                         │
│       ├── 完全控制每个操作 ────────────▶ default                │
│       │                                                         │
│       ├── 先看计划再批准 ──────────────▶ plan                   │
│       │                                                         │
│       ├── 快速开发，信任文件编辑 ──────▶ acceptEdits            │
│       │                                                         │
│       ├── 安全沙箱环境，全自动化 ──────▶ bypassPermissions      │
│       │                                                         │
│       └── 安全优先，只做允许的 ────────▶ dontAsk                │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 6.3 权限检查流程

### 6.3.1 四层检查模型

```
工具调用请求
      │
      ▼
┌─────────────────────────────────────────────────────────────────┐
│ Layer 1: 输入验证 (validateInput)                               │
│                                                                 │
│ • 检查输入格式是否正确                                           │
│ • 检查路径是否为绝对路径                                         │
│ • 检查参数是否在有效范围内                                       │
│                                                                 │
│ 结果：通过 / 拒绝（不进入下一层）                                │
└─────────────────────────────────────────────────────────────────┘
      │
      ▼
┌─────────────────────────────────────────────────────────────────┐
│ Layer 2: 工具权限检查 (checkPermissions)                        │
│                                                                 │
│ • 工具特定的权限逻辑                                             │
│ • 例如：Edit 检查文件是否存在                                    │
│ • 例如：Bash 检查命令是否只读                                    │
│                                                                 │
│ 结果：通过 / 拒绝 / 需要用户确认                                 │
└─────────────────────────────────────────────────────────────────┘
      │
      ▼
┌─────────────────────────────────────────────────────────────────┐
│ Layer 3: 全局规则匹配 (Permission Rules)                        │
│                                                                 │
│ • 匹配 alwaysAllow 规则                                          │
│ • 匹配 alwaysDeny 规则                                           │
│ • 匹配 alwaysAsk 规则                                            │
│                                                                 │
│ 结果：通过 / 拒绝 / 需要用户确认                                 │
└─────────────────────────────────────────────────────────────────┘
      │
      ▼
┌─────────────────────────────────────────────────────────────────┐
│ Layer 4: PreToolUse Hook                                        │
│                                                                 │
│ • 用户自定义的 Shell 脚本                                        │
│ • 可以检查任何自定义条件                                         │
│ • 可以修改输入参数                                               │
│                                                                 │
│ 结果：通过 / 拒绝 / 需要用户确认                                 │
└─────────────────────────────────────────────────────────────────┘
      │
      ▼
┌─────────────────────────────────────────────────────────────────┐
│ Layer 5: 用户交互确认                                            │
│                                                                 │
│ • 显示操作详情                                                   │
│ • 用户选择：允许 / 拒绝 / 总是允许 / 总是拒绝                    │
│                                                                 │
│ 结果：通过 / 拒绝                                                │
└─────────────────────────────────────────────────────────────────┘
      │
      ▼
   执行工具
```

### 6.3.2 代码实现

```typescript
/**
 * 权限检查器
 */
class PermissionChecker {
  /**
   * 执行权限检查
   */
  async check(
    tool: Tool,
    input: unknown,
    context: ToolUseContext
  ): Promise<PermissionResult> {
    // Layer 1: 输入验证
    if (tool.validateInput) {
      const validation = await tool.validateInput(input, context)
      if (validation.result === false) {
        return {
          behavior: 'deny',
          reason: validation.message,
        }
      }
    }

    // Layer 2: 工具权限检查
    const toolPermission = await tool.checkPermissions(input, context)
    if (toolPermission.behavior !== 'ask') {
      return toolPermission
    }

    // Layer 3: 全局规则匹配
    const ruleResult = this.matchRules(tool.name, input, context)
    if (ruleResult.behavior !== 'ask') {
      return ruleResult
    }

    // Layer 4: PreToolUse Hook
    const hookResult = await this.executePreToolUseHooks(
      tool.name,
      input,
      context
    )
    if (hookResult?.decision) {
      return {
        behavior: hookResult.decision === 'approve' ? 'allow' : 'deny',
        reason: hookResult.reason,
        updatedInput: hookResult.updatedInput,
      }
    }

    // Layer 5: 用户交互确认
    return await this.requestUserConfirmation(tool.name, input, context)
  }

  /**
   * 匹配权限规则
   */
  private matchRules(
    toolName: string,
    input: unknown,
    context: ToolUseContext
  ): PermissionResult {
    const { toolPermissionContext } = context

    // 检查拒绝规则
    const denyMatch = this.findMatchingRule(
      toolName,
      input,
      toolPermissionContext.alwaysDenyRules
    )
    if (denyMatch) {
      return {
        behavior: 'deny',
        reason: `Denied by rule: ${denyMatch}`,
      }
    }

    // 检查允许规则
    const allowMatch = this.findMatchingRule(
      toolName,
      input,
      toolPermissionContext.alwaysAllowRules
    )
    if (allowMatch) {
      return { behavior: 'allow' }
    }

    // 检查询问规则
    const askMatch = this.findMatchingRule(
      toolName,
      input,
      toolPermissionContext.alwaysAskRules
    )
    if (askMatch) {
      return {
        behavior: 'ask',
        message: `Rule requires confirmation: ${askMatch}`,
      }
    }

    // 无匹配规则，根据模式决定
    if (toolPermissionContext.mode === 'dontAsk') {
      return {
        behavior: 'deny',
        reason: 'Operation not in allow list',
      }
    }

    return { behavior: 'ask', message: 'Confirm this operation?' }
  }
}
```

---

## 6.4 权限规则

### 6.4.1 规则格式

```typescript
/**
 * 权限规则格式
 *
 * 格式: "ToolName(pattern)"
 *
 * 示例:
 *   - "Read(*)"              - 允许读取所有文件
 *   - "Read(/home/user/**)"   - 允许读取 home 目录
 *   - "Write(src/**)"         - 允许写入 src 目录
 *   - "Edit(config.json)"     - 允许编辑特定文件
 *   - "Bash(git *)"           - 允许所有 git 命令
 *   - "Bash(npm run *)"       - 允许 npm run 命令
 *   - "*"                     - 允许所有工具
 */

/**
 * 规则类型
 */
type PermissionRule = {
  toolName: string | '*'      // 工具名或通配符
  pattern?: string            // 参数匹配模式
  source: 'user' | 'project' | 'enterprise'  // 规则来源
}

/**
 * 规则解析
 */
function parseRule(rule: string): PermissionRule {
  const match = rule.match(/^(\w+)(?:\((.+)\))?$/)

  if (!match) {
    throw new Error(`Invalid rule format: ${rule}`)
  }

  return {
    toolName: match[1],
    pattern: match[2],
    source: 'user',
  }
}
```

### 6.4.2 规则匹配

```typescript
/**
 * 规则匹配器
 */
class RuleMatcher {
  /**
   * 检查规则是否匹配
   */
  matches(
    rule: PermissionRule,
    toolName: string,
    input: unknown,
    tool: Tool
  ): boolean {
    // 检查工具名
    if (rule.toolName !== '*' && rule.toolName !== toolName) {
      return false
    }

    // 无模式 = 匹配所有
    if (!rule.pattern) {
      return true
    }

    // 获取工具特定匹配器
    if (tool.preparePermissionMatcher) {
      const matcher = tool.preparePermissionMatcher(input)
      return matcher(rule.pattern)
    }

    // 默认：路径匹配
    const path = tool.getPath?.(input)
    if (path) {
      return minimatch(path, rule.pattern)
    }

    return false
  }
}
```

### 6.4.3 规则配置示例

```json
// .claude/settings.json
{
  "permissions": {
    "allow": [
      "Read(*)",
      "Glob(*)",
      "Grep(*)",
      "Edit(src/**)",
      "Write(docs/**)",
      "Bash(git *)",
      "Bash(npm *)",
      "Bash(node *)"
    ],
    "deny": [
      "Bash(rm -rf /*)",
      "Bash(sudo *)",
      "Write(/etc/**)",
      "Write(.env)"
    ]
  }
}
```

---

## 6.5 权限结果处理

### 6.5.1 结果类型

```typescript
/**
 * 权限结果
 */
type PermissionResult =
  | { behavior: 'allow'; updatedInput?: unknown }
  | { behavior: 'deny'; reason: string }
  | { behavior: 'ask'; message: string }
```

### 6.5.2 结果处理流程

```typescript
/**
 * 处理权限结果
 */
async function handlePermissionResult(
  result: PermissionResult,
  tool: Tool,
  input: unknown,
  context: ToolUseContext
): Promise<{ allowed: boolean; input: unknown }> {
  switch (result.behavior) {
    case 'allow':
      // 记录日志
      logEvent('permission_allowed', {
        tool: tool.name,
        source: result.updatedInput ? 'hook' : 'rule',
      })

      return { allowed: true, input: result.updatedInput ?? input }

    case 'deny':
      // 记录日志
      logEvent('permission_denied', {
        tool: tool.name,
        reason: result.reason,
      })

      // 显示原因
      context.addNotification?.({
        type: 'error',
        message: `Permission denied: ${result.reason}`,
      })

      return { allowed: false, input }

    case 'ask':
      // 显示确认对话框
      const userChoice = await showPermissionDialog({
        tool: tool.name,
        input,
        message: result.message,
      })

      if (userChoice === 'allow') {
        return { allowed: true, input }
      }

      if (userChoice === 'alwaysAllow') {
        // 添加规则
        await addPermissionRule(tool.name, input, 'allow')
        return { allowed: true, input }
      }

      if (userChoice === 'alwaysDeny') {
        // 添加规则
        await addPermissionRule(tool.name, input, 'deny')
      }

      return { allowed: false, input }
  }
}
```

---

## 6.6 特殊权限场景

### 6.6.1 Bypass 模式

```typescript
/**
 * 检查是否启用 Bypass 模式
 */
function isBypassModeEnabled(context: ToolUseContext): boolean {
  return (
    context.toolPermissionContext.mode === 'bypassPermissions' &&
    context.toolPermissionContext.isBypassPermissionsModeAvailable
  )
}

/**
 * Bypass 模式下的权限检查
 */
function checkWithBypass(
  tool: Tool,
  input: unknown,
  context: ToolUseContext
): PermissionResult {
  // 即使 bypass 也要检查硬性限制
  if (isHardRestricted(tool, input)) {
    return {
      behavior: 'deny',
      reason: 'Operation is hard-restricted even in bypass mode',
    }
  }

  return { behavior: 'allow' }
}
```

### 6.6.2 Plan 模式

```typescript
/**
 * Plan 模式下的权限检查
 */
function checkWithPlanMode(
  tool: Tool,
  input: unknown,
  context: ToolUseContext
): PermissionResult {
  // 只读操作自动允许
  if (tool.isReadOnly(input)) {
    return { behavior: 'allow' }
  }

  // 写入操作加入待批准列表
  return {
    behavior: 'ask',
    message: 'This operation will be included in the plan for approval',
  }
}
```

---

## 6.7 最佳实践

### 6.7.1 权限设计清单

- [ ] 是否实现多层权限检查？
- [ ] 默认是否安全（拒绝）？
- [ ] 是否支持权限规则？
- [ ] 是否记录权限决策？
- [ ] 用户确认是否清晰？

### 6.7.2 常见错误

```typescript
// ❌ 错误 1：默认允许
const defaultPermission = 'allow'

// ✅ 正确：默认拒绝
const defaultPermission = 'deny'

// ❌ 错误 2：硬编码权限检查
if (input.path === '/secret') {
  throw new Error('Access denied')
}

// ✅ 正确：使用权限规则
{
  "deny": ["Read(/secret/**)"]
}

// ❌ 错误 3：不记录权限决策
function checkPermission() {
  return true  // 无日志
}

// ✅ 正确：记录决策
function checkPermission(tool, input) {
  const result = evaluateRules(tool, input)
  logEvent('permission_decision', { tool, result })
  return result
}
```

---

## 6.8 小结

本章详细阐述了权限系统：

1. **权限模式**：default, plan, acceptEdits, bypass, dontAsk, auto
2. **四层检查**：输入验证 → 工具检查 → 规则匹配 → Hook → 用户确认
3. **权限规则**：格式、解析、匹配
4. **结果处理**：allow, deny, ask

---

**下一章：[第 7 章：消息处理](./07-message-handling.md)**