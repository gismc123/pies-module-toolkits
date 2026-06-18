# TASK_047: PocketBase Access Rules Hardening

**Phase**: PHASE_06 — Rewards, Progress & Polish
**Category**: Auth
**Priority**: Critical
**Estimated Effort**: 3–4 hours
**Depends On**: All database tasks (TASK_005, TASK_006), TASK_002 (auth)

---

## Description

Security audit and hardening of all PocketBase collection access rules across every collection in the project. All collections must enforce user-level row isolation — no user can ever read or modify another user's data. This task also creates the SECURITY.md documentation and verifies all client-side auth guards.

## Implementation Notes

**Complete Collection Inventory** (verify access rules on every collection):

| Collection | List/Search Rule | View Rule | Create Rule | Update Rule | Delete Rule | Notes |
|---|---|---|---|---|---|---|
| `users` | `id = @request.auth.id` | `id = @request.auth.id` | (registration only) | `id = @request.auth.id` | — | Built-in collection |
| `streaks` | `@request.auth.id = user.id` | `@request.auth.id = user.id` | `@request.auth.id = user.id` | `@request.auth.id = user.id` | — | No delete |
| `user_module_progress` | `@request.auth.id = user.id` | `@request.auth.id = user.id` | `@request.auth.id = user.id` | `@request.auth.id = user.id` | — | Standard CRUD |
| `physical_assessments` | `@request.auth.id = user.id` | `@request.auth.id = user.id` | `@request.auth.id = user.id` | blocked (see below) | — | Immutable after save |
| `physical_journal_entries` | `@request.auth.id = user.id` | `@request.auth.id = user.id` | `@request.auth.id = user.id` | `@request.auth.id = user.id` | `@request.auth.id = user.id` | Full CRUD |
| `food_journal_entries` | `@request.auth.id = user.id` | `@request.auth.id = user.id` | `@request.auth.id = user.id` | `@request.auth.id = user.id` | `@request.auth.id = user.id` | Full CRUD |
| `food_principles` | `@request.auth.id = user.id` | `@request.auth.id = user.id` | `@request.auth.id = user.id` | `@request.auth.id = user.id` | — | Single row per user |
| `workout_plans` | `@request.auth.id = user.id` | `@request.auth.id = user.id` | `@request.auth.id = user.id` | `@request.auth.id = user.id` | `@request.auth.id = user.id` | Full CRUD |
| `stress_inventory` | `@request.auth.id = user.id` | `@request.auth.id = user.id` | `@request.auth.id = user.id` | `@request.auth.id = user.id` | — | Single row per user |
| `life_plans` | `@request.auth.id = user.id` | `@request.auth.id = user.id` | `@request.auth.id = user.id` | `@request.auth.id = user.id` | — | Single row per user |
| `pies_goals` | `@request.auth.id = user.id` | `@request.auth.id = user.id` | `@request.auth.id = user.id` | `@request.auth.id = user.id` | `@request.auth.id = user.id` | Full CRUD |
| `habit_tracker_entries` | `@request.auth.id = user.id` | `@request.auth.id = user.id` | `@request.auth.id = user.id` | `@request.auth.id = user.id` | `@request.auth.id = user.id` | Full CRUD |
| `daily_pies_bites` | `@request.auth.id = user.id` | `@request.auth.id = user.id` | `@request.auth.id = user.id` | `@request.auth.id = user.id` | — | No delete |
| `user_rewards` | `@request.auth.id = user.id` | `@request.auth.id = user.id` | `@request.auth.id = user.id` | `@request.auth.id = user.id` | `@request.auth.id = user.id` | Full CRUD |

**Standard Access Rule** (applied to all collections):
```
List/Search rule:  @request.auth.id = user.id
View rule:         @request.auth.id = user.id
Create rule:       @request.auth.id = user.id
Update rule:       @request.auth.id = user.id
Delete rule:       @request.auth.id = user.id   (omit to block deletion)
```
These rules are set in the PocketBase admin UI under each collection's API Rules tab.

**Special Rule: `physical_assessments` — No Update After Save**:

Set the Update rule to blank (disabled) — assessments are write-once historical records. If a user needs to re-assess, a new record is created (`assessment_type: 'post'`). This prevents retroactive score manipulation.

**Special Rule: `streaks` — Controlled Updates Only**:

The Update rule allows the authenticated user to update their own streak row. However, the client-side streak service (TASK_031/TASK_032) is the only code path that should call update on this collection. No UI component should write to `streaks` directly.

**Client-Side Auth Guards** (verify all routes):
All React routes under `/physical/*` must be wrapped in `AuthGuard` (TASK_004).

Verify:
- [ ] `/physical` → requires auth
- [ ] `/physical/assessment` → requires auth
- [ ] `/physical/daily` → requires auth
- [ ] `/physical/food` → requires auth
- [ ] `/physical/habits` → requires auth
- [ ] `/physical/progress` → requires auth
- [ ] `/physical/life-plan` → requires auth
- [ ] All deep links via push notifications → auth required before showing content

**Token Security**:
- PocketBase token stored in `localStorage` via `pb.authStore` — acceptable for this use case (PWA)
- Never expose token in URL parameters
- PocketBase client auto-refreshes tokens before expiry
- PocketBase `VITE_POCKETBASE_URL` is safe to expose in the client bundle (it's just a URL, not a secret key)

**Security Test Checklist**:
```
Test 1: Cross-user read
  - Create User A, create a journal entry
  - Login as User B, attempt to fetch physical_journal_entries
  - Expected: 0 records returned (access rules block it)

Test 2: Cross-user write
  - Login as User B, attempt to create a record with user = User A's ID
  - Expected: Error — Create rule rejects it (user.id !== auth.id)

Test 3: Unauthenticated access
  - Make request with no auth token
  - Expected: Error — all rules require @request.auth.id

Test 4: Expired token
  - Manually expire token, attempt API call
  - Expected: PocketBase client auto-refreshes token and retries

Test 5: Physical route without auth
  - Navigate to /physical/daily without being logged in
  - Expected: Redirect to /login
```

**`SECURITY.md`** (create at project root level):
Document:
- Security model: user data isolation via PocketBase collection access rules
- Rationale: sensitive personal/marriage content requires strict privacy
- Token storage choice and justification
- Known limitations and accepted risks
- All collection access rules summarized
- Testing approach

## UX & Content Notes

No user-facing changes from this task. This is entirely infrastructure hardening. The "only for your eyes" promise made throughout the app in journal sections is backed by these access rules. Without them, the promise is hollow.

## Acceptance Criteria

- [ ] Access rules are set on ALL 14 collections
- [ ] All 5 security tests pass (cross-user read, cross-user write, unauthenticated, expired token, unauthenticated route)
- [ ] `physical_assessments` Update rule is disabled (write-once records)
- [ ] All `/physical/*` routes redirect to `/login` when unauthenticated
- [ ] Token is never exposed in URL parameters
- [ ] `SECURITY.md` is created with complete access rule documentation

## Source Reference

ROADMAP.md — Key Design Decision #2: "Private-First Architecture." Security requirement: user data is sensitive marriage/personal content — user data isolation is non-negotiable.
