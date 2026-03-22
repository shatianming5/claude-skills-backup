# Claude Code Skills Backup

Claude Code 自定义 skill 集合，包含通用项目流水线、研究流水线、40 个自定义 skill 和 7 个官方插件 skill。

## 目录结构

```
claude-skills-backup/
├── universal-pipeline/     # 通用项目全流程流水线（10 skills）
├── research-pipeline/      # ML 研究流水线（9 skills）
├── user-skills/            # 40 个自定义 skill
├── plugin-skills/          # 7 个官方插件 skill
└── README.md
```

---

## Universal Pipeline — 通用项目全流程流水线

适用于**任意项目类型**（前端/后端/ML/CLI/库等）的完整开发流水线。10 个 skill 通过类型化 I/O 合约串联，由 orchestrator 编排为 6 阶段门控状态机。

### 流程图

```
┌─ 阶段0: 前置检查 ────────────────────────────────────┐
│  检查 plan.md、Git、MCP 可用性 → 记录 degraded_stages │
└──────────────────────────────────────────────────────┘
        ↓
┌─ 阶段1: 理解与规划 ─────────────────────────────────┐
│  ① project-scanner → ② plan-gap-finder              │
│  ALL_CLEAR → 跳到阶段6 | HAS_GAPS → 进入阶段2       │
└──────────────────────────────────────────────────────┘
        ↓
┌─ 阶段2: 实现循环（门控） ───────────────────────────┐
│  WHILE gaps 非空 (max 10 轮):                        │
│    ③ impl-verify-loop → ⑦ git-sync(commit)          │
│    ② plan-gap-finder → ALL_CLEAR: BREAK              │
│  P0 未完成 → HALT                                    │
└──────────────────────────────────────────────────────┘
        ↓
┌─ 阶段3: 运行验证 ───────────────────────────────────┐
│  ④ run-verify-loop (smoke test → full run)           │
│  长任务: nohup + PID + 心跳 + checkpoint             │
└──────────────────────────────────────────────────────┘
        ↓
┌─ 阶段4: 深度 Review ────────────────────────────────┐
│  ⑤ review-loop (Codex MCP / self-review 降级)       │
│  fixes[] → ③ impl-verify-loop → 重跑验证            │
│  ⑧ review-journal → ⑦ git-sync(push)               │
└──────────────────────────────────────────────────────┘
        ↓
┌─ 阶段5: 可视化验收 ─────────────────────────────────┐
│  ⑥ visual-check (Playwright 截图对比)               │
│  FIXED → 失效 stamp → 重跑验证                       │
└──────────────────────────────────────────────────────┘
        ↓
┌─ 阶段6: 最终验收 ────────────────────────────────────┐
│  校验 validation_stamps → ⑨ conclusion-check         │
│  PASS → push + PR | REDO → 回到阶段1                 │
└──────────────────────────────────────────────────────┘
```

### 10 个 Skill

| # | Skill | 行数 | 职责 | 返回值 |
|---|-------|------|------|--------|
| 01 | **project-scanner** | 131 | 深度扫描项目 + 自动检测类型 | `DONE` / `ERROR` |
| 02 | **plan-gap-finder** | 138 | 对比 plan.md 与代码，输出 3 份清单 | `ALL_CLEAR` / `HAS_GAPS` / `ERROR` |
| 03 | **impl-verify-loop** | 190 | 逐一实现 + 类级审查 + 验证 | `ALL_DONE` / `PARTIAL` / `BLOCKED_MANUAL` / `ERROR` |
| 04 | **run-verify-loop** | 298 | smoke test → full run + 长任务模型 | `ALL_PASS` / `PARTIAL` / `BLOCKED_MANUAL` / `ERROR` |
| 05 | **review-loop** | 242 | 双引擎多轮审查（只建议不修改） | `PASS` / `IMPROVED` / `DEGRADED` / `SKIP` |
| 06 | **visual-check** | 188 | UI/TUI/图表截图对比修复 | `PASS` / `FIXED` / `SKIP` / `ERROR` |
| 07 | **git-sync** | 165 | commit / push / pr / push_and_pr | `DONE` / `NOTHING` / `CONFLICT` / `ERROR` |
| 08 | **review-journal** | 168 | 美观 Markdown 审查记录 | `WRITTEN` / `ERROR` |
| 09 | **conclusion-check** | 200 | 最终验收 + 降级策略 | `PASS` / `REDO` / `ERROR` |
| 10 | **pipeline-orchestrator** | 696 | 6 阶段门控状态机编排 | — |

### 核心特性

- **I/O 合约**：每个 skill 有明确的输入/输出类型和返回值枚举
- **HALT 语义**：遇到无法自动解决的问题时暂停并通知用户
- **validation_stamps**：基于 git hash 的验证戳，代码变更自动失效
- **显式状态机**：GOTO_PHASE 替代 JUMP_TO，恢复语义明确
- **长任务模型**：nohup + PID + heartbeat + checkpoint + MAX_RESTARTS=3
- **降级模式**：Codex/Playwright MCP 不可用时优雅降级
- **上下文窗口管理**：Agent 委托 + 增量 diff + 状态文件替代上下文

### MCP 工具依赖

| MCP | 用途 | 缺失时降级 |
|-----|------|-----------|
| Codex MCP | 外部 review | 本地 self-review |
| Copilot MCP | 辅助分析 | 不影响 |
| GitHub MCP | PR 管理 | `gh` CLI 替代 |
| Playwright MCP | 可视化截图 | 跳过 visual-check |

### 使用方式

```
# 触发全流程
> 全流程 / pipeline / 开始流水线

# 前置条件
- 项目目录存在
- docs/plan.md 已写好
- Git 已初始化
```

### 审查记录

经过 7 轮 Codex MCP 审查（详见 `universal-pipeline/AUTO_REVIEW.md`），累计修复 50+ 个问题。

| Round | 得分 | 判定 |
|-------|------|------|
| R1 | 4.0/10 | not ready |
| R2 | 6.0/10 | not ready |
| R3 | 6.8/10 | not ready |
| R4 | **7.4/10** | **almost** |
| R5 | 5.3/10* | not ready |
| R6 | 6.8/10 | not ready |
| R7 | 6.5/10 | needs work |

*Round 5 评分尺度变化 (37/70)

---

## Research Pipeline — ML 研究流水线

面向 ML/AI 研究的嵌套循环流水线（9 skills），已被 universal-pipeline 取代但保留供参考。

| Skill | 职责 |
|-------|------|
| project-analyzer | 项目深度分析 |
| gap-analyzer | 实现差距分析 |
| impl-loop | 实现循环 |
| clarify-loop | 澄清循环 |
| experiment-planner | 实验规划 |
| smoke-test-loop | 冒烟测试循环 |
| full-training-loop | 完整训练循环 |
| conclusion-verifier | 结论验证 |
| research-orchestrator | 研究编排器 |

---

## User Skills — 40 个自定义 Skill

按用途分类：

### 研究全流程

| Skill | 说明 |
|-------|------|
| `idea-gen` | 生成和排序研究 idea |
| `idea-refine` | 细化研究方案 |
| `idea-pipeline` | idea 发现全流程 |
| `idea-refine-pipeline` | 方案细化 + 实验规划 |
| `idea-robot` | 机器人/具身 AI 方向 |
| `lit-review` | 文献检索与分析 |
| `novelty-check` | 查新（新颖性验证） |
| `research-review` | 外部 Codex 审查 |
| `research-full` | 从找 idea 到投稿全流程 |

### 实验管理

| Skill | 说明 |
|-------|------|
| `exp-plan` | 实验规划（ablation matrix） |
| `exp-run` | 部署和运行实验 |
| `exp-monitor` | 监控实验进度 |
| `exp-analyze` | 分析实验结果 |
| `param-sweep` | 参数空间探索 |

### 论文写作

| Skill | 说明 |
|-------|------|
| `paper-outline` | 论文大纲 |
| `paper-draft` | LaTeX 逐章撰写 |
| `paper-figure` | 论文图表生成 |
| `paper-compile` | LaTeX 编译 |
| `paper-polish-loop` | 自动润色循环 |
| `paper-pipeline` | 论文写作全流程 |
| `proof-writer` | 数学证明撰写 |

### Review 循环

| Skill | 说明 |
|-------|------|
| `auto-review-loop` | 自动迭代审查 |
| `review-loop-codex` | Codex MCP 审查循环 |
| `review-loop-llm` | 通用 LLM API 审查 |
| `review-loop-minimax` | MiniMax API 审查 |

### 多媒体制作

| Skill | 说明 |
|-------|------|
| `remotion` / `remotion-official` / `remotion-best-practices` | Remotion 视频制作 |
| `elevenlabs` | AI 语音合成 |
| `ffmpeg` | 音视频处理 |
| `manim-skill` | 数学动画（3B1B 风格） |
| `playwright-recording` | 浏览器录制 |
| `youtube-clipper` | YouTube 视频剪辑 |
| `pixel-art` | 像素风 SVG 插画 |
| `qwen-edit` | AI 图片编辑 |

### 工具集成

| Skill | 说明 |
|-------|------|
| `arxiv-search` | arXiv 论文检索 |
| `feishu-notify` | 飞书通知 |
| `runpod` | RunPod GPU 云服务 |
| `safe-visual-edit` | 安全可视化编辑 |
| `frontend-design` | 前端界面设计 |

---

## Plugin Skills — 7 个官方插件

| 插件 | 说明 |
|------|------|
| `code-review` | PR 代码审查 |
| `code-simplifier` | 代码简化 |
| `feature-dev` | 引导式功能开发（含 code-explorer/architect/reviewer） |
| `frontend-design` | 高品质前端界面 |
| `playwright` | 浏览器自动化 |
| `ralph-loop` | Ralph Loop 循环 |
| `superpowers` | 超级能力集（brainstorming/TDD/debugging/git worktree 等 18 个子 skill） |

---

## 安装使用

将 skill 目录复制到 `~/.claude/skills/` 即可使用：

```bash
# 安装 universal-pipeline
cp -r universal-pipeline/* ~/.claude/skills/

# 安装单个 user skill
cp -r user-skills/idea-gen ~/.claude/skills/

# 安装全部 user skills
cp -r user-skills/* ~/.claude/skills/
```

## License

Personal skill collection. Use at your own discretion.
