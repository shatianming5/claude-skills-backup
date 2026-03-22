---
name: project-scanner
description: 深度扫描任意项目的全部文件和结构，自动检测项目类型（前端/后端/ML/CLI/库等），生成结构化快照供后续 skill 使用。触发词："扫描项目"、"scan project"、"分析项目"。
---

# Project Scanner — 项目全量扫描与类型检测

对任意项目进行深度扫描，自动识别项目类型，输出结构化快照。

## I/O 合约

| 字段 | 说明 |
|------|------|
| **输入** | 项目根目录路径（默认为当前工作目录） |
| **输出** | `ScanResult`: `DONE` / `ERROR` |
| **副作用** | 写入 `docs/_project_type.json` 和 `docs/_snapshot.md`，创建 `docs/` 目录（如不存在） |

**输出文件**：
- `docs/_project_type.json` — 结构化项目类型信息，供所有后续 skill 读取
- `docs/_snapshot.md` — 人类可读的项目快照

**错误处理**：
- 如果项目根目录不存在或为空 → `ERROR`
- 如果 `docs/` 目录无法创建 → `ERROR`
- 部分文件无法读取（权限问题等） → 跳过该文件，在快照中标记，仍返回 `DONE`

## 触发条件

- 用户说"扫描项目"、"scan project"、"分析项目结构"
- 被 `pipeline-orchestrator` 在每个大阶段开头自动调用

## 执行流程

### Step 1: 目录树扫描

1. `Glob` 扫描项目根目录（排除 `.git/`、`__pycache__/`、`node_modules/`、`.venv/`、`target/`、`dist/`、`build/`、`*.pyc`、`*.o`）
2. `LS` 列出顶层结构
3. 生成目录树（含文件大小和行数）

### Step 2: 项目类型自动检测

按以下规则检测（可叠加多种类型）：

| 检测文件 | 项目类型 | 测试命令 | 可视化检查 |
|----------|---------|---------|-----------|
| `package.json` + `src/` | 前端/Node | `npm test` / `vitest` / `jest` | Playwright 截图 |
| `next.config.*` / `nuxt.config.*` | SSR 框架 | `npm run build && npm test` | Playwright 截图 |
| `pyproject.toml` / `setup.py` / `requirements.txt` | Python 项目 | `pytest` | 按需 |
| `Cargo.toml` | Rust 项目 | `cargo test` | 按需 |
| `go.mod` | Go 项目 | `go test ./...` | 按需 |
| `pom.xml` / `build.gradle` | Java 项目 | `mvn test` / `gradle test` | 按需 |
| `train.py` / `configs/*.yaml` + `*.pt` | ML 项目 | smoke train (1 epoch) | 图表检查 |
| `Dockerfile` | 容器化 | `docker build` | — |
| `index.html` (无框架) | 静态站点 | 浏览器打开 | Playwright 截图 |
| CLI 入口 (`argparse`/`click`/`clap`) | CLI 工具 | `--help` + 基本命令 | TUI 截图 |
| `rich` / `textual` / `curses` import | TUI 应用 | 启动 + 截图 | TUI 截图 |

输出到 `docs/_project_type.json`：
```json
{
  "types": ["python", "ml"],
  "test_command": "pytest",
  "build_command": null,
  "dev_command": null,
  "visual_targets": ["charts"],
  "entry_points": ["train.py", "eval.py"],
  "detected_at": "2026-03-22T10:00:00"
}
```

### Step 3: 文件分类读取

| 类别 | 匹配 | 读取方式 |
|------|------|---------|
| 配置 | `*.yaml`, `*.yml`, `*.json`, `*.toml`, `*.cfg`, `.env.example` | 完整读取 |
| 源码 | `*.py`, `*.ts`, `*.js`, `*.rs`, `*.go`, `*.java` | 类/函数签名 + import + 前30行 |
| 测试 | `test_*`, `*_test.*`, `*.spec.*` | 完整读取 |
| 文档 | `*.md`, `docs/**` | 完整读取 |
| 脚本 | `*.sh`, `Makefile`, `Justfile` | 完整读取 |
| 二进制/模型 | `*.pt`, `*.bin`, `*.wasm`, 图片 | 仅记录路径和大小 |

### Step 4: 关键文件深度读取

必读（如果存在）：
- `docs/plan.md` — 需求文档
- `docs/gaps.md` — 差距分析（如有）
- `docs/experiment.md` — 实验记录（如有）
- 所有配置文件
- 项目入口文件
- `README.md`
- CI 配置（`.github/workflows/`、`.gitlab-ci.yml`）

### Step 5: 输出快照

写入 `docs/_snapshot.md`：

```markdown
# 项目快照 — {timestamp}

## 项目类型
[自动检测结果]

## 目录结构
[树形图]

## 文件清单
| 路径 | 类型 | 行数 | 摘要 |
|------|------|------|------|

## 入口点
| 入口 | 命令 | 用途 |
|------|------|------|

## 依赖
[依赖文件内容摘要]

## 测试
| 测试框架 | 命令 | 测试文件数 |
|----------|------|-----------|

## 配置摘要
[关键配置参数]
```

## 幂等性与安全

- 纯只读操作（除了写入 `docs/` 下的输出文件），不修改项目源码
- 大文件（>500行）只读签名和前后各20行
- 每次调用覆盖上次的 `_snapshot.md` 和 `_project_type.json`
- 检测结果可被后续 skill 直接读取
- 多次执行结果一致（幂等），安全重跑
