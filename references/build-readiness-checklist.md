# 构建与测试就绪清单

检查模板，使用时将 `[项目目录]` 替换为实际路径。

## 一、启动与关闭

- [ ] 启动序列明确（dotenv → 中间件 → 路由 → 迁移 → listen）
- [ ] listen 调用前无阻塞操作（同步迁移可能导致启动超时）
- [ ] listen 有 error 事件处理（端口占用时优雅报错）
- [ ] `SIGTERM` 和 `SIGINT` 信号有处理（优雅关闭）
- [ ] 关闭逻辑包含：结束活跃连接、关闭 DB 连接池、清理临时文件
- [ ] 迁移失败不会静默导致服务器空跑

## 二、前端构建

- [ ] `npm run build` 可成功执行（无 TypeScript 错误、无 Vite 错误）
- [ ] `dist/` 输出目录结构正确（index.html + assets/）
- [ ] index.html 引用资源的路径正确（绝对路径 `/assets/...` 还是相对路径）
- [ ] `vite.config.js` 的 `base` 配置与部署路径一致
- [ ] 开发代理（Vite proxy）与生产托管方式之间的关系已文档化

## 三、数据库连接

- [ ] 开发库（SQLite）和生产库（PG）之间的切换逻辑明确
- [ ] PG 连接池配置合理（max connections、idle timeout）
- [ ] 连接失败时有明确的错误处理（不静默回退到 SQLite）
- [ ] 手动列名映射（camelCase）覆盖了所有被查询的列

## 四、测试

- [ ] `package.json` 中有 `test` 脚本
- [ ] `npm test` 可独立运行（不依赖预先启动的服务器更佳）
- [ ] 测试覆盖关键路径（认证、CRUD、SSE 流）
- [ ] 测试不依赖开发数据库的特定状态（可重复运行）
- [ ] 无 flaky 测试被标记为强制通过

## 五、Node 版本与依赖

- [ ] `.nvmrc` 或 `engines` 字段指定了 Node 版本
- [ ] 使用了需要特定 Node 版本的特性（如 `node:sqlite`）且已在文档中标注
- [ ] 原生模块（如 bcrypt）在目标平台（Linux）上可编译
- [ ] `npm ci` 可成功完成（lock 文件可用）

## 六、日志

- [ ] 请求日志中间件已配置（morgan 或 pino）
- [ ] 错误日志包含时间戳和足够的上下文信息
- [ ] 日志输出到 stdout/stderr（容器友好）
- [ ] 不存在把 `console.error` 降级为 `console.log` 的情况

## 七、健康检查

- [ ] `GET /api/health` 端点存在
- [ ] 健康检查探查了数据库连接（而不仅仅是返回硬编码 200）
- [ ] 存在独立的就绪检查（可选，K8s 部署时建议）

## 八、容器化

- [ ] Dockerfile 存在且可构建
- [ ] docker-compose.yml 包含所有必要服务（应用 + DB + 可选反向代理）
- [ ] 应用容器不使用 root 用户运行
- [ ] 应用配置通过环境变量注入（不 baked into image）

## 九、CI/CD

- [ ] 存在 `.github/workflows/` 或等效 CI 配置
- [ ] CI 流程包含：install → build → test → lint
- [ ] CI 流程包含安全扫描（npm audit / CodeQL）
- [ ] 部署流程有文档说明

## 自动化检测命令

```bash
# 构建
cd [项目目录] && npm run build

# 测试
cd [项目目录] && npm test

# 端口占用检查
lsof -i :[端口] 2>/dev/null || netstat -an | grep [端口]

# 依赖漏洞
npm audit

# Docker 构建
docker build -t [image-name] .
```
