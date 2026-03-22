---
name: run-verify-loop
description: 对项目执行真实运行验证：先 smoke test（快速跑通），再 full run（完整执行），按项目类型自动选择验证策略。失败则深度排查修复后重试。支持长任务超时、心跳、checkpoint 恢复。触发词："运行验证"、"run verify"、"smoke test"、"full run"。
---

# Run & Verify Loop — 真实运行验证

对项目执行分层验证：smoke test → full run，确保代码不仅编译通过，而且真实可运行。

## I/O 合约

| 字段 | 说明 |
|------|------|
| **输入** | `docs/_project_type.json`，可选 `scope` 参数（"all" / "changed_files" / "visual_related"） |
| **输出** | `RunResult`: `ALL_PASS` / `PARTIAL` / `BLOCKED_MANUAL` / `ERROR` |
| **副作用** | 更新 `docs/_run_state.json`，可能修改代码修 bug |

## 触发条件

- 用户说"运行验证"、"smoke test"、"full run"
- 被 `pipeline-orchestrator` 在阶段3自动调用
- 被阶段4/5修复代码后局部重调

## 前置依赖

- `impl-verify-loop` 已完成（gaps.md 清单1为空或接近空）
- `docs/_project_type.json` 存在

## 两阶段验证

### 阶段 A: Smoke Test（快速验证 — 能跑通）

根据项目类型自动生成验证策略：

| 项目类型 | Smoke Test 内容 | 超时 |
|----------|----------------|------|
| 前端 | `npm run build` + `npm run dev`（启动后5秒检查存活）+ Playwright 首页 | 5min |
| Node API | `npm start`（启动后检查 health endpoint） | 3min |
| Python CLI | `python -m xxx --help` + 基本命令 `--dry-run` | 2min |
| Python 库 | `pytest -x --timeout=60` | 5min |
| ML 项目 | 1 epoch / 10 steps + 1 sample 推理 | 10min |
| Rust | `cargo test` + 基本 CLI | 5min |
| Go | `go test -short ./...` | 3min |
| Docker | `docker build -t test .` + `docker run test --help` | 10min |
| 静态站点 | HTTP server + Playwright | 2min |

**Smoke Test 循环**：

```python
FOR EACH test_item IN smoke_tests:
    RETRY = 0
    MAX_RETRY = 5

    WHILE RETRY < MAX_RETRY:
        result = run_with_timeout(test_item, timeout=test_item.timeout)

        IF result.passed:
            record_pass(test_item)
            BREAK
        ELIF result.timed_out:
            record_timeout(test_item)
            # 超时不算失败，但需诊断
            diagnose_timeout(test_item)
            RETRY += 1
        ELSE:
            diagnosis = deep_diagnose(result.error)
            causes = rank_by_confidence(diagnosis)
            FOR cause IN causes:
                applied = apply_fix(cause)
                IF applied:
                    quick_check = run_with_timeout(test_item, timeout=test_item.timeout)
                    IF quick_check.passed:
                        record_pass(test_item)
                        GOTO next_test  # 修好了，跳出
                    IF introduced_new_error(quick_check):
                        rollback(cause)  # 引入新错误则回滚
            RETRY += 1

    IF RETRY >= MAX_RETRY:
        mark_blocked(test_item, reason=last_error)
        # 不继续下一个，先判断是否可以跳过
        IF test_item.is_critical:
            RETURN "BLOCKED_MANUAL"
        ELSE:
            log_warning(f"非关键测试 {test_item.name} 被跳过")

next_test:
    continue

# 总结
IF all_passed:
    RETURN "ALL_PASS"
ELIF any_blocked:
    RETURN "PARTIAL"
```

### 阶段 B: Full Run（完整验证 — 功能正确）

仅在全部 smoke test 通过后执行。

| 项目类型 | Full Run 内容 | 超时 |
|----------|-------------|------|
| 前端 | 完整 E2E + Lighthouse | 15min |
| API | 全部接口测试 | 10min |
| Python 库 | `pytest -v --cov` | 15min |
| ML 项目 | 完整训练 + 评测 | **见长任务模型** |
| CLI | 全部子命令 + edge case | 10min |
| 通用 | 完整测试套件 | 15min |

## 长任务执行模型（Critical — 防止循环中断）

对于超过 15 分钟的任务（如 ML 完整训练），使用异步监控模式：

### 启动

```bash
# 1. 后台启动，记录 PID 和日志路径
nohup <command> > logs/full_run_EXXX.log 2>&1 &
PID=$!

# 2. 持久化任务元数据
save_job_state({
    "job_id": "full_run_E001",
    "pid": PID,
    "command": "<command>",
    "log_path": "logs/full_run_EXXX.log",
    "start_time": now(),
    "timeout": "4h",
    "heartbeat_file": "logs/.heartbeat_EXXX",
    "checkpoint_dir": "checkpoints/EXXX/",
    "expected_artifacts": ["model.pt", "results.json"],
    "status": "running"
})
```

### 监控（轮询模式）

```python
WHILE job.status == "running":
    wait(interval=60)  # 每分钟检查一次

    # 心跳检查
    IF job.heartbeat_file exists AND age(job.heartbeat_file) < 5min:
        heartbeat_ok = True
    ELSE:
        heartbeat_ok = process_alive(job.pid)

    IF NOT heartbeat_ok:
        IF process_alive(job.pid):
            log("心跳停止但进程存活，可能卡死")
            IF elapsed > job.timeout:
                kill(job.pid)
                job.status = "timeout"
                BREAK
        ELSE:
            # 进程退出
            exit_code = get_exit_code(job.pid)
            IF exit_code == 0:
                job.status = "completed"
            ELSE:
                job.status = "failed"
            BREAK

    # 进度检查（从日志提取）
    progress = parse_progress(job.log_path)  # e.g. "Epoch 3/10"
    log(f"进度: {progress}")

    # 异常检测
    IF detect_nan_loss(job.log_path):
        kill(job.pid)
        job.status = "failed"
        job.reason = "Loss NaN detected"
        BREAK

    IF elapsed > job.timeout:
        kill(job.pid)
        job.status = "timeout"
        BREAK
```

### 恢复（checkpoint-aware，有重启预算）

```python
MAX_RESTARTS = 3
# 从持久化状态恢复 restart_count，防止进程崩溃后重启预算被重置为 0
restart_count = job.get("restart_count", 0)

IF job.status == "failed" OR job.status == "timeout":
    restart_count += 1
    job.restart_count = restart_count  # 持久化到 _run_state.json
    save_job_state(job)

    IF restart_count > MAX_RESTARTS:
        log_error(f"长任务 {job.job_id} 重启 {MAX_RESTARTS} 次仍失败")
        job.status = "blocked"
        RETURN "BLOCKED_MANUAL"  # 交给 orchestrator 决定

    # 检查是否有 checkpoint 可以恢复
    latest_ckpt = find_latest_checkpoint(job.checkpoint_dir)
    IF latest_ckpt:
        log(f"从 checkpoint 恢复 (第{restart_count}次): {latest_ckpt}")
        new_command = job.command + f" --resume {latest_ckpt}"
        restart_job(new_command)
    ELSE:
        diagnose_and_fix(job)
        restart_job(job.command)  # 从头重跑

    # 重新进入监控循环
    GOTO monitoring_loop
```

## scope 参数支持

当 orchestrator 传入 `scope` 参数时：

| scope | 行为 |
|-------|------|
| `"all"` | 运行全部测试（默认） |
| `"changed_files"` | 只运行与变更文件相关的测试 |
| `"visual_related"` | 只运行 UI/前端相关测试 |

```python
IF scope == "changed_files":
    changed = git_diff_files()
    tests = find_related_tests(changed)
    smoke_tests = filter(smoke_tests, tests)
```

## 深度排查机制

失败时的诊断流程：

1. **收集信息**：
   - 完整错误日志（traceback / stderr）
   - 系统状态（`free -m`, `df -h`, `nvidia-smi`）
   - 环境信息（Python/Node 版本、依赖版本）

2. **生成原因清单**：

```markdown
### Smoke Test 失败诊断 — {test_item}

| # | 可能原因 | 置信度 | 排查命令 | 修复方案 |
|---|---------|--------|---------|---------|
| 1 | [原因] | 高 | [如何确认] | [怎么修] |
```

3. **逐一排查修复**：
   - 高置信度的先修
   - 每修一个问题就重新跑 smoke test
   - 修复引入新错误 → 回滚该修复

## 状态持久化（v2 — 含任务元数据）

`docs/_run_state.json`：

```json
{
  "schema_version": 2,
  "scope": "all",
  "smoke_tests": {
    "build": {"status": "pass", "time": "12s", "attempts": 1},
    "unit_tests": {"status": "pass", "time": "45s", "attempts": 1},
    "integration": {"status": "blocked", "time": null, "attempts": 5, "reason": "DB connection refused"}
  },
  "full_run": {
    "status": "pass",
    "coverage": "87%",
    "time": "5m10s"
  },
  "long_jobs": {
    "full_train_E001": {
      "pid": 12345,
      "command": "python train.py --config ...",
      "log_path": "logs/full_run_E001.log",
      "status": "completed",
      "start_time": "...",
      "end_time": "...",
      "checkpoint_dir": "checkpoints/E001/",
      "artifacts": ["model.pt", "results.json"],
      "restart_count": 0
    }
  },
  "overall_result": "ALL_PASS",
  "git_hash": "abc123",
  "timestamp": "2026-03-22T10:00:00"
}
```

## 注意事项

- Smoke test 不追求完整覆盖，只追求"能跑通"
- Full run 追求"功能正确 + 结果可靠"
- **超时是硬性保障** — 每个测试都有明确超时，防止无限等待
- **长任务必须用异步模式** — nohup + PID + 心跳 + checkpoint
- 修复 bug 时不能改变已有功能的行为
- 所有修复都要记录原因和方案
- `overall_result` + `git_hash` 供 orchestrator 做 stamp 验证
