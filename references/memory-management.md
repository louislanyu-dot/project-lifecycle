# Memory 管理规范

## 文件结构

```
C:\Users\<user>\.claude\projects\<project-hash>\memory\
  MEMORY.md              ← 索引（每条一行，<150字符）
  user_role.md           ← 用户角色/偏好
  feedback_xxx.md        ← 用户反馈/规则
  project_xxx.md         ← 项目状态/决策
  reference_xxx.md       ← 外部资源引用
```

## 四类 Memory

### user — 用户画像
- **何时写**：了解用户角色、技术水平、偏好时
- **内容**：用户是什么角色（PM/工程师/全栈）、擅长什么、不擅长什么
- **用法**：回答技术问题时据此调整深度和类比

### feedback — 用户反馈/规则
- **何时写**：用户纠正你的做法，或确认了一个非显而易见的做法
- **内容结构**：规则本身 + **Why:**（背后的原因）+ **How to apply:**（何时启用）
- **关键**：正向反馈和负向反馈同样重要。用户不说"不对"但沉默接受一个不寻常做法，也是 feedback。

### project — 项目状态
- **何时写**：了解谁在做什么、为什么、在哪个分支上时
- **内容结构**：事实/决策 + **Why:**（动机/约束）+ **How to apply:**（如何影响后续建议）
- **注意**：项目状态衰减快。相对日期转为绝对日期。

### reference — 外部引用
- **何时写**：了解外部系统中的资源位置时
- **内容**：资源名称 + URL/路径 + 用途

## 什么不要写进 Memory

- 代码模式、架构、文件路径 → 读代码本身
- Git 历史、谁改了什么 → `git log` / `git blame`
- 调试解决方案 → 修在代码里，commit message 有上下文
- CLAUDE.md 已有的内容
- 当前对话的临时状态

## MEMORY.md 格式

```markdown
# Memory 索引

## 启动指令（新会话优先读）
- [Title](file.md) — 一行说明

## 用户规则 (feedback)
- [Title](file.md) — 一行说明

## 当前项目状态 (project)
- [Title](file.md) — 一行说明

## 参考文档 (reference)
- [Title](file.md) — 一行说明
```

规则：
- MEMORY.md 是索引，不是 memory 本身
- 每条一行，150 字符以内
- 不写 frontmatter
- 按语义分组，不按时间

## 单个 Memory 文件格式

```markdown
---
name: kebab-case-slug
description: 一行描述（用于判断相关性）
metadata:
  type: user | feedback | project | reference
---

正文。feedback/project 类型使用 Why/How to apply 结构。
用 [[name]] 链接到相关 memory。
```
