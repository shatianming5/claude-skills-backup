---
name: review-loop
description: 多轮自动代码 review 循环，使用 Codex MCP (GPT-5.4) 做主审 + Copilot MCP 做辅助大文件分析。12维度评分，直到 score>=7 且无 critical issue。触发词："auto review"、"代码审查"、"review loop"。
---

# Review Loop — 双引擎多轮自动审查

使用外部 AI 引擎对项目进行多维度深度审查。**本 skill 只负责审查和收集修复建议，不直接修改代码。** 代码修改由 orchestrator 调用 `impl-verify-loop` 完成。

## I/O 合约

| 字段 | 说明 |
|------|------|
| **输入** | 源码文件（优先发送 `git diff`，非全量）、可选 `mode` 参数 |
| **输出** | `ReviewResult`: `{status, score, fixes[], code_changed}` |
| **status 值** | `PASS`(score>=7,0 critical) / `IMPROVED`(score<7但有进步) / `DEGRADED`(分数下降) / `SKIP`(无MCP) |
| **副作用** | 写入 `docs/_review_state.json`，**不直接修改项目代码** |

**mode 参数**：
- `"full"` — 完整多轮 review（默认）
- `"self_review"` — 无 Codex MCP 时的本地 self-review 降级模式
- `"quick_recheck"` — 仅针对最新变更做快速复查（1 轮）

**职责边界**：
- review-loop：发送代码 → 收集评审意见 → 验证意见正确性 → 输出 `fixes[]` 列表
- orchestrator：拿到 `fixes[]` → 调用 `impl-verify-loop` 修复 → 调用 `review-journal` 记录
- **review-loop 不调用 impl-verify-loop 或 review-journal**

## 触发条件

- 用户说"auto review"、"review loop"、"代码审查"
- 被 `pipeline-orchestrator` 在阶段4自动调用

## 常量

- MAX_ROUNDS = 4
- PASS_THRESHOLD: score >= 7/10 且 0 critical issues 且 verdict 包含 "ready"
- REVIEWER_MODEL = `gpt-5.4` (via Codex MCP)
- OUTPUT: `docs/_review_state.json`

## 上下文预算策略

**不发送全量文件**，而是：
1. 首轮：`git diff main..HEAD`（变更的 diff）+ 项目结构摘要 + 关键文件签名
2. 后续轮：只发送上一轮修复涉及的 diff
3. 如果 diff 超过 8000 行：按文件重要性排序，分批发送
4. 大文件（>500行）只发送类/函数签名 + 变更部分的上下文

## 降级模式：self_review

当 Codex MCP 不可用时：

```python
IF mode == "self_review":
    # 不调用外部 MCP，而是执行本地检查清单
    checks = [
        run_linter(),           # eslint / flake8 / clippy
        run_type_checker(),     # mypy / tsc
        check_test_coverage(),  # pytest --cov / jest --coverage
        scan_security(),        # bandit / npm audit
        check_unused_deps(),    # depcheck / pip-extra
    ]
    score = calculate_local_score(checks)
    RETURN ReviewResult(status="PASS" if score>=7 else "IMPROVED", score=score, fixes=checks.issues)
```

## 审查维度（12维）

| # | 维度 | 检查内容 |
|---|------|---------|
| 1 | 代码质量 | 可读性、命名、DRY、复杂度、日志 |
| 2 | 架构设计 | 模块结构、关注点分离、依赖方向、耦合度 |
| 3 | 安全性 | 输入验证、注入防护、认证授权、密钥管理、OWASP Top 10 |
| 4 | 测试覆盖 | 覆盖率、边界用例、测试质量、mock 策略 |
| 5 | 错误处理 | 优雅降级、重试逻辑、错误传播、资源清理 |
| 6 | 性能 | 算法效率、IO优化、内存管理、缓存、并发 |
| 7 | 类型安全 | 类型标注、类型一致性、null 安全 |
| 8 | API 设计 | 接口一致性、版本管理、错误响应 |
| 9 | 文档 | 代码注释、API 文档、README |
| 10 | 依赖 | 版本锁定、未用依赖、已知漏洞 |
| 11 | DevOps | 构建流程、部署配置、监控 |
| 12 | UX/CLI | 帮助文本、错误提示、视觉一致性、键盘导航 |

**根据项目类型自动选择活跃维度**：
- 前端项目 → 重点 1,2,3,5,7,12
- API 项目 → 重点 1,2,3,4,5,8
- CLI 工具 → 重点 1,2,5,7,12
- 库 → 重点 1,2,4,7,8,9
- ML 项目 → 重点 1,2,4,5,6

## 执行流程

### Phase A: 收集代码发送审查

**Round 1 — Codex MCP 主审**：

```
mcp__codex__codex:
  config: {"model_reasoning_effort": "xhigh"}
  prompt: |
    [Round 1/MAX_ROUNDS — Project Code Review]
    [Scope: {active_dimensions}]

    ## Project: {name} ({project_types})

    ## Source Code
    [粘贴关键源码文件，带文件路径和行号]

    ## Test Code
    [粘贴测试文件]

    ## Configuration
    [粘贴配置文件]

    ---

    请作为资深软件工程师进行全面 code review。

    对每个维度评分 (1-10) 并给出:
    - 具体问题（文件:行号）
    - 修复建议
    - 严重程度: critical / important / minor

    总评:
    - 总分 (1-10 加权平均)
    - 判定: "ready" / "almost" / "not ready"
    - 亮点（做得好的地方）

    要求具体，引用真实代码。
```

**Copilot MCP 辅审**（如可用）：

对 Codex 无法覆盖的大文件，用 Copilot 做补充分析：
```
通过 Copilot MCP 发送大文件内容
请求：检查此文件中 Codex review 可能遗漏的问题
```

**Round 2+ — Codex MCP 跟进**：

```
mcp__codex__codex-reply:
  threadId: [Round 1 保存的 ID]
  config: {"model_reasoning_effort": "xhigh"}
  prompt: |
    [Round N 更新]

    已实施的修复:
    1. [critical] [file:line] — [修复内容]: [结果]
    2. [important] [file:line] — [修复内容]: [结果]

    验证: Tests [pass/fail], Build [pass/fail]
    延迟处理: [列表及原因]

    [粘贴修改后的代码段]

    请重新审查。关注: (1) 修复是否正确 (2) 新问题 (3) 更新评分
```

### Phase B: 解析评估 + 怀疑验证

保存完整原始响应。提取：
- 总分、各维度分、判定、问题列表

**怀疑验证**（不盲信外部 review）：

```
FOR EACH issue:
    1. 读取 reviewer 指出的 file:line
    2. 验证: reviewer 理解是否正确?
    3. 验证: 建议的修复是否合理?
    4. 验证: 修复是否会破坏已有功能?

    IF reviewer 理解错误 → 标记 "reviewer error — skipped"
    IF 修复风险太高 → 标记 "deferred — high risk"
```

### Phase C: 输出修复清单（不修改代码）

将验证后的 issues 按优先级排序输出：

```python
validated_fixes = []
FOR EACH issue IN verified_issues:
    IF issue.status != "reviewer_error" AND issue.status != "deferred":
        validated_fixes.append({
            "severity": issue.severity,  # critical / important / minor
            "file": issue.file,
            "line": issue.line,
            "description": issue.description,
            "suggested_fix": issue.fix,
        })

# 按严重程度排序: critical > important > minor
validated_fixes.sort(by=severity)
```

**注意**：review-loop 不执行修复，只输出 `fixes[]` 列表。orchestrator 拿到后调用 impl-verify-loop 实施修复。

### Phase D: 判断停止条件

```python
IF score >= 7 AND critical_count == 0 AND verdict contains "ready":
    RETURN ReviewResult(status="PASS", score=score, fixes=[], code_changed=False)
ELIF score > previous_score:
    RETURN ReviewResult(status="IMPROVED", score=score, fixes=validated_fixes, code_changed=False)
ELIF score <= previous_score:
    RETURN ReviewResult(status="DEGRADED", score=score, fixes=validated_fixes, code_changed=False)
```

如果 status 不是 PASS 且 round < MAX_ROUNDS → 回到 Phase A 下一轮（orchestrator 决定是否继续）。

## 状态持久化

`docs/_review_state.json`：
```json
{
  "schema_version": 2,
  "round": 2,
  "max_rounds": 4,
  "threadId": "019cd392-...",
  "status": "in_progress",
  "mode": "full",
  "scores": [
    {"round": 1, "score": 5.2, "critical": 3, "important": 8, "minor": 5},
    {"round": 2, "score": 6.8, "critical": 0, "important": 3, "minor": 4}
  ],
  "latest_fixes": [],
  "overall_status": "IMPROVED",
  "timestamp": "2026-03-22T10:00:00"
}
```

## 注意事项

- **必须发送实际代码**，不能只发描述（外部模型无法读文件）
- 始终用 `model_reasoning_effort: "xhigh"`
- 保存完整原始响应，不截断
- 不盲信 reviewer，每条建议都验证后再实施
- Critical 必须修，Minor 可延期
- 不做 reviewer 没要求的额外修改
