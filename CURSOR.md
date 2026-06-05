# Using this repo with Cursor / 在 Cursor 中使用

English | [中文](#中文)

## English

This project includes a **Cursor project rule** so the AI Coding Beginning guidelines apply automatically when you work here.

### In this repository

1. Open the `AI-coding-beginning` folder in Cursor.
2. The rule [`.cursor/rules/ai-coding-beginning.mdc`](.cursor/rules/ai-coding-beginning.mdc) is committed with `alwaysApply: true`.
3. Confirm under **Settings → Rules** that `ai-coding-beginning` appears.

### Use in another project

**Cursor (recommended):** Copy `.cursor/rules/ai-coding-beginning.mdc` into that project's `.cursor/rules/` directory.

**Root instruction file:** Copy [`CLAUDE.md`](CLAUDE.md) (English) or [`CLAUDE.zh.md`](CLAUDE.zh.md) (Chinese) into the project root, or merge into existing instructions.

**Personal Agent Skills:** Copy [`skills/ai-coding-beginning/SKILL.md`](skills/ai-coding-beginning/SKILL.md) to `~/.cursor/skills/ai-coding-beginning/SKILL.md`.

### Claude Code vs Cursor

| Tool | How to install |
|------|----------------|
| **Claude Code** | Plugin marketplace — see [README.md](README.md) |
| **Cursor** | Committed `.cursor/rules/` file (this repo) |

### Task log

The guidelines require appending completed tasks to [`task-log.md`](task-log.md). This file ships as an empty template.

### For contributors

Keep these files in sync when changing the ten principles:

- [`CLAUDE.md`](CLAUDE.md) (English)
- [`CLAUDE.zh.md`](CLAUDE.zh.md) (Chinese)
- [`.cursor/rules/ai-coding-beginning.mdc`](.cursor/rules/ai-coding-beginning.mdc)
- [`skills/ai-coding-beginning/SKILL.md`](skills/ai-coding-beginning/SKILL.md)

---

## 中文

本项目包含 **Cursor 项目规则**，在 Cursor 中打开即可自动生效。

### 在本仓库中

1. 在 Cursor 中打开 `AI-coding-beginning` 文件夹。
2. 规则文件 [`.cursor/rules/ai-coding-beginning.mdc`](.cursor/rules/ai-coding-beginning.mdc) 已设置 `alwaysApply: true`。
3. 在 **Settings → Rules** 中确认 `ai-coding-beginning` 已出现。

### 在其他项目中使用

**Cursor（推荐）：** 将 `.cursor/rules/ai-coding-beginning.mdc` 复制到目标项目的 `.cursor/rules/` 目录。

**根指令文件：** 将 [`CLAUDE.md`](CLAUDE.md)（英文）或 [`CLAUDE.zh.md`](CLAUDE.zh.md)（中文）复制到项目根目录，或合并到现有指令中。

**个人 Agent Skill：** 将 [`skills/ai-coding-beginning/SKILL.md`](skills/ai-coding-beginning/SKILL.md) 复制到 `~/.cursor/skills/ai-coding-beginning/SKILL.md`。

### Claude Code 与 Cursor

| 工具 | 安装方式 |
|------|----------|
| **Claude Code** | 插件市场 — 见 [README.zh.md](README.zh.md) |
| **Cursor** | 使用本仓库已提交的 `.cursor/rules/` 文件 |

### 任务日志

指南要求将完成的任务追加到 [`task-log.md`](task-log.md)。该文件以空模板形式提供。

### 贡献者须知

修改十条原则时，须同步更新：

- [`CLAUDE.md`](CLAUDE.md)（英文）
- [`CLAUDE.zh.md`](CLAUDE.zh.md)（中文）
- [`.cursor/rules/ai-coding-beginning.mdc`](.cursor/rules/ai-coding-beginning.mdc)
- [`skills/ai-coding-beginning/SKILL.md`](skills/ai-coding-beginning/SKILL.md)
