# Git 状态审计清单

检查模板，使用时将 `[项目目录]` 替换为实际路径。

## 一、分支状态

- [ ] 所有本地分支列表，标注是否已合入 main、是否已推送
- [ ] 当前部署分支与 origin 是否同步（无未推送 commits）
- [ ] `main` 是否已推送到 origin（`git log origin/main..main` 为空）
- [ ] 是否有本地 main 领先 origin 的未推送 commits

## 二、工作区清洁度

- [ ] `git status` 无未提交的修改文件
- [ ] `git stash list` 无残留的 stash（或已确认每个 stash 的去留）
- [ ] `git worktree list` 无废弃 worktree（已删除或已确认保留）
- [ ] 无 `.claude/worktrees/` 下的 agent 残留目录

## 三、Git 配置安全

- [ ] `.git/hooks/` 无意外激活的钩子（可能影响构建/部署流程）
- [ ] `.gitignore` 覆盖敏感文件（`.env`、`node_modules/`、`dist/`、`*.log`）
- [ ] 实际文件与 gitignore 规则一致（无被漏追踪的敏感文件，无被误忽略的源码）

## 四、源码清洁度

- [ ] 无合并冲突标记残留（搜索 `<<<<<<<`、`=======`、`>>>>>>>`）
- [ ] 无 `git fsck --unreachable` 异常（近期 reset/rebase 残留）

## 五、远程状态

- [ ] `git remote -v` URL 正确
- [ ] 所有需要推送的分支已推送到 origin
- [ ] network 可达（`git ls-remote` 不超时）

## 自动化检测命令

```bash
# 分支状态
git branch -a
git log --oneline origin/main..main

# 工作区
git status --short
git stash list
git worktree list

# 冲突标记
grep -rn "<<<<<<< \|=======\|>>>>>>>" --include="*.js" --include="*.ts" --include="*.css" --include="*.html"

# 敏感文件追踪
git ls-files -- "*.env" "*.pem" "*.key"

# 远程
git remote -v
git ls-remote --heads origin
```
