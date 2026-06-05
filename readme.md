# AI Coding Beginning

> Task-level engineering guidelines for focused, reviewable, and verifiable AI-assisted coding.

English | [简体中文](./README.zh.md)

## The Problem

LLM-assisted coding often produces:

- Scope creep and drive-by refactors bundled with the real task
- Public API or dependency changes that weren't requested
- Code written before the user reviews the plan
- Inconsistent error shapes and `200 OK` on failures
- Missing or one-sided test coverage
- No auditable record of what changed and why

## The Solution

Ten principles in one package, distributed across Claude Code, Cursor, and plain `CLAUDE.md`:

| # | Principle | Addresses |
|---|-----------|-----------|
| 1 | **Single-Task Focus** | Scope creep, drive-by refactors |
| 2 | **Hard Constraints** | API breakage, new dependencies |
| 3 | **Plan Before Code** | Coding before understanding |
| 4 | **Small, Reversible Changes** | Large risky diffs |
| 5 | **Unified Error Responses** | Inconsistent error shapes |
| 6 | **Semantic HTTP Status Codes** | `200` on failure |
| 7 | **Testing Requirements** | Untested or one-sided coverage |
| 8 | **Output & Task Log** | No audit trail |
| 9 | **Commit Format** | Unreadable git history |
| 10 | **Prohibitions** | Leaked secrets, unrelated diffs |

## The Ten Principles (Summary)

### 1. Single-Task Focus
Complete exactly one clear task. No drive-by refactoring.

### 2. Hard Constraints
No public API changes. No new dependencies. Related files only.

### 3. Plan Before Code
Read code → present plan → **wait for confirmation** → then edit.

### 4. Small, Reversible Changes
Smallest diff that solves the problem. Easy to review and revert.

### 5. Unified Error Responses
```json
{ "error": { "code": "...", "message": "...", "requestId": "..." } }
```

### 6. Semantic HTTP Status Codes
Match status to outcome. Never `200` on failure.

### 7. Testing Requirements
At least 1 success + 1 failure case. Bug fixes: failing test first.

### 8. Output & Task Log
Report what / why / impact / verification. Append to [`task-log.md`](task-log.md).

### 9. Commit Format
`feat` / `fix` / `refactor` / `test` / `docs` / `chore`

### 10. Prohibitions
No secrets, tokens, `.env`. No unrelated changes.

See [EXAMPLES.md](./EXAMPLES.md) for right/wrong comparisons.

## Project Structure

```
AI-coding-beginning/
├── CLAUDE.md                          # English guidelines (Claude Code)
├── CLAUDE.zh.md                       # Chinese guidelines
├── task-log.md                        # Task log (append after each task)
├── README.md / README.zh.md           # Documentation
├── CURSOR.md                          # Cursor setup guide
├── EXAMPLES.md / EXAMPLES.zh.md       # Right/wrong examples
├── .cursor/rules/
│   └── ai-coding-beginning.mdc        # Cursor rule (alwaysApply)
├── skills/ai-coding-beginning/
│   └── SKILL.md                       # Agent skill
└── .claude-plugin/
    ├── plugin.json                    # Claude Code plugin
    └── marketplace.json               # Plugin marketplace
```

## Install

### Option A: Claude Code Plugin

Add marketplace (adjust owner/repo if you publish to GitHub):

```
/plugin marketplace add new8341/AI-coding-beginning
```

Install:

```
/plugin install ai-coding-beginning@ai-coding-beginning
```

### Option B: CLAUDE.md (per-project)

New project:

```bash
curl -o CLAUDE.md https://raw.githubusercontent.com/new8341/AI-coding-beginning/main/CLAUDE.md
```

Chinese:

```bash
curl -o CLAUDE.zh.md https://raw.githubusercontent.com/new8341/AI-coding-beginning/main/CLAUDE.zh.md
```

### Option C: Cursor (per-project)

Copy `.cursor/rules/ai-coding-beginning.mdc` into your project's `.cursor/rules/` directory.

Or open this folder directly — the rule is pre-configured with `alwaysApply: true`.

## Using with Cursor

See **[CURSOR.md](CURSOR.md)** for setup, using the rule in other projects, and sync requirements.

## Combine with Karpathy Guidelines

This package complements [Karpathy-inspired guidelines](../README.md):

| Layer | Package | Role |
|-------|---------|------|
| Meta-behavior | Karpathy guidelines | How the LLM thinks and scopes changes |
| Task execution | AI Coding Beginning | What to deliver, how to format errors/tests/commits |

Recommended: Karpathy as global base + this package as project-specific overlay.

## Customization

Merge with project-specific rules in `CLAUDE.md`:

```markdown
## Project-Specific Guidelines

- Stack: Node.js + Express + PostgreSQL
- Error codes prefix: `APP_`
- requestId from `X-Request-Id` header
```

## How to Know It's Working

- Diffs contain only task-related lines
- Plans appear before any code changes
- All failures return `error.code` + `message` + `requestId`
- Tests cover both success and failure
- [`task-log.md`](task-log.md) grows into a readable task history
- Commits follow conventional format; no secrets in diffs

## Tradeoff Note

These guidelines bias toward **caution and human confirmation**. For trivial fixes (typos, obvious one-liners), use judgment.

## License

MIT
