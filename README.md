# project-lifecycle

[简体中文](./README.md) | [English](./README.en.md)

`project-lifecycle` 是一个可复用的 agent skill，用于把已确认的产品方案推进到可交付状态。它管理多 agent 协作体系、产品级全链路验收和交付前四维审计，覆盖从方案到交付的工程全流程。

它采用通用的 `SKILL.md` 组织方式，而不是绑定某一个平台的专属提示词格式，因此可以适配 Claude Code、Codex 以及其他支持 skill / instruction bundle 机制的 agent 系统。

## 适用场景

- `项目启动`：新项目搭建 CLAUDE.md 多 agent 协作体系、Memory 持久化结构、任务拆分
- `迭代验收`：多轮代码改动后的全链路回归验收，拦截遗漏缺陷
- `交付审计`：部署或交接前的 Git 状态、安全、代码完整性、构建就绪四维并行扫描
- `断点续接`：跨会话恢复项目进度，自动判断当前阶段并继续

## 这个 Skill 能做什么

- 自动判断项目所处阶段（初始化 / 迭代 / 交付），激活对应流程
- 生成项目的 CLAUDE.md 职责边界表和子会话 prompt 模板
- 将 PRD 功能模块拆分为可并行构建的任务树
- 管理 worktree 隔离的子会话委派——总控不直接改业务代码
- 执行产品级全链路验收：6 条核心纪律 + 从 PRD 动态生成的验收路线 + 逐模块检查表 + 13 项实战检查清单
- 缺陷按根因三级分类（事实错误 / 推断错误 / 假设未验），仅 CRITICAL 和 HIGH 阻塞交付
- 交付前启动四个独立 agent 并行审计，按 CRITICAL / HIGH / MEDIUM / LOW 四级汇总
- 生成 `DEPLOY_HANDOFF.md` 和 `DEPLOY_TASKS.md` 部署交接文档
- 跨会话断点续接——通过 Memory 记录项目阶段和进度，下次调用自动恢复
- 上游可衔接 prd-dialogue-writer，从已确认的 PRD 直接提取任务树和验收标准

## 和 prd-dialogue-writer 的关系

```
prd-dialogue-writer          project-lifecycle
       │                           │
  定义"做什么"                执行"怎么做"
       │                           │
  PRD 已确认 ──── 交接点 ────→ 任务拆分
                               agent 编排
                               构建循环
                               全链路验收
                               交付审计
```

两个 skill 可联动使用：prd-dialogue-writer 产出 PRD 确认后，project-lifecycle 从其「功能模块」节提取任务树，从「验收条件」节提取检查清单，从「指标、依赖与风险」节提取非功能基线。

## 仓库结构

```text
.
├── SKILL.md
├── README.md
├── README.en.md
├── LICENSE
├── downloads/
│   ├── project-lifecycle-v1.0.0.zip
│   └── checksums.txt
└── references/
    ├── git-audit-checklist.md          ← Git 状态审计模板
    ├── security-audit-checklist.md     ← 安全审计模板
    ├── code-completeness-checklist.md  ← 代码完整性审计模板
    ├── build-readiness-checklist.md    ← 构建与测试就绪审计模板
    └── memory-management.md            ← Memory 体系规范
```

## 安装

把这个目录复制到你的 agent skill 目录中。

如果是 Claude Code，把仓库放到 skills 目录并按 Claude Code 的约定加载 `SKILL.md`。

如果是 Codex，常见安装路径示例：

```powershell
Copy-Item -Recurse -Force .\project-lifecycle $env:USERPROFILE\.codex\skills\
```

然后重启 Codex 或开启一个新会话。

如果是其他 agent 系统，把仓库放到对应的 skills 目录，并按该系统的约定加载 `SKILL.md`。

## 下载版本

当前版本：

- [project-lifecycle-v1.0.0.zip](./downloads/project-lifecycle-v1.0.0.zip)
- [SHA256 校验文件](./downloads/checksums.txt)

## 使用示例

- 新项目启动：`Use project-lifecycle to set up the project's multi-agent collaboration rules, CLAUDE.md and memory structure.`
- 验收验证：`Use project-lifecycle to run a full-chain acceptance test on the latest changes.`
- 交付审计：`Use project-lifecycle to run a pre-deployment audit and generate handoff documents.`
- 上下游联动：`I've confirmed the PRD from prd-dialogue-writer. Use project-lifecycle to start the engineering phase.`

## 适用项目类型

- 有前后端的 Web 应用
- 纯后端 API 服务
- AI / LLM 增强型产品
- 需要多 agent 协作的中大型项目

不适用于：
- 纯文档或纯配置仓库（无运行时代码）
- 单文件脚本或一次性工具
- 需求未明确且无法提供任何目标/用户/边界信息的项目

## 说明

- Skill 内容以中文为主，因为初始设计场景是中文产品的工程执行。审计 agent prompt 等子会话通信建议使用英文以节省 token。
- 详细规则和检查清单拆分在 `references/` 中，以保持主 skill 精简。
- 这个项目不替代 PRD 写作、UI 设计或技术架构设计——它执行的是方案确认之后的工程和交付阶段。
- 所有检查清单和模板不绑定具体技术栈，使用时代入项目实际的文件路径和依赖名称。

## License

MIT
