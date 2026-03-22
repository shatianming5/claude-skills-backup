---
name: pipeline-orchestrator
description: 主编排器：串联 project-scanner → plan-gap-finder → impl-verify-loop → run-verify-loop → review-loop → visual-check → git-sync → review-journal → conclusion-check 的完整通用项目流水线。触发词："全流程"、"pipeline"、"开始流水线"、"串起来"、"run pipeline"。
---

# Pipeline Orchestrator — 通用项目全流程编排器

将 9 个子 skill 串联为适用于任意项目的完整开发流水线。

## 子 Skill I/O 合约

每个子 skill 必须返回一个类型化结果，orchestrator 根据结果决定下一步：

| Skill | 输入 | 输出类型 | 可能的值 |
|-------|------|---------|---------|
| project-scanner | 项目根路径 | `ScanResult` | `DONE` / `ERROR` |
| plan-gap-finder | `_snapshot.md` + `plan.md` | `GapResult` | `ALL_CLEAR`(无gap) / `HAS_GAPS`(有gap) / `ERROR` |
| impl-verify-loop | `gaps.md` 或 `items: review_fixes[]` | `ImplResult` | `ALL_DONE` / `PARTIAL`(有failed) / `BLOCKED_MANUAL` / `ERROR` |
| run-verify-loop | `_project_type.json`, 可选 `scope` | `RunResult` | `ALL_PASS` / `PARTIAL`(部分跳过/失败但非阻塞，stamp 仍写入表示"已执行验证"，`run_verify_partial=True` 标记不完整) / `BLOCKED_MANUAL` / `ERROR` |
| review-loop | 源码diff, 可选 `mode` | `ReviewResult` | `PASS`(score>=7,0 critical) / `IMPROVED`(score<7) / `DEGRADED` / `SKIP`(无MCP) |
| visual-check | `_project_type.json` | `VisualResult` | `PASS` / `FIXED`(有修复) / `SKIP`(无可视化) / `ERROR` |
| git-sync | `mode` + 可选 `files`/`message` | `GitResult` | `DONE` / `NOTHING`(无变更) / `CONFLICT`(需人工) / `ERROR` |
| review-journal | `entry_type` + 对应数据 | `JournalResult` | `WRITTEN` / `ERROR` |
| conclusion-check | `plan.md` + 各状态文件 | `ConclusionResult` | `PASS`(全部通过) / `REDO`(有❌,附redo_items[]) / `ERROR` |

**关键规则**：orchestrator 必须检查每个返回值并分支处理，不允许忽略返回值继续推进。

## 触发条件

- 用户说"全流程"、"pipeline"、"串起来"、"开始流水线"
- 用户提供了项目路径和 `docs/plan.md`

## 前置条件

- 项目目录存在
- `docs/plan.md` 已写好（如不存在 → 提示用户创建，不自动生成）
- Git 已初始化
- 如需远程执行：SSH 变量已配置

## 全局状态（v2 — 含完整恢复字段）

`docs/_pipeline_state.json`：

```json
{
  "schema_version": 2,
  "phase": "phase_2_implement",
  "sub_phase": "impl_loop",
  "last_successful_step": "plan-gap-finder",
  "iteration": 1,
  "max_iterations": 5,
  "impl_round": 3,
  "status": "in_progress",
  "project_types": ["python", "web_ui"],
  "phase_results": {
    "phase_1": "HAS_GAPS",
    "phase_2": null,
    "phase_3": null,
    "phase_4": null,
    "phase_5": null,
    "phase_6": null
  },
  "validation_stamps": {
    "run_verify": null,
    "review": null,
    "visual": null
  },
  "run_verify_partial": false,
  "degraded_stages": [],
  "pending_user_input": null,
  "history": [
    {"phase": "phase_1", "result": "HAS_GAPS", "gaps": 5, "timestamp": "..."}
  ],
  "timestamp": "2026-03-22T10:00:00"
}
```

**validation_stamps**：记录每个验证阶段通过时的 HEAD commit hash。stamp 仅在其值严格等于当前 HEAD 时有效——任何后续 commit（包括其他阶段的 commit）都会使 stamp 失效，需要重跑对应验证。stamp 必须在对应的 git commit **之后**写入，以确保记录的是包含验证产物的提交。

**stamp 不可变模型**：stamp 写入后到下一次代码 commit 之间，不应有其他 commit。`docs/reviews/` 等由 `review-journal` 写入的输出文件已被 `git-sync` 排除在自动 commit 之外（见 `07-git-sync/SKILL.md` 的排除列表），因此不会改变 HEAD、不会使 stamp 失效。这些文件仅在最终 push+PR 阶段统一 commit。Phase 4 的正确顺序：先 `review-journal`（写记录文件但不 commit）→ 再 `git-sync(commit)`（commit 代码变更）→ 最后写 stamp。

## 完整流程图

```
┌──────────────────────────────────────────────────────────────┐
│               UNIVERSAL PIPELINE ORCHESTRATOR                 │
│                                                              │
│  ┌─── 阶段 0: 前置检查 ──────────────────────────────────┐  │
│  │  检查 plan.md 存在、Git 初始化、环境就绪              │  │
│  │  检测可用 MCP → 记录 degraded_stages                  │  │
│  └────────────────────────────────────────────────────────┘  │
│          ↓                                                    │
│  ┌─── 阶段 1: 理解与规划 ────────────────────────────────┐  │
│  │  ① project-scanner → IF ERROR: HALT                   │  │
│  │  ② plan-gap-finder → IF ALL_CLEAR: skip to 阶段6       │  │
│  │                       IF HAS_GAPS: 进入阶段2            │  │
│  └────────────────────────────────────────────────────────┘  │
│          ↓                                                    │
│  ┌─── 阶段 2: 实现循环（有门控） ────────────────────────┐  │
│  │  WHILE gaps 非空 (max 10 轮):                         │  │
│  │    ③ impl-verify-loop                                 │  │
│  │      → ALL_DONE: commit + 重新 gap-finder             │  │
│  │      → PARTIAL: commit + 记录failed + 继续            │  │
│  │      → BLOCKED_MANUAL: HALT 等待用户                   │  │
│  │    ⑦ git-sync(commit)                                 │  │
│  │    ② plan-gap-finder → ALL_CLEAR: BREAK                │  │
│  │                                                        │  │
│  │  循环结束检查:                                         │  │
│  │    IF 仍有 P0 gaps → HALT("P0需求未完成，无法继续")   │  │
│  │    IF 仅剩 P1 gaps → 记录warning，继续                │  │
│  │  ⑦ git-sync(push)                                     │  │
│  └────────────────────────────────────────────────────────┘  │
│          ↓                                                    │
│  ┌─── 阶段 3: 运行验证 ──────────────────────────────────┐  │
│  │  ④ run-verify-loop                                    │  │
│  │    → ALL_PASS: 记录 stamp + commit                    │  │
│  │    → PARTIAL: commit fixes + 记录blocked项            │  │
│  │    → BLOCKED_MANUAL: HALT 等待用户                     │  │
│  └────────────────────────────────────────────────────────┘  │
│          ↓                                                    │
│  ┌─── 阶段 4: 深度 Review ───────────────────────────────┐  │
│  │  IF Codex MCP 不可用:                                  │  │
│  │    记录 degraded + 降低最终判定标准                    │  │
│  │    执行本地 self-review 替代                           │  │
│  │  ELSE:                                                 │  │
│  │    ⑤ review-loop (内部多轮)                           │  │
│  │      → PASS: 记录 stamp                               │  │
│  │      → has fixes: impl-verify fixes[] → rerun verify   │  │
│  │  ⑧ review-journal                                     │  │
│  │  ⑦ git-sync(push)                                     │  │
│  └────────────────────────────────────────────────────────┘  │
│          ↓                                                    │
│  ┌─── 阶段 5: 可视化验收 ────────────────────────────────┐  │
│  │  ⑥ visual-check                                       │  │
│  │    → SKIP: 跳过                                       │  │
│  │    → PASS: 无需修复                                   │  │
│  │    → FIXED: commit + 失效 run_verify stamp            │  │
│  │             → 重跑 run-verify(仅受影响的测试)         │  │
│  │  ⑧ review-journal                                     │  │
│  └────────────────────────────────────────────────────────┘  │
│          ↓                                                    │
│  ┌─── 阶段 6: 最终验收 ──────────────────────────────────┐  │
│  │  检查 validation_stamps 是否全部有效                   │  │
│  │  IF 有失效 stamp → 重跑对应验证阶段                   │  │
│  │  ⑨ conclusion-check                                   │  │
│  │    → PASS: 完成!                                      │  │
│  │    → REDO: 更新gaps.md + 回到阶段1                    │  │
│  └────────────────────────────────────────────────────────┘  │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

## 执行逻辑（v2 — 门控 + 恢复 + stamp 失效）

```python
MAX_ITERATIONS = 5
iteration = 0

# ═══════════════════════════════════
# 阶段 0: 前置检查
# ═══════════════════════════════════
assert_exists("docs/plan.md", "请先创建 docs/plan.md")
assert_git_initialized()
degraded = detect_unavailable_mcps()  # ["codex", "playwright", ...]
save_state("degraded_stages", degraded)

IF "codex" IN degraded:
    log_warning("Codex MCP 不可用，Review 阶段将使用本地 self-review 替代（质量降级）")
IF "playwright" IN degraded:
    log_warning("Playwright MCP 不可用，visual-check 将返回 SKIP")
    # visual-check 内部已有检测逻辑，会自动返回 SKIP

# ═══════════════════════════════════
# 恢复检查
# ═══════════════════════════════════
resumed_impl_round = 0  # 默认值，非恢复路径下使用
state = load_state("docs/_pipeline_state.json")
GOTO_PHASE = 1  # 默认从阶段1开始
IF state AND state.status IN ["in_progress", "halted"] AND age(state) < 24h:
    IF state.status == "halted":
        log(f"上次在 {state.phase} 暂停: {state.pending_user_input}")
        show_user(state.pending_user_input)
        wait_for_user_resolution()
        save_state("status", "in_progress")
        save_state("pending_user_input", None)
    iteration = state.iteration - 1  # 修正 off-by-one：循环开头会 +1，所以恢复时先 -1
    resumed_impl_round = state.get("impl_round", 0)  # 恢复子步骤：impl_round
    # 无论从 halted 还是 in_progress 恢复，都显式写入 in_progress 确保状态一致
    save_state("status", "in_progress")

    # 恢复跳转（显式状态机）
    IF state.phase == "phase_1_understand":
        GOTO_PHASE = 1
    ELIF state.phase == "phase_2_implement":
        GOTO_PHASE = 2
    ELIF state.phase == "phase_3_run_verify":
        GOTO_PHASE = 3
    ELIF state.phase == "phase_4_review":
        GOTO_PHASE = 4
    ELIF state.phase == "phase_5_visual":
        GOTO_PHASE = 5
    ELIF state.phase == "phase_6_conclusion":
        GOTO_PHASE = 6
    ELSE:
        GOTO_PHASE = 1  # 未知状态，从头开始

    log(f"恢复自: iteration={iteration}, phase={state.phase} (GOTO_PHASE={GOTO_PHASE}), impl_round={resumed_impl_round}")
ELSE:
    # 全新运行（无可恢复状态），设置 status
    save_state("status", "in_progress")

WHILE iteration < MAX_ITERATIONS:
    iteration += 1
    save_state("iteration", iteration)

    # ═══════════════════════════════════
    # 阶段 1: 理解与规划
    # ═══════════════════════════════════
    IF GOTO_PHASE > 1:
        log(f"跳过阶段1（GOTO_PHASE={GOTO_PHASE}）")
        GOTO phase_1_done

    save_state("phase", "phase_1_understand")

    scan_result = invoke("project-scanner")
    IF scan_result == "ERROR":
        HALT("项目扫描失败，请检查项目目录")

    gap_result = invoke("plan-gap-finder")
    save_state("phase_results.phase_1", gap_result.status)

    IF gap_result.status == "ALL_CLEAR":
        # 无 gap（首次=项目已完成 / 后续=所有gap已修复），跳到最终验收
        GOTO_PHASE = 6

    IF gap_result.status == "ERROR":
        HALT("差距分析失败")

    phase_1_done:

    # ═══════════════════════════════════
    # 阶段 2: 实现循环（门控）
    # ═══════════════════════════════════
    IF GOTO_PHASE > 2:
        log(f"跳过阶段2（GOTO_PHASE={GOTO_PHASE}）")
        GOTO phase_2_done

    save_state("phase", "phase_2_implement")

    # 如果是从崩溃恢复，从上次断点的 impl_round 继续；否则从 0 开始
    impl_round = resumed_impl_round IF (state AND state.phase == "phase_2_implement") ELSE 0
    resumed_impl_round = 0  # 恢复值只使用一次，后续阶段不再复用
    WHILE impl_round < 10:
        impl_round += 1
        save_state("impl_round", impl_round)

        impl_result = invoke("impl-verify-loop")

        IF impl_result == "BLOCKED_MANUAL":
            HALT("存在无法自动解决的阻塞项，需要用户介入")
            # HALT 语义已包含设置 pending_user_input，无需手动设置
        IF impl_result == "ERROR":
            HALT("实现循环执行出错，请检查环境")

        commit_result = invoke("git-sync", mode="commit")
        IF commit_result == "ERROR":
            HALT("阶段2 Git commit 失败")
        # DONE 或 NOTHING 均为正常（NOTHING = 无变更，可继续）
        save_state("last_successful_step", f"impl_round_{impl_round}")

        gap_result = invoke("plan-gap-finder")
        IF gap_result.status == "ERROR":
            HALT("阶段2内差距分析失败")
        IF gap_result.status == "ALL_CLEAR":
            BREAK

    # 门控：检查是否有 P0 gap 仍未解决
    remaining = read_gaps("docs/gaps.md")
    IF any(g.priority == "P0" AND g.status != "done" for g in remaining):
        p0_remaining = len([g for g in remaining if g.priority == "P0" and g.status != "done"])
        HALT(f"阶段2结束但仍有 {p0_remaining} 个 P0 需求未完成，无法继续")
    p1_count = len([g for g in remaining if g.priority == "P1" and g.status != "done"])
    IF p1_count > 0:
        log_warning(f"仍有 {p1_count} 个 P1 需求未完成，记录后继续")

    push_result = invoke("git-sync", mode="push")
    IF push_result == "CONFLICT":
        HALT("阶段2 Git push 冲突，需人工解决")
    IF push_result == "ERROR":
        HALT("阶段2 Git push 失败")
    save_state("phase_results.phase_2", f"DONE:impl_rounds={impl_round},remaining_p1={p1_count}")

    phase_2_done:

    # ═══════════════════════════════════
    # 阶段 3: 运行验证
    # ═══════════════════════════════════
    IF GOTO_PHASE > 3:
        log(f"跳过阶段3（GOTO_PHASE={GOTO_PHASE}）")
        GOTO phase_3_done

    save_state("phase", "phase_3_run_verify")

    run_result = invoke("run-verify-loop")

    IF run_result == "ERROR":
        HALT("运行验证执行出错")
    IF run_result == "BLOCKED_MANUAL":
        HALT("运行验证遇到无法自动修复的问题，需要用户介入")
    # 先 commit，再写 stamp（确保 stamp 记录的是包含验证产物的提交）
    commit_result = invoke("git-sync", mode="commit")
    IF commit_result == "ERROR":
        HALT("阶段3 Git commit 失败")
    # DONE 或 NOTHING 均为正常（NOTHING = 无变更，可继续）

    IF run_result == "ALL_PASS":
        save_state("validation_stamps.run_verify", current_git_hash())
        save_state("run_verify_partial", False)  # 重置：全部通过时清除 partial 标记
    ELIF run_result == "PARTIAL":
        log_warning("部分运行验证未通过，记录后继续")
        save_state("validation_stamps.run_verify", current_git_hash())
        save_state("run_verify_partial", True)

    save_state("phase_results.phase_3", run_result)

    phase_3_done:

    # ═══════════════════════════════════
    # 阶段 4: 深度 Review
    # ═══════════════════════════════════
    IF GOTO_PHASE > 4:
        log(f"跳过阶段4（GOTO_PHASE={GOTO_PHASE}）")
        GOTO phase_4_done

    save_state("phase", "phase_4_review")

    IF "codex" IN degraded:
        # 降级模式：本地 self-review
        review_result = invoke("review-loop", mode="self_review")
        log_warning("使用本地 self-review（无外部 Codex）")
    ELSE:
        review_result = invoke("review-loop")

    IF review_result.status == "SKIP":
        log_warning("Review 跳过（无可用 MCP 且非 self_review 模式）")
    ELIF review_result.status IN ["PASS", "IMPROVED", "DEGRADED"]:
        # 如果有修复建议 → 调用 impl-verify-loop 执行修复
        IF len(review_result.fixes) > 0:
            fix_result = invoke("impl-verify-loop", items=review_result.fixes)
            IF fix_result == "ERROR":
                HALT("Review 修复实施失败")
            IF fix_result == "BLOCKED_MANUAL":
                HALT("Review 修复遇到阻塞，需用户介入")
            # 代码被修改 → 失效 run_verify stamp → 局部重跑
            save_state("validation_stamps.run_verify", None)
            rerun_result = invoke("run-verify-loop", scope="changed_files")
            IF rerun_result == "ERROR":
                HALT("Review 修复后运行验证执行出错")
            IF rerun_result == "BLOCKED_MANUAL":
                HALT("Review 修复后运行验证遇到阻塞")
            # 先 commit review 修复产物，再写 run_verify stamp
            fix_commit = invoke("git-sync", mode="commit")
            IF fix_commit == "ERROR":
                HALT("阶段4 Review 修复后 Git commit 失败")
            # DONE 或 NOTHING 均为正常
            IF rerun_result == "ALL_PASS":
                save_state("validation_stamps.run_verify", current_git_hash())
                save_state("run_verify_partial", False)  # 重置 partial 标记
            ELIF rerun_result == "PARTIAL":
                # PARTIAL 仍需写 stamp（与 Phase 3 一致：stamp 表示"已执行验证"）
                save_state("validation_stamps.run_verify", current_git_hash())
                save_state("run_verify_partial", True)
                log_warning("Review 修复后运行验证部分通过，已标记 partial")

    journal_result = invoke("review-journal", entry_type="review_round", data=review_result)
    IF journal_result == "ERROR":
        log_warning("Review 记录写入失败")
    commit_result = invoke("git-sync", mode="commit")
    IF commit_result == "ERROR":
        HALT("阶段4 Git commit 失败")
    # DONE 或 NOTHING 均为正常
    # review stamp 在 commit 之后写入，确保记录的是包含 review 产物的提交
    IF review_result.status IN ["PASS", "IMPROVED", "DEGRADED"]:
        save_state("validation_stamps.review", current_git_hash())
    push_result = invoke("git-sync", mode="push")
    IF push_result == "CONFLICT":
        HALT("阶段4 Git push 冲突，需人工解决")
    IF push_result == "ERROR":
        HALT("阶段4 Git push 失败")
    save_state("phase_results.phase_4", review_result.status)

    phase_4_done:

    # ═══════════════════════════════════
    # 阶段 5: 可视化验收
    # ═══════════════════════════════════
    IF GOTO_PHASE > 5:
        log(f"跳过阶段5（GOTO_PHASE={GOTO_PHASE}）")
        GOTO phase_5_done

    save_state("phase", "phase_5_visual")

    visual_result = invoke("visual-check")

    IF visual_result == "ERROR":
        log_warning("可视化检查出错，清理遗留 stamp 后继续")
        save_state("validation_stamps.visual", None)  # 清理可能存在的上一轮遗留 stamp
    ELIF visual_result == "FIXED":
        # 有代码修改 → 失效之前的 stamps
        save_state("validation_stamps.run_verify", None)
        # 局部重跑受影响的验证
        rerun = invoke("run-verify-loop", scope="visual_related")
        IF rerun == "ERROR":
            HALT("Visual 修复后运行验证执行出错")
        IF rerun == "BLOCKED_MANUAL":
            HALT("Visual 修复后运行验证遇到阻塞")
        # 先 commit，再写 stamps（确保 stamp 记录的是包含产物的提交）
        commit_result = invoke("git-sync", mode="commit")
        IF commit_result == "ERROR":
            HALT("阶段5 Git commit 失败")
        # DONE 或 NOTHING 均为正常
        IF rerun == "ALL_PASS":
            save_state("validation_stamps.run_verify", current_git_hash())
            save_state("run_verify_partial", False)  # 重置 partial 标记
        ELIF rerun == "PARTIAL":
            # PARTIAL 仍需写 stamp（与 Phase 3 一致：stamp 表示"已执行验证"）
            save_state("validation_stamps.run_verify", current_git_hash())
            save_state("run_verify_partial", True)
            log_warning("Visual 修复后运行验证部分通过，已标记 partial")
        save_state("validation_stamps.visual", current_git_hash())
    ELIF visual_result == "PASS":
        save_state("validation_stamps.visual", current_git_hash())
    ELIF visual_result == "SKIP":
        # 清理可能存在的上一轮迭代遗留的 visual stamp
        save_state("validation_stamps.visual", None)

    IF visual_result NOT IN ["SKIP", "ERROR"]:
        journal_result = invoke("review-journal", entry_type="visual_check", data=visual_result)
        IF journal_result == "ERROR":
            log_warning("Visual 记录写入失败")

    save_state("phase_results.phase_5", visual_result)

    phase_5_done:

    # ═══════════════════════════════════
    # 阶段 6: 最终验收
    # ═══════════════════════════════════
    # （恢复模式下 GOTO_PHASE=6 直接到达此处；ALL_CLEAR 时 GOTO_PHASE=6 也跳至此处）
    save_state("phase", "phase_6_conclusion")
    GOTO_PHASE = 1  # 重置，后续迭代从阶段1开始

    # 检查所有 validation stamps 是否有效（严格相等：stamp 必须等于当前 HEAD）
    # 固定检查顺序：run_verify → review → visual（从最基础到最上层）
    # 最多 3 轮扫描：如果前几轮有 stamp 被失效/重写，后续轮次再检查确保稳定；3 轮仍未收敛则 HALT
    STAMP_CHECK_ORDER = ["run_verify", "review", "visual"]

    scan_round = 0
    any_invalidated = True  # 初始为 True，确保至少进入一次循环
    WHILE any_invalidated AND scan_round < 3:  # 最多 3 轮，带上限防止无限循环
        scan_round += 1
        any_invalidated = False
        stamps = load_state("validation_stamps")  # 每轮重新加载，反映上一轮的修改
        current_hash = current_git_hash()

        FOR stamp_name IN STAMP_CHECK_ORDER:
            stamp_hash = stamps.get(stamp_name)

            # visual stamp 为 None 且项目无可视化 → 跳过
            IF stamp_name == "visual" AND stamp_hash IS None AND "SKIP" == load_state("phase_results").get("phase_5"):
                CONTINUE

            # 严格相等判定：stamp hash 必须等于当前 HEAD
            IF stamp_hash IS None OR stamp_hash != current_hash:
                log(f"[第{scan_round}轮] {stamp_name} stamp 已失效（stamp={stamp_hash}, HEAD={current_hash}），重跑对应验证")
                any_invalidated = True

                IF stamp_name == "run_verify":
                    rerun = invoke("run-verify-loop")
                    IF rerun == "ERROR":
                        HALT("Phase 6 重跑运行验证出错")
                    IF rerun == "BLOCKED_MANUAL":
                        HALT("Phase 6 重跑运行验证遇到阻塞")
                    # stamp 在 commit 之后写入，确保记录的是包含验证产物的提交
                    commit_result = invoke("git-sync", mode="commit")
                    IF commit_result == "ERROR":
                        HALT("Phase 6 run_verify 重跑后 Git commit 失败")
                    # DONE 或 NOTHING 均为正常
                    IF rerun == "ALL_PASS":
                        save_state("validation_stamps.run_verify", current_git_hash())
                        save_state("run_verify_partial", False)
                    ELIF rerun == "PARTIAL":
                        save_state("validation_stamps.run_verify", current_git_hash())
                        save_state("run_verify_partial", True)

                ELIF stamp_name == "review":
                    # 降级语义：Codex 不可用时使用 self_review 替代 quick_recheck
                    IF "codex" IN degraded:
                        recheck = invoke("review-loop", mode="self_review")
                    ELSE:
                        recheck = invoke("review-loop", mode="quick_recheck")
                    IF recheck.status == "SKIP":
                        log_warning("Review recheck 跳过（无可用 MCP），降级写入 stamp 以避免无限循环")
                        # 降级场景：写入 stamp 防止 scan 循环不收敛（降级信息已在 degraded_stages 中记录）
                        save_state("validation_stamps.review", current_git_hash())
                    ELIF len(recheck.fixes) > 0:
                        fix_result = invoke("impl-verify-loop", items=recheck.fixes)
                        IF fix_result == "ERROR":
                            HALT("Phase 6 review 修复实施失败")
                        IF fix_result == "BLOCKED_MANUAL":
                            HALT("Phase 6 review 修复遇到阻塞，需用户介入")
                        # 代码被修改 → 失效 run_verify stamp
                        save_state("validation_stamps.run_verify", None)
                        commit_result = invoke("git-sync", mode="commit")
                        IF commit_result == "ERROR":
                            HALT("Phase 6 review 修复后 Git commit 失败")
                        # DONE 或 NOTHING 均为正常
                        rerun = invoke("run-verify-loop", scope="changed_files")
                        IF rerun == "ERROR":
                            HALT("Phase 6 review 修复后重跑运行验证出错")
                        IF rerun == "BLOCKED_MANUAL":
                            HALT("Phase 6 review 修复后运行验证遇到阻塞")
                        # run_verify stamp 在 commit 之后写入
                        commit_result = invoke("git-sync", mode="commit")
                        IF commit_result == "ERROR":
                            HALT("Phase 6 run_verify 重跑后 commit 失败")
                        # DONE 或 NOTHING 均为正常
                        IF rerun == "ALL_PASS":
                            save_state("validation_stamps.run_verify", current_git_hash())
                            save_state("run_verify_partial", False)
                        ELIF rerun == "PARTIAL":
                            save_state("validation_stamps.run_verify", current_git_hash())
                            save_state("run_verify_partial", True)
                            log_warning("Phase 6 review 修复后运行验证部分通过，已标记 partial")
                    # review stamp 在所有 commit 之后写入（仅非 SKIP 时）
                    IF recheck.status != "SKIP":
                        commit_result = invoke("git-sync", mode="commit")
                        IF commit_result == "ERROR":
                            HALT("Phase 6 review stamp commit 失败")
                        # DONE 或 NOTHING 均为正常
                        save_state("validation_stamps.review", current_git_hash())

                ELIF stamp_name == "visual":
                    visual_recheck = invoke("visual-check")
                    IF visual_recheck == "ERROR":
                        log_warning("Phase 6 可视化重验出错，不写 stamp")
                    ELIF visual_recheck IN ["PASS", "SKIP"]:
                        save_state("validation_stamps.visual", current_git_hash())
                    ELIF visual_recheck == "FIXED":
                        # 代码被修改 → 失效 run_verify/review stamps
                        save_state("validation_stamps.run_verify", None)
                        save_state("validation_stamps.review", None)
                        commit_result = invoke("git-sync", mode="commit")
                        IF commit_result == "ERROR":
                            HALT("Phase 6 visual 修复后 Git commit 失败")
                        # DONE 或 NOTHING 均为正常
                        # visual stamp 在 commit 之后写入
                        save_state("validation_stamps.visual", current_git_hash())
                        rerun = invoke("run-verify-loop", scope="visual_related")
                        IF rerun == "ERROR":
                            HALT("Phase 6 visual 修复后重跑运行验证出错")
                        IF rerun == "BLOCKED_MANUAL":
                            HALT("Phase 6 visual 修复后运行验证遇到阻塞")
                        commit_result = invoke("git-sync", mode="commit")
                        IF commit_result == "ERROR":
                            HALT("Phase 6 visual 修复后 run_verify commit 失败")
                        # DONE 或 NOTHING 均为正常
                        IF rerun == "ALL_PASS":
                            save_state("validation_stamps.run_verify", current_git_hash())
                            save_state("run_verify_partial", False)
                        ELIF rerun == "PARTIAL":
                            save_state("validation_stamps.run_verify", current_git_hash())
                            save_state("run_verify_partial", True)
                            log_warning("Phase 6 visual 修复后运行验证部分通过，已标记 partial")

        # 稳定性检查：WHILE 条件 any_invalidated 已自动控制循环退出
        IF NOT any_invalidated:
            log(f"[第{scan_round}轮] 所有 stamps 有效，扫描收敛")
        ELIF scan_round == 3:
            HALT("Phase 6 stamp 三轮扫描后仍未收敛，需人工检查")

    result = invoke("conclusion-check")

    IF result.status == "ERROR":
        HALT("最终验收执行出错")
    IF result.status == "PASS":
        # 最终阶段：将之前排除的 docs/reviews/* 记录文件统一 commit
        # 这些文件不影响 stamp（stamp 验证的是代码，不是记录文件）
        final_commit = invoke("git-sync", mode="commit", files=["docs/reviews/"])
        IF final_commit == "ERROR":
            log_warning("最终 reviews 文件 commit 失败，继续 push")
        # DONE 或 NOTHING 均为正常（NOTHING = 无 review 文件）
        push_result = invoke("git-sync", mode="push")
        IF push_result == "CONFLICT":
            HALT("阶段6 Git push 冲突，需人工解决")
        IF push_result == "ERROR":
            HALT("阶段6 Git push 失败")
        pr_result = invoke("git-sync", mode="pr")
        IF pr_result == "ERROR":
            log_warning("阶段6 创建 PR 失败，继续完成流程")
        journal_result = invoke("review-journal", entry_type="final", data=result)
        IF journal_result == "ERROR":
            log_warning("最终记录写入失败")
        save_state("status", "completed")
        log("全部需求已实现并验证通过！")
        BREAK
    ELSE:  # REDO
        journal_result = invoke("review-journal", entry_type="final", data=result)
        IF journal_result == "ERROR":
            log_warning("REDO 记录写入失败")
        log(f"第 {iteration} 轮未完全通过，进入下一轮...")
        # conclusion-check 已将未通过项写入 gaps.md

IF iteration >= MAX_ITERATIONS:
    journal_result = invoke("review-journal", entry_type="final", data={"verdict": "max_iterations_reached"})
    IF journal_result == "ERROR":
        log_warning("最终记录写入失败")
    save_state("status", "max_iterations_reached")
    # 注意：不调 HALT（因为这不是阻塞等待用户解决的场景，而是终态）
    # HALT 会将 status 覆写为 "halted"，导致终态不可区分
    log("达到最大迭代次数，请人工检查未完成项")
```

## HALT 语义

当 orchestrator 调用 `HALT(message)` 时：
1. 保存当前完整状态到 `_pipeline_state.json`
2. 设置 `status: "halted"`，`pending_user_input: message`
3. 用 `AskUserQuestion` 通知用户并等待指示
4. 用户解决后，读取状态恢复执行

## 恢复机制（v2 — 细粒度）

恢复逻辑已集成在主执行循环的"恢复检查"段落中。使用显式状态机（`GOTO_PHASE` 变量）而非隐式跳转标签，确保恢复语义明确。要点：

1. 读取 `_pipeline_state.json`，检查 `status`：
   - `"completed"` → 全新开始
   - `"in_progress"` → 通过显式 `IF/ELIF` 将 `state.phase` 映射为 `GOTO_PHASE`（1-6），跳过已完成的阶段，**并恢复子步骤状态**（如 `impl_round`）
   - `"halted"` → 展示 `pending_user_input` → 等待用户 → 恢复为 `in_progress` → 继续
   - 未知 `state.phase` → 默认 `GOTO_PHASE = 1`，从头开始
2. **跳过机制**：每个阶段开头检查 `IF GOTO_PHASE > N`，若成立则跳到对应的 `phase_N_done` 标签。阶段6执行后重置 `GOTO_PHASE = 1`，确保后续迭代从阶段1开始
3. **恢复粒度包含子步骤**：不仅恢复到 `state.phase` 级别，还恢复 `state.impl_round` 等子步骤字段。例如，Phase 2 崩溃在 impl_round=5 时，恢复后从 impl_round=5 继续，而非从 0 重新开始
4. 状态超过 24h → 状态文件被忽略，从 Phase 1 重新开始（`GOTO_PHASE = 1`，`iteration = 0`）
5. 子 skill 各自读取自己的状态文件（`_impl_state.json`、`_run_state.json`、`_review_state.json`）从内部断点继续
6. 所有状态文件都有 `schema_version` 字段，防止读取旧格式

## 上下文窗口管理策略

**问题**：长循环会耗尽 Claude Code 的上下文窗口。

**对策**：
1. **子 skill 用 Agent 工具委托**：impl-verify-loop 的每个功能点实现、run-verify-loop 的每个测试执行，都应通过 Agent 工具分派给子 agent，保护主 orchestrator 的上下文。
2. **增量而非全量**：project-scanner 只在首次全量扫描，后续只扫描变更文件。review-loop 发送 `git diff` 而非全量代码。
3. **状态文件替代上下文**：所有中间结果写入文件（`gaps.md`、`_impl_state.json` 等），不依赖上下文记忆。
4. **每阶段结束时压缩**：完成一个大阶段后，将阶段摘要写入 `_pipeline_state.json` 的 history，后续阶段只需读取摘要，不需要回溯全部细节。

## 用户交互点

| 节点 | 确认内容 | AUTO_MODE |
|------|---------|-----------|
| 阶段0 | 前置条件检查结果 | 跳过（除非有问题） |
| 阶段1完成 | "发现 X 个待处理项，继续？" | 跳过 |
| HALT | 需要用户解决的问题 | **不可跳过** |
| 阶段3开始 | "开始运行验证" | 跳过 |
| 阶段4开始 | "开始外部 review" | 跳过 |
| 阶段6 push+PR | "准备 push 并创建 PR" | 跳过 |
| REDO | "X 项未通过，进入下一轮？" | 跳过 |

## MCP 工具依赖与降级策略

| MCP | 用途 | 缺失时的降级 | 对最终评分的影响 |
|-----|------|-------------|----------------|
| Codex MCP | 外部 review | 本地 self-review（手动检查清单） | 最终判定降低1档 |
| Copilot MCP | 辅助分析 | 不影响 | 无 |
| GitHub MCP | PR 管理 | `gh` CLI 替代 | 无 |
| Playwright MCP | 可视化截图 | 跳过 visual-check | 如有可视化输出则降低1档 |

**降级标记**：`degraded_stages[]` 记录哪些阶段降级了，conclusion-check 会据此调整判定标准。

## 飞书通知（可选）

如配置了 `~/.claude/feishu.json`：
- 每个大阶段开始/完成
- HALT 时立即通知
- Review 评分
- 最终验收结果

## 注意事项

- **每个 invoke 的返回值都必须检查** — 不允许忽略返回值继续
- orchestrator 不重复子 skill 逻辑，只做流控和门控
- 状态文件每步更新，是恢复的唯一依据
- validation_stamps 使用严格相等（`stamp_hash == current_git_hash()`）确保结论基于最新代码，任何新 commit 都会使旧 stamp 失效
- **stamp 写入时机**：当验证阶段产生了代码变更时，`save_state("validation_stamps.xxx", current_git_hash())` 必须在对应的 `invoke("git-sync", mode="commit")` **之后**调用，避免 commit 改变 HEAD 导致 stamp 立即失效。当验证阶段未产生代码变更时（如 visual PASS、review 无 fixes），可直接写 stamp（当前 HEAD 即为最新代码）
- HALT 是唯一的阻塞语义，用于需要人工介入的场景
- 所有结果如实记录，包括负面结果和降级信息
