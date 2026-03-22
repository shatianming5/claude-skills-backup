---
name: research-orchestrator
description: 主编排器：串联 project-analyzer → gap-analyzer → impl-loop → clarify-loop → experiment-planner → smoke-test-loop → full-training-loop → conclusion-verifier 的完整研究流水线，自动管理三个大循环和所有子循环。触发词："全流程"、"research pipeline"、"开始研究流水线"、"串起来"、"run pipeline"。
---

# Research Orchestrator — 研究全流程编排器

将 8 个子 skill 串联为完整的研究流水线，自动管理三大循环和所有子循环的执行与状态。

## 触发条件

- 用户说"全流程"、"research pipeline"、"串起来"、"开始研究流水线"
- 用户提供了项目路径和 `docs/plan.md`

## 前置条件

- 项目目录存在
- `docs/plan.md` 已写好（至少有初始版本）
- SSH 变量已配置（如需远程执行）

## 全局状态文件

`docs/_pipeline_state.json`：

```json
{
  "phase": "mega_loop_1",
  "sub_phase": "impl_loop",
  "iteration": 1,
  "max_iterations": 5,
  "status": "in_progress",
  "history": [
    {"phase": "mega_loop_1", "iteration": 1, "result": "CONTINUE", "timestamp": "..."}
  ],
  "timestamp": "2026-03-22T10:00:00"
}
```

## 完整流程图

```
┌─────────────────────────────────────────────────────────┐
│                   RESEARCH ORCHESTRATOR                  │
│                                                         │
│  ┌─── 大循环 1: 实现与澄清 ──────────────────────────┐  │
│  │                                                    │  │
│  │  ① project-analyzer  (扫描项目)                    │  │
│  │          ↓                                         │  │
│  │  ② gap-analyzer  (找未实现+模糊点)                 │  │
│  │          ↓                                         │  │
│  │     ┌─ 结果为空? ─── YES ──→ 退出大循环1 ──┐      │  │
│  │     │      NO                               │      │  │
│  │     ↓                                       │      │  │
│  │  ③ impl-loop  (实现未完成点)                │      │  │
│  │          ↓                                  │      │  │
│  │  ④ clarify-loop  (澄清模糊点)              │      │  │
│  │          ↓                                  │      │  │
│  │     回到 ② (重新 gap-analyzer)              │      │  │
│  │                                             │      │  │
│  └─────────────────────────────────────────────┘      │
│          ↓                                            │
│  ┌─── 大循环 2: 实验执行 ────────────────────────────┐│
│  │                                                    ││
│  │  ⑤ project-analyzer  (重新扫描)                   ││
│  │          ↓                                         ││
│  │  ⑥ experiment-planner  (规划实验表)                ││
│  │          ↓                                         ││
│  │  ⑦ smoke-test-loop  (冒烟测试)                    ││
│  │          ↓                                         ││
│  │     指标保存检查 → 修复 → 重跑(如需)              ││
│  │          ↓                                         ││
│  │  ⑧ full-training-loop  (完整训练)                 ││
│  │          ↓                                         ││
│  │     结果写入 experiment.md                         ││
│  │                                                    ││
│  └────────────────────────────────────────────────────┘│
│          ↓                                             │
│  ┌─── 大循环 3: 结论验证 ────────────────────────────┐ │
│  │                                                    │ │
│  │  ⑨ project-analyzer  (重新扫描)                   │ │
│  │          ↓                                         │ │
│  │  ⑩ conclusion-verifier  (验证结论)                │ │
│  │          ↓                                         │ │
│  │     ┌─ 全部通过? ─── YES ──→ 🎉 完成 ──┐         │ │
│  │     │      NO                            │         │ │
│  │     ↓                                    │         │ │
│  │  修改 plan.md                            │         │ │
│  │     → 回到大循环1 (重新开始)             │         │ │
│  │                                          │         │ │
│  └──────────────────────────────────────────┘         │
│                                                        │
└────────────────────────────────────────────────────────┘
```

## 执行逻辑（伪代码）

```python
MAX_MEGA_ITERATIONS = 5  # 防止无限循环
iteration = 0

WHILE iteration < MAX_MEGA_ITERATIONS:
    iteration += 1
    save_state("iteration", iteration)

    # ══════════════════════════════════════
    # 大循环 1: 实现与澄清
    # ══════════════════════════════════════
    save_state("phase", "mega_loop_1")

    outer_loop_count = 0
    WHILE outer_loop_count < 10:  # 外层循环上限
        outer_loop_count += 1

        # Step 1: 扫描项目
        invoke("project-analyzer")

        # Step 2: 差距分析
        result = invoke("gap-analyzer")

        IF result == "PASS":
            BREAK  # 没有未实现和模糊点了

        # Step 3: 子循环1 — 实现未完成点
        IF mohu.md 清单1 非空:
            invoke("impl-loop")

        # Step 4: 子循环2 — 澄清模糊点
        IF mohu.md 清单2 非空:
            invoke("clarify-loop")

        # 回到 Step 2 重新检查

    # ══════════════════════════════════════
    # 大循环 2: 实验执行
    # ══════════════════════════════════════
    save_state("phase", "mega_loop_2")

    # Step 5: 重新扫描
    invoke("project-analyzer")

    # Step 6: 规划实验
    invoke("experiment-planner")

    # Step 7: 冒烟测试
    invoke("smoke-test-loop")

    # Step 8: 完整训练
    invoke("full-training-loop")

    # ══════════════════════════════════════
    # 大循环 3: 结论验证
    # ══════════════════════════════════════
    save_state("phase", "mega_loop_3")

    # Step 9: 重新扫描
    invoke("project-analyzer")

    # Step 10: 验证结论
    result = invoke("conclusion-verifier")

    IF result == "STOP":
        print("🎉 所有结论已被实验验证！流水线完成。")
        save_state("status", "completed")
        BREAK
    ELSE:  # result == "REDO"
        print(f"第 {iteration} 轮未通过，plan 已修改，开始新一轮...")
        # 自动回到大循环1

IF iteration >= MAX_MEGA_ITERATIONS:
    print("⚠️ 达到最大迭代次数，请人工检查")
    save_state("status", "max_iterations_reached")
```

## 恢复机制

如果流程中断（上下文溢出、网络断连等）：

1. 读取 `docs/_pipeline_state.json`
2. 根据 `phase` 和 `sub_phase` 跳转到对应步骤
3. 读取各子 skill 的状态文件（`_impl_state.json`、`_smoke_state.json` 等）
4. 从断点继续执行

## 用户交互点

在以下节点暂停等待用户确认（可配置跳过）：

| 节点 | 确认内容 |
|------|---------|
| gap-analyzer 完成后 | "发现 X 个未实现点、Y 个模糊点，是否继续？" |
| experiment-planner 完成后 | "生成了 N 个实验，请确认实验列表" |
| full-training 开始前 | "即将开始完整训练（预计耗时 X 小时），是否继续？" |
| conclusion-verifier 返回 REDO | "X 条结论未通过，plan 已修改，是否进入下一轮？" |

设置 `AUTO_MODE=true` 可跳过所有确认。

## 飞书通知（可选）

在关键节点发送飞书通知（如配置了 `~/.claude/feishu.json`）：

- 大循环切换时
- 实验开始/完成时
- 结论验证结果
- 流程完成或失败时

## 注意事项

- 每个 invoke 内部已有完整的错误处理和重试
- orchestrator 层面的错误处理：如果子 skill 异常退出，记录状态后暂停
- 不要在 orchestrator 中重复实现子 skill 的逻辑
- 状态文件是恢复的关键，每步都要更新
- MAX_MEGA_ITERATIONS 防止无限循环
- 诚实记录每一轮的结果，包括负面结果
