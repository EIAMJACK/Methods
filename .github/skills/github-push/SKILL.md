---
name: github-push
description: "用于将本地项目安全推送到 GitHub 的多步骤工作流。Use when: 推送代码到 GitHub、发布仓库、上传到 GitHub、首次关联远程仓库、修复 push 失败、提交前检查、分支发布。"
---

# GitHub 项目推送skills

## 目标

将本地代码以可审计、低风险、可回滚的方式推送到 GitHub，覆盖以下场景：
- 首次推送新项目
- 已有关联仓库的日常提交推送
- 推送失败后的排障与恢复

## 触发边界

### 触发条件（应调用本技能）
- 用户提到："推送到 GitHub"、"git push"、"发布到远程"、"同步仓库"、"首次上传项目"、"发布仓库"、"上传到 GitHub"
- 需要从 `git status` 到 `git push` 的完整流程
- 需要处理认证、分支、远程地址、冲突或被拒绝推送

### 不触发条件（不应调用本技能）
- 仅查看代码或仅做本地修改，无需远程同步
- 用户明确要求改用 GitLab/Bitbucket 等非 GitHub 平台
- 用户只问 Git 基础概念，不需要执行推送流程

## 输入与前置条件

- 本地目录已是 Git 仓库（若不是需先 `git init`）
- 用户已登录 GitHub 且具备目标仓库权限
- 目标分支与远程策略已明确（通常为 `main` 或 `master`）

## 工具列表（建议）

- 终端命令：`git status`、`git add`、`git commit`、`git branch`、`git remote -v`、`git fetch`、`git pull --rebase`、`git push`
- 代码搜索/读取：用于确认是否存在敏感文件、构建产物、大文件误提交
- 错误检查：推送前后确认项目未引入明显编译或 lint 错误（若项目已有校验流程）

## 核心禁令

- 禁止在未获用户明确授权时执行破坏性命令：`git reset --hard`、`git clean -fd`、`git push --force`、`git push --force-with-lease`
- 禁止泄露凭据、Token、私钥、`.env` 中敏感内容
- 默认禁止强推；仅当用户明确授权且已说明影响范围后，才可受控使用 `git push --force-with-lease`
- 禁止在工作区存在不明变更时直接提交全部文件

## 标准流程

### 步骤 1：仓库与分支识别

1. 运行 `git status`，确认当前分支、未跟踪文件、未提交变更。
2. 运行 `git branch --show-current`，确认目标分支。
3. 运行 `git remote -v`，确认是否已配置 GitHub 远程。

决策点：
- 若无远程：进入“首次关联远程”分支流程。
- 若有远程但 URL 非 GitHub：提示用户确认是否继续。

### 步骤 2：提交前检查

1. 检查 `.gitignore` 是否覆盖构建产物、依赖目录、临时文件。
2. 检查是否包含敏感文件（如 `.env`、密钥、证书）。
3. 运行项目最小验证（如测试或 lint，按项目能力执行）。

质量门禁：
- 不提交敏感数据
- 不提交明显无关的大文件
- 校验失败时先修复再提交

### 步骤 3：暂存与提交

1. 使用精确暂存（优先选择性 `git add <path>`，避免盲目 `git add .`）。
2. 运行 `git status` 复核暂存内容。
3. 使用语义化提交信息执行 `git commit -m "..."`。

### 步骤 4：同步远端并推送

1. 运行 `git fetch origin`。
2. 若远端领先，执行 `git pull --rebase origin <branch>`。
3. 解决冲突并继续 rebase（如需要）。
4. 运行 `git push -u origin <branch>`（首次）或 `git push`（后续）。

### 步骤 5：结果确认

1. 通过 `git status` 确认工作区干净。
2. 确认输出中出现推送成功提示。
3. 必要时提示用户在 GitHub 页面核验 commit/PR。

完成标准：
- 本地与远端分支同步
- 无未解释错误
- 关键改动已可追踪（commit 信息清晰）

## 常见失败分支与处理

- `rejected (non-fast-forward)`：先 `git fetch` + `git pull --rebase`，解决冲突后再推送。
- `Authentication failed`：检查 GitHub 登录状态、PAT 权限与远程 URL。
- `src refspec <branch> does not match any`：当前分支不存在提交，需先完成至少一次 commit。
- `remote origin already exists`：使用 `git remote set-url origin <url>` 修正远程地址。

## 调用方式

- 直接在对话中触发：
  - “请按 github-push 技能把当前项目安全推送到 GitHub。”
  - “用 github-push 流程排查 push 被拒绝的问题。”
  - “按发布仓库流程把这个项目上传到 GitHub。”
- 斜杠调用（若环境支持）：
  - `/github-push`

## 个人复用方式

- VS Code 当前技能通常按仓库目录加载，建议将本技能作为模板保留。
- 在新项目中复制到 `.github/skills/github-push/SKILL.md`，即可复用同一工作流。
- 若需要团队统一规范，可将本技能加入项目模板仓库。

## 参考文档

- Git 官方文档（总览）：https://git-scm.com/docs
- GitHub Docs（Git 与 GitHub）：https://docs.github.com/zh/get-started/git-basics
- GitHub 认证与凭据：https://docs.github.com/zh/authentication
- Pro Git（免费电子书）：https://git-scm.com/book/zh/v2
