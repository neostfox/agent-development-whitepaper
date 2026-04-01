# 附录 A：记忆系统

> 记忆系统让智能体能够跨会话持久化知识，本附录详细阐述记忆类型、存储机制和使用模式。

---

## A.1 记忆系统概述

### A.1.1 为什么需要记忆

智能体在多轮对话中积累的知识如果丢失，会导致：

```
问题场景：

会话 1:
用户: 我使用 TypeScript 和 React
Agent: [理解并适配]

会话 2 (新会话):
用户: 写一个组件
Agent: [重新询问用户使用什么技术]
```

记忆系统解决跨会话知识保留问题。

### A.1.2 设计原则

```
┌─────────────────────────────────────────────────────────────────┐
│                    记忆设计原则                                  │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  不可推导 ──── 只存储无法从代码/配置推导的信息                   │
│                                                                 │
│  分类清晰 ──── 四种类型覆盖不同场景                             │
│                                                                 │
│  自动管理 ──── 系统自动加载和更新                               │
│                                                                 │
│  隐私优先 ──── 敏感信息标记为 private                           │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## A.2 记忆类型

### A.2.1 四种记忆类型

```typescript
/**
 * 记忆类型
 */
type MemoryType =
  | 'user'      // 用户偏好
  | 'feedback'  // 反馈指导
  | 'project'   // 项目信息
  | 'reference' // 外部引用
```

### A.2.2 User 记忆

**用途：** 记录用户的角色、偏好、知识背景。

```markdown
---
name: user_role
description: User is a senior backend engineer
type: user
---

User has 10 years of Go experience, new to React.
Frame frontend explanations in terms of backend patterns.
```

**保存时机：** 学习到用户的角色、偏好、技能水平。

**使用场景：** 个性化响应，适应用户背景。

### A.2.3 Feedback 记忆

**用途：** 记录用户对工作方式的指导。

```markdown
---
name: testing_feedback
description: Integration tests must use real database
type: feedback
---

Integration tests must hit a real database, not mocks.

**Why:** Prior incident where mock/prod divergence masked a broken migration.
**How to apply:** All integration tests must connect to test database instance.
```

**保存时机：** 用户纠正或确认非显而易见的做法。

**使用场景：** 避免重复犯同样的错误，保持一致的工作方式。

### A.2.4 Project 记忆

**用途：** 记录项目特定的上下文信息。

```markdown
---
name: merge_freeze
description: Merge freeze for mobile release
type: project
---

Merge freeze begins 2026-03-05 for mobile release cut.

**Why:** Mobile team needs stable main branch.
**How to apply:** Flag any non-critical PR work after this date.
```

**保存时机：** 学习到项目相关的决策、约束、计划。

**使用场景：** 理解项目上下文，做出更合适的建议。

### A.2.5 Reference 记忆

**用途：** 记录外部系统资源的引用。

```markdown
---
name: linear_tracking
description: Pipeline bugs tracked in Linear
type: reference
---

Pipeline bugs are tracked in Linear project "INGEST".
```

**保存时机：** 学习到外部系统的位置和用途。

**使用场景：** 快速定位外部资源。

---

## A.3 存储机制

### A.3.1 存储位置

```
~/.claude/
├── memory/
│   ├── MEMORY.md          # 入口索引文件
│   ├── user/
│   │   └── user-role.md
│   ├── feedback/
│   │   └── testing-feedback.md
│   ├── project/
│   │   └── merge-freeze.md
│   └── reference/
│       └── linear-tracking.md
└── projects/
    └── <project-slug>/
        └── memory/        # 项目级记忆
            └── MEMORY.md
```

### A.3.2 文件格式

```markdown
---
name: <memory-name>
description: <one-line description>
type: <user|feedback|project|reference>
---

<Memory content>

**Why:** <Reason this memory exists>
**How to apply:** <When/where this applies>
```

### A.3.3 入口文件限制

```typescript
/**
 * 入口文件限制
 */
const MAX_ENTRYPOINT_LINES = 200    // 最大行数
const MAX_ENTRYPOINT_BYTES = 25000  // 最大字节数 (~25KB)
```

入口文件 `MEMORY.md` 是索引，不应包含详细内容。详细内容应放在单独的文件中。

---

## A.4 记忆生命周期

### A.4.1 加载流程

```
会话启动
    │
    ▼
检查记忆是否启用 (isAutoMemoryEnabled)
    │
    ├── 禁用 → 跳过加载
    │
    └── 启用 → 加载记忆目录
              │
              ▼
         解析 MEMORY.md
              │
              ▼
         注入系统提示
```

### A.4.2 写入流程

```
识别记忆内容
    │
    ▼
确定记忆类型
    │
    ▼
确定存储范围 (private/team)
    │
    ▼
检查是否已存在相同记忆
    │
    ├── 存在 → 更新或跳过
    │
    └── 不存在 → 创建新记忆文件
                 │
                 ▼
            更新 MEMORY.md 索引
```

### A.4.3 记忆过期

记忆应该有明确的时效性：

```markdown
---
name: merge_freeze
description: Merge freeze for mobile release
type: project
expires: 2026-03-10
---

Merge freeze until 2026-03-05.
**How to apply:** Check if date has passed before applying.
```

---

## A.5 私有 vs 团队记忆

### A.5.1 范围选择

| 类型 | 默认范围 | 团队范围条件 |
|------|----------|-------------|
| **user** | 总是私有 | 无 |
| **feedback** | 私有 | 项目级约定时团队 |
| **project** | 偏向团队 | 项目级信息 |
| **reference** | 团队 | 通常团队 |

### A.5.2 存储位置

```
私有记忆：
~/.claude/memory/

团队记忆：
<project>/.claude/memory/
```

---

## A.6 最佳实践

### A.6.1 什么不应该保存

```
不要保存：

❌ 代码模式     → 可通过 grep 分析
❌ 架构信息     → 可从代码推导
❌ Git 历史     → git log 可查
❌ 文件结构     → 文件系统可查
❌ 敏感凭证     → 使用密钥管理
```

### A.6.2 记忆质量检查

- [ ] 信息是否可从代码推导？
- [ ] 记忆是否有明确的应用场景？
- [ ] 是否包含 "Why" 说明？
- [ ] 是否有 "How to apply" 指导？
- [ ] 是否设置了过期时间（如适用）？

### A.6.3 记忆维护

```bash
# 查看记忆
cat ~/.claude/memory/MEMORY.md

# 编辑记忆
vim ~/.claude/memory/feedback/testing-feedback.md

# 清理过期记忆
rm ~/.claude/memory/project/merge-freeze.md
# 更新索引
```

---

## A.7 小结

记忆系统是智能体跨会话保留知识的关键能力：

1. **四种类型**：user, feedback, project, reference
2. **存储机制**：MEMORY.md 索引 + 独立文件
3. **范围控制**：私有 vs 团队
4. **质量标准**：不可推导、有 Why、有 How to apply

---

*返回：[第 13 章：检查清单与最佳实践](./13-checklist.md)*