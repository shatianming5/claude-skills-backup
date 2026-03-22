---
name: full-training-loop
description: 对 docs/experiment.md 中通过 smoke test 的实验逐一执行完整训练，跑完则打勾并记录结果，失败则排查修复后重试。触发词："full training"、"完整训练"、"跑实验"、"开始训练"。
---

# Full Training Loop — 完整训练执行循环

对 `docs/experiment.md` 中已通过 smoke test 的实验执行完整训练，记录完整结果。

## 触发条件

- 用户说"full training"、"完整训练"、"跑实验"
- 被 `research-orchestrator` 在大循环2中自动调用

## 前置依赖

- `docs/experiment.md` 存在
- `smoke-test-loop` 已完成（至少部分实验通过 smoke test）

## 核心循环

```
FOR EACH experiment E-XXX in docs/experiment.md WHERE smoke_test == ✅ AND full_training == ☐:

    RETRY_COUNT = 0
    MAX_RETRY = 3

    WHILE RETRY_COUNT < MAX_RETRY:
        1. 启动完整训练
        2. 监控训练过程
        3. 检查训练结果

        IF 训练成功完成:
            收集完整结果
            更新 experiment.md 表格
            打 ✅
            BREAK → 下一个实验
        ELSE:
            深度排查失败原因
            修复问题
            RETRY_COUNT += 1

    IF RETRY_COUNT >= MAX_RETRY:
        标记 🔴，记录原因
```

## 详细步骤

### Step 1: 启动完整训练

1. 读取实验 E-XXX 的完整配置
2. 使用生成的启动脚本（不修改任何参数）：

```bash
ssh ${SSH_USER}@${SSH_HOST} "set -Eeuo pipefail; cd ${PROJECT_DIR} && nohup bash scripts/run_EXXX_single.sh > logs/EXXX.log 2>&1 &"
```

3. 记录启动时间和 PID

### Step 2: 监控训练过程

定期检查（间隔取决于预估训练时长）：

1. **进程存活**：`ps -p <PID>`
2. **GPU 利用率**：`nvidia-smi`
3. **最新日志**：`tail -20 logs/EXXX.log`
4. **磁盘空间**：`df -h`
5. **Loss 趋势**：提取最近 loss 值确认在下降

异常检测：
- 进程消失但训练未完成 → 失败
- Loss 变为 NaN/Inf → 停止并标记失败
- GPU 利用率持续为 0 → 可能卡死
- 磁盘空间不足 → 提前告警

### Step 3: 训练完成检查

成功标准：
- 进程正常退出（exit code 0）
- 最终 epoch 的指标已记录
- 最佳模型权重已保存
- 评测结果文件存在且完整

### Step 4: 收集完整结果

1. 读取训练日志提取：
   - 每个 epoch 的 loss 和各项指标
   - 最佳 epoch 和对应指标
   - 总训练时间
   - 实际使用显存峰值

2. 读取评测结果文件提取：
   - plan.md 要求的所有指标最终值
   - 混淆矩阵（如有）
   - 其他关键统计

### Step 5: 更新 docs/experiment.md

在表格下方为每个实验追加详细结果：

```markdown
### E-XXX 结果详情

| 指标 | 值 |
|------|-----|
| Best Epoch | [X] |
| [指标1] | [值] |
| [指标2] | [值] |
| 训练时长 | [实际时间] |
| 峰值显存 | [实际GB] |

训练曲线数据: [日志文件路径]
最佳权重: [权重文件路径]
```

将 Full Training 列改为 ✅。

### Step 6: 失败处理

与 smoke-test-loop 类似，但额外关注：

| 常见问题 | 排查方向 |
|----------|---------|
| 训练中途 OOM | 减小 batch size 或开启梯度累积 |
| Loss 爆炸 | 降低 learning rate、检查数据 |
| 训练卡死 | 检查 DataLoader num_workers、分布式通信 |
| 磁盘满 | 清理旧 checkpoint、减少保存频率 |
| 指标异常 | 检查数据预处理、评测逻辑 |

修复后从头重新训练（不能从失败点续训，除非代码有 resume 支持）。

## 状态持久化

`docs/_training_state.json`：
```json
{
  "current": "E-002",
  "completed": {"E-001": {"status": "done", "best_metric": 0.85}},
  "failed": [],
  "timestamp": "2026-03-22T10:00:00"
}
```

## 注意事项

- 完整训练可能耗时很长，需要用 `nohup` 后台运行
- 不修改训练参数（除非失败需要修复 bug）
- 所有结果必须写回 `docs/experiment.md` 表格
- 如果训练中断可以 resume，优先用 resume 而非从头开始
- 多卡训练优先使用多卡脚本
- 训练日志必须完整保留，不能删除
