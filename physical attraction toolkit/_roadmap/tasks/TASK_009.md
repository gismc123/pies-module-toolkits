# TASK_009: Streak Engine Data Model & Service Definition

**Phase**: PHASE_01 — Foundation & Module Architecture
**Category**: Data Model
**Priority**: High
**Estimated Effort**: 2–3 hours
**Depends On**: TASK_005 (streaks table), TASK_002 (auth)

---

## Description

Document and define the complete streak calculation logic as a service specification. This is a planning document that defines the rules, edge cases, and data flows for the streak engine — not code. The implementation will reference this spec when building the actual streak logic in Phase 04.

## Implementation Notes

**Core Definitions**:
- A **streak day** = any calendar day on which the user submitted at least 1 Daily PIES Bite check-in
- **Streak count** = number of consecutive days with at least one check-in, counting backward from today (or yesterday if today's check-in hasn't happened yet)
- **Streak break** = missing a day entirely with no check-in recorded and no freeze available

**Streak Calculation Algorithm**:
```
FUNCTION calculateStreak(userId, moduleId):
  last_checkin_date = SELECT last_check_in_date FROM streaks WHERE user_id = userId AND module_id = moduleId
  today = CURRENT_DATE (user's local date, not server UTC)
  yesterday = today - 1 day

  CASE:
    last_checkin_date == today:
      → current_streak is correct (already incremented today)
      → display as-is

    last_checkin_date == yesterday:
      → user hasn't checked in today yet
      → show "Check in to keep your N-day streak!"
      → current_streak is still valid (not broken)

    last_checkin_date < yesterday AND streak_freeze_available == true:
      → Auto-consume freeze: set streak_freeze_available = false
      → Set last_check_in_date = yesterday (treat as if checked in)
      → current_streak remains intact
      → Show "Your streak freeze saved your N-day streak!"
      → Set streak_freeze_last_reset = CURRENT_DATE (to track 30-day refill)

    last_checkin_date < yesterday AND streak_freeze_available == false:
      → Streak is broken
      → current_streak resets to 0
      → longest_streak remains (only update if current > longest)
      → Show "Yesterday was tough — today is a fresh start. Let's rebuild."
```

**On Each Check-In** (called when user submits Daily PIES Bites):
```
FUNCTION recordCheckIn(userId, moduleId):
  today = CURRENT_DATE
  current = SELECT * FROM streaks WHERE user_id = userId AND module_id = moduleId

  IF current.last_check_in_date == today:
    → Already checked in today, do nothing (idempotent)
    RETURN

  calculateStreak(userId, moduleId)  // apply freeze logic first

  new_streak = current.current_streak + 1
  UPDATE streaks SET
    current_streak = new_streak,
    longest_streak = MAX(new_streak, current.longest_streak),
    last_check_in_date = today
  WHERE user_id = userId AND module_id = moduleId
```

**Streak Freeze Refill**:
- Freeze refills every 30 days from last reset date
- Check on app open: if `streak_freeze_last_reset < CURRENT_DATE - 30 days`, set `streak_freeze_available = true`
- Maximum 1 freeze available at any time (no stacking)

**Time Zone Handling**:
- Dates must use the USER'S local date, not server UTC
- Client sends `CURRENT_DATE` (local) with each check-in
- Do not rely on `now()` server-side for date comparison — use the client-provided date

**Edge Cases**:
1. User checks in at 11:58 PM, opens app again at 12:02 AM → new day, streak still valid (yesterday = last check-in)
2. User misses exactly 1 day → freeze auto-applies
3. User misses 2+ days → freeze can only cover 1 day; streak breaks
4. First ever check-in → streak starts at 1
5. User deletes check-in → streak recalculation needed (complex — defer, just disallow delete)

**Streak-Related UI States** (reference for TASK_031/TASK_032):
- `CHECKED_IN_TODAY`: "🔥 N-day streak" (complete state, no urgency)
- `PENDING_TODAY`: "Keep your N-day streak — check in today!" (action needed)
- `FREEZE_USED`: "Your streak freeze saved your N-day streak last night" (informational)
- `STREAK_BROKEN`: "Yesterday was tough — today is a fresh start. Let's rebuild." (recovery)
- `NO_STREAK`: "Start your streak — check in today!" (new/returning user)

**PocketBase Implementation Notes**:
- The streak update logic runs as a client-side service called after each check-in (no server-side functions needed)
- Validate that the date math uses `new Date()` in the user's local timezone (not UTC)
- The `streaks` collection update rule allows the authenticated user to write their own row, but only the streak service module should ever call update — no UI component writes to `streaks` directly

## UX & Content Notes

Streak numbers are powerful motivators — but ONLY if breaking them doesn't feel catastrophic. The freeze mechanic is critical to retention. Duolingo research showed that "streak shields" reduced churn significantly on day-after-miss. The messaging on streak breaks must be recovery-focused, not shame-focused.

Numbers to display: current streak (primary, large), longest streak (secondary, smaller). Never show a "days missed" counter.

## Acceptance Criteria

- [ ] Streak calculation algorithm is fully documented with all 5 edge cases handled
- [ ] Freeze mechanic rules are unambiguous (when it applies, when it refills)
- [ ] Time zone handling strategy is defined
- [ ] All 5 UI states are defined with exact copy
- [ ] The spec is implementable by a developer without further clarification

## Source Reference

ROADMAP.md — Streak System engagement mechanic. Habit Loop psychology: Cue → Routine → Reward. Duolingo-style streak with recovery mechanic.
