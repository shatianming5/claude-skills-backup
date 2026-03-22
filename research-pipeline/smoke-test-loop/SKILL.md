---
name: smoke-test-loop
description: 对 docs/experiment.md 中的每个实验逐一执行 smoke test（如跑1个epoch），通过则打勾，不通过则深度排查修复后重试，直到全部通过。触发词："smoke test"、"冒烟测试"、"验证实验"。
---

# Smoke Test Loop — 实验冒烟测试循环

对 `docs/experiment.md` 中的每个实验执行最小化运行（1 epoch / 几个 step），验证能否跑通。

## 触发条件

- 用户说"smoke test"、"冒烟测试"、"验证实验"
- 被 `research-orchestrator` 在大循环2中自动调用

## 前置依赖

- `docs/experiment.md` 存在且实验清单非空
- `experiment-planner` 已完成
- 启动脚本已生成

## 核心循环

```
FOR EACH experiment E-XXX in docs/experiment.md WHERE smoke_test == ☐:

    RETRY_COUNT = 0
    MAX_RETRY = 5

    WHILE RETRY_COUNT < MAX_RETRY:
        1. 执行 smoke test（1 epoch 或 10 steps）
        2. 检查运行结果

        IF 运行成功:
            检查指标保存完整性
            IF 指标保存完整:
                在 experiment.md 中打 ✅
                BREAK → 下一个实验
            ELSE:
                修复指标保存逻辑
                RETRY_COUNT += 1
        ELSE:
            深度排查失败原因
            生成原因清单
            逐一修复
            RETRY_COUNT += 1

    IF RETRY_COUNT >= MAX_RETRY:
        标记 🔴，记录失败原因
```

## 详细步骤

### Step 1: 准备 smoke test

1. 读取 `docs/experiment.md` 找到当前实验 E-XXX
2. 读取对应的启动脚本
3. 修改参数为 smoke test 模式：
   - `epochs=1` 或 `max_steps=10`
   - `eval_steps=5`（确保会触发一次评测）
   - 保留其他所有参数不变
4. 生成 smoke test 专用脚本 `scripts/smoke_E-XXX.sh`

### Step 2: 执行 smoke test

```bash
# 远程执行格式
ssh ${SSH_USER}@${SSH_HOST} "set -Eeuo pipefail; cd ${PROJECT_DIR} && bash scripts/smoke_E-XXX.sh"
```

**超时设置**：单个 smoke test 最长 10 分钟。超时视为失败。

### Step 3: 检查结果

成功标准：
- 进程退出码 == 0
- 无 CUDA OOM 错误
- 无 NaN/Inf loss
- 模型权重文件已保存
- 日志文件包含 loss 数值
- plan.md 要求的**所有指标**都有记录

### Step 4: 失败处理

如果失败，执行深度排查：

1. **收集错误信息**：
   - 完整的 traceback
   - 最后 100 行日志
   - GPU 状态（`nvidia-smi`）
   - 磁盘空间（`df -h`）

2. **生成原因清单**：

```markdown
### E-XXX Smoke Test 失败分析

| # | 可能原因 | 确信度 | 排查方法 |
|---|---------|--------|---------|
| 1 | [具体原因] | 高/中/低 | [如何确认] |
```

3. **按确信度从高到低逐一排查修复**：
   - 读取相关代码
   - 实施修复
   - 记录修复内容

4. **重新执行 smoke test**（回到 Step 2）

### Step 5: 指标保存完整性检查

smoke test 通过后，额外检查：

1. 读取输出目录的文件列表
2. 确认以下文件/日志存在：
   - 模型权重 checkpoint
   - 训练日志（含 loss 曲线数据）
   - 评测指标结果文件
3. 读取指标文件，确认 plan.md 要求的每个指标都有对应值
4. 如果缺少 → 修复保存逻辑 → 重跑

### Step 6: 更新 docs/experiment.md

通过后：
1. 将该实验 Smoke Test 列改为 ✅
2. 清理 smoke test 临时文件（保留脚本）

## 状态持久化

`docs/_smoke_state.json`：
```json
{
  "current": "E-003",
  "passed": ["E-001", "E-002"],
  "failed": [],
  "timestamp": "2026-03-22T10:00:00"
}
```

## 注意事项

- smoke test 只跑 1 epoch，**不关心指标数值**，只关心能否跑通和能否保存
- 修复代码时不能改变训练逻辑，只修复 bug（路径、import、类型等）
- 修复后必须重跑 smoke test 验证
- 所有修复都要记录在 `docs/experiment.md` 的备注中
- smoke test 脚本执行后自删：`rm -- "$0"`
