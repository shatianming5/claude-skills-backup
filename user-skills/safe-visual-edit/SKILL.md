---
name: safe-visual-edit
description: "Safe TUI/visual editing for open-researcher with auto-backup, screenshot comparison, and instant revert. Use when user says \"改图\", \"调图\", \"调TUI\", \"改widget\", \"改样式\", \"safe edit\", \"visual edit\", \"调heatmap\", \"改布局\", \"改Metrics\", \"截图对比\", or wants to modify TUI widgets, styles, charts, or any visual output in open-researcher."
argument-hint: [widget-or-file and change description]
allowed-tools: Bash(*), Read, Write, Edit, Glob, Grep, Agent
---

# Safe Visual Edit — Open-Researcher TUI

Target: **$ARGUMENTS**

## Core Principle

**Visual changes are subjective and high-risk for rejection.** This skill enforces:
1. Auto-backup before ANY edit
2. BEFORE screenshot capture
3. Conservative, incremental changes (never redesign)
4. AFTER screenshot + side-by-side comparison
5. Tests must pass before showing result
6. Instant revert on rejection — no debate

---

## Project File Map

| File | What it controls |
|------|-----------------|
| `src/open_researcher_v2/tui/widgets.py` | All v2 widgets: StatsBar, PhaseStripBar, FrontierPanel, WorkerPanel, LogPanel, MetricChart |
| `src/open_researcher_v2/tui/styles.css` | v2 CSS layout/colors (Textual CSS variables) |
| `src/open_researcher_v2/tui/app.py` | v2 main App, tab layout, polling |
| `src/open_researcher_v2/tui/modals/` | v2 modal screens (hypothesis, frontier, result, goal, inject) |
| `src/open_researcher/tui/widgets.py` | v1 widgets (legacy, larger file) |
| `src/open_researcher/tui/styles.css` | v1 CSS (540 lines, dark theme) |
| `imgs/tui-*.png` | README screenshots (12 files, referenced by README.md) |

**Screenshot generation:**
- Main script: `/tmp/gen_readme_screenshots.py` — generates 12 PNGs to `imgs/`
- Quick test scripts: `/tmp/test_metrics_current.py`, `/tmp/test_metrics_variants.py`
- Dependency: `rsvg-convert` (librsvg) for SVG→PNG

---

## Step 1: Identify Target

Determine which file(s) to edit based on user request:

| User says | Edit file |
|-----------|----------|
| "改 Metrics / 改图表 / 折线图" | `src/open_researcher_v2/tui/widgets.py` (MetricChart class) |
| "改状态栏 / StatsBar" | `src/open_researcher_v2/tui/widgets.py` (StatsBar class) |
| "改样式 / 颜色 / 布局" | `src/open_researcher_v2/tui/styles.css` |
| "改 Modal / 弹窗" | `src/open_researcher_v2/tui/modals/*.py` |
| "改 Tab / 标签" | `src/open_researcher_v2/tui/app.py` |
| "改 Frontier / Worker 面板" | `src/open_researcher_v2/tui/widgets.py` (FrontierPanel/WorkerPanel) |
| "改日志面板" | `src/open_researcher_v2/tui/widgets.py` (LogPanel) |

**If ambiguous, ask the user to confirm the exact file. Do NOT guess.**

## Step 2: Backup

**MANDATORY — before ANY edit.**

```bash
TIMESTAMP=$(date +%Y%m%d_%H%M%S)
cp <target_file> /tmp/visual_backup_${TIMESTAMP}_$(basename <target_file>)
```

For multi-file changes, back up ALL:
```bash
for f in src/open_researcher_v2/tui/widgets.py src/open_researcher_v2/tui/styles.css; do
    cp "$f" "/tmp/visual_backup_${TIMESTAMP}_$(basename $f)"
done
```

Announce: "Backup saved to `/tmp/visual_backup_<timestamp>_<filename>`"

## Step 3: BEFORE Screenshot

Capture current visual state. Choose the right screenshot method:

**For MetricChart changes** (most common):
```bash
python3 /tmp/test_metrics_current.py   # → /tmp/current_metrics.png
python3 /tmp/test_metrics_variants.py  # → /tmp/metrics_single.png + /tmp/metrics_five.png
```

**For general TUI changes** (StatsBar, panels, layout):
```bash
python3 /tmp/gen_readme_screenshots.py  # → imgs/tui-*.png (all 12)
```

**For specific tab/state** — use a quick inline test app:
```python
# /tmp/quick_visual_test.py
import asyncio
from textual.app import App, ComposeResult
from textual.widgets import TabbedContent, TabPane
from textual.containers import Horizontal
from open_researcher_v2.tui.widgets import (
    StatsBar, PhaseStripBar, FrontierPanel, WorkerPanel, LogPanel, MetricChart,
)

class QuickTestApp(App):
    CSS_PATH = "src/open_researcher_v2/tui/styles.css"
    def compose(self) -> ComposeResult:
        yield StatsBar(id="stats")
        yield PhaseStripBar(id="phase")
        # ... mount relevant widgets with sample data ...

async def main():
    app = QuickTestApp()
    async with app.run_test(size=(120, 42)) as pilot:
        # update widgets with sample data
        await pilot.pause()
        app.save_screenshot("/tmp/before_visual.svg")
    # Convert
    import subprocess
    subprocess.run(["rsvg-convert", "/tmp/before_visual.svg", "-o", "/tmp/before_visual.png"])

asyncio.run(main())
```

**Show the BEFORE screenshot to user** via Read tool on the PNG file.

## Step 4: Run Tests (Pre-check)

```bash
python3 -m pytest tests/v2/test_tui_widgets.py -v --timeout=30
```

If tests fail BEFORE editing, fix those first.

## Step 5: Make CONSERVATIVE Changes

**RULES — strictly enforce:**

| Rule | Why |
|------|-----|
| Change ONE thing at a time | Easier to approve/reject |
| Adjust by 10-20%, not 50%+ | Avoid rejection |
| Do NOT restructure layout | Layout redesigns always get rejected |
| Do NOT change color schemes wholesale | Change individual colors only |
| Preserve existing visual structure | User chose it for a reason |

**Textual-specific gotchas:**
- Textual strips whitespace after `[/]` markup tags — use NBSP (`\xa0`) inside styled spans
- When using Rich `Text` objects, put NBSP at style boundaries: `t.append(f"value{S}", style="bold")`
- `Static.update()` accepts Rich `Text`, `Group`, or markup strings
- For braille charts: 2px line thickness looks better than 1px
- CSS uses Textual variables (`$surface`, `$text`, `$primary-background`), not raw colors

## Step 6: Run Tests (Post-check)

```bash
python3 -m pytest tests/v2/test_tui_widgets.py -v --timeout=30
```

**If tests fail, fix before proceeding. Never show broken screenshots.**

## Step 7: AFTER Screenshot

Re-run the same screenshot command used in Step 3:
```bash
python3 /tmp/test_metrics_current.py   # → /tmp/current_metrics.png
```

**Show the AFTER screenshot to user** via Read tool.

Present comparison clearly:
```
BEFORE: /tmp/before_xxx.png  (shown above)
AFTER:  /tmp/current_metrics.png

Changes made:
- [specific change 1]
- [specific change 2]

Accept or revert?
```

## Step 8: Handle Response

### ACCEPTED → Update README Screenshots

```bash
# Regenerate all 12 README screenshots
python3 /tmp/gen_readme_screenshots.py

# Verify the changed screenshot
ls -la imgs/tui-*.png

# Commit
git add src/open_researcher_v2/tui/widgets.py  # or whatever was edited
git add imgs/tui-*.png                          # updated screenshots
git commit -m "feat(v2/tui): <description of visual change>"
```

### REJECTED → Instant Revert

**Do NOT argue. Do NOT suggest alternatives first. Just revert.**

```bash
# Find the backup
BACKUP=$(ls -t /tmp/visual_backup_*_$(basename <target_file>) | head -1)
cp "$BACKUP" <target_file>
echo "Reverted."
```

Re-run tests + screenshot to confirm revert succeeded.

### PARTIAL → Selective Revert

Revert to backup, then re-apply only the accepted changes.

## Step 9: Iterative Refinement

If user wants more changes after acceptance:
1. Create a NEW backup of the current (accepted) state
2. Repeat Steps 5-8
3. Each iteration is independently revertable

Only regenerate README screenshots + commit after the FINAL approval.

---

## Anti-Patterns (from real session history)

These caused rejections — AVOID:

| What happened | What to do instead |
|--------------|-------------------|
| Changed single-panel to dual-panel layout | Only adjust within existing layout |
| Braille area fill → scattered noise look | Use line-only rendering with 2px thickness |
| Changed font-to-figure ratio by 2x | Change by 10-20% per iteration |
| Spaces eaten by Textual after `[/]` tags | Use NBSP inside styled spans / Rich Text objects |
| Redesigned entire color scheme | Only change specifically requested colors |

## Key Rules

- **NEVER skip backup** — this is the whole point
- **NEVER skip tests** — broken widgets don't get shown
- **NEVER skip BEFORE screenshot** — user needs comparison baseline
- **NEVER argue on revert** — just do it instantly
- **ONE change axis per iteration** — don't change font AND color AND layout simultaneously
- **Always use `/tmp/` for backups and temp screenshots** — don't pollute the repo
- **README screenshots go in `imgs/`** — that's what README.md references
