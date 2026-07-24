---
name: auto-git
description: "安全自动提交并推送：在用户明确要求“提交并推送代码”、“执行自动提交”、“自动提交并推送”、“/auto-git”或“commit and push”时，检查 Git 状态、暂存变更、拦截敏感/大文件、生成 Conventional Commits 信息、先本地提交，再 fetch/rebase 并推送。不要在用户说“不要提交”、“不要推送”、“只检查提交”、“生成提交信息”或“预览提交”时触发。"
metadata:
  name: Auto Git
  description: 一键自动暂存变更、生成 Conventional Commits 提交信息、提交并推送。
  author: YanBo
  created: 2026-05-08T05:52:00Z
---

# Auto Git 技能

安全自动提交推送。仅在用户明确要求自动提交并推送时触发；先本地提交，再同步远程并推送。只在遇到冲突、敏感文件、大文件、危险分支或异常时暂停。

## 前置条件

- Git 已安装且在 PATH 中
- 工作目录在 Git 仓库内

## 触发边界

自动执行仅限明确命令：

- `提交并推送代码`
- `执行自动提交`
- `自动提交并推送`
- `/auto-git`
- `commit and push`

不要因以下表达触发自动执行：

- `不要提交`
- `不要推送`
- `只检查提交`
- `看看这个提交有没有问题`
- `生成提交信息`
- `预览提交`
- 单独出现的 `提交`、`推送`、`commit`、`push`，除非上下文明确要求立即提交并推送

## 执行流程

按顺序执行。常规路径不询问；发现安全风险、冲突或异常时停止并说明。

### 一、预检查

```bash
git rev-parse --is-inside-work-tree 2>&1
branch="$(git branch --show-current)"

if [ -z "$branch" ]; then
  echo "当前处于 Detached HEAD 状态，停止提交"
  exit 1
fi

git status --porcelain=v1
```

- 预检查失败或非 Git 仓库 → 报错停止
- Detached HEAD → 报错停止
- 未完成 merge/rebase/cherry-pick → 跳到「异常处理」
- 当前分支为 `main`、`master`、`release` 或 `production` → 跳到「主分支保护」
- 一切正常 → 继续

### 二、暂存 + 安全检查

```bash
# 暂存所有变更（包括新文件）
git add -A

# 如果确实没有变更，停止并告知
git diff --cached --quiet && echo "没有变更" && exit 0

# 查看已暂存文件
git diff --cached --name-only
git diff --cached --numstat
```

发现下列路径或名称时停止，不提交：

```regex
(^|/)\.env($|\.)
\.pem$
\.key$
id_rsa
credentials
secret
token
password
```

发现单个已暂存文件超过 10MB 时停止，不提交。向用户列出风险文件，并说明需要移除、加入 `.gitignore` 或明确改名后再继续。

### 三、分析 + 提交

```bash
# 查看变更内容用于生成提交信息
git diff --cached --name-status
git diff --cached --stat
git diff --cached -U3 -- "*.ts" "*.tsx" "*.js" "*.jsx" "*.py" "*.go" "*.rs" "*.java" "*.vue" "*.css" "*.scss" "*.html" "*.md" "*.json" "*.yaml" "*.yml" "*.toml" 2>/dev/null | head -500

# 生成提交信息并提交（见下方规则）
git commit -m "<自动生成的提交信息>"
```

### 四、同步远程 + 推送

```bash
git fetch origin

if git show-ref --verify --quiet "refs/remotes/origin/$branch"; then
  git rebase "origin/$branch"
fi

if git rev-parse --abbrev-ref '@{upstream}' >/dev/null 2>&1; then
  git push
else
  git push -u origin "$branch"
fi
```

不要用 `git push origin "$branch" || git push -u origin "$branch"` 作为通用重试。认证失败、分支保护、网络异常、远程领先都不能靠 `-u` 解决，应按错误类型停止并说明。

### 五、输出摘要

完成后输出一行摘要即可：

```text
✓ <hash短格式> <提交信息> (<分支名>) | <文件数> 文件, +<新增> -<删除>
```

## 提交信息生成规则

格式：`<type>(<scope>): <description>`

类型速选：`feat` 新功能 | `fix` 修复 | `docs` 文档 | `style` 格式 | `refactor` 重构 | `perf` 性能 | `test` 测试 | `chore` 杂项 | `ci` CI/CD | `revert` 回退

规则：

- 祈使语气，首字母小写，72字符以内，不加句号
- 作用域从目录/模块推导，跨模块时省略
- 正文（可选）：解释做了什么和为什么，每行72字符
- 脚注（可选）：`BREAKING CHANGE:` 或 `Closes #issue`

示例：

```text
feat(auth): add OAuth2 login flow
fix(api): handle null response from user service
chore(deps): bump express from 4.18 to 4.19
refactor(db): extract query builder into separate module
```

## 冲突处理

仅在遇到冲突时才暂停流程：

1. 列出冲突文件：`git diff --name-only --diff-filter=U`
2. 读取每个冲突文件的双方内容（grep 冲突标记前后各25行）
3. 向用户展示冲突摘要和解决方案，等待确认后再解决
4. 解决后 `git add` + `git rebase --continue`
5. 继续推送流程

## 主分支保护

当前分支为 `main`、`master`、`release` 或 `production` 时，不直接推送该分支。

默认执行：

```bash
new_branch="auto-git/$(date +%Y%m%d-%H%M%S)"
git switch -c "$new_branch"
```

然后继续暂存、提交、同步远程和推送新分支。推送后建议用户创建草稿 PR；除非运行环境明确提供 PR 创建能力且用户已经要求创建 PR，否则不要假装已经创建 PR。

## 异常处理

| 情况 | 处理 |
|------|------|
| Detached HEAD | 报错停止 |
| 敏感文件或大文件 | 停止并列出文件，不提交 |
| 受保护分支推送失败 | 建议走 PR，不强制推送 |
| 未完成的合并、rebase 或 cherry-pick | 询问继续还是中止 |
| 认证失败 | 报错，提示检查凭据 |
| 远程有新提交导致推送被拒 | `git fetch origin` 后 `git rebase origin/$branch`，冲突则进入冲突处理 |
| 大体积 Diff（>500行） | 按文件/函数摘要，不读全文 |
