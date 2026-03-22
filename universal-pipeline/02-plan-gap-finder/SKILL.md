---
name: plan-gap-finder
description: 对比 docs/plan.md 与项目实际代码，输出三份清单到 docs/gaps.md：①未实现的点 ②模糊/不明确的点 ③阻塞点（依赖缺失、环境问题等）。触发词："找差距"、"gap analysis"、"找未实现"。
---

# Plan Gap Finder — 需求差距分析

对比 `docs/plan.md` 与项目实际实现，输出三份结构化清单。

## I/O 合约

| 字段 | 说明 |
|------|------|
| **输入** | `docs/plan.md` + `docs/_snapshot.md`（来自 project-scanner） |
| **输出** | `GapResult`: `ALL_CLEAR`(三份清单全空) / `HAS_GAPS`(有待处理项) / `ERROR` |
| **副作用** | 写入或更新 `docs/gaps.md` |

**返回值语义**：
- `ALL_CLEAR` — 所有需求已实现，无模糊点，无阻塞。orchestrator 可跳过实现阶段。
- `HAS_GAPS` — 存在未实现/模糊/阻塞项。orchestrator 必须进入 impl-verify-loop。
- `ERROR` — 无法完成分析（plan.md 缺失、格式无法解析等）。

## 触发条件

- 用户说"找差距"、"gap analysis"、"找未实现"、"分析差距"
- 被 `pipeline-orchestrator` 在阶段1和每次循环回来时调用

## 前置依赖

- `project-scanner` 已执行
- `docs/plan.md` 存在

## 执行流程

### Step 1: 解析 plan.md

1. 完整读取 `docs/plan.md`
2. 逐条提取需求点，按类型分类：
   - **功能需求** (F-001, F-002, ...) — 需要实现的具体功能
   - **设计需求** (D-001, ...) — 架构/结构/接口设计
   - **质量需求** (Q-001, ...) — 性能/安全/测试覆盖
   - **运行需求** (R-001, ...) — 部署/构建/CI
3. 每个需求点提取：编号、描述、验收标准（如有）

### Step 2: 逐条对比实现

对每个需求点，在项目代码中搜索对应实现：

```
FOR EACH requirement:
    1. Grep/Glob 定位相关文件和代码段
    2. Read 关键实现代码
    3. 判断状态:
       ✅ 已完整实现 — 代码存在且逻辑完整
       ❌ 未实现 — 无对应代码
       ⚠️ 部分实现 — 有代码但不完整
       ❓ 模糊 — plan 描述不明确，无法判断
       🔴 被阻塞 — 有外部依赖/环境问题阻止实现
```

### Step 3: 识别阻塞点

阻塞点检测：
- 依赖未安装（`import xxx` 但不在 requirements/package.json 中）
- 环境变量缺失（代码引用了未定义的 env var）
- 外部服务不可用（API key 缺失、服务地址未配置）
- 数据/模型文件缺失（代码引用但不存在的路径）
- 权限问题（需要特定访问权限的资源）

### Step 4: 写入 docs/gaps.md

```markdown
# 差距分析报告 — {timestamp}

## 总览
- 总需求: X 条
- ✅ 已实现: Y 条
- ❌ 未实现: Z 条
- ❓ 模糊: M 条
- 🔴 阻塞: N 条

## 1. 未实现的点

| 编号 | 需求描述 | 当前状态 | 缺失内容 | 优先级 | 预估工作量 |
|------|---------|---------|---------|--------|-----------|
| F-001 | [描述] | ❌ | [具体缺什么] | P0/P1/P2 | 小/中/大 |

## 2. 模糊/不明确的点

| 编号 | 相关描述 | 模糊原因 | 涉及文件 | 建议澄清方向 |
|------|---------|----------|---------|-------------|
| M-001 | [描述] | [为何模糊] | [文件] | [建议] |

## 3. 阻塞点

| 编号 | 阻塞内容 | 阻塞原因 | 影响范围 | 解决建议 |
|------|---------|---------|---------|---------|
| B-001 | [什么被阻塞] | [为什么] | [影响哪些需求] | [如何解决] |

## 4. 已完成的点（供参考）

| 编号 | 需求描述 | 实现位置 |
|------|---------|---------|
| F-003 | [描述] | `src/auth.py:45-120` |
```

### Step 5: 返回结果

```python
gaps = unimplemented + ambiguous + blockers

IF len(gaps) == 0:
    RETURN GapResult(status="ALL_CLEAR", stats={"total": total_reqs, "done": total_reqs})
ELSE:
    RETURN GapResult(
        status="HAS_GAPS",
        stats={
            "total": total_reqs,
            "done": count_done,
            "unimplemented": len(unimplemented),
            "ambiguous": len(ambiguous),
            "blocked": len(blockers)
        }
    )
```

## 可选：Copilot MCP 辅助分析

如果 Copilot MCP 可用（`@aykahshi/copilot-mcp-server` 已配置）：
- 对大型代码文件，用 Copilot 辅助理解复杂逻辑
- 对模糊点，用 Copilot 提供上下文推断

## 注意事项

- 逐条检查，不能笼统评价
- 优先级：P0=核心功能, P1=重要功能, P2=辅助功能
- 阻塞点优先于未实现点处理（先解除阻塞）
- 工作量估计：小=<1小时, 中=1-4小时, 大=>4小时
