---
name: review-journal
description: 将所有 review、检查、验证的记录写入 docs/reviews/ 目录，格式美观清晰，含前后对比、分数变化、修复历史。触发词："记录review"、"review journal"、"生成报告"。
---

# Review Journal — Review 记录与美观报告

所有审查、检查、验证结果的结构化记录系统。

## I/O 合约

| 字段 | 说明 |
|------|------|
| **输入** | `entry_type`（`"review_round"` / `"visual_check"` / `"final"`）+ 对应数据。orchestrator 统一使用这3种 type。 |
| **输出** | `JournalResult`: `WRITTEN` / `ERROR` |
| **副作用** | 写入 `docs/reviews/YYYY-MM-DD-{type}.md`，更新 `docs/reviews/SUMMARY.md` |

**输入数据格式**：
- `review_round`: `{round, score, dimensions[], issues[], raw_response, diffs[], verification}`
- `visual_check`: `{visual_type, screenshots[], issues[], fixes[]}`
- `final`: `{requirements[], stats, verdict}`

**幂等性**：同一 `entry_type` + 同一 round 编号的重复写入会覆盖对应的单轮记录文件（不会产生重复）。SUMMARY.md 每次调用时根据 `docs/reviews/` 目录下所有记录重新生成。

## 触发条件

- 被 `pipeline-orchestrator` 在 review（阶段4）、visual-check（阶段5）、conclusion（阶段6）完成后调用
- 用户说"记录review"、"生成报告"

## 输出目录结构

```
docs/reviews/
├── 2026-03-22-round-1.md      # 第1轮 review 记录
├── 2026-03-22-round-2.md      # 第2轮 review 记录
├── 2026-03-22-visual-check.md # 可视化检查记录
├── 2026-03-22-final.md        # 最终验收记录
└── SUMMARY.md                 # 总览（自动更新）
```

## 单轮 Review 记录格式

`docs/reviews/YYYY-MM-DD-round-N.md`：

```markdown
# Review Round N — {date} {time}

## 评分

| 维度 | 分数 | 变化 |
|------|------|------|
| 代码质量 | 7/10 | +2 ↑ |
| 架构设计 | 6/10 | +1 ↑ |
| 安全性 | 8/10 | — |
| ... | ... | ... |
| **总分** | **7.2/10** | **+1.5 ↑** |

**判定**: ready ✅ / almost ⚠️ / not ready ❌

## 发现的问题

### Critical (0)
无

### Important (3)
1. **[I-01]** `src/auth.py:45` — 缺少输入验证
   - **问题**: 用户输入未经过滤直接用于查询
   - **修复**: 添加 `validate_input()` 调用
   - **状态**: ✅ 已修复 → `src/auth.py:45-52`

2. **[I-02]** `src/api.py:120` — 错误处理不完整
   - **问题**: 网络超时未捕获
   - **修复**: 添加 `except TimeoutError` 分支
   - **状态**: ✅ 已修复 → `src/api.py:120-135`

3. **[I-03]** `tests/` — 缺少集成测试
   - **问题**: 只有单元测试，缺少 API 集成测试
   - **修复**: 新增 `tests/test_integration.py`
   - **状态**: ✅ 已修复

### Minor (2)
1. **[M-01]** 命名不一致 — 延迟到下轮
2. **[M-02]** 冗余 import — ✅ 已修复

## Reviewer 原始响应

<details>
<summary>点击展开完整的 reviewer 响应</summary>

[完整原始响应，不截断不编辑]

</details>

## 修复前后对比

### src/auth.py 主要变更

```diff
- def login(username, password):
-     user = db.query(f"SELECT * FROM users WHERE name='{username}'")
+ def login(username: str, password: str) -> Optional[User]:
+     username = validate_input(username)
+     user = db.query("SELECT * FROM users WHERE name=?", (username,))
```

## 验证结果

| 检查 | 结果 |
|------|------|
| 单元测试 | ✅ 42/42 passed |
| 集成测试 | ✅ 8/8 passed |
| 类型检查 | ✅ 0 errors |
| 构建 | ✅ success |
```

## 总览文件格式

`docs/reviews/SUMMARY.md`（每次记录后自动更新）：

```markdown
# Review 总览

## 分数变化趋势

| 轮次 | 日期 | 总分 | Critical | Important | Minor | 判定 |
|------|------|------|----------|-----------|-------|------|
| R1 | 2026-03-22 | 5.2 | 3 | 8 | 5 | not ready |
| R2 | 2026-03-22 | 6.8 | 0 | 3 | 4 | almost |
| R3 | 2026-03-22 | 7.5 | 0 | 1 | 2 | ready |

## 累计统计

- 总发现问题: 26
- 已修复: 23 (88%)
- 延迟处理: 2 (8%)
- Reviewer 误判: 1 (4%)

## 可视化检查

| 日期 | 类型 | 问题数 | 已修复 |
|------|------|--------|--------|
| 2026-03-22 | web_ui | 2 | 2 |

## 最终验收

| 日期 | 需求完成度 | 判定 |
|------|-----------|------|
| 2026-03-22 | 100% (15/15) | PASS |
```

## 格式要求

- 使用标准 Markdown，GitHub 兼容
- 表格对齐
- 代码块标注语言
- diff 使用 ```diff 格式
- 截图使用相对路径引用
- 每个文件都有清晰的标题和日期
- 长内容折叠（`<details>`）

## 注意事项

- 每个 round/type 对应一个独立文件（如 `round-1.md`），重复调用覆盖该文件
- 不同 round/type 产生不同文件，不会互相覆盖
- SUMMARY.md 每次调用时根据目录下所有记录文件重新生成
- 原始 reviewer 响应完整保留
- 修复记录包含具体的 file:line 和 diff
- 这些文件可以 commit 到 git（作为项目文档的一部分）
