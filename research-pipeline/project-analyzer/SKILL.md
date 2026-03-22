---
name: project-analyzer
description: 深度解析当前项目的每一个文件和完整项目结构，生成结构化的项目快照。用于大循环1/2/3的首步。触发词："解析项目"、"分析项目结构"、"project scan"。
---

# Project Analyzer — 项目全量解析

对当前项目的**每一个文件**进行深度扫描，输出结构化的项目快照，供后续 skill 使用。

## 触发条件

- 用户说"解析项目"、"分析项目结构"、"scan project"
- 被 `research-orchestrator` 在大循环开头自动调用

## 执行流程

### Step 1: 目录树扫描

1. 用 `Glob` 扫描项目根目录下所有文件（排除 `.git/`、`__pycache__/`、`node_modules/`、`.venv/`、`*.pyc`）
2. 用 `LS` 列出顶层目录结构
3. 生成完整的目录树（带文件大小和行数统计）

### Step 2: 文件分类与内容解析

按文件类型分类扫描：

| 类别 | 匹配模式 | 解析内容 |
|------|----------|----------|
| 配置文件 | `*.yaml`, `*.yml`, `*.json`, `*.toml`, `*.cfg` | 完整读取，提取关键参数 |
| Python 源码 | `*.py` | 类/函数签名、import、docstring |
| 脚本 | `*.sh`, `*.bash` | 入口命令、参数 |
| 文档 | `*.md`, `*.txt`, `*.rst` | 完整读取 |
| 模型/权重 | `*.pt`, `*.pth`, `*.ckpt`, `*.safetensors` | 仅记录路径和大小 |
| 数据文件 | `*.csv`, `*.tsv`, `*.parquet` | 仅记录路径和大小 |

### Step 3: 关键文件深度读取

必须完整读取的文件：
- `docs/plan.md`（如果存在）
- `docs/mohu.md`（如果存在）
- `docs/experiment.md`（如果存在）
- 所有 `configs/` 下的配置文件
- 项目入口文件（`main.py`、`train.py`、`run.py` 等）
- `requirements.txt` / `pyproject.toml` / `setup.py`

### Step 4: 输出项目快照

将解析结果写入 `docs/_project_snapshot.md`（内部使用，不作为最终交付物），格式：

```markdown
# 项目快照 — {timestamp}

## 目录结构
[树形结构]

## 文件清单
| 文件路径 | 类型 | 行数 | 摘要 |
|----------|------|------|------|

## 关键入口
- 训练入口: [路径] [启动命令]
- 推理入口: [路径] [启动命令]
- 评测入口: [路径] [启动命令]

## 依赖
[requirements 内容]

## 配置摘要
[每个配置文件的关键参数]
```

## 注意事项

- 不修改任何项目文件
- 大文件（>1000行）只读取前50行和后20行，中间用摘要替代
- 二进制文件只记录元信息
- 每次调用都会覆盖上一次的 `_project_snapshot.md`
