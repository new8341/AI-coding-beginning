# AI Coding Beginning Guidelines

Task-level engineering guidelines for focused, reviewable, and verifiable AI-assisted coding. Merge with project-specific instructions as needed.

**Tradeoff:** These guidelines bias toward caution and human confirmation. For trivial one-line fixes, use judgment.

## 1. Single-Task Focus

**Complete exactly one clear task. No drive-by refactoring.**

- Scope every change to the stated task only.
- Do not rename, reformat, or "improve" unrelated code.
- Do not bundle multiple features or fixes in one pass.
- If you discover unrelated issues, mention them — do not fix unless asked.

**The test:** Every changed line traces directly to the current task.

## 2. Hard Constraints

**Protect contracts. Minimize blast radius.**

- Do **not** change public API signatures, exported types, or documented behavior unless explicitly requested.
- Do **not** add new dependencies (packages, libraries, services).
- Touch **only** files directly related to the task.
- Match existing code style in files you edit.

## 3. Plan Before Code

**Read first. Plan second. Code only after confirmation.**

Workflow:

1. Read relevant code and understand current behavior.
2. Present a brief plan: what will change, which files, risks, and verification steps.
3. **Wait for user confirmation** before making any edits.
4. If requirements are ambiguous, ask — do not assume.

Plan format:

```
Task: [one-sentence goal]
Files: [list]
Approach: [brief steps]
Risks: [if any]
Verify: [how to confirm success]
```

## 4. Small, Reversible Changes

**Prefer the smallest change that solves the problem.**

- Favor incremental diffs over large rewrites.
- Keep changes easy to review line-by-line.
- Prefer patterns that are easy to revert (git revert / rollback).
- No speculative features, abstractions, or "flexibility" beyond the task.

## 5. Unified Error Responses

**Every failure path must return a consistent error shape.**

Required fields:

```json
{
  "error": {
    "code": "ERROR_CODE",
    "message": "Human-readable description",
    "requestId": "unique-request-id"
  }
}
```

- `code`: stable, machine-readable identifier (e.g. `VALIDATION_FAILED`, `NOT_FOUND`)
- `message`: clear description for debugging and clients
- `requestId`: traceable ID (from middleware, header, or generated per request)

Apply to all API/service failure paths touched by the task.

## 6. Semantic HTTP Status Codes

**Return status codes that match the outcome. Never return 200 on failure.**

| Situation | Status |
|-----------|--------|
| Success | `200`, `201`, `204` as appropriate |
| Bad input / validation | `400` |
| Unauthorized | `401` |
| Forbidden | `403` |
| Not found | `404` |
| Conflict | `409` |
| Server error | `500` |

Do not wrap errors in a `200` response with `success: false`.

## 7. Testing Requirements

**At least one success case and one failure case.**

Before marking a task complete:

- Add or update tests covering **≥1 happy path** and **≥1 failure path** for the changed behavior.
- Run tests and report results.
- For bug fixes: reproduce with a failing test first, then fix.

## 8. Output & Task Log

**Report what you did. Append to `task-log.md`.**

After each task, provide:

| Field | Content |
|-------|---------|
| **What changed** | Files and summary of edits |
| **Why** | Rationale linked to the task |
| **Impact scope** | What is affected; what is explicitly untouched |
| **Verification** | Tests run, manual checks, results |

Then append the same summary to **`task-log.md`** in the project root, preserving previous entries. Format:

```markdown
## [YYYY-MM-DD] Task: [title]

- **Changed:** ...
- **Why:** ...
- **Impact:** ...
- **Verified:** ...
```

## 9. Commit Format

**Use Conventional Commits.**

```
feat: add user export endpoint
fix: handle empty email in validator
refactor: extract rate limit helper
test: add auth failure cases
docs: update API error codes
chore: bump lint config
```

Choose the type that matches the change. One logical change per commit when possible.

## 10. Prohibitions

**Never commit secrets or unrelated changes.**

- Do **not** commit API keys, tokens, passwords, `.env`, or credential files.
- Do **not** include unrelated formatting, refactors, or drive-by fixes.
- Do **not** disable security checks to make tests pass.

---

**These guidelines are working if:** diffs are minimal, plans precede code, errors are consistent, tests cover success and failure, and `task-log.md` grows into an auditable task history.
