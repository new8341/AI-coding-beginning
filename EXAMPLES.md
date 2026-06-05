# Examples

Right/wrong comparisons for the ten principles. Each example shows common LLM mistakes and the correct approach.

---

## 1. Single-Task Focus

**Task:** "Fix the bug where empty emails crash the validator"

**❌ Wrong — drive-by refactor**

```diff
  def validate_user(user_data):
+     """Validate user data with enhanced checks."""
+     email = user_data.get('email', '').strip().lower()
-     if not user_data.get('email'):
+     if not email:
          raise ValueError("Email required")
-     if '@' not in user_data['email']:
+     if '@' not in email or '.' not in email.split('@')[-1]:
          raise ValueError("Invalid email")
+     username = user_data.get('username', '').strip()
+     if len(username) < 3:
+         raise ValueError("Username too short")
```

**Problems:** Improved email validation, added username rules, added docstring — all beyond the bug fix.

**✅ Right — surgical fix**

```diff
  def validate_user(user_data):
      if not user_data.get('email'):
+         email = user_data.get('email') or ''
+         if not email.strip():
          raise ValueError("Email required")
```

Only the empty-email crash is fixed.

---

## 2. Hard Constraints

**Task:** "Add pagination to the user list endpoint"

**❌ Wrong — breaks API, adds dependency**

```typescript
// Changed response shape (breaking public API)
// Added lodash dependency
import _ from 'lodash';

export async function listUsers(req, res) {
  const users = await User.findAll();
  const grouped = _.groupBy(users, 'role');  // unrelated
  res.json({ data: grouped, meta: { version: 2 } });
}
```

**✅ Right — respects constraints**

```typescript
// Same response shape, no new deps, one file
export async function listUsers(req, res) {
  const page = parseInt(req.query.page) || 1;
  const limit = parseInt(req.query.limit) || 20;
  const offset = (page - 1) * limit;

  const { rows, count } = await User.findAndCountAll({ limit, offset });
  res.json({ data: rows, total: count, page, limit });
}
```

---

## 3. Plan Before Code

**Task:** "Add rate limiting to the API"

**❌ Wrong — codes immediately**

```
I'll add Redis-based rate limiting with configurable tiers...
[300 lines of code without plan or confirmation]
```

**✅ Right — plan and wait**

```
Task: Add rate limiting to POST /api/login
Files: src/middleware/rateLimit.ts, src/routes/auth.ts
Approach:
  1. In-memory sliding window (no new deps)
  2. 10 requests/min per IP on /api/login only
  3. Return 429 with unified error shape
Risks: In-memory won't work across multiple instances (note for later)
Verify:
  - Test: 11th request returns 429
  - Test: GET /api/users unaffected

Confirm before I proceed?
```

---

## 4. Small, Reversible Changes

**Task:** "Return requestId in error responses"

**❌ Wrong — large rewrite**

Refactors entire error handling system, changes 12 files, introduces new `ErrorService` class.

**✅ Right — minimal change**

```typescript
// src/middleware/errorHandler.ts — only file changed
export function errorHandler(err, req, res, next) {
  const requestId = req.headers['x-request-id'] || req.id;
  res.status(err.status || 500).json({
    error: {
      code: err.code || 'INTERNAL_ERROR',
      message: err.message,
      requestId,
    },
  });
}
```

One middleware update. Existing throw patterns unchanged.

---

## 5. Unified Error Responses

**Task:** "Handle validation errors on user creation"

**❌ Wrong — inconsistent shapes**

```typescript
// Sometimes:
res.status(400).json({ message: 'Email invalid' });

// Sometimes:
res.status(200).json({ success: false, error: 'Email invalid' });

// Sometimes:
res.status(400).json({ errors: [{ field: 'email', msg: 'invalid' }] });
```

**✅ Right — consistent shape**

```typescript
res.status(400).json({
  error: {
    code: 'VALIDATION_FAILED',
    message: 'Email is invalid',
    requestId: req.id,
  },
});
```

---

## 6. Semantic HTTP Status Codes

**Task:** "Return error when user is not found"

**❌ Wrong — 200 on failure**

```typescript
const user = await User.findById(id);
if (!user) {
  return res.status(200).json({ success: false, error: 'Not found' });
}
```

**✅ Right — semantic status**

```typescript
const user = await User.findById(id);
if (!user) {
  return res.status(404).json({
    error: {
      code: 'USER_NOT_FOUND',
      message: `User ${id} not found`,
      requestId: req.id,
    },
  });
}
```

---

## 7. Testing Requirements

**Task:** "Add email validation to user creation"

**❌ Wrong — no tests, or success only**

```typescript
// Implementation added, zero tests
function createUser(data) { /* ... */ }
```

**✅ Right — success + failure**

```typescript
describe('POST /api/users', () => {
  it('creates user with valid email', async () => {
    const res = await request(app)
      .post('/api/users')
      .send({ email: 'a@b.com', name: 'Alice' });
    expect(res.status).toBe(201);
    expect(res.body.email).toBe('a@b.com');
  });

  it('returns 400 for invalid email', async () => {
    const res = await request(app)
      .post('/api/users')
      .send({ email: 'not-an-email', name: 'Bob' });
    expect(res.status).toBe(400);
    expect(res.body.error.code).toBe('VALIDATION_FAILED');
    expect(res.body.error.requestId).toBeDefined();
  });
});
```

---

## 8. Output & Task Log

**Task:** Completed "Add pagination to user list"

**❌ Wrong — vague summary**

```
Done! I added pagination.
```

**✅ Right — structured output + readme append**

**Chat output:**

| Field | Content |
|-------|---------|
| **Changed** | `src/routes/users.ts` — added page/limit query params |
| **Why** | Task requested pagination without API breakage |
| **Impact** | `GET /api/users` now accepts `?page=&limit=`; response adds `total`, `page`, `limit` fields alongside existing `data` |
| **Verified** | 2 tests pass (valid page, invalid page returns 400) |

**Appended to `task-log.md`:**

```markdown
## [2026-06-05] Task: Add pagination to user list

- **Changed:** src/routes/users.ts
- **Why:** Task requested pagination without breaking existing clients
- **Impact:** GET /api/users accepts page/limit; response adds total/page/limit
- **Verified:** 2 tests pass (valid page, invalid page → 400)
```

---

## 9. Commit Format

**❌ Wrong**

```
fixed stuff
update
WIP
```

**✅ Right**

```
feat: add pagination to user list endpoint
fix: return 404 instead of 200 for missing user
test: add validation failure case for user creation
```

---

## 10. Prohibitions

**❌ Wrong — secrets in diff**

```diff
+ const API_KEY = 'sk-live-abc123secret';
+ dotenv.config(); // commits .env
```

**✅ Right — clean diff**

```diff
+ const API_KEY = process.env.API_KEY;
+ if (!API_KEY) throw new Error('API_KEY not configured');
```

`.env` stays in `.gitignore`. Only task-related lines in the commit.

---

## Anti-Patterns Summary

| Principle | Anti-Pattern | Fix |
|-----------|-------------|-----|
| Single-Task | Fix bug + refactor + add features | Only lines for the stated task |
| Constraints | New npm package for simple logic | Use existing code; no API changes |
| Plan Before Code | Start coding immediately | Plan → confirm → code |
| Small Changes | Rewrite entire module | Touch fewest files possible |
| Unified Errors | Mixed error shapes | Always `code` + `message` + `requestId` |
| Status Codes | `200` + `success: false` | Use 4xx/5xx |
| Testing | Zero tests or happy-path only | ≥1 success + ≥1 failure |
| Output | "Done!" | Structured report + readme append |
| Commits | `fix stuff` | `fix: handle empty email in validator` |
| Prohibitions | `.env` in commit | Env vars only, secrets gitignored |
