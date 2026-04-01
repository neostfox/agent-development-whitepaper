# 第 11 章：错误处理

> 错误处理是智能体的"容错能力"，本章详细阐述如何设计健壮的错误处理机制。

---

## 11.1 错误处理概述

### 11.1.1 挑战

智能体系统面临的错误类型：

```
┌─────────────────────────────────────────────────────────────────┐
│                    错误类型                                     │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  网络错误 ──── 连接超时、DNS 失败、服务不可用                   │
│                                                                 │
│  API 错误 ──── 速率限制、认证失败、参数错误                     │
│                                                                 │
│  文件错误 ──── 文件不存在、权限不足、磁盘满                     │
│                                                                 │
│  用户中断 ──── Ctrl+C、取消操作                                 │
│                                                                 │
│  程序错误 ──── 空指针、类型错误、逻辑错误                       │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 11.1.2 设计目标

| 目标 | 说明 |
|------|------|
| **分类清晰** | 不同类型错误有不同处理策略 |
| **可重试** | 网络错误等可自动重试 |
| **用户友好** | 错误消息清晰易懂 |
| **可追踪** | 错误可记录和调试 |
| **安全上报** | 不泄露敏感信息 |

---

## 11.2 错误类型体系

### 11.2.1 基础错误类

```typescript
/**
 * 基础错误类
 */
class ClaudeError extends Error {
  constructor(message: string) {
    super(message)
    this.name = this.constructor.name
  }
}

/**
 * 用户中断错误
 */
class AbortError extends Error {
  constructor(message?: string) {
    super(message ?? 'Operation was aborted')
    this.name = 'AbortError'
  }
}

/**
 * 配置解析错误
 */
class ConfigParseError extends Error {
  filePath: string
  defaultConfig: unknown

  constructor(message: string, filePath: string, defaultConfig: unknown) {
    super(message)
    this.name = 'ConfigParseError'
    this.filePath = filePath
    this.defaultConfig = defaultConfig
  }
}

/**
 * Shell 命令错误
 */
class ShellError extends Error {
  stdout: string
  stderr: string
  code: number
  interrupted: boolean

  constructor(
    stdout: string,
    stderr: string,
    code: number,
    interrupted: boolean
  ) {
    super('Shell command failed')
    this.name = 'ShellError'
    this.stdout = stdout
    this.stderr = stderr
    this.code = code
    this.interrupted = interrupted
  }
}

/**
 * 遥测安全错误（可安全上报）
 */
class TelemetrySafeError extends Error {
  readonly telemetryMessage: string

  constructor(message: string, telemetryMessage?: string) {
    super(message)
    this.name = 'TelemetrySafeError'
    this.telemetryMessage = telemetryMessage ?? message
  }
}
```

### 11.2.2 错误辅助函数

```typescript
/**
 * 判断是否为中断错误
 */
function isAbortError(e: unknown): boolean {
  return (
    e instanceof AbortError ||
    e instanceof APIUserAbortError ||
    (e instanceof Error && e.name === 'AbortError')
  )
}

/**
 * 转换为 Error 对象
 */
function toError(e: unknown): Error {
  return e instanceof Error ? e : new Error(String(e))
}

/**
 * 提取错误消息
 */
function errorMessage(e: unknown): string {
  return e instanceof Error ? e.message : String(e)
}

/**
 * 获取错误码
 */
function getErrnoCode(e: unknown): string | undefined {
  if (e && typeof e === 'object' && 'code' in e && typeof e.code === 'string') {
    return e.code
  }
  return undefined
}

/**
 * 判断是否为文件不存在错误
 */
function isENOENT(e: unknown): boolean {
  return getErrnoCode(e) === 'ENOENT'
}

/**
 * 判断是否为文件系统不可访问错误
 */
function isFsInaccessible(e: unknown): boolean {
  const code = getErrnoCode(e)
  return ['ENOENT', 'EACCES', 'EPERM', 'ENOTDIR', 'ELOOP'].includes(code ?? '')
}
```

---

## 11.3 错误分类与重试

### 11.3.1 错误分类

```typescript
/**
 * 错误分类
 */
type ErrorKind =
  | 'auth'      // 认证错误 (401/403)
  | 'timeout'   // 超时
  | 'network'   // 网络错误
  | 'http'      // HTTP 错误
  | 'other'     // 其他

/**
 * 分类 Axios 错误
 */
function classifyAxiosError(e: unknown): {
  kind: ErrorKind
  status?: number
  message: string
} {
  const message = errorMessage(e)

  if (!isAxiosError(e)) {
    return { kind: 'other', message }
  }

  const status = e.response?.status

  if (status === 401 || status === 403) {
    return { kind: 'auth', status, message }
  }

  if (e.code === 'ECONNABORTED') {
    return { kind: 'timeout', status, message }
  }

  if (['ECONNREFUSED', 'ENOTFOUND'].includes(e.code ?? '')) {
    return { kind: 'network', status, message }
  }

  return { kind: 'http', status, message }
}
```

### 11.3.2 重试策略

```typescript
/**
 * 重试配置
 */
interface RetryConfig {
  maxAttempts: number
  baseDelay: number    // 基础延迟（毫秒）
  maxDelay: number     // 最大延迟
  retryableErrors: ErrorKind[]
}

const DEFAULT_RETRY_CONFIG: RetryConfig = {
  maxAttempts: 3,
  baseDelay: 1000,
  maxDelay: 30000,
  retryableErrors: ['timeout', 'network'],
}

/**
 * 带重试的执行
 */
async function withRetry<T>(
  fn: () => Promise<T>,
  config: RetryConfig = DEFAULT_RETRY_CONFIG
): Promise<T> {
  let lastError: Error | null = null

  for (let attempt = 0; attempt < config.maxAttempts; attempt++) {
    try {
      return await fn()
    } catch (e) {
      const classified = classifyAxiosError(e)

      if (!config.retryableErrors.includes(classified.kind)) {
        throw e  // 不可重试，直接抛出
      }

      lastError = toError(e)

      // 计算延迟（指数退避）
      const delay = Math.min(
        config.baseDelay * Math.pow(2, attempt),
        config.maxDelay
      )

      await sleep(delay)
    }
  }

  throw lastError
}
```

---

## 11.4 错误显示

### 11.4.1 错误格式化

```typescript
/**
 * 短错误堆栈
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

/**
 * 用户友好的错误消息
 */
function formatUserError(e: unknown): string {
  if (isAbortError(e)) {
    return 'Operation was cancelled'
  }

  if (isENOENT(e)) {
    return 'File or directory not found'
  }

  if (e instanceof ShellError) {
    return `Command failed with exit code ${e.code}:\n${e.stderr || e.stdout}`
  }

  if (e instanceof Error) {
    return e.message
  }

  return String(e)
}
```

---

## 11.5 最佳实践

### 11.5.1 错误处理清单

- [ ] 是否有明确的错误类型体系？
- [ ] 是否正确分类错误？
- [ ] 是否实现重试策略？
- [ ] 错误消息是否用户友好？
- [ ] 是否安全上报错误？

### 11.5.2 常见错误

```typescript
// ❌ 错误：捕获所有错误但不分类
try {
  await apiCall()
} catch (e) {
  retry()  // 认证错误也重试，可能锁定账户
}

// ✅ 正确：分类处理
try {
  await apiCall()
} catch (e) {
  const classified = classifyError(e)
  if (classified.kind === 'auth') {
    throw e  // 不重试
  }
  if (['timeout', 'network'].includes(classified.kind)) {
    await retry()
  }
}

// ❌ 错误：泄露敏感信息
throw new Error(`API key ${apiKey} is invalid`)

// ✅ 正确：安全上报
throw new TelemetrySafeError(
  'API key is invalid',  // 用户消息
  'Authentication failed'  // 遥测消息（无敏感信息）
)
```

---

## 11.6 小结

本章详细阐述了错误处理：

1. **错误类型**：自定义错误类体系
2. **辅助函数**：判断、转换、提取
3. **分类重试**：网络错误可重试，认证错误不重试
4. **错误显示**：用户友好的格式化

---

**下一章：[第 12 章：性能优化](./12-performance.md)**