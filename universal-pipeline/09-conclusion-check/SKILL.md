---
name: conclusion-check
description: 最终验收：逐条核对 docs/plan.md 的每个需求是否已完整实现并通过验证，生成完成度报告。全部通过则流水线完成，否则列出未满足项触发重新循环。触发词："最终验收"、"conclusion check"、"验收"、"需求完成度"。
---

# Conclusion Check — 最终需求验收

逐条核对 `docs/plan.md` 中的每个需求，判断是否被实现并通过验证。

## I/O 合约

| 字段 | 说明 |
|------|------|
| **输入** | `docs/plan.md` + `docs/gaps.md` + `docs/_run_state.json` + `docs/_review_state.json` + `docs/_pipeline_state.json`（读取 `degraded_stages`） |
| **输出** | `ConclusionResult`: `PASS`(全部通过) / `REDO`(有未通过项,需重新循环) / `ERROR` |
| **副作用** | 写入 `docs/reviews/YYYY-MM-DD-final.md`，可能更新 `docs/gaps.md` 和 `docs/plan.md` |

**返回值语义**：
- `PASS` — 所有需求 ✅ 或 ⚠️（无 ❌），流水线可完成
- `REDO` — 存在 ❌ 未通过项，orchestrator 需将未通过项写回 `gaps.md` 并重新循环
- `ERROR` — 无法完成验收（前置依赖缺失等）

**REDO 输出**：返回 `REDO` 时附带 `redo_items[]`，每项包含 `{id, reason, suggested_action}`，供 orchestrator 直接注入到 impl-verify-loop。

## 触发条件

- 用户说"最终验收"、"conclusion check"
- 被 `pipeline-orchestrator` 在阶段6自动调用

## 前置依赖

- 阶段2（实现）、3（运行验证）、4（review）、5（可视化）均已完成
- `docs/plan.md` 存在
- `docs/gaps.md` 存在（含实现记录）

## 执行流程

### Step 1: 重新扫描项目

调用 `project-scanner` 获取最新项目快照。

### Step 2: 提取需求清单

从 `docs/plan.md` 提取所有需求点（与 `plan-gap-finder` 相同的编号体系）。

### Step 3: 逐条验收

对每个需求点：

```python
FOR EACH requirement IN plan_requirements:
    # 1. 检查实现存在性
    impl = find_implementation(requirement)

    # 2. 检查测试覆盖
    tests = find_tests(requirement)

    # 3. 检查 review 通过
    review_status = check_review_status(requirement)

    # 4. 检查运行验证
    run_status = check_run_status(requirement)

    # 5. 综合判定
    IF impl.exists AND tests.pass AND review_status.ok AND run_status.ok:
        status = "✅ 通过"
    ELIF impl.exists AND (tests.partial OR review_status.minor_issues):
        status = "⚠️ 基本通过，有小问题"
    ELSE:
        status = "❌ 未通过"
        unmet_list.append(requirement)
```

### Step 4: 可选 — Codex MCP 外部验证

对复杂项目，用 Codex 做最终交叉验证：

```
mcp__codex__codex:
  config: {"model_reasoning_effort": "xhigh"}
  prompt: |
    ## 需求验收

    ### 需求文档 (plan.md)
    [完整 plan.md 内容]

    ### 项目实际代码
    [关键实现代码]

    ### 测试结果
    [测试通过记录]

    ---

    请逐条验证每个需求是否被正确实现。
    对每条给出: 通过/未通过 + 理由
```

### Step 5: 生成验收报告

写入 `docs/reviews/YYYY-MM-DD-final.md`：

```markdown
# 最终验收报告 — {timestamp}

## 总览

| 指标 | 值 |
|------|-----|
| 总需求数 | 15 |
| ✅ 通过 | 13 |
| ⚠️ 基本通过 | 1 |
| ❌ 未通过 | 1 |
| **完成度** | **93%** |

## 逐条验收

| 编号 | 需求 | 实现位置 | 测试 | Review | 运行 | 状态 |
|------|------|---------|------|--------|------|------|
| F-001 | 用户登录 | `src/auth.py` | ✅ | ✅ | ✅ | ✅ |
| F-002 | 数据导出 | `src/export.py` | ✅ | ✅ | ✅ | ✅ |
| F-003 | 批量处理 | `src/batch.py` | ⚠️ 缺边界测试 | ✅ | ✅ | ⚠️ |
| F-004 | 实时通知 | — | — | — | — | ❌ |

## 未通过项详情

### F-004: 实时通知
- **状态**: ❌ 未实现
- **原因**: WebSocket 服务未搭建，plan.md 中描述了但实现阶段漏掉
- **建议**: 需要额外 1 轮实现循环

### F-003: 批量处理
- **状态**: ⚠️ 缺少边界测试
- **建议**: 补充空列表、超大文件的测试用例

## 判定

❌ **未全部通过** — 需要重新进入实现循环

需要处理:
1. F-004: 实现实时通知功能
2. F-003: 补充边界测试
```

### Step 6: 判断流程走向

```python
IF all requirements are ✅ or ⚠️ (no ❌):
    RETURN ConclusionResult(status="PASS", completion_rate="100%")
    # orchestrator 负责调用 git-sync 和 review-journal

ELIF any ❌:
    redo_items = [
        {"id": req.id, "reason": req.failure_reason, "suggested_action": req.suggestion}
        FOR req IN failed_requirements
    ]
    # 将未通过项写回 gaps.md
    update_gaps_md(redo_items)
    RETURN ConclusionResult(status="REDO", redo_items=redo_items, completion_rate=f"{done}/{total}")
    # orchestrator 拿到 redo_items 后决定是否重新循环
```

**plan.md 修改**（仅当需求本身不合理时）：
- 如果是 plan.md 本身的问题（需求不合理），修改 plan.md 并保留修改历史：

```markdown
## Plan 修改历史

### 修改 #1 — {date}
**修改前**: > [原始需求]
**修改后**: > [修改后的需求]
**原因**: [基于实际实现和验证结果的判断]
```

## 降级验收策略

读取 `_pipeline_state.json` 的 `degraded_stages[]`，调整验收标准：

```python
degraded = load_state("docs/_pipeline_state.json").get("degraded_stages", [])

# Codex MCP 不可用 → review 维度用 self-review 分数，判定降低1档
IF "codex" IN degraded:
    review_threshold = "self_review"  # 接受 linter/type-check 通过即可
    log("降级验收：Review 使用本地 self-review 结果")

# Playwright MCP 不可用 → 跳过可视化验收维度
IF "playwright" IN degraded:
    skip_visual_dimension = True
    log("降级验收：跳过可视化检查维度")
```

## 注意事项

- 验收必须基于客观证据（代码存在、测试通过、运行成功）
- 不能"差不多就行"——每个 ❌ 都必须回去处理
- ⚠️ 的项可以在下一轮修复，不强制立即回炉
- plan.md 的修改要诚实——如果需求确实不合理就改，不要硬凑
- 修改历史必须完整保留
- 降级验收时在报告中明确标注哪些维度被降级
