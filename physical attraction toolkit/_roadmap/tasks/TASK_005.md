# TASK_005: Shared User Profile Schema & PocketBase Collections

**Phase**: PHASE_01 — Foundation & Module Architecture
**Category**: Data Model
**Priority**: Critical
**Estimated Effort**: 2–3 hours
**Depends On**: TASK_002 (PocketBase auth configured)

---

## Description

Create the shared PocketBase collections used across all PIES modules: user profile fields (extended on the built-in `users` collection), streaks (cross-module), and module progress tracking. Apply access rules to all collections from creation.

## Implementation Notes

**Collection: `users`** (built-in — extend with custom fields)

PocketBase's built-in `users` collection already handles email, password, verification. Add these custom fields:
- `display_name` — text, optional
- `onboarding_complete` — bool, default: false
- `preferred_check_in_time` — text, default: "08:00" (stored as HH:MM string)
- `notifications_enabled` — bool, default: true
- `push_subscription` — json, optional (stores Web Push subscription object)

Access rules (built-in `users` collection):
- View rule: `id = @request.auth.id` (users can only view their own profile)
- Update rule: `id = @request.auth.id`

**Collection: `streaks`** (shared, keyed by module_id)

Fields:
- `user` — relation → `users`, required, cascade delete
- `module_id` — text, required (values: `'physical'`, `'intellectual'`, etc.)
- `current_streak` — number, default: 0
- `longest_streak` — number, default: 0
- `last_check_in_date` — text (ISO date string `YYYY-MM-DD`), optional
- `streak_freeze_available` — bool, default: true
- `streak_freeze_last_reset` — text (ISO date string), optional

Access rules:
- List/View: `@request.auth.id = user.id`
- Create: `@request.auth.id = user.id`
- Update: `@request.auth.id = user.id`
- Delete: `@request.auth.id = user.id`

Unique constraint: enforce one row per (user, module_id) via a PocketBase unique index on those two fields (configure in admin UI under Collection → Indexes).

**Collection: `user_module_progress`** (shared progress tracker)

Fields:
- `user` — relation → `users`, required, cascade delete
- `module_id` — text, required
- `current_phase` — number, default: 1
- `sections_completed` — json, default: `[]` (array of completed section keys)
- `started_at` — date, auto-set on create
- `completed_at` — date, optional

Access rules: same user-isolation pattern as `streaks`.

Unique constraint: one row per (user, module_id).

**Auto-create streak + progress rows on registration**:

PocketBase doesn't have database triggers, but the client can handle this:
- After successful `signUp()`, immediately call:
  ```typescript
  await pb.collection('streaks').create({ user: pb.authStore.model.id, module_id: 'physical' })
  await pb.collection('user_module_progress').create({ user: pb.authStore.model.id, module_id: 'physical' })
  ```
- Alternatively, use a PocketBase hook (`pb_hooks/on_user_create.pb.js`) to auto-create these rows server-side on each new user registration.

## UX & Content Notes

No user-facing impact directly. These collections power the streak display, progress rings, and onboarding gate across all modules.

## Acceptance Criteria

- [ ] `users` collection has all 5 custom fields with correct types and defaults
- [ ] `streaks` and `user_module_progress` collections exist with correct fields
- [ ] Access rules on all collections correctly block cross-user reads (test with two test accounts)
- [ ] New user registration triggers creation of a `streaks` row and `user_module_progress` row for `'physical'`
- [ ] Unique (user, module_id) constraint prevents duplicate rows

## Source Reference

ROADMAP.md — Data Model section. Cross-module architecture requirement: streaks and progress are shared infra, not module-specific.
