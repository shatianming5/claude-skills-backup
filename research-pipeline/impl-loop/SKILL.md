---
name: impl-loop
description: 子循环1：逐一实现 docs/mohu.md 中"未实现的点"，每实现一个必须验证通过才继续下一个，验证不通过则修复后重试。触发词："实现未完成"、"impl loop"、"开始实现"。
---

# Implementation Loop — 未实现功能逐一实现与验证

从 `docs/mohu.md` 的清单1中取出未实现的点，逐一实现并验证，直到清单为空。

## 触发条件

- 用户说"实现未完成的点"、"impl loop"、"开始实现"
- 被 `research-orchestrator` 在子循环1中自动调用

## 前置依赖

- `docs/mohu.md` 存在且清单1非空
- `docs/plan.md` 存在
- `docs/_project_snapshot.md` 存在

## 核心循环

```
WHILE docs/mohu.md 清单1 非空:
    item = 清单1中优先级最高的第一个未实现点

    RETRY_COUNT = 0
    MAX_RETRY = 3

    WHILE RETRY_COUNT < MAX_RETRY:
        1. 实现该点
        2. 执行验证
        IF 验证通过:
            标记该点为 ✅
            更新 docs/mohu.md（从清单1中移除）
            BREAK → 进入下一个点
        ELSE:
            分析失败原因
            修复问题
            RETRY_COUNT += 1

    IF RETRY_COUNT >= MAX_RETRY:
        标记该点为 🔴 无法自动完成
        记录失败原因到 docs/mohu.md
        继续下一个点
```

## 详细步骤

### Step 1: 读取当前待实现项

1. 读取 `docs/mohu.md` 清单1
2. 按优先级排序：高 > 中 > 低
3. 取第一个未标记 ✅ 的项

### Step 2: 理解需求

1. 回读 `docs/plan.md` 中对应的原始描述
2. 理解该点的完整上下文（前后依赖、关联模块）
3. 确定实现范围：需要新建/修改哪些文件

### Step 3: 实现

1. 如需新建文件 → 用 `Write` 创建
2. 如需修改文件 → 先 `Read` 再 `Edit`
3. 遵循项目现有代码风格和约定
4. 不改变公共 API 签名
5. 不引入模拟/占位/随机数据

### Step 4: 验证

验证方式按优先级选择：

| 验证方式 | 条件 | 命令 |
|----------|------|------|
| 单元测试 | 有对应测试文件 | `python -m pytest tests/test_xxx.py -v` |
| 语法检查 | Python 文件 | `python -c "import ast; ast.parse(open('file.py').read())"` |
| 导入检查 | Python 模块 | `python -c "import module_name"` |
| 运行检查 | 有入口脚本 | 最小化运行（1 step/epoch） |
| 类型检查 | 有 mypy 配置 | `mypy file.py` |

**验证通过标准**：
- 无语法错误
- 无导入错误
- 已有测试全部通过
- 功能逻辑与 plan.md 描述一致

### Step 5: 更新 docs/mohu.md

验证通过后：
1. 将该项状态改为 ✅
2. 记录实现位置（文件:行号）
3. 记录验证结果

验证失败时：
1. 记录失败原因
2. 分析根因
3. 实施修复
4. 回到 Step 4 重试

### Step 6: 循环结束判断

- 清单1所有项都标记为 ✅ 或 🔴 → 结束循环
- 返回统计：已完成 X 项，失败 Y 项

## 状态持久化

每完成一个点，写入 `docs/_impl_state.json`：

```json
{
  "current_item": "P-003",
  "completed": ["P-001", "P-002"],
  "failed": [],
  "retry_count": 0,
  "timestamp": "2026-03-22T10:00:00"
}
```

## 注意事项

- 每个点实现后**必须验证**，不能跳过
- 验证失败必须修复再重试，不能直接跳到下一个
- 超过 MAX_RETRY 次才允许标记失败并跳过
- 实现过程中发现新的未实现点 → 追加到清单1末尾
- 不做 plan.md 未要求的额外功能
