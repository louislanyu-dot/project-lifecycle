# 代码完整性清单

检查模板，使用时将 `[项目目录]` 替换为实际路径。

## 一、服务端

- [ ] 所有路由文件都在入口文件（index.js/app.js）中注册
- [ ] 每个路由的路径无重复/错误挂载（如挂载在 `/api/traces` 下但定义 `get("/traces")`）
- [ ] 所有 `process.env.*` 变量在部署文档中有说明
- [ ] 数据库 DDL 文件（SQL 或迁移脚本）与当前代码使用的表结构一致
- [ ] PG 生产 DDL 不缺少迁移脚本中新增的表
- [ ] 种子数据脚本可用（无硬编码的绝对路径）
- [ ] 无未使用的 dead route 文件

## 二、前端

- [ ] 所有页面在路由表中注册
- [ ] 每个路由有对应的渲染 handler
- [ ] API 客户端对象覆盖了所有被前端调用的后端端点
- [ ] API 客户端对象上存在所有被调用的 HTTP 方法（get / post / put / patch / delete）
- [ ] 通用 HTTP 方法的动词与后端期望一致（PATCH 不是 PUT）
- [ ] 所有硬编码的 URL/路径可在环境变量中覆盖

## 三、环境变量

- [ ] 所有生产必需的环境变量在 `DEPLOY_HANDOFF.md` 中列出
- [ ] 每个变量有说明、默认值、未设置时的行为
- [ ] 前端开发代理变量（如 `VITE_API_PROXY_TARGET`）不被误当成生产变量
- [ ] 测试专用变量（如 `TEST_BASE`）与生产变量分开标注

## 四、数据库

- [ ] DDL 与当前迁移状态一致（用 `diff` 或 checklist 比对）
- [ ] PG DDL 文件包含了所有 SQLite 迁移脚本中的表
- [ ] 种子数据不包含硬编码的绝对文件路径
- [ ] 种子数据脚本不需要交互输入（可无人值守执行）

## 五、硬编码值

搜索以下模式，确认每个实例是可配置的或明确标注为预期行为：
- [ ] 文件路径不包含 `C:/Users/`、`/home/` 等用户特定路径
- [ ] 端口号不写死（通过环境变量或配置读取）
- [ ] 前端 API 基础路径不写死完整域名

## 六、错误处理

- [ ] 每个路由处理器有 try/catch（或全局错误中间件）
- [ ] SSE 端点检测客户端断连（`req.on('close')`）
- [ ] 错误响应不泄露 `e.message` 中的内部实现细节
- [ ] 无遗漏的未处理 Promise rejection

## 七、TODO / 死代码

- [ ] 源代码中无未解决的 TODO/FIXME/HACK/XXX 注释
- [ ] 无临时文件、日志文件、测试产物被提交
- [ ] 无重复的初始化脚本（如 `create-db.js` 和 `create-db-pg.js` 内容重复）

## 自动化检测命令

```bash
# 路由注册检查
grep "app.use\|router\." [入口文件]

# 环境变量使用
grep -rn "process.env\." --include="*.js" | grep -v node_modules

# 硬编码路径
grep -rn "[A-Z]:/" --include="*.js" --include="*.json"

# 错误处理覆盖
grep -rn "catch\|\.catch" --include="*.js" | grep -v node_modules

# TODO 标记
grep -rn "TODO\|FIXME\|HACK\|XXX" --include="*.js" --include="*.ts"
```
