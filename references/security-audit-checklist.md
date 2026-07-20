# 安全审计清单

检查模板，使用时将 `[项目目录]` 替换为实际路径。

## 一、密钥与凭证

- [ ] 源代码中无硬编码的 API key（搜索 `sk-`、`api_key`、`apiKey`）
- [ ] 源代码中无硬编码的密码（搜索 `password`、`passwd`）
- [ ] `.env` 文件被 `.gitignore` 覆盖且未被追踪
- [ ] `.env.example` 中无真实的密钥值（只有占位符）
- [ ] JWT secret 无硬编码回退（未设置环境变量时进程应拒绝启动）
- [ ] 数据库连接串不使用硬编码值

## 二、认证与授权

- [ ] 注册端点仅管理员可调用
- [ ] 角色切换端点有权限等级校验（低权限不能切换到高权限）
- [ ] 所有写操作端点有认证中间件
- [ ] 所有写操作端点有角色校验
- [ ] 无绕过认证的后门路径（如 debug 模式下的特殊头）
- [ ] 种子数据中的默认密码是公开已知的（标注为仅开发用）

## 三、注入防护

- [ ] 所有 SQL 查询使用参数化（无字符串拼接用户输入）
- [ ] 动态 SQL 列名使用白名单过滤（`Object.keys(req.body)` 不可直接用于构建 SET 子句）
- [ ] 无 eval() 执行用户输入
- [ ] 无 innerHTML 直接注入用户输入（XSS）

## 四、网络层安全

- [ ] CORS 不允许通配符 `*`（生产环境必须指定具体域名）
- [ ] helmet 安全头已启用（至少 X-Frame-Options、X-XSS-Protection、nosniff）
- [ ] trust proxy 已配置（反向代理后 IP 正确）
- [ ] 绑定地址为 `0.0.0.0`仅当容器部署需要；否则使用 `127.0.0.1`

## 五、速率限制

- [ ] 全局 API 速率限制已启用
- [ ] 认证端点有独立的更严格速率限制
- [ ] 速率限制值对正常使用不构成障碍

## 六、依赖安全

- [ ] `npm audit` 或等效工具无 critical/high 漏洞
- [ ] 生产依赖和开发依赖分离（`--omit=dev`）
- [ ] 无已弃用的关键依赖（检查 package-lock.json 中的 deprecated 标记）

## 七、数据安全

- [ ] 错误响应不泄露内部路径、栈追踪、SQL 语句
- [ ] 种子数据/测试数据不含真实用户信息
- [ ] 数据库文件不被 git 追踪
- [ ] 日志不记录敏感信息（密码、token、完整请求体）

## 自动化检测命令

```bash
# 密钥搜索
grep -rn "sk-\|api_key\|apiKey\|password.*=\|secret.*=" --include="*.js" --include="*.json" --include="*.ts"

# .env 追踪检查
git ls-files -- "**/.env"

# SQL 注入风险
grep -rn "Object.keys(req.body)" --include="*.js"

# 依赖漏洞
npm audit --omit=dev

# 认证中间件覆盖
grep -rn "router.use(auth)" --include="*.js"
```
