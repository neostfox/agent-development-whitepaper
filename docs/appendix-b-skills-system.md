# 附录 B：技能系统

> 技能系统让智能体能够快速调用预定义的工作流，本附录详细阐述技能定义、注册和使用机制。

---

## B.1 技能系统概述

### B.1.1 什么是技能

**技能（Skill）** 是预定义的提示模板，用户可以通过 `/skill-name` 快速调用。技能封装了常用的工作流程，减少重复输入。

```
无技能：
用户: 请帮我审查代码，检查代码质量、安全漏洞、性能问题...

有技能：
用户: /review-pr
Agent: [自动执行代码审查流程]
```

### B.1.2 技能类型

| 类型 | 来源 | 示例 |
|------|------|------|
| **内置技能** | 编译到 CLI | /commit, /review-pr |
| **磁盘技能** | 从目录加载 | 自定义工作流 |
| **MCP 技能** | 从 MCP 服务器 | 外部工具集成 |

---

## B.2 技能定义

### B.2.1 内置技能结构

```typescript
/**
 * 内置技能定义
 */
interface BundledSkillDefinition {
  // 基本信息
  name: string              // 技能名称
  description: string       // 描述
  aliases?: string[]        // 别名

  // 使用提示
  whenToUse?: string        // 何时使用
  argumentHint?: string     // 参数提示

  // 执行配置
  allowedTools?: string[]   // 可用工具
  model?: string            // 使用的模型
  context?: 'inline' | 'fork'  // 执行上下文

  // 用户交互
  userInvocable?: boolean   // 用户是否可调用
  isEnabled?: () => boolean // 是否启用

  // 扩展
  hooks?: HooksSettings     // 关联的 Hooks
  files?: Record<string, string>  // 附加文件

  // 提示生成
  getPromptForCommand(args: string, context: ToolUseContext): Promise<ContentBlock[]>
}
```

### B.2.2 注册内置技能

```typescript
/**
 * 注册内置技能
 */
registerBundledSkill({
  name: 'review-pr',
  description: 'Review a pull request',
  aliases: ['pr-review'],
  whenToUse: 'Review code changes in a PR',
  argumentHint: '<pr-number>',
  allowedTools: ['Read', 'Bash', 'Grep'],
  userInvocable: true,

  getPromptForCommand: async (args, context) => {
    const prNumber = args.trim()
    return [{
      type: 'text',
      text: `Review PR ${prNumber} for:
- Code quality
- Security issues
- Performance concerns
- Test coverage`,
    }]
  },
})
```

### B.2.3 磁盘技能格式

```markdown
---
name: my-skill
description: My custom skill
allowedTools:
  - Read
  - Edit
---

# My Skill

This skill does X, Y, Z.

## Steps

1. First step
2. Second step
```

---

## B.3 技能加载

### B.3.1 加载顺序

```
1. 内置技能 (bundled skills)
   └── 编译时包含

2. 用户技能
   └── ~/.claude/skills/

3. 项目技能
   └── <project>/.claude/skills/

4. MCP 技能
   └── 从 MCP 服务器动态生成
```

### B.3.2 技能发现

```typescript
/**
 * 加载技能目录
 */
async function loadSkillsDir(dir: string): Promise<Skill[]> {
  const skills: Skill[] = []

  // 遍历 .md 文件
  for (const file of await glob('*.md', { cwd: dir })) {
    const content = await readFile(join(dir, file))
    const skill = parseSkillMarkdown(content)
    skills.push(skill)
  }

  return skills
}
```

---

## B.4 技能调用

### B.4.1 用户调用

```
用户输入: /review-pr 123

系统处理:
1. 匹配技能名称
2. 提取参数 (123)
3. 调用 getPromptForCommand
4. 注入提示到对话
```

### B.4.2 Agent 调用

```typescript
// Agent 可以通过 SkillTool 调用技能
Skill({
  skill: 'review-pr',
  args: '123'
})
```

---

## B.5 最佳实践

### B.5.1 技能设计清单

- [ ] 技能是否有明确的使用场景？
- [ ] 描述是否清晰（一句话）？
- [ ] 是否设置了 whenToUse？
- [ ] 是否限制了必要的工具？
- [ ] 是否有参数提示？

### B.5.2 常见模式

```typescript
// 简单技能：快速命令
registerBundledSkill({
  name: 'commit',
  description: 'Create a git commit',
  getPromptForCommand: async () => [{
    type: 'text',
    text: 'Create a git commit for the current changes...',
  }],
})

// 参数技能：带参数的命令
registerBundledSkill({
  name: 'search',
  description: 'Search for a pattern',
  argumentHint: '<pattern>',
  getPromptForCommand: async (args) => [{
    type: 'text',
    text: `Search for "${args}" in the codebase...`,
  }],
})

// 复杂技能：多步骤工作流
registerBundledSkill({
  name: 'batch',
  description: 'Orchestrate parallel work',
  allowedTools: ['Agent', 'Read', 'Bash', 'Glob', 'Grep'],
  getPromptForCommand: async (args, ctx) => {
    // 返回复杂的多步骤提示
  },
})
```

---

## B.6 小结

技能系统是扩展智能体能力的便捷方式：

1. **内置技能**：编译时包含，开箱即用
2. **磁盘技能**：用户自定义，灵活扩展
3. **MCP 技能**：外部工具，集成扩展
4. **调用方式**：用户 `/skill` 或 Agent `Skill()`

---

*返回：[第 13 章：检查清单与最佳实践](./13-checklist.md)*