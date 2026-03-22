---
name: impl-verify-loop
description: 逐一实现 docs/gaps.md 中的功能点或 review 修复项，每写完一个类/模块立即审查是否多余或不当，验证通过后才继续下一个。触发词："开始实现"、"impl loop"、"逐一实现"。
---

# Implementation & Verify Loop — 逐一实现 + 即时审查 + 验证

从 `docs/gaps.md` 或传入的 `review_fixes[]` 取出待实现项，逐一实现、审查、验证。

## I/O 合约

| 字段 | 说明 |
|------|------|
| **输入** | `docs/gaps.md`（默认）或 `items: review_fixes[]`（阶段4传入的 review 修复项） |
| **输出** | `ImplResult`: `ALL_DONE` / `PARTIAL`(有 failed 项) / `BLOCKED_MANUAL`(需人工) / `ERROR` |
| **副作用** | 修改代码文件，更新 `docs/gaps.md`，更新 `docs/_impl_state.json` |

**输入源判断**：
- 如果传入 `items` 参数 → 直接使用该列表（来自 review-loop 的修复项）
- 如果未传入 → 从 `docs/gaps.md` 读取

## 核心原则

**简洁高效**：每写完一个类/模块/函数，立刻审查：
1. 这个类/函数是否多余？能否合并到已有代码？
2. 职责是否单一清晰？有没有塞进不相关的逻辑？
3. 是否过度设计？（不需要的抽象、不需要的配置化、不需要的泛化）
4. 命名是否准确反映意图？
5. 有没有更简洁的实现方式？

**只有审查通过 + 验证通过，才能继续下一个点。**

## 触发条件

- 用户说"开始实现"、"impl loop"、"逐一实现"
- 被 `pipeline-orchestrator` 在阶段2自动调用
- 也被阶段4（review修复）调用

## 前置依赖

- `docs/gaps.md` 存在且清单非空
- `docs/_project_type.json` 存在

## 核心循环

```python
# 先处理阻塞点（清单3），再处理未实现（清单1），最后处理模糊点（清单2）
work_items = blockers(P0→P2) + unimplemented(P0→P2) + ambiguous(P0→P2)

FOR EACH item IN work_items:
    save_state("current", item.id)

    IF item.type == "blocker":
        resolve_blocker(item)  # 安装依赖/配置环境/获取资源
    ELIF item.type == "ambiguous":
        clarify_then_implement(item)
    ELSE:
        implement(item)

    # 类级即时审查
    FOR EACH new_or_modified_class IN changes:
        review = class_review(new_or_modified_class)
        IF review.has_issues:
            refactor(review.issues)

    # 验证
    RETRY = 0
    WHILE RETRY < 3:
        result = verify(item)
        IF result.passed:
            mark_done(item)
            BREAK
        ELSE:
            fix(result.errors)
            RETRY += 1

    IF RETRY >= 3:
        mark_failed(item, reason=last_error)
        IF item.priority == "P0" AND item.type == "blocker":
            RETURN "BLOCKED_MANUAL"  # P0阻塞项无法自动解决 → 立即上报

# 汇总返回
IF all items done:
    RETURN "ALL_DONE"
ELIF any failed:
    RETURN "PARTIAL"  # 有失败但非阻塞，orchestrator 可决定是否继续
```

## 详细步骤

### Step 1: 选取下一个工作项

1. 读取 `docs/gaps.md`
2. 按优先级排序：P0 > P1 > P2
3. 同优先级内：阻塞点 > 未实现 > 模糊点

### Step 2: 理解需求上下文

1. 读 `docs/plan.md` 对应段落
2. 读相关已有代码（理解上下文和约定）
3. 确定影响范围：哪些文件需要新建/修改

### Step 3: 实现

**新建文件规则**：
- 先检查是否能在已有文件中添加，避免不必要的文件膨胀
- 新文件必须符合项目已有的目录结构约定
- 文件名/类名/函数名遵循项目现有命名风格

**代码规则**：
- 遵循项目已有代码风格（缩进、引号、import 顺序等）
- 不改变已有公共 API 的签名和语义
- 不引入不必要的依赖
- 不做 plan.md 未要求的事情

### Step 4: 类级即时审查（关键步骤）

对每个新增或修改的类/模块/重要函数，逐一检查：

```markdown
### 审查清单 — [类名/函数名]

| 检查项 | 结果 | 说明 |
|--------|------|------|
| 是否多余？能否合并？ | ✅/❌ | [如果多余，合并到哪里] |
| 职责是否单一？ | ✅/❌ | [如果不单一，如何拆分] |
| 是否过度设计？ | ✅/❌ | [哪里过度了] |
| 命名是否准确？ | ✅/❌ | [建议更好的名字] |
| 有更简洁的写法？ | ✅/❌ | [简洁版本] |
| 与已有代码一致？ | ✅/❌ | [不一致的地方] |
```

**如果任何检查项为 ❌ → 立即重构，不等后续 review。**

### Step 5: 验证

根据 `_project_type.json` 自动选择验证方式：

| 项目类型 | 验证命令 |
|----------|---------|
| Python | `python -c "import module"` + `pytest tests/test_xxx.py -v` |
| Node/前端 | `npm run build` + `npm test -- --filter=xxx` |
| Rust | `cargo check` + `cargo test xxx` |
| Go | `go vet ./...` + `go test ./...` |
| ML | import 检查 + 最小化运行 (1 step) |
| 通用 | 语法检查 + import/编译检查 |

**验证通过标准**：
- 无编译/语法错误
- 无 import/依赖错误
- 已有测试全部通过（不能破坏已有功能）
- 新功能逻辑与 plan.md 描述一致

### Step 6: 更新 docs/gaps.md

通过后：
- 将该项标记 ✅
- 记录实现位置（`file:line`）
- 记录审查和验证结果摘要

### Step 7: 触发 git-sync

每个功能点完成后：
- 通知 orchestrator 执行 `git-sync` 的小粒度 commit

## 状态持久化

`docs/_impl_state.json`：
```json
{
  "schema_version": 2,
  "current": "F-003",
  "completed": ["B-001", "F-001", "F-002"],
  "failed": [],
  "blocked_manual": [],
  "reviews": {
    "F-002": {"classes_reviewed": 3, "refactored": 1}
  },
  "overall_result": "PARTIAL",
  "timestamp": "2026-03-22T10:00:00"
}
```

## 注意事项

- **绝不跳过类级审查** — 这是保证代码简洁的核心机制
- 验证失败必须修复再重试，不能跳过
- 审查发现的多余代码必须立即删除/重构
- 不做"留着以后可能用到"的代码
- 每个功能点是独立的 commit 粒度
