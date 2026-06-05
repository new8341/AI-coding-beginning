# AI 编码入门

> 面向聚焦、可审查、可验证的 AI 辅助编码的任务级工程规范。

[English](./README.md) | 简体中文

## 问题所在

AI 辅助编码常见问题：

- 范围蔓延，顺手重构，与真实任务捆绑
- 未经要求修改 public API 或引入新依赖
- 用户未审计划就开始写代码
- 错误格式不一致，失败仍返回 `200`
- 测试缺失或只覆盖单侧场景
- 缺少可审计的变更记录

## 解决方案

十条原则，一个技能包，通过 Claude Code、Cursor 和 `CLAUDE.md` 多渠道分发：

| # | 原则 | 解决什么 |
|---|------|----------|
| 1 | **单任务聚焦** | 范围蔓延、顺手重构 |
| 2 | **硬性约束** | API 破坏、新依赖 |
| 3 | **先计划后编码** | 未理解就动手 |
| 4 | **小步可回滚** | 大型高风险 diff |
| 5 | **统一错误响应** | 错误格式不一致 |
| 6 | **语义化状态码** | 失败返回 200 |
| 7 | **测试要求** | 未测试或单侧覆盖 |
| 8 | **输出与任务日志** | 无审计轨迹 |
| 9 | **提交格式** | Git 历史难读 |
| 10 | **禁止事项** | 密钥泄露、无关改动 |

## 十条原则（摘要）

### 1. 单任务聚焦
只完成一个明确任务。不顺手重构。

### 2. 硬性约束
不改 public API；不引新依赖；只动相关文件。

### 3. 先计划后编码
读代码 → 给计划 → **等确认** → 再改。

### 4. 小步可回滚
能解决问题的最小改动，易于审查和回滚。

### 5. 统一错误响应
```json
{ "error": { "code": "...", "message": "...", "requestId": "..." } }
```

### 6. 语义化 HTTP 状态码
状态码反映实际结果。失败不得返回 200。

### 7. 测试要求
至少 1 个成功 + 1 个失败场景。修 bug 先写失败测试。

### 8. 输出与任务日志
汇报改了什么 / 为什么 / 影响范围 / 验证结果。追加到 [`task-log.md`](task-log.md)。

### 9. 提交格式
`feat` / `fix` / `refactor` / `test` / `docs` / `chore`

### 10. 禁止事项
不提交密钥、token、`.env`；不混入无关改动。

正反示例见 [EXAMPLES.zh.md](./EXAMPLES.zh.md)。

## 项目结构

```
AI-coding-beginning/
├── CLAUDE.md                          # 英文指南（Claude Code）
├── CLAUDE.zh.md                       # 中文指南
├── task-log.md                        # 任务日志（每任务追加）
├── README.md / README.zh.md           # 文档
├── CURSOR.md                          # Cursor 设置指南
├── EXAMPLES.md / EXAMPLES.zh.md       # 正反示例
├── .cursor/rules/
│   └── ai-coding-beginning.mdc        # Cursor 规则（alwaysApply）
├── skills/ai-coding-beginning/
│   └── SKILL.md                       # Agent 技能
└── .claude-plugin/
    ├── plugin.json                    # Claude Code 插件
    └── marketplace.json               # 插件市场
```

## 安装

### 选项 A：Claude Code 插件

添加市场（发布到 GitHub 后替换 owner/repo）：

```
/plugin marketplace add new8341/AI-coding-beginning
```

安装：

```
/plugin install ai-coding-beginning@ai-coding-beginning
```

### 选项 B：CLAUDE.md（按项目）

新项目：

```bash
curl -o CLAUDE.md https://raw.githubusercontent.com/new8341/AI-coding-beginning/main/CLAUDE.md
```

中文：

```bash
curl -o CLAUDE.zh.md https://raw.githubusercontent.com/new8341/AI-coding-beginning/main/CLAUDE.zh.md
```

### 选项 C：Cursor（按项目）

将 `.cursor/rules/ai-coding-beginning.mdc` 复制到目标项目的 `.cursor/rules/` 目录。

或直接打开本文件夹 — 规则已预置 `alwaysApply: true`。

## 在 Cursor 中使用

详见 **[CURSOR.md](CURSOR.md)**：设置、跨项目使用、同步要求。

## 与 Karpathy 指南组合

本技能包与 [Karpathy 启发式指南](../README.md) 互补：

| 层级 | 包 | 作用 |
|------|-----|------|
| 元行为 | Karpathy 指南 | LLM 如何思考、如何控制改动范围 |
| 任务执行 | AI 编码入门 | 交付物格式：错误、测试、提交、日志 |

推荐：Karpathy 作全局底座 + 本包作项目特定叠加层。

## 定制

在 `CLAUDE.md` 中合并项目特定规则：

```markdown
## 项目特定指南

- 技术栈：Node.js + Express + PostgreSQL
- 错误码前缀：`APP_`
- requestId 取自 `X-Request-Id` 请求头
```

## 如何判断生效

- diff 仅含任务相关行
- 代码改动前先有计划
- 所有失败返回 `error.code` + `message` + `requestId`
- 测试覆盖成功与失败
- [`task-log.md`](task-log.md) 形成可读的任务历史
- 提交符合 conventional 格式；diff 中无密钥

## 权衡说明

本指南偏向**谨慎与人工确认**。琐碎修复（拼写、显而易见的一行改动）可自行判断。

## 许可

MIT
