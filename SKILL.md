---
name: project-lifecycle
description: 从方案到交付的全生命周期执行引擎。承接已确认的 PRD，管理多 agent 协作体系、产品级全链路验收、交付前四维审计。适用场景：PRD 确认后进入工程阶段、多轮迭代修复后的回归验收、部署/交接前的完整性审查。上游可衔接 prd-dialogue-writer。
---

# Project Lifecycle

## 核心目标

把已确认的产品方案推进到可交付状态。

不做需求澄清或 PRD 写作（那是上游的事），做三件事：
- **搭台子**：建立项目的多 agent 协作体系和职责边界
- **跑验收**：每轮改动后按全链路标准验证，不放过遗漏
- **锁交付**：部署/交接前四维并行审计，按严重级别排序

### 三个原则

1. **总控不碰业务代码**。总控负责读代码、派任务、审结果、做决策。业务代码的修改必须在隔离的 worktree 子会话中执行。
2. **验收不是一次性的事**。每轮修复后都要跑，不能用"上次验过了"替代。
3. **发现缺陷不边测边修**。先汇总完，再统一评估优先级，批量修复。

---

## 适用边界

### 本 skill 负责

- 搭建项目的 CLAUDE.md 多 agent 协作规则
- 将 PRD 功能模块拆分为可并行构建的任务树
- 每轮代码改动后的全链路回归验收
- 交付前的四维安全/审计扫描
- 生成部署交接文档

### 本 skill 不负责

- 需求发现、用户访谈、PRD 写作（→ prd-dialogue-writer）
- 视觉设计、高保真原型
- 技术选型调研（可委派子 agent 做，但 skill 本身不管）
- 上线后的运维、监控、事故响应

### 和 prd-dialogue-writer 的关系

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

本 skill 可以从 prd-dialogue-writer 的产出直接启动。当用户提供已确认的 PRD 时：
- 从「功能模块」节提取任务树
- 从「验收条件」节提取检查清单
- 从「指标、依赖与风险」节提取非功能基线
- 从「待确认事项」节识别遗留风险

**无 PRD 时的替代方案**：如果用户没有 PRD 但有明确的需求描述（口头说明、issue 列表、设计稿截图等），在阶段一中先做一轮快速收敛——列出从对话中可提取的目标、用户、主流程、功能模块，让用户确认后再进入阶段二。如果用户连这些都无法提供，建议先用 prd-dialogue-writer。

---

## 阶段路由

skill 被调用后，先读 memory 判断断点续接（见「断点续接」节），再判断当前阶段。

判断规则（按优先级，命中即停）：
1. 用户消息含"部署/交接/上线/审计/推送" → **阶段三：交付**（覆盖其他阶段）
2. memory 中记录了「上次阶段」且任务未完成 → 恢复到该阶段继续
3. 项目无 CLAUDE.md → **阶段一：初始化**
4. 有 CLAUDE.md，且满足以下任一条件 → **阶段二：迭代**
   - `git status` 显示有未提交的改动
   - 自上次验收后有新的 commits 未被验收
   - 用户明确要求"验收"或"验证"

### 阶段一：初始化（搭台子）

**目标**：建立项目的基础协作体系。

**执行步骤**：
1. 生成项目的 CLAUDE.md，包含职责边界表、子会话 prompt 模板、子 Agent 行为规范、修复验证流程、启动流程、测试命令
2. 初始化 memory 目录结构
3. 如果用户提供了已确认的 PRD（或替代需求描述），拆分为任务树并按依赖排序
4. 在 memory 中写入 `project_status.md`，记录项目名称、技术栈、目录结构、当前阶段

**CLAUDE.md 职责边界表模板**：

```markdown
## 职责边界

### 总控可直接执行（不委派）

| 类别 | 示例 |
|------|------|
| 文件读取/搜索 | Read、Grep、Glob |
| Memory 管理 | 读写 memory 文件 |
| 服务器/浏览器 | 启动停止 dev server、预览、截图 |
| Git 操作 | add、commit、merge（仅文档/配置） |
| 测试运行 | npm test、playwright test |

### 必须委派子会话（Agent + isolation: "worktree"）

以下文件类型的任何修改都不得直接操作：
- [项目特定的业务源码路径模式]
- [项目特定的公共层路径]
- [项目特定的样式/数据文件路径]
```

**子会话 prompt 模板**（四段式，对照真实填写示例）：

```markdown
## 范围锁死
只修改以下文件：
- server/src/routes/auth.js
- server/src/index.js

## 禁止
- 不碰其他路由文件
- 不修改 db.js、中间件
- 不修改前端文件

## 目标
1. switch-role 路由缺少权限等级校验——operator 可通过 {"role":"admin"} 提权。
   添加 ROLE_LEVEL 常量，在角色切换前检查目标等级 ≤ 当前等级。
2. CORS 回退到通配符 "*" ——未设置 CORS_ORIGIN 时拒绝启动。

## 验收标准
- operator 调用 switch-role 到 admin → 403 FORBIDDEN
- approver 调用 switch-role 到 admin → 403 FORBIDDEN
- admin 调用 switch-role 到任何角色 → 200 OK
- CORS_ORIGIN 未设置 → 进程 exit(1)
```

**关键规则**：
- 「范围锁死」列出具体文件路径，不用模式或目录
- 「禁止」列出绝对不能碰的文件和不能做的操作
- 「目标」写清楚现状缺陷和修复方案，不写模糊的"修复 X 问题"
- 「验收标准」是可验证的断言，能用 curl 或浏览器直接测试

### 阶段二：迭代（构建 + 验收）

**目标**：控制代码改动质量，每轮改动后验证。

**循环流程**：
```
待修复项 → 拆分任务 → 并行委派 → merge → 冒烟验证 → 全链路验收
                                                      │
                                              缺陷清单 ← 有缺陷
                                                      │
                                              无 CRITICAL/HIGH
                                                      │
                                              进入阶段三
```

**执行步骤**：
1. **拆分任务**：将待修复/待构建的内容拆为独立任务，标注依赖关系。同一文件的改动合并为一个任务。
2. **并行委派**：无依赖的任务分配给多个 worktree agent 同时改。修改同一文件的 agent 必须串行。
3. **合并验证**：全部 agent 完成后 merge，跑冒烟检查（build 不报错、server 能启动）。
4. **全链路验收**：按下方「验收标准」节执行。
5. **缺陷汇总**：发现的问题不边测边修，先记录、分类、评估优先级。
6. **退出判定**：仅 CRITICAL 和 HIGH 缺陷阻塞交付。MEDIUM 和 LOW 记录在交接文档中，不阻断进入阶段三。如果连续两轮验收无新增 CRITICAL/HIGH 缺陷，可退出迭代。

**agent 并行度规则**：
- 修改同一文件的 agent 不能并行
- 修改不同文件的 agent 可全部并行
- 每个 agent 必须声明 `isolation: "worktree"`
- 每个 agent 必须指定 `subagent_type: "general-purpose"`（Plan agent 只出方案不改代码）

#### 子 Agent 行为规范

委派给子 agent 的每次修改任务，子 agent 必须遵守：

- **最小改动**：只改任务相关的行，不改相邻代码、注释、格式、引号风格
- **风格匹配**：匹配项目现有代码风格，即使与你的习惯不同
- **清理自己的死代码**：改动造成的死代码（import / 变量 / 函数）自己清理；改动前就存在的 dead code 只标注不修改
- **先复现再修复**：修 bug 时先确认问题可复现，再改代码，改后验证通过
- **模糊任务先澄清**：把模糊任务转化为可验证目标后再动手

#### 修复验证流程

子 agent 完成修改后，按以下路径验证：

| 变更类型 | 验证路径 |
|---------|---------|
| 前端 | 修改代码 → build 通过 → 浏览器/Playwright 验证 → 汇报结果 |
| 后端 | 修改代码 → 重启 server → curl/API 合约测试验证 → 汇报结果 |
| 全栈 | 后端变更流程 → 前端变更流程 → E2E 验证 |

### 阶段三：交付（审计 + 交接）

**目标**：确保没有遗漏的严重问题，生成交接文档。

**执行步骤**：

1. **四维并行审计**：同时启动四个 agent，每个按对应的 reference checklist 扫描：

| 维度 | 检查内容 | 对应 reference |
|------|---------|---------------|
| Git 状态 | 分支同步、stash、worktree、冲突标记 | `references/git-audit-checklist.md` |
| 安全 | 密钥暴露、权限校验、列名注入、CORS、速率限制 | `references/security-audit-checklist.md` |
| 代码完整性 | 路由注册、API 覆盖、env 变量、DB 表一致性、硬编码 | `references/code-completeness-checklist.md` |
| 构建就绪 | 优雅关闭、健康检查、日志、Docker、测试 | `references/build-readiness-checklist.md` |

**审计 agent prompt 示例**（建议发给子 agent 的 prompt 用英文——token 效率更高——检查项内容不变）：

```
Conduct a thorough security audit of [项目路径].

Check ALL of these:
1. Hardcoded secrets (grep for sk-, api_key, password, token, JWT_SECRET)
2. Auth bypass risks — are all write endpoints protected by auth middleware?
   Does role switching have privilege escalation guard?
3. SQL injection — any string concatenation of user input into SQL?
   Any PATCH endpoints using Object.keys(req.body) directly as column names?
4. CORS — is it using wildcard *? Is CORS_ORIGIN required to be set?
5. Rate limiting — is it enabled globally? Auth-specific?
6. Dependencies — npm audit results, deprecated packages
7. .env tracking — is .env in .gitignore? Any committed .env files?

Report findings by severity: CRITICAL / HIGH / MEDIUM / LOW
Each finding must include: file path, line number, what's wrong, fix suggestion
```

2. **汇总去重**：合并四个 agent 的结果，去重，按严重级别排序：
   - **CRITICAL**：安全漏洞、数据丢失、主流程断裂 → 必须修
   - **HIGH**：生产不可用的缺陷、重要防护缺失 → 建议修
   - **MEDIUM**：非功能完善项、已知限制 → 标注进交接文档
   - **LOW**：代码风格、优化建议 → 记录不阻断

3. **修复 CRITICAL/HIGH**：委派子 agent 修复，修复后仅重新审计被修改的维度。
4. **生成交接文档**：输出 `DEPLOY_HANDOFF.md`（分支信息、启动命令、环境变量、安全修复清单、已知待处理）和 `DEPLOY_TASKS.md`（可复制的部署命令清单——容器配置、环境变量设置、DB 迁移脚本、运维团队操作入口）。

---

## 断点续接

### 跨会话恢复

每次阶段结束时，在 memory 中写入当前进度。下次 skill 被调用时，先读 memory 恢复上下文。

**进度记录格式**（以 `project_status.md` 为例）：
```markdown
---
name: project-status
description: 当前项目阶段和进度
metadata:
  type: project
---

当前阶段：[阶段一/二/三] — [进行中/已完成]
本轮状态：[已完成/未完成的具体描述]
待处理： [下一项要做的]
分支：   [分支名] @ [commit hash]
上轮验收结果：[如有] 通过 X / 跳过 Y / 失败 Z
```

**skill 被调用时的恢复逻辑**：
1. 读 `MEMORY.md` → 找到 `project_status.md`（或最新的 project 类 memory）
2. 如果有「当前阶段」未标记「已完成」→ 直接从断点继续
3. 如果标记为「已完成」→ 自动推进到下一阶段
4. 如果无 memory → 从阶段路由的第一步开始

### Memory 维护规则

skill 运行过程中持续维护 memory：

| 类型 | 保存时机 | 内容示例 |
|------|---------|---------|
| user | 了解用户角色/偏好时 | 用户是 PM 还是全栈、偏好简短回复 |
| feedback | 用户纠正方法或确认做法时 | 不要 mock DB、需要逐字段审查 |
| project | 每个阶段开始/结束时 | 当前阶段、分支、commit 链、验收结果 |
| reference | 发现外部资源时 | API 文档链接、设计稿地址、PRD 路径 |

详细规范见 `references/memory-management.md`。

---

## 验收标准

### 核心纪律

1. **模拟真实用户**：从入口操作走到终点，不跳步。不因为"这段之前验过"而跳过。
2. **禁止代码捷径**：不用 eval 跳过交互、不直接 URL 跳到已有数据的页面、不手动改 DB 绕过正常流程。
3. **AI 等待**：如项目涉及 SSE / WebSocket / 长时间异步任务，等足上限时间（通常 5 分钟），超时才判阻塞。
4. **卡住就重来**：同一操作连续失败后记录根因，从头重试，上限 5 次。
5. **不边测边修**：验收过程中只记录问题，验收完统一评估优先级再修。
6. **逐字段审查**：页面/API 响应中每个字段都要检查——`null` / `—` / `加载中…` / `undefined` / `[object Object]` / fixture 残留分别判定根因。

### 验收路线生成

验收路线从 PRD 的「功能模块」和「流程与核心方案」两节生成，不硬编码具体产品或页面。

**生成方法**：
1. 从「流程与核心方案」提取用户主链路（从入口到终点的完整路径）
2. 将主链路拆为串行阶段（每个阶段是用户连续操作的一段，阶段之间需要前序阶段的数据）
3. 每个阶段内列出涉及的功能模块（从「功能模块」节提取）
4. 对每个模块按下方「逐模块检查表」生成检查项

**路线结构**：
```
S1 [链路名] — 步骤1→步骤2→...→阶段终点
S2 [链路名] — 步骤N→...→阶段终点
S3 [配置+回归] — 配置中心→全局回归（如适用）
S4 [汇总] — 各阶段报告合并→去重→分类→根因→最终清单
```

### 逐模块检查表

每个功能模块至少检查：

| 检查项 | 适用范围 | 判定标准 |
|--------|---------|---------|
| 入口可达 | 全部 | 页面/端点可正常加载，0 error；network 无 failed 请求 |
| 数据来源 | 全部 | 展示字段从 API/DB 动态加载，非硬编码；检查 network/日志确认 |
| 持久化 | 全部 | 创建/编辑→保存→刷新/重新查询→数据保留且正确 |
| 权限边界 | 全部 | 无权限访问时返回明确错误（不能静默失败或返回空）；有权限正常操作 |
| 异常展示 | 有 UI 的项目 | 空数据、加载中、API 失败时不出现 `undefined`/`—`/英文占位符 |
| 状态一致性 | 全部 | 界面显示的字段值与 API/DB 中的实际值一致。界面反馈 ≠ 事实 |
| 上下文隔离 | 全部 | 带 ID 参数的列表页/端点只返回该上下文数据，不混入其他数据 |

### 缺陷分类

| 分类 | 定义 | 典型示例 |
|------|------|---------|
| 事实错误 | 代码实现与已确认的需求/接口契约不符 | 字段映射缺失、API 路径错误、HTTP 动词不匹配 |
| 推断错误 | 合理的实现推断被证明不成立 | JSON 格式兼容假设失效、SSE 完成时机判断错误 |
| 假设未验 | 需求未明确处开发者自行判断 | 权限边界模糊、超时处理策略缺失、空状态展示逻辑未定义 |

### 缺陷汇报格式

每项缺陷必须包含以下信息：

```
- 位置：文件:行号（前端用页面/操作步骤定位）
- 现象：实际输出 vs 预期输出
- 根因分类：事实错误 / 推断错误 / 假设未验
- 严重级别：CRITICAL / HIGH / MEDIUM / LOW
```

**验收报告汇总格式**：

| 模块 | 通过 | 跳过 | 失败 | 阻塞 | 状态 |
|------|------|------|------|------|------|
| [模块名] | N | N | N | N | ✅/⚠️/❌ |

- ✅ 全部通过 / ⚠️ 有 MEDIUM 及以下缺陷 / ❌ 有 CRITICAL 或 HIGH 缺陷
- 失败项附带根因分类和修复建议
- flaky 判定：同一项验证 3 次失败且错误信息不一致 → 标记为 flaky，不阻断

### 实战检查清单

以下来自多轮实战验收中暴露的遗漏，每轮验收必须覆盖。标注了适用范围的项在不匹配的项目类型中可以跳过：

| # | 适用范围 | 检查项 | 说明 |
|---|---------|--------|------|
| 1 | SSE/流式 | 中间态多次采样 | 流进行中至少采样 2 次，确认步骤渐进推进 |
| 2 | 全部 | 前后端双重验证 | 界面成功提示出现后查 DB/API 确认真实落库 |
| 3 | 全部 | 编辑数据刷新持久性 | 所有编辑保存后刷新/重新查询二次验证 |
| 4 | 全部 | 权限矩阵验收 | 每个写操作 × 每个角色至少抽验关键组合 |
| 5 | 有 UI | 事件触发可靠性 | 按钮首次无响应时用多种方式重试并记录差异 |
| 6 | 有 UI | 动态弹窗绑定 | innerHTML/动态注入的 UI 需验证操作按钮实际触发请求 |
| 7 | 全部 | 列表隔离性 | 带过滤参数的查询只返回匹配数据 |
| 8 | 有 UI | 假反馈检测 | success toast/提示验证是条件性的（依赖真实响应） |
| 9 | 全部 | flaky 判定与隔离 | 同验证 3 次错误不一致→flaky，标记不阻断 |
| 10 | 全部 | 数据卫生基线 | 验收前清理测试残留数据（fixture、seed 测试账号） |
| 11 | 有 UI | 弹窗预填一致性 | 编辑弹窗预填内容与当前数据一致，非模板默认值 |
| 12 | AI 项目 | AI 输出契约抽验 | AI 生成后抽验 JSON 关键字段完整性 |
| 13 | 全部 | 卡点诊断降级 | 同操作连续 3 次失败→停止重试，切底层诊断根因 |

---

## 审计维度

四维审计的详细检查清单（阶段三使用），详见四个 reference 文件。每个 agent 使用对应的 checklist 作为 prompt 基础，代入项目的实际文件路径、依赖名称、端口号。

---

## 输出产物

### 阶段一
- `CLAUDE.md`（项目代码目录下）
- `memory/` 目录初始化（`MEMORY.md` + 首次状态记录）
- `memory/project_status.md`（当前阶段标记）
- 任务拆分树（如提供了 PRD）

### 阶段二
- 每轮验收报告（模块清单 + 通过/跳过/失败/阻塞 + 缺陷列表 + 根因分类）
- 修复 commits
- `memory/project_status.md` 更新（迭代轮次、当前缺陷状态）

### 阶段三
- 四维审计合并报告（按 CRITICAL → LOW 排序，每项含文件:行号 + 修复建议）
- `DEPLOY_HANDOFF.md`（分支信息、启动命令、环境变量表、安全修复清单、已知待处理）
- `DEPLOY_TASKS.md`（可复制执行的部署命令清单，含容器配置、环境变量、DB 迁移）

---

## 推荐联动

本 skill 可以独立使用。以下联动为推荐方案，不影响独立运行。

### 上游：从 prd-dialogue-writer 启动

如果项目使用了 prd-dialogue-writer，可从其已确认的 PRD 直接提取任务树和验收标准（见「和 prd-dialogue-writer 的关系」节）。如果未使用 prd-dialogue-writer，由用户直接提供 PRD 文档或通过阶段一的快速收敛流程（见「无 PRD 时的替代方案」）启动。

### 下游：交接给部署方

当交付阶段全部完成、分支推送后，可输出以下交接入口：

> 部署分支已推送。建议在仓库内生成 `DEPLOY_HANDOFF.md` 和 `DEPLOY_TASKS.md` 作为交接文档。
>
> 运维/部署方操作入口：
> ```
> git clone <仓库URL>
> git checkout <部署分支>
> cd <代码目录>
> # 阅读 DEPLOY_HANDOFF.md 和 DEPLOY_TASKS.md
> ```

即使项目没有走阶段一和阶段二，也可以单独调用阶段三做部署前审计和交接文档生成。

---

## 阻断条件

### 阶段一阻断
- 用户无法提供任何目标/用户/边界信息且无 PRD → 建议先用 prd-dialogue-writer 产出 PRD

### 阶段二阻断
- build 失败 → 不允许进入验收，先修 build
- 存在 CRITICAL 级别缺陷未修复 → 不允许进入阶段三

### 迭代退出条件
- 连续两轮全链路验收无新增 CRITICAL 或 HIGH 缺陷
- MEDIUM 和 LOW 不阻塞退出，记录在交接文档的「已知待处理」中

### 阶段三阻断
- 存在未推送的 commit → 提示推送后再生成交接文档
- 存在 CRITICAL 级别审计发现 → 必须先修复再重新审计对应维度
