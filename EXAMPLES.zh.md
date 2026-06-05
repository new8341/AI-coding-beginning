# 示例

十条原则的正反对比。每个示例展示 LLM 常见错误与正确做法。

---

## 1. 单任务聚焦

**任务：**「修复空邮箱导致校验器崩溃的 bug」

**❌ 错误 — 顺手重构**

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

**问题：** 改进了邮箱校验、加了用户名规则、加了 docstring — 均超出 bug 修复范围。

**✅ 正确 — 精准修复**

```diff
  def validate_user(user_data):
      if not user_data.get('email'):
+         email = user_data.get('email') or ''
+         if not email.strip():
          raise ValueError("Email required")
```

只修复空邮箱崩溃问题。

---

## 2. 硬性约束

**任务：**「给用户列表接口加分页」

**❌ 错误 — 破坏 API、引入依赖**

```typescript
// 改了响应结构（破坏 public API）
// 引入 lodash
import _ from 'lodash';

export async function listUsers(req, res) {
  const users = await User.findAll();
  const grouped = _.groupBy(users, 'role');  // 无关逻辑
  res.json({ data: grouped, meta: { version: 2 } });
}
```

**✅ 正确 — 遵守约束**

```typescript
// 保持响应结构，无新依赖，只改一个文件
export async function listUsers(req, res) {
  const page = parseInt(req.query.page) || 1;
  const limit = parseInt(req.query.limit) || 20;
  const offset = (page - 1) * limit;

  const { rows, count } = await User.findAndCountAll({ limit, offset });
  res.json({ data: rows, total: count, page, limit });
}
```

---

## 3. 先计划后编码

**任务：**「给 API 加速率限制」

**❌ 错误 — 直接写代码**

```
我将添加基于 Redis 的速率限制，支持可配置层级...
[300 行代码，无计划、无确认]
```

**✅ 正确 — 先计划，等确认**

```
任务：给 POST /api/login 加速率限制
文件：src/middleware/rateLimit.ts, src/routes/auth.ts
方案：
  1. 内存滑动窗口（不引新依赖）
  2. 仅 /api/login，每 IP 10 次/分钟
  3. 超限返回 429 + 统一错误格式
风险：内存方案多实例不共享（后续可换 Redis）
验证：
  - 测试：第 11 次请求返回 429
  - 测试：GET /api/users 不受影响

确认后我再开始？
```

---

## 4. 小步可回滚

**任务：**「在错误响应中返回 requestId」

**❌ 错误 — 大范围重写**

重构整个错误处理系统，改 12 个文件，新增 `ErrorService` 类。

**✅ 正确 — 最小改动**

```typescript
// 只改 src/middleware/errorHandler.ts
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

只更新一个中间件，现有 throw 方式不变。

---

## 5. 统一错误响应

**任务：**「处理创建用户时的校验错误」

**❌ 错误 — 格式不一致**

```typescript
// 有时：
res.status(400).json({ message: 'Email invalid' });

// 有时：
res.status(200).json({ success: false, error: 'Email invalid' });

// 有时：
res.status(400).json({ errors: [{ field: 'email', msg: 'invalid' }] });
```

**✅ 正确 — 统一结构**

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

## 6. 语义化 HTTP 状态码

**任务：**「用户不存在时返回错误」

**❌ 错误 — 失败仍返回 200**

```typescript
const user = await User.findById(id);
if (!user) {
  return res.status(200).json({ success: false, error: 'Not found' });
}
```

**✅ 正确 — 语义化状态码**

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

## 7. 测试要求

**任务：**「给用户创建接口加邮箱校验」

**❌ 错误 — 无测试或只测成功**

```typescript
// 实现了，零测试
function createUser(data) { /* ... */ }
```

**✅ 正确 — 成功 + 失败**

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

## 8. 输出与任务日志

**任务：** 已完成「给用户列表加分页」

**❌ 错误 — 模糊汇报**

```
搞定了！我加了分页。
```

**✅ 正确 — 结构化输出 + 追加 readme**

**对话输出：**

| 字段 | 内容 |
|------|------|
| **改了什么** | `src/routes/users.ts` — 增加 page/limit 查询参数 |
| **为什么** | 任务要求加分页且不破坏 API |
| **影响范围** | `GET /api/users` 接受 `?page=&limit=`；响应在 `data` 外增加 `total`、`page`、`limit` |
| **验证结果** | 2 个测试通过（合法分页、非法 page 返回 400） |

**追加到 `task-log.md`：**

```markdown
## [2026-06-05] 任务：给用户列表加分页

- **改了什么：** src/routes/users.ts
- **为什么：** 任务要求加分页且不破坏现有客户端
- **影响范围：** GET /api/users 接受 page/limit；响应增加 total/page/limit
- **验证结果：** 2 个测试通过（合法分页、非法 page → 400）
```

---

## 9. 提交格式

**❌ 错误**

```
fixed stuff
update
WIP
```

**✅ 正确**

```
feat: add pagination to user list endpoint
fix: return 404 instead of 200 for missing user
test: add validation failure case for user creation
```

---

## 10. 禁止事项

**❌ 错误 — diff 含密钥**

```diff
+ const API_KEY = 'sk-live-abc123secret';
+ dotenv.config(); // 提交了 .env
```

**✅ 正确 — 干净 diff**

```diff
+ const API_KEY = process.env.API_KEY;
+ if (!API_KEY) throw new Error('API_KEY not configured');
```

`.env` 保留在 `.gitignore` 中。提交仅含任务相关行。

---

## 反模式汇总

| 原则 | 反模式 | 修正 |
|------|--------|------|
| 单任务聚焦 | 修 bug + 重构 + 加功能 | 只改与任务相关的行 |
| 硬性约束 | 为简单逻辑引新 npm 包 | 用现有代码；不改 API |
| 先计划后编码 | 直接开写 | 计划 → 确认 → 编码 |
| 小步可回滚 | 重写整个模块 | 动尽可能少的文件 |
| 统一错误 | 多种错误格式混用 | 始终 `code` + `message` + `requestId` |
| 语义化状态码 | `200` + `success: false` | 用 4xx/5xx |
| 测试要求 | 零测试或只测正常路径 | ≥1 成功 + ≥1 失败 |
| 输出与日志 | 「搞定了！」 | 结构化汇报 + 追加 readme |
| 提交格式 | `fix stuff` | `fix: handle empty email in validator` |
| 禁止事项 | 提交 `.env` | 仅用环境变量，密钥不入库 |
