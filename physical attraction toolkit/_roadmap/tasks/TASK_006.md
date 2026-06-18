# TASK_006: Physical Module PocketBase Collections

**Phase**: PHASE_01 — Foundation & Module Architecture
**Category**: Data Model
**Priority**: Critical
**Estimated Effort**: 3–4 hours
**Depends On**: TASK_005 (shared collections), TASK_002 (auth)

---

## Description

Create all Physical module-specific PocketBase collections with proper schemas, constraints, and access rules. All collections are prefixed with `physical_` to enforce module isolation and avoid naming conflicts when future modules (I, E, S) are added.

All collections share the same access rules pattern:
```
List/Search: @request.auth.id = user.id
View:         @request.auth.id = user.id
Create:       @request.auth.id = user.id
Update:       @request.auth.id = user.id
Delete:       @request.auth.id = user.id
```

## Implementation Notes

**Collection: `physical_assessments`** (pre and post self-assessment scores)

Fields:
- `user` — relation → `users`, required, cascade delete
- `assessment_type` — select, options: `pre` / `post`, required
- `q1_fitness` through `q10_overall` — number (1–10), each required (10 fields)
- `total_score` — number, required (computed client-side: sum of all 10 q fields before saving)
- `taken_at` — date, auto-set on create

Note: PocketBase does not have generated/computed columns. Compute `total_score` on the client before the create call. Validate that it equals the sum of q1–q10.

---

**Collection: `physical_journal_entries`**

Fields:
- `user` — relation → `users`, required, cascade delete
- `section` — text, required (values: `intro`, `body_awareness`, `food`, `movement`, `style`, `stress`, `breath`, `sleep`, `recap`)
- `prompt_key` — text, required (identifies which question, e.g., `q1_feel_about_self`)
- `response` — text (long), optional
- `aha_note` — text, optional
- `tada_note` — text, optional

Unique index on (user, section, prompt_key) — one response per prompt per user.

---

**Collection: `food_journal_entries`**

Fields:
- `user` — relation → `users`, required, cascade delete
- `entry_date` — text (ISO date `YYYY-MM-DD`), required
- `entries` — json, default: `[]` (array of `{time, ate, drank}` objects)
- `how_i_feel` — text, optional

Unique index on (user, entry_date) — one journal per day per user.

---

**Collection: `food_principles`** (user's principle selections — one row per user)

Fields:
- `user` — relation → `users`, required, unique, cascade delete
- `already_doing` — json, default: `[]` (array of principle numbers 1–5)
- `need_help_with` — json, default: `[]`
- `focus_principle` — number, optional (the one principle to work on first)

---

**Collection: `workout_plans`**

Fields:
- `user` — relation → `users`, required, cascade delete
- `activity` — text, optional
- `schedule` — text, optional
- `accountability_method` — text, optional

---

**Collection: `stress_inventory`** (one row per user)

Fields:
- `user` — relation → `users`, required, unique, cascade delete
- `macro_stressors` — text (long), optional
- `elimination_plan` — text (long), optional
- `digital_detox_completed` — bool, default: false
- `digital_detox_completed_at` — date, optional

---

**Collection: `life_plans`** (one row per user)

Fields:
- `user` — relation → `users`, required, unique, cascade delete
- `values_passions` — json, default: `{}`
- `current_self` — json, default: `{}`
- `relationships` — json, default: `{}`
- `career_vocation` — json, default: `{}`
- `ideal_self` — json, default: `{}`
- `priority_items` — json, default: `[]`
- `ranked_items` — json, default: `[]`
- `commit_statement` — text, optional
- `measurement_method` — text, optional
- `end_date` — text (ISO date), optional
- `accountability_partner` — text, optional
- `daily_habit` — text, optional

---

**Collection: `pies_goals`**

Fields:
- `user` — relation → `users`, required, cascade delete
- `module_id` — text, default: `physical`
- `goal_text` — text, optional
- `specific` — text, optional
- `measurable` — text, optional
- `attainable` — text, optional
- `relevant` — text, optional
- `time_based` — text, optional
- `daily_intent_1` — text, optional
- `daily_intent_2` — text, optional

---

**Collection: `habit_tracker_entries`**

Fields:
- `user` — relation → `users`, required, cascade delete
- `habit_name` — text, required
- `habit_id` — text, optional (ID referencing a future `habits` collection)
- `entry_date` — text (ISO date `YYYY-MM-DD`), required
- `completed` — bool, default: true

Unique index on (user, habit_id, entry_date).

---

**Collection: `daily_pies_bites`**

Fields:
- `user` — relation → `users`, required, cascade delete
- `entry_date` — text (ISO date `YYYY-MM-DD`), required
- `breathing` — bool, default: false
- `healthy_meals` — bool, default: false
- `three_good_things` — text, optional (stores the 3 gratitude items)
- `loved_one_time` — bool, default: false
- `seven_hours_sleep` — bool, default: false
- `walking` — bool, default: false
- `new_thing` — bool, default: false
- `how_i_feel` — text, optional

Unique index on (user, entry_date) — one entry per day per user.

---

**Collection: `user_rewards`**

Fields:
- `user` — relation → `users`, required, cascade delete
- `reward_text` — text, required
- `category` — select, options: `social` / `healthy` / `tangible` / `self_care`, optional
- `is_goal` — bool, default: false
- `is_completed` — bool, default: false
- `milestone_trigger` — text, optional (what milestone unlocked this reward)
- `completed_at` — date, optional

---

## UX & Content Notes

Collection structure directly mirrors the workbook sections. The `section` field in `physical_journal_entries` uses lowercase snake_case keys that match the content section names throughout the app.

## Acceptance Criteria

- [ ] All 11 collections created in PocketBase without errors
- [ ] All collections have access rules set to the user-isolation pattern
- [ ] `physical_assessments.total_score` is computed and validated client-side before saving
- [ ] Unique indexes prevent duplicate entries (e.g., two pre-assessments, two food journals for the same date)
- [ ] Cross-user access blocked: user A cannot read user B's data (test with two test accounts)
- [ ] All `user` fields are relation fields pointing to the `users` collection with cascade delete

## Source Reference

ROADMAP.md — Data Model section. All 11 collections defined there with their fields.
