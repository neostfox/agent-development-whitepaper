# 附录 D：配置系统

> 配置系统管理智能体的所有设置，本附录详细阐述配置层次、优先级和验证机制。

---

## D.1 配置系统概述

### D.1.1 配置层次

```
配置优先级（低 → 高）：

┌─────────────────────────────────────────────────────────────────┐
│                    配置层次                                     │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  1. 默认配置                                                    │
│     └── 代码中定义的默认值                                      │
│                                                                 │
│  2. 用户配置                                                    │
│     └── ~/.claude/settings.json                                 │
│                                                                 │
│  3. 项目配置                                                    │
│     └── <project>/.claude/settings.json                         │
│                                                                 │
│  4. 企业配置                                                    │
│     └── 组织级策略文件                                          │
│                                                                 │
│  5. 动态配置                                                    │
│     └── 运行时/GrowthBook 特性开关                              │
│                                                                 │
│  6. 命令行参数                                                  │
│     └── --model, --permission-mode 等                           │
│                                                                 │
│  7. 环境变量                                                    │
│     └── CLAUDE_* 环境变量                                       │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### D.1.2 配置作用域

| 作用域 | 说明 | 存储位置 |
|--------|------|----------|
| **local** | 当前项目 | `<project>/.claude/` |
| **user** | 当前用户 | `~/.claude/` |
| **project** | 项目级 | `<project>/.claude/` |
| **dynamic** | 动态生成 | 运行时 |
| **enterprise** | 企业策略 | 系统级 |
| **claudeai** | Claude.ai 云端 | 云端同步 |
| **managed** | 托管配置 | 企业管理 |

---

## D.2 配置文件结构

### D.2.1 完整配置示例

```json
{
  // API 配置
  "apiKey": "sk-ant-...",

  // 模型配置
  "model": "claude-sonnet-4-20250514",

  // 权限配置
  "permissions": {
    "allow": [
      "Read(*)",
      "Edit(src/**)"
    ],
    "deny": [
      "Bash(rm -rf /*)"
    ],
    "additionalDirectories": ["/workspace"]
  },

  // MCP 服务器
  "mcpServers": {
    "my-server": {
      "type": "stdio",
      "command": "node",
      "args": ["server.js"]
    }
  },

  // Hooks
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "command": "./scripts/validate.sh"
      }
    ]
  },

  // 其他设置
  "outputStyle": "concise",
  "verbose": false,
  "autoMemoryEnabled": true
}
```

### D.2.2 配置类型定义

```typescript
/**
 * 设置类型
 */
type SettingsJson = {
  // API 配置
  apiKey?: string

  // 模型配置
  model?: string

  // 权限配置
  permissions?: {
    allow?: string[]
    deny?: string[]
    ask?: string[]
    additionalDirectories?: string[]
  }

  // MCP 服务器
  mcpServers?: Record<string, MCPServerConfig>

  // Hooks
  hooks?: {
    PreToolUse?: HookMatcher[]
    PostToolUse?: HookMatcher[]
    PreCompact?: HookMatcher[]
    PostCompact?: HookMatcher[]
    SessionStart?: HookMatcher[]
    SessionEnd?: HookMatcher[]
    Stop?: HookMatcher[]
    Notification?: HookMatcher[]
  }

  // 输出配置
  outputStyle?: 'default' | 'concise' | 'verbose'
  verbose?: boolean

  // 记忆配置
  autoMemoryEnabled?: boolean

  // 工具配置
  toolValidationConfig?: Record<string, {
    enabled?: boolean
    rules?: Record<string, unknown>
  }>

  // 主题配置
  theme?: 'dark' | 'light' | 'system'

  // 其他
  customInstructions?: string
  appendSystemPrompt?: string
}
```

---

## D.3 配置加载流程

### D.3.1 加载顺序

```
会话启动
    │
    ▼
加载默认配置
    │
    ▼
加载用户配置 (~/.claude/settings.json)
    │
    ▼
加载项目配置 (<project>/.claude/settings.json)
    │
    ▼
加载企业配置 (如果存在)
    │
    ▼
应用命令行参数覆盖
    │
    ▼
应用环境变量覆盖
    │
    ▼
验证配置
    │
    ├── 有效 → 继续启动
    │
    └── 无效 → 显示错误，使用默认值
```

### D.3.2 配置合并

```typescript
/**
 * 合并配置
 */
function mergeSettings(
  base: SettingsJson,
  override: Partial<SettingsJson>
): SettingsJson {
  return {
    ...base,
    ...override,
    // 数组合并策略
    permissions: {
      allow: [...(base.permissions?.allow ?? []), ...(override.permissions?.allow ?? [])],
      deny: [...(base.permissions?.deny ?? []), ...(override.permissions?.deny ?? [])],
    },
    // 对象合并策略
    mcpServers: {
      ...base.mcpServers,
      ...override.mcpServers,
    },
    hooks: {
      ...base.hooks,
      ...override.hooks,
    },
  }
}
```

---

## D.4 配置验证

### D.4.1 Schema 验证

```typescript
/**
 * 设置 Schema
 */
const SettingsSchema = z.object({
  apiKey: z.string().optional(),
  model: z.string().optional(),
  permissions: z.object({
    allow: z.array(z.string()).optional(),
    deny: z.array(z.string()).optional(),
    ask: z.array(z.string()).optional(),
    additionalDirectories: z.array(z.string()).optional(),
  }).optional(),
  mcpServers: z.record(z.string(), MCPServerConfigSchema).optional(),
  hooks: HooksSchema.optional(),
  outputStyle: z.enum(['default', 'concise', 'verbose']).optional(),
  verbose: z.boolean().optional(),
  autoMemoryEnabled: z.boolean().optional(),
})

/**
 * 验证配置
 */
function validateSettings(settings: unknown): ValidationResult {
  const result = SettingsSchema.safeParse(settings)

  if (!result.success) {
    return {
      valid: false,
      errors: result.error.issues.map(issue => ({
        path: issue.path.join('.'),
        message: issue.message,
      })),
    }
  }

  return { valid: true, data: result.data }
}
```

### D.4.2 语义验证

```typescript
/**
 * 语义验证
 */
async function validateSettingsSemantics(
  settings: SettingsJson
): Promise<ValidationResult> {
  const errors: string[] = []

  // 验证 MCP 服务器连接
  if (settings.mcpServers) {
    for (const [name, config] of Object.entries(settings.mcpServers)) {
      if (!await canConnectToMCPServer(config)) {
        errors.push(`MCP server "${name}" cannot be reached`)
      }
    }
  }

  // 验证权限规则语法
  if (settings.permissions) {
    for (const rule of [...(settings.permissions.allow ?? []), ...(settings.permissions.deny ?? [])]) {
      if (!isValidPermissionRule(rule)) {
        errors.push(`Invalid permission rule: ${rule}`)
      }
    }
  }

  // 验证 Hooks 命令存在
  if (settings.hooks) {
    for (const [event, matchers] of Object.entries(settings.hooks)) {
      for (const matcher of matchers ?? []) {
        if (!await commandExists(matcher.command)) {
          errors.push(`Hook command not found: ${matcher.command}`)
        }
      }
    }
  }

  return {
    valid: errors.length === 0,
    errors: errors.map(msg => ({ path: '', message: msg })),
  }
}
```

---

## D.5 环境变量

### D.5.1 支持的环境变量

```bash
# API 配置
CLAUDE_API_KEY=sk-ant-...        # API 密钥
ANTHROPIC_API_KEY=sk-ant-...     # Anthropic API 密钥

# 模型配置
CLAUDE_MODEL=claude-sonnet-4-20250514  # 模型选择

# 权限配置
CLAUDE_PERMISSION_MODE=default    # 权限模式
CLAUDE_BYPASS_PERMISSIONS=1       # 跳过权限检查

# 调试配置
CLAUDE_DEBUG=1                    # 启用调试
CLAUDE_VERBOSE=1                  # 详细输出

# MCP 配置
CLAUDE_MCP_TIMEOUT=30000          # MCP 超时（毫秒）

# 记忆配置
CLAUDE_CODE_DISABLE_AUTO_MEMORY=1 # 禁用自动记忆

# 远程配置
CLAUDE_CODE_REMOTE=1              # 远程模式
CLAUDE_CODE_REMOTE_MEMORY_DIR=/path  # 远程记忆目录

# 功能开关
CLAUDE_CODE_DISABLE_BACKGROUND_TASKS=1  # 禁用后台任务
CLAUDE_CODE_SIMPLE=1              # 简单模式
```

### D.5.2 环境变量优先级

```typescript
/**
 * 获取配置值（带环境变量覆盖）
 */
function getConfigValue<T>(
  settingsValue: T | undefined,
  envVar: string,
  defaultValue: T
): T {
  // 1. 环境变量优先
  const envValue = process.env[envVar]
  if (envValue !== undefined) {
    return parseEnvValue(envValue) as T
  }

  // 2. 配置文件值
  if (settingsValue !== undefined) {
    return settingsValue
  }

  // 3. 默认值
  return defaultValue
}
```

---

## D.6 动态配置

### D.6.1 GrowthBook 特性开关

```typescript
/**
 * 特性开关检查
 */
function isFeatureEnabled(featureName: string): boolean {
  // 检查环境变量覆盖
  const envOverride = process.env[`CLAUDE_FEATURE_${featureName.toUpperCase()}`]
  if (envOverride !== undefined) {
    return envOverride === '1' || envOverride === 'true'
  }

  // 检查 GrowthBook
  return getFeatureValue_CACHED_MAY_BE_STALE(featureName, false)
}

/**
 * 使用示例
 */
if (isFeatureEnabled('KAIROS')) {
  // 启用 KAIROS 功能
}

if (isFeatureEnabled('EXPERIMENTAL_SKILL_SEARCH')) {
  // 启用实验性技能搜索
}
```

### D.6.2 特性开关列表

| 开关名称 | 说明 |
|----------|------|
| `KAIROS` | 助手模式 |
| `COORDINATOR_MODE` | 协调者模式 |
| `TEAMMEM` | 团队记忆 |
| `PROACTIVE` | 主动建议 |
| `EXPERIMENTAL_SKILL_SEARCH` | 实验性技能搜索 |
| `HISTORY_SNIP` | 历史压缩优化 |
| `REACTIVE_COMPACT` | 响应式压缩 |

---

## D.7 配置变更检测

### D.7.1 变更监听

```typescript
/**
 * 配置变更监听器
 */
class SettingsWatcher {
  private watchers: FSWatcher[] = []

  /**
   * 开始监听
   */
  start(callback: (changes: SettingsChange[]) => void): void {
    const paths = [
      getUserSettingsPath(),
      getProjectSettingsPath(),
    ]

    for (const path of paths) {
      if (fs.existsSync(path)) {
        const watcher = fs.watch(path, (event) => {
          if (event === 'change') {
            const changes = this.detectChanges()
            callback(changes)
          }
        })
        this.watchers.push(watcher)
      }
    }
  }

  /**
   * 停止监听
   */
  stop(): void {
    for (const watcher of this.watchers) {
      watcher.close()
    }
    this.watchers = []
  }
}
```

### D.7.2 变更应用

```typescript
/**
 * 应用配置变更
 */
async function applySettingsChange(
  changes: SettingsChange[]
): Promise<void> {
  for (const change of changes) {
    switch (change.type) {
      case 'mcp_server_added':
        await connectMCPServer(change.name, change.config)
        break

      case 'mcp_server_removed':
        await disconnectMCPServer(change.name)
        break

      case 'permission_changed':
        updatePermissionContext(change.newPermissions)
        break

      case 'hook_changed':
        updateHooks(change.newHooks)
        break
    }
  }

  // 触发配置变更 Hook
  await executeConfigChangeHooks(changes)
}
```

---

## D.8 最佳实践

### D.8.1 配置管理清单

- [ ] 敏感信息是否使用环境变量？
- [ ] 项目配置是否提交到版本控制？
- [ ] 是否验证了配置语法？
- [ ] 是否处理了配置加载失败？
- [ ] 是否监听了配置变更？

### D.8.2 安全建议

```json
// ✅ 正确：敏感信息使用环境变量
{
  "mcpServers": {
    "api-server": {
      "env": {
        "API_KEY": "${MY_API_KEY}"
      }
    }
  }
}

// ❌ 错误：硬编码密钥
{
  "mcpServers": {
    "api-server": {
      "env": {
        "API_KEY": "sk-xxxxx"  // 不要这样做
      }
    }
  }
}
```

### D.8.3 项目配置示例

```json
// <project>/.claude/settings.json
{
  "permissions": {
    "allow": [
      "Read(*)",
      "Edit(src/**)",
      "Write(docs/**)",
      "Bash(npm *)",
      "Bash(git *)"
    ],
    "deny": [
      "Bash(rm -rf /*)",
      "Write(.env)"
    ]
  },
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "command": "./scripts/validate-bash.sh"
      }
    ],
    "PostToolUse": [
      {
        "matcher": "Edit",
        "command": "npm run lint --fix"
      }
    ]
  },
  "outputStyle": "concise"
}
```

---

## D.9 小结

配置系统是智能体行为定制的核心：

1. **配置层次**：默认 → 用户 → 项目 → 企业 → 动态 → 命令行 → 环境变量
2. **配置结构**：API、模型、权限、MCP、Hooks、输出
3. **配置验证**：Schema 验证 + 语义验证
4. **动态配置**：环境变量 + 特性开关
5. **变更管理**：监听变更，热更新

---

*返回：[第 13 章：检查清单与最佳实践](./13-checklist.md)*