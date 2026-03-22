---
name: visual-check
description: 自动检测项目是否有可视化输出（UI/TUI/图表），用 Playwright 截图对比修改前后效果，发现视觉问题则修复并重新截图验证。触发词："可视化检查"、"visual check"、"截图对比"、"UI检查"。
---

# Visual Check — 可视化检查与修复

自动检测项目的可视化输出类型，截图对比，发现问题则修复。

## I/O 合约

| 字段 | 说明 |
|------|------|
| **输入** | `docs/_project_type.json` |
| **输出** | `VisualResult`: `PASS` / `FIXED`(有代码修改) / `SKIP`(无可视化) / `ERROR` |
| **副作用** | 可能修改 CSS/布局代码，生成截图到 `docs/screenshots/` |

**关键**：如果返回 `FIXED`，意味着代码被修改了，orchestrator 必须失效之前的 run_verify stamp 并局部重跑验证。

## 触发条件

- 用户说"可视化检查"、"visual check"、"截图对比"
- 被 `pipeline-orchestrator` 在阶段5自动调用
- 项目有可视化输出时激活，否则跳过

## 前置依赖

- `docs/_project_type.json` 存在
- 项目可正常运行（`run-verify-loop` 已通过）

## Step 1: 检测可视化类型

读取 `_project_type.json` 的 `visual_targets`，如果为空则主动检测：

```python
visual_targets = []

# 前端/Web UI
IF has_files("*.html", "*.jsx", "*.tsx", "*.vue", "*.svelte"):
    visual_targets.append("web_ui")

# TUI 应用
IF grep_imports("rich", "textual", "curses", "blessed", "ink"):
    visual_targets.append("tui")

# 图表/绘图
IF grep_imports("matplotlib", "plotly", "seaborn", "altair", "d3", "chart.js", "echarts"):
    visual_targets.append("charts")

# 静态站点生成
IF has_files("_config.yml", "mkdocs.yml", "docusaurus.config.js"):
    visual_targets.append("static_site")

# 无可视化输出
IF len(visual_targets) == 0:
    RETURN "SKIP"  # 跳过此 skill
```

## Step 2: 基线截图（修复前）

根据检测到的类型执行截图：

### Web UI 截图

```python
# 1. 启动 dev server
start_dev_server()  # npm run dev / python manage.py runserver / etc.

# 2. 确定关键页面
pages = detect_routes()  # 从路由配置中提取
IF not pages:
    pages = ["/", "/login", "/dashboard"]  # 常见页面猜测

# 3. Playwright 截图
FOR page IN pages:
    browser_navigate(url=f"http://localhost:{port}{page}")
    browser_take_screenshot(filename=f"docs/screenshots/baseline_{page_name}.png")
    browser_snapshot(filename=f"docs/screenshots/baseline_{page_name}_a11y.md")
```

### TUI 截图

```python
# 启动 TUI 应用并截取终端输出
# 使用 Playwright 终端模拟或直接截取
run_tui_app()
capture_terminal_screenshot(filename="docs/screenshots/baseline_tui.png")
```

### 图表截图

```python
# 运行绘图脚本，收集输出图片
run_chart_scripts()
collect_chart_outputs("docs/screenshots/baseline_charts/")
```

## Step 3: 检查清单

对每张截图检查：

| 检查项 | Web UI | TUI | 图表 |
|--------|--------|-----|------|
| 页面是否正常渲染（无白屏/报错） | ✅ | ✅ | ✅ |
| 布局是否合理（无溢出/重叠） | ✅ | ✅ | — |
| 文字是否可读（无截断/乱码） | ✅ | ✅ | ✅ |
| 颜色/对比度是否正常 | ✅ | ✅ | ✅ |
| 交互元素是否可见且可用 | ✅ | ✅ | — |
| 数据是否正确显示 | ✅ | ✅ | ✅ |
| 图表标签/图例是否完整 | — | — | ✅ |
| 响应式适配（如需要） | ✅ | — | — |
| 无障碍（a11y snapshot） | ✅ | — | — |

## Step 4: 修复循环（有上限）

```python
issues = check_screenshots(screenshots)
code_changed = False
MAX_FIX_ROUNDS = 5
fix_round = 0

WHILE issues AND fix_round < MAX_FIX_ROUNDS:
    fix_round += 1

    FOR issue IN issues:
        locate_code(issue)
        fix_visual_issue(issue)
        code_changed = True

    # 重新截图
    retake_screenshots()

    # 重新检查
    issues = check_screenshots(new_screenshots)

    # 保存对比
    save_comparison(before=old_screenshots, after=new_screenshots)

IF issues AND fix_round >= MAX_FIX_ROUNDS:
    log_warning(f"视觉修复达到上限 {MAX_FIX_ROUNDS} 轮，仍有 {len(issues)} 个问题")

# 关闭 dev server（必须！）
stop_dev_server()

# 返回结果
IF code_changed AND NOT issues:
    RETURN "FIXED"  # 修复成功，orchestrator 需要重跑 run-verify
ELIF code_changed AND issues:
    RETURN "ERROR"  # 修复了部分但仍有问题，orchestrator 记录后继续
ELIF NOT issues:
    RETURN "PASS"   # 无需修复，一切正常
```

## Step 5: 生成对比报告

写入 `docs/screenshots/VISUAL_CHECK.md`：

```markdown
# 可视化检查报告 — {timestamp}

## 检测到的可视化类型
[web_ui / tui / charts]

## 检查结果

### 页面: /
| 检查项 | 状态 | 备注 |
|--------|------|------|
| 正常渲染 | ✅ | |
| 布局合理 | ✅ | |
| 文字可读 | ✅ | |

**截图**: ![baseline](baseline_index.png) → ![fixed](fixed_index.png)

### 修复记录
| 问题 | 文件:行号 | 修复内容 |
|------|----------|---------|
| 按钮溢出 | `src/Button.tsx:42` | 添加 overflow-hidden |
```

## 注意事项

- 如果项目没有可视化输出 → 直接返回 SKIP
- 截图保存在 `docs/screenshots/`，随项目一起 commit
- 使用 Playwright MCP 进行浏览器操作
- dev server 截图完成后要关闭
- 修复视觉问题时不能改变功能逻辑
- 对比图要保留（便于 review）
