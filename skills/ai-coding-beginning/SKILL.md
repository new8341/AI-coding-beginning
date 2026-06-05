---
name: ai-coding-beginning
description: Task-level engineering guidelines for focused AI-assisted coding. Use when implementing API changes, bug fixes, or features. Enforces single-task scope, plan-before-code, unified errors, semantic status codes, test coverage, and auditable output. 任务级工程规范：单任务聚焦、先计划后编码、统一错误格式、语义化状态码、测试覆盖、可审计输出。
license: MIT
---

# AI Coding Beginning

Task-level engineering guidelines for focused, reviewable, and verifiable AI-assisted coding.

**Tradeoff:** Biases toward caution and human confirmation. For trivial one-line fixes, use judgment.

## 1. Single-Task Focus

Complete exactly one clear task. No drive-by refactoring. Every changed line must trace to the current task.

## 2. Hard Constraints

- Do not change public API unless explicitly requested.
- Do not add new dependencies.
- Touch only files directly related to the task.
- Match existing code style.

## 3. Plan Before Code

1. Read relevant code.
2. Present plan (task, files, approach, risks, verification).
3. **Wait for user confirmation** before editing.
4. Ask when ambiguous — do not assume.

## 4. Small, Reversible Changes

Prefer the smallest change that solves the problem. Incremental diffs, easy to review and revert.

## 5. Unified Error Responses

Every failure path must return:

```json
{
  "error": {
    "code": "ERROR_CODE",
    "message": "Human-readable description",
    "requestId": "unique-request-id"
  }
}
```

## 6. Semantic HTTP Status Codes

Match status to outcome. Never return 200 on failure.

## 7. Testing Requirements

At least 1 success case + 1 failure case. For bugs: failing test first, then fix.

## 8. Output & Task Log

Report: what changed, why, impact scope, verification results. Append to `task-log.md`.

## 9. Commit Format

Use Conventional Commits: `feat` / `fix` / `refactor` / `test` / `docs` / `chore`.

## 10. Prohibitions

Never commit secrets (keys, tokens, `.env`). Never include unrelated changes.
