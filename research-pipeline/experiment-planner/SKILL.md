---
name: experiment-planner
description: 根据 docs/plan.md 和项目结构，在 docs/experiment.md 中生成完整的实验清单表格，包含参数、模型、权重、路径、指标、资源需求、启动脚本等。触发词："规划实验"、"experiment plan"、"生成实验表"。
---

# Experiment Planner — 实验清单规划与生成

根据 `docs/plan.md` 和当前项目结构，生成结构化的实验计划文档 `docs/experiment.md`。

## 触发条件

- 用户说"规划实验"、"生成实验表"、"experiment plan"
- 被 `research-orchestrator` 在大循环2中自动调用

## 前置依赖

- `project-analyzer` 已执行
- `docs/plan.md` 存在
- 大循环1（impl-loop + clarify-loop）已完成

## 执行流程

### Step 1: 提取实验需求

1. 读取 `docs/plan.md`，提取所有需要实验验证的结论/假设
2. 读取项目代码，确定：
   - 可用的模型定义（模型类名、文件位置）
   - 可用的数据集（路径、大小）
   - 可用的训练脚本（入口文件、参数格式）
   - 可用的评测脚本和指标
   - 可用的预训练权重

### Step 2: 确定实验元信息

写入 `docs/experiment.md` 头部：

```markdown
# 实验计划

## 实验目标
[从 plan.md 提取的核心实验目标]

## Baseline
- 模型: [baseline 模型名称和来源]
- 配置: [baseline 的关键参数]
- 预期指标: [baseline 应达到的指标]

## 主要模型
- 模型: [主要提出的模型/方法名称]
- 核心改进: [相比 baseline 的改进点]
```

### Step 3: 生成实验清单表格

对每个实验生成一行，表格格式：

```markdown
## 实验清单

| 编号 | 实验名称 | 模型 | 模型权重路径 | 配置文件 | 关键参数 | 评测指标 | 检测内容 | 训练显存 | 每epoch时间 | 总训练时长 | 单卡启动脚本 | 多卡启动脚本 | Smoke Test | Full Training |
|------|---------|------|-------------|---------|---------|---------|---------|---------|-----------|-----------|------------|------------|:---:|:---:|
| E-001 | [名称] | [模型类名] | [权重路径] | [yaml路径] | [lr, bs, epochs等] | [Acc, mAP, F1等] | [检测什么] | [估计GB] | [估计时间] | [估计总时长] | [脚本路径] | [脚本路径] | ☐ | ☐ |
```

### Step 4: 生成启动脚本

对每个实验生成两个脚本：

**单卡脚本** `scripts/run_E001_single.sh`：
```bash
#!/bin/bash
set -Eeuo pipefail
# E-001: [实验名称]
python -m [入口模块] \
    --config [配置路径] \
    --model [模型名] \
    [其他参数]
```

**多卡脚本** `scripts/run_E001_multi.sh`：
```bash
#!/bin/bash
set -Eeuo pipefail
# E-001: [实验名称]
torchrun --nproc_per_node=${NUM_GPUS:-4} \
    -m [入口模块] \
    --config [配置路径] \
    --model [模型名] \
    [其他参数]
```

### Step 5: 交叉检查

完成所有实验条目后，逐一检查：

1. **完整性**：plan.md 中每个需要实验验证的点都有对应实验
2. **可执行性**：每个实验的配置文件、模型文件、数据路径真实存在
3. **指标覆盖**：plan.md 要求的所有指标都有实验去测量
4. **对比性**：baseline 和改进模型的实验参数可控（只改变一个变量）
5. **资源合理性**：显存估计合理、时间估计合理

如有遗漏 → 补充实验条目
如有不合理 → 调整参数并标注原因

### Step 6: 指标保存检查

检查每个实验的代码是否能完整保存 plan.md 需要的指标：

1. 读取训练/评测代码中的日志和保存逻辑
2. 确认以下内容都会被保存：
   - 每个 epoch 的 loss、指标
   - 最佳模型权重
   - 最终评测结果
   - 训练配置快照
3. 如果缺少保存逻辑 → 记录到 `docs/experiment.md` 的备注列

## 输出

- `docs/experiment.md` — 完整的实验计划文档
- `scripts/run_EXXX_single.sh` — 每个实验的单卡启动脚本
- `scripts/run_EXXX_multi.sh` — 每个实验的多卡启动脚本

## 注意事项

- 所有路径必须是真实存在的路径，不允许占位
- 所有参数必须是真实可用的值
- 启动脚本必须能直接执行（chmod +x）
- 显存/时间估计基于模型大小和数据量推算，标注"估计"
- 表格中 Smoke Test 和 Full Training 列初始都是 ☐，后续由对应 skill 打勾
