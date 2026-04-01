# 附录 C：MCP 集成

> MCP (Model Context Protocol) 让智能体能够调用外部工具，本附录详细阐述 MCP 配置、连接和工具调用机制。

---

## C.1 MCP 概述

### C.1.1 什么是 MCP

**Model Context Protocol (MCP)** 是一个开放协议，允许 AI 模型与外部工具和数据源交互。通过 MCP，Claude Code 可以：

- 调用外部 API
- 访问数据库
- 使用第三方工具
- 集成企业系统

```
┌─────────────────────────────────────────────────────────────────┐
│                    MCP 架构                                     │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Claude Code (Client)                                          │
│       │                                                         │
│       │ MCP Protocol                                           │
│       ▼                                                         │
│  ┌─────────────────────────────────────────┐                   │
│  │           MCP Server                    │                   │
│  │                                         │                   │
│  │  • Tools (可调用的函数)                  │                   │
│  │  • Resources (可读取的数据)              │                   │
│  │  • Prompts (预定义的提示)                │                   │
│  └─────────────────────────────────────────┘                   │
│       │                                                         │
│       ▼                                                         │
│  外部系统 (API / 数据库 / 文件系统)                             │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### C.1.2 传输方式

| 传输类型 | 说明 | 使用场景 |
|----------|------|----------|
| **stdio** | 标准输入输出 | 本地进程 |
| **sse** | Server-Sent Events | HTTP 服务 |
| **http** | HTTP 请求 | REST API |
| **ws** | WebSocket | 实时通信 |

---

## C.2 MCP 配置

### C.2.1 配置格式

```json
// ~/.claude/settings.json 或 <project>/.claude/settings.json
{
  "mcpServers": {
    "my-server": {
      "type": "stdio",
      "command": "node",
      "args": ["server.js"],
      "env": {
        "API_KEY": "xxx"
      }
    },
    "remote-server": {
      "type": "sse",
      "url": "https://api.example.com/mcp",
      "headers": {
        "Authorization": "Bearer token"
      }
    }
  }
}
```

### C.2.2 配置类型

```typescript
/**
 * MCP 服务器配置
 */
type MCPServerConfig =
  | StdioConfig
  | SSEConfig
  | HTTPConfig
  | WebSocketConfig

/**
 * Stdio 配置
 */
type StdioConfig = {
  type?: 'stdio'
  command: string        // 执行命令
  args?: string[]        // 命令参数
  env?: Record<string, string>  // 环境变量
}

/**
 * SSE 配置
 */
type SSEConfig = {
  type: 'sse'
  url: string            // 服务端点
  headers?: Record<string, string>  // 请求头
  oauth?: OAuthConfig    // OAuth 配置
}

/**
 * OAuth 配置
 */
type OAuthConfig = {
  clientId?: string
  callbackPort?: number
  authServerMetadataUrl?: string
  xaa?: boolean  // Cross-App Access
}
```

### C.2.3 配置作用域

```
配置优先级（低 → 高）：

1. 用户配置 (~/.claude/settings.json)
   └── 所有项目共享

2. 项目配置 (<project>/.claude/settings.json)
   └── 仅当前项目

3. 企业配置
   └── 组织级策略

4. 动态配置
   └── 运行时注入
```

---

## C.3 MCP 连接生命周期

### C.3.1 连接流程

```
会话启动
    │
    ▼
加载 MCP 配置
    │
    ▼
┌─────────────────────────────────────────────────────────────────┐
│                    并行连接所有服务器                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Server A ──── 启动进程 / 建立连接                              │
│  Server B ──── 启动进程 / 建立连接                              │
│  Server C ──── 启动进程 / 建立连接                              │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
    │
    ▼
发现工具、资源、提示
    │
    ▼
注册到工具列表
    │
    ▼
会话运行中...
    │
    ▼
会话结束
    │
    ▼
清理连接
```

### C.3.2 连接管理

```typescript
/**
 * MCP 连接管理器
 */
class MCPConnectionManager {
  private connections: Map<string, MCPServerConnection> = new Map()

  /**
   * 连接服务器
   */
  async connect(name: string, config: MCPServerConfig): Promise<void> {
    const connection = await this.createConnection(config)
    this.connections.set(name, connection)

    // 发现能力
    const capabilities = await connection.listCapabilities()

    // 注册工具
    for (const tool of capabilities.tools) {
      this.registerTool(name, tool)
    }
  }

  /**
   * 断开连接
   */
  async disconnect(name: string): Promise<void> {
    const connection = this.connections.get(name)
    if (connection) {
      await connection.close()
      this.connections.delete(name)
    }
  }

  /**
   * 断开所有连接
   */
  async disconnectAll(): Promise<void> {
    for (const [name] of this.connections) {
      await this.disconnect(name)
    }
  }
}
```

---

## C.4 MCP 工具调用

### C.4.1 工具发现

```typescript
/**
 * 获取服务器工具
 */
async function fetchToolsForClient(
  connection: MCPServerConnection
): Promise<Tool[]> {
  const response = await connection.listTools()

  return response.tools.map(tool => ({
    name: `mcp__${connection.name}__${tool.name}`,
    description: tool.description,
    inputSchema: tool.inputSchema,
    isMcp: true,
    mcpInfo: {
      serverName: connection.name,
      toolName: tool.name,
    },
    // ... 其他工具属性
  }))
}
```

### C.4.2 工具调用流程

```
用户/Agent 调用工具
    │
    ▼
识别 MCP 工具 (name: mcp__server__tool)
    │
    ▼
提取服务器名和工具名
    │
    ▼
获取 MCP 连接
    │
    ▼
发送 tools/call 请求
    │
    ▼
┌─────────────────────────────────────────────────────────────────┐
│                    MCP Server                                   │
│                                                                 │
│  1. 验证权限                                                    │
│  2. 执行工具                                                    │
│  3. 返回结果                                                    │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
    │
    ▼
处理结果
    │
    ├── 成功 → 返回内容
    │
    ├── 错误 (-32042) → 引导用户访问 URL
    │
    └── 其他错误 → 抛出异常
```

### C.4.3 代码示例

```typescript
/**
 * 调用 MCP 工具
 */
async function callMCPTool(
  serverName: string,
  toolName: string,
  input: unknown
): Promise<ToolResult> {
  const connection = getMCPConnection(serverName)

  if (!connection) {
    throw new Error(`MCP server ${serverName} not connected`)
  }

  try {
    const result = await connection.callTool({
      name: toolName,
      arguments: input,
    })

    return {
      data: result.content,
      mcpMeta: {
        _meta: result._meta,
        structuredContent: result.structuredContent,
      },
    }
  } catch (error) {
    // 处理特殊错误
    if (isElicitationError(error)) {
      // 需要用户交互
      return await handleElicitation(error, connection)
    }

    throw error
  }
}
```

---

## C.5 MCP 资源访问

### C.5.1 资源类型

```typescript
/**
 * MCP 资源
 */
type MCPResource = {
  uri: string           // 资源 URI
  name: string          // 显示名称
  description?: string  // 描述
  mimeType?: string     // MIME 类型
}
```

### C.5.2 资源读取

```typescript
/**
 * 读取 MCP 资源
 */
async function readMCPResource(
  serverName: string,
  uri: string
): Promise<string> {
  const connection = getMCPConnection(serverName)

  const result = await connection.readResource({ uri })

  // 处理资源内容
  if (result.contents.length === 1) {
    const content = result.contents[0]
    if (content.type === 'text') {
      return content.text
    }
  }

  throw new Error('Unsupported resource format')
}
```

---

## C.6 MCP 认证

### C.6.1 OAuth 认证流程

```
┌─────────────────────────────────────────────────────────────────┐
│                    OAuth 流程                                   │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  1. 启动本地回调服务器 (callbackPort)                           │
│                                                                 │
│  2. 获取授权端点元数据 (authServerMetadataUrl)                  │
│                                                                 │
│  3. 构建授权 URL                                                │
│     └── 包含 client_id, redirect_uri, scope                    │
│                                                                 │
│  4. 打开浏览器让用户授权                                        │
│                                                                 │
│  5. 用户授权后重定向到本地服务器                                │
│                                                                 │
│  6. 接收授权码，交换访问令牌                                    │
│                                                                 │
│  7. 存储令牌，完成认证                                          │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### C.6.2 令牌管理

```typescript
/**
 * 存储 OAuth 令牌
 */
async function storeOAuthToken(
  serverName: string,
  token: {
    access_token: string
    refresh_token?: string
    expires_at?: number
  }
): Promise<void> {
  // 使用系统密钥库存储
  await keychain.set(`mcp_oauth_${serverName}`, JSON.stringify(token))
}

/**
 * 获取 OAuth 令牌
 */
async function getOAuthToken(serverName: string): Promise<string | null> {
  const stored = await keychain.get(`mcp_oauth_${serverName}`)
  if (!stored) return null

  const token = JSON.parse(stored)

  // 检查是否过期
  if (token.expires_at && Date.now() > token.expires_at) {
    // 刷新令牌
    return await refreshOAuthToken(serverName, token.refresh_token)
  }

  return token.access_token
}
```

---

## C.7 MCP 工具命名

### C.7.1 命名规则

```
格式: mcp__<server>__<tool>

示例:
- mcp__github__create_issue
- mcp__linear__get_ticket
- mcp__slack__send_message
```

### C.7.2 前缀控制

```typescript
// 默认：带前缀
// mcp__github__create_issue

// 无前缀模式 (CLAUDE_AGENT_SDK_MCP_NO_PREFIX)
// create_issue (直接使用工具名)
```

---

## C.8 最佳实践

### C.8.1 MCP 配置清单

- [ ] 服务器配置是否正确？
- [ ] 环境变量是否安全存储？
- [ ] 是否配置了适当的超时？
- [ ] 是否处理了认证失败？
- [ ] 是否有错误恢复机制？

### C.8.2 常见错误

```json
// ❌ 错误：硬编码密钥
{
  "mcpServers": {
    "my-server": {
      "env": {
        "API_KEY": "sk-xxxxx"  // 不要硬编码
      }
    }
  }
}

// ✅ 正确：使用环境变量引用
{
  "mcpServers": {
    "my-server": {
      "env": {
        "API_KEY": "${MY_API_KEY}"  // 从环境变量读取
      }
    }
  }
}
```

### C.8.3 调试技巧

```bash
# 启用 MCP 调试日志
export CLAUDE_DEBUG_MCP=1

# 查看连接状态
/doctor

# 重新连接 MCP
/reload-plugins
```

---

## C.9 小结

MCP 是扩展智能体能力的关键机制：

1. **传输方式**：stdio, sse, http, ws
2. **配置管理**：多级配置，安全存储
3. **连接生命周期**：发现、连接、注册、清理
4. **工具调用**：命名规则，错误处理
5. **认证机制**：OAuth 流程，令牌管理

---

*返回：[第 13 章：检查清单与最佳实践](./13-checklist.md)*