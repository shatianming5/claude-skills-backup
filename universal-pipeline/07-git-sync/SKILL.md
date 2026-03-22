---
name: git-sync
description: Git 自动管理：小粒度 commit（每功能点）+ 大节点 push（每阶段）+ 自动创建 PR。支持 GitHub MCP 进行 PR/issue 管理。触发词："git sync"、"提交代码"、"push"、"创建PR"。
---

# Git Sync — 自动 Git 提交与推送

管理项目的 Git 工作流：粒度化 commit、阶段性 push、自动 PR。

## I/O 合约

| 字段 | 说明 |
|------|------|
| **输入** | `mode`（`"commit"` / `"push"` / `"pr"` / `"push_and_pr"`）+ 可选 `message`、`files` |
| **输出** | `GitResult`: `DONE` / `NOTHING`(无变更) / `CONFLICT`(需人工) / `ERROR` |
| **副作用** | Git commit/push/PR 创建 |

**返回值语义**：
- `DONE` — 操作成功完成
- `NOTHING` — 无变更可提交（工作区干净）。`commit` 模式和 `push` 模式均可能返回
- `CONFLICT` — 远程有冲突，需要用户手动解决（不自动 force push）。仅 `push` / `push_and_pr` 模式返回，`commit` 模式不会产生此值
- `ERROR` — Git 操作失败（无权限、网络问题等）

**安全保证**：
- 永远不 force push
- 永远不修改已 push 的 commit
- 内部状态文件（`_*.json`, `_*.md`）不 commit
- 密钥/敏感文件自动排除

## 触发条件

- 被 `pipeline-orchestrator` 在各节点自动调用
- 用户说"git sync"、"提交代码"、"push"、"创建PR"

## 四种操作模式

> `push_and_pr` = 依次执行 `push` + `pr`，任一步失败则返回对应错误。

### Mode 1: 功能点 Commit（小粒度）

每完成一个功能点验证通过后调用。

```bash
# 1. 检查当前状态
git status
git diff --stat

# 2. 暂存相关文件（只暂存与该功能点相关的文件）
git add src/auth.py tests/test_auth.py

# 3. 提交（commit message 格式）
git commit -m "$(cat <<'EOF'
feat(auth): implement JWT token validation

- Add token_validator.py with expiry check
- Add unit tests for edge cases
- Resolves gap F-003

Co-Authored-By: Claude Opus 4.6 <noreply@anthropic.com>
EOF
)"
```

**Commit Message 规范**：
```
<type>(<scope>): <description>

[可选正文]
[可选: Resolves gap X-XXX]

Co-Authored-By: Claude Opus 4.6 <noreply@anthropic.com>
```

type: `feat` / `fix` / `refactor` / `test` / `docs` / `chore`

### Mode 2: 阶段 Push（大节点）

每个大阶段完成后调用。

```bash
# 1. 确认分支
git branch --show-current

# 2. 确认远程状态
git fetch origin
git log --oneline origin/main..HEAD  # 查看待推送的 commits

# 3. Push
git push origin <branch>
```

**Push 时机**：
- 阶段2（实现）完成后 → push
- 阶段4（review）通过后 → push
- 阶段6（最终验收）通过后 → push + 创建 PR

### Mode 3: 创建 PR（最终阶段）

使用 GitHub MCP（如配置了 `github-mcp-server`）：

```
github-mcp: create_pull_request
  title: "[Pipeline] {简要描述}"
  body: |
    ## Summary
    - [改动摘要，从 gaps.md 和 review 记录中提取]

    ## Changes
    - [主要改动文件列表]

    ## Verification
    - ✅ Smoke test passed
    - ✅ Full run passed
    - ✅ Review score: X/10
    - ✅ Visual check: [passed/skipped]

    ## Review Log
    - [链接到 docs/reviews/ 中的记录]

    Generated with Claude Code Pipeline
```

如果没有 GitHub MCP，用 `gh` CLI：

```bash
gh pr create --title "[Pipeline] ..." --body "$(cat <<'EOF'
...
EOF
)"
```

## Commit 内容审查

在 commit 前自动检查：

| 检查项 | 处理 |
|--------|------|
| `.env` / 密钥文件 | 警告并排除 |
| 大二进制文件 (>10MB) | 警告，建议用 LFS |
| `console.log` / `print` 调试语句 | 提醒（不强制移除） |
| 未跟踪的测试文件 | 提醒添加 |
| `docs/_*.md` / `docs/_*.json`（内部状态文件） | 排除，不 commit |
| `docs/reviews/*`（review-journal 输出） | 排除，不自动 commit（仅在最终 push+PR 阶段统一 commit） |

## 分支策略

```
IF 在 main/master 上:
    创建新分支: feature/pipeline-{date}-{short-desc}
    切换到新分支
    在新分支上工作

IF 已在 feature 分支:
    直接在当前分支上 commit/push
```

## 注意事项

- **永远不 force push**
- **永远不修改已 push 的 commit**（不 amend）
- commit 前检查不要包含密钥/敏感文件
- 内部状态文件（`_snapshot.md`、`_impl_state.json` 等）不 commit
- push 前确认远程分支状态，避免冲突
- 如果远程有新变更，先 pull --rebase 再 push
- 创建 PR 需要用户确认（除非 AUTO_MODE=true）
