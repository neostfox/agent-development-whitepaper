# 附录 H：KAIROS 助手模式

> KAIROS 是 Claude Code 的主动助手模式，本附录详细阐述其设计理念、启用条件和核心能力。

---

## H.1 KAIROS 概述

### H.1.1 什么是 KAIROS

**KAIROS** 是 Claude Code 的"助手模式"（Assistant Mode），它将 Claude Code 从被动的命令执行工具转变为主动的智能助手。

```
┌─────────────────────────────────────────────────────────────────┐
│                    KAIROS 模式特点                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  传统模式                                                       │
│  ├── 用户发起所有交互                                           │
│  ├── Claude 等待指令                                            │
│  └── 被动响应                                                   │
│                                                                 │
│  KAIROS 模式                                                    │
│  ├── Claude 可以主动建议                                        │
│  ├── 智能预测用户需求                                           │
│  ├── 提供上下文感知的帮助                                       │
│  └── 更自然的协作体验                                           │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### H.1.2 命名由来

**Kairos** (καιρός) 是古希腊语，意为"关键时刻"或"恰当的时机"。这象征着助手模式在正确的时刻提供正确的帮助。

---

## H.2 启用条件

### H.2.1 启用检查链

```typescript
/**
 * KAIROS 启用条件
 *
 * 必须同时满足以下条件：
 */
function isKairosEnabled(): boolean {
  // 1. 功能开关启用
  if (!feature('KAIROS')) {
    return false
  }

  // 2. 用户已信任
  if (!hasUserTrusted()) {
    return false
  }

  // 3. GrowthBook 门控通过
  if (!getFeatureValue_CACHED_MAY_BE_STALE('tengu_kairos', false)) {
    return false
  }

  return true
}
```

### H.2.2 信任流程

```
首次使用 KAIROS：
    │
    ▼
┌─────────────────────────────────────────────────────────────────┐
│                    信任对话框                                   │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  "启用助手模式后，Claude 可以：                                 │
│   • 主动提供建议                                                │
│   • 预测你的需求                                                │
│   • 在关键时刻提供帮助                                          │
│                                                                 │
│  你确定要启用吗？"                                              │
│                                                                 │
│  [启用] [取消]                                                  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
    │
    ▼
用户选择 [启用]
    │
    ▼
保存信任状态 → 启用 KAIROS
```

### H.2.3 功能开关

```typescript
/**
 * KAIROS 相关的功能开关
 */
const KAIROS_FEATURE_GATES = {
  // 主开关
  'KAIROS': '主助手模式开关',

  // 子功能
  'tengu_kairos': 'GrowthBook 门控',
  'tengu_proactive': '主动建议',
  'tengu_auto_dream': '自动后台任务',
  'tengu_companion': '陪伴精灵',
}
```

---

## H.3 核心能力

### H.3.1 主动建议

KAIROS 可以在用户尚未明确请求时提供建议：

```typescript
/**
 * 主动建议触发条件
 */
type ProactiveTrigger =
  | 'idle_timeout'      // 空闲超时
  | 'context_change'    // 上下文变化
  | 'error_detected'    // 检测到错误
  | 'opportunity_found' // 发现机会
  | 'user_confused'     // 用户困惑

/**
 * 主动建议类型
 */
type ProactiveSuggestion =
  | { type: 'action'; description: string; command?: string }
  | { type: 'information'; content: string }
  | { type: 'clarification'; question: string }
```

### H.3.2 会话历史感知

```typescript
/**
 * 会话历史追踪
 *
 * KAIROS 可以访问历史会话信息
 */
interface SessionHistory {
  // 最近会话列表
  recentSessions: SessionSummary[]

  // 常见任务模式
  frequentPatterns: TaskPattern[]

  // 用户偏好学习
  learnedPreferences: UserPreference[]
}
```

### H.3.3 Companion 精灵

```typescript
/**
 * Companion 精灵
 *
 * KAIROS 可以显示一个可视化的精灵角色
 */
interface CompanionConfig {
  // 是否启用
  enabled: boolean

  // 精灵类型
  type: 'sprite' | 'emoji' | 'minimal'

  // 交互模式
  interaction: 'reactive' | 'proactive'

  // 显示位置
  position: 'bottom-right' | 'bottom-left' | 'hidden'
}

/**
 * Companion 状态
 */
type CompanionState =
  | { status: 'idle'; hint?: string }
  | { status: 'thinking'; message: string }
  | { status: 'suggesting'; suggestion: ProactiveSuggestion }
  | { status: 'error'; message: string }
```

---

## H.4 自动后台任务

### H.4.1 Auto Dream

```typescript
/**
 * 自动后台任务配置
 */
interface AutoDreamConfig {
  // 是否启用
  enabled: boolean

  // 触发条件
  triggers: {
    // 会话结束后
    onSessionEnd: boolean

    // 空闲时
    onIdle: boolean

    // 定期
    periodic: {
      enabled: boolean
      interval: number  // 毫秒
    }
  }

  // 任务类型
  taskTypes: (
    | 'memory_consolidation'  // 记忆整理
    | 'code_analysis'         // 代码分析
    | 'learning'              // 学习用户偏好
  )[]
}
```

### H.4.2 记忆整理

```typescript
/**
 * 记忆整理流程
 */
async function consolidateMemories(): Promise<void> {
  // 1. 分析近期对话
  const recentConversations = await getRecentConversations()

  // 2. 提取可整理的内容
  const extractable = await analyzeForExtraction(recentConversations)

  // 3. 整理为记忆
  for (const item of extractable) {
    await saveMemory({
      type: item.type,  // 'user' | 'feedback' | 'project'
      content: item.content,
      source: 'auto_consolidation',
    })
  }
}
```

---

## H.5 结构化会话

### H.5.1 会话状态追踪

```typescript
/**
 * 会话状态
 */
interface SessionState {
  // 会话 ID
  sessionId: string

  // 会话模式
  mode: 'normal' | 'plan' | 'coordinator' | 'assistant'

  // 活动追踪
  activities: Activity[]

  // 任务追踪
  tasks: TaskSummary[]

  // 使用统计
  usage: {
    totalTokens: number
    totalCost: number
    duration: number
  }
}
```

### H.5.2 会话恢复

```typescript
/**
 * 会话恢复机制
 *
 * KAIROS 支持更智能的会话恢复
 */
interface SessionRecovery {
  // 恢复选项
  options: {
    // 恢复消息历史
    restoreMessages: boolean

    // 恢复任务状态
    restoreTasks: boolean

    // 恢复文件缓存
    restoreFileCache: boolean

    // 恢复权限上下文
    restorePermissions: boolean
  }

  // 恢复流程
  async restore(sessionId: string): Promise<RestoredSession>
}
```

---

## H.6 与其他系统的集成

### H.6.1 与 Bridge 集成

```
KAIROS + Bridge = 远程助手

┌────────────────────┐     ┌────────────────────┐
│   claude.ai        │     │   Claude Code CLI  │
│   (浏览器)         │     │   (本地运行)       │
│                    │     │                    │
│  显示助手建议      │◀────│  KAIROS 生成建议   │
│  接收通知          │     │  处理后台任务      │
│                    │     │                    │
└────────────────────┘     └────────────────────┘
```

### H.6.2 与记忆系统集成

```typescript
/**
 * KAIROS 可以访问和更新记忆
 */
async function kairosMemoryAccess(): Promise<void> {
  // 读取用户偏好记忆
  const userPreferences = await readMemories({ type: 'user' })

  // 根据偏好调整行为
  adaptBehavior(userPreferences)

  // 保存新的学习
  await saveMemory({
    type: 'user',
    content: 'User prefers concise responses',
  })
}
```

### H.6.3 与 Hooks 集成

```typescript
/**
 * KAIROS 特定的 Hooks
 */
type KairosHooks = {
  // 主动建议前
  'PreProactiveSuggestion': {
    trigger: ProactiveTrigger
    suggestion: ProactiveSuggestion
  }

  // 助手通知
  'AssistantNotification': {
    type: 'info' | 'warning' | 'opportunity'
    message: string
  }

  // 后台任务完成
  'AutoTaskCompleted': {
    taskType: string
    result: unknown
  }
}
```

---

## H.7 最佳实践

### H.7.1 KAIROS 使用清单

- [ ] 是否启用了信任？
- [ ] 是否配置了偏好？
- [ ] 是否了解了主动建议？
- [ ] 是否检查了后台任务？
- [ ] 是否集成了 Companion？

### H.7.2 配置示例

```json
// ~/.claude/settings.json
{
  "assistant": {
    "enabled": true,
    "proactive": true,
    "companion": {
      "enabled": true,
      "type": "sprite"
    },
    "autoDream": {
      "enabled": true,
      "triggers": {
        "onSessionEnd": true,
        "onIdle": false
      }
    }
  }
}
```

### H.7.3 调试技巧

```bash
# 检查 KAIROS 状态
/status

# 查看 KAIROS 日志
export CLAUDE_DEBUG_KAIROS=1

# 禁用 KAIROS（临时）
export CLAUDE_DISABLE_KAIROS=1
```

---

## H.8 小结

KAIROS 助手模式的核心能力：

1. **主动建议**：在关键时刻提供帮助
2. **会话感知**：理解历史上下文
3. **Companion 精灵**：可视化交互
4. **自动后台任务**：记忆整理、学习
5. **结构化会话**：状态追踪、恢复

KAIROS 代表了智能体从"工具"向"助手"的进化方向。

---

*返回：[第 13 章：检查清单与最佳实践](./13-checklist.md)*