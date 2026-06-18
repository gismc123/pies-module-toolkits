# TASK_039: Daily Intent Tracker (30-Day Check-Off)

**Phase**: PHASE_05 — Life Plan & Goal Setting
**Category**: UI Component
**Priority**: High
**Estimated Effort**: 2–3 hours
**Depends On**: TASK_006 (pies_goals table — stores daily_intent_1 and daily_intent_2), TASK_037 (Life Plan COMMIT — may pre-fill intent)

---

## Description

Build the 30-Day Daily Intent Tracker — a numbered grid where the user checks off each day they completed their stated daily intent. This is distinct from the Habit Tracker (which tracks multiple habits) and the PIES Bites check-in (which tracks daily micro-habits). The Intent Tracker is for the ONE most important goal habit.

## Implementation Notes

**Two Parallel Trackers** (from workbook):
1. "Each day I intend to: ___" → `pies_goals.daily_intent_1`
2. "Each day I intend to make it easier by: ___" → `pies_goals.daily_intent_2`

Example:
- Intent 1: "Drink 64oz of water daily"
- Intent 2: "Keep a filled water bottle at my desk"

**Setup Screen** (shown first time):
- Two text inputs: "My daily intent is:" and "To make it easier, I will:"
- Pre-fill from Life Plan COMMIT `daily_habit` field if available
- "Start My 30 Days →"

**30-Day Grid Display**:
```
My daily intent: "Drink 64oz of water daily"

[1] [2] [3] [4] [5] [6] [7]
[8] [9] [10] [11] [12] [13] [14]
[15] [16] [17] [18] [19] [20] [21]
[22] [23] [24] [25] [26] [27] [28]
[29] [30]

Make it easier: "Keep a filled water bottle at my desk"
[1] [2] [3] ... [30]

✅ 12 of 30 days complete     18 days remaining
```

**Grid Cells**:
- Numbered squares: 1–30 (shown in 7-column rows)
- Unfilled: light gray, number visible
- Filled: teal, checkmark icon, number below
- Today's day: subtle teal border (visual pointer to current cell)
- Future days: gray, not tappable
- Past days: tappable to retroactively mark (up to 7 days back)

**Day Calculation**:
- Day 1 = the date when the user first saved their intent text
- Day 30 = 29 days after Day 1
- Store `intent_start_date` in `pies_goals` table
- Current day number = `differenceInDays(today, intent_start_date) + 1`
- If current day > 30: show "Your 30 days are complete!" → celebration

**Completion Tracking**:
- A separate table or column tracks which day numbers are checked
- Option: add `intent_1_completed_days integer[]` and `intent_2_completed_days integer[]` columns to `pies_goals`
- Array of day numbers checked: `[1, 2, 3, 5, 7, ...]`

**Day 30 Completion Celebration**:
- When the user checks Day 30: full-screen celebration
- "🎉 30 Days Complete! You built a habit. That's a real achievement."
- Stats: "You completed X of 30 days for [intent name]"
- CTA: "Set Your Next 30-Day Intent →" → resets tracker with new intent (preserves history)
- Previous intents stored as completed rounds (show as a "completed goals" list)

**Progress Summary** (below the grid):
- "X of 30 days complete"
- "Your consistency rate: X%"
- "Days remaining: Y"
- Motivational note for low completion: never judgmental — "Every check gets you closer."

**Integration**:
- Accessible from Module Home section list under "Life Plan & Goals"
- Also accessible as a quick-tap widget from the module home screen once a goal is set

## UX & Content Notes

The 30-day grid is psychologically powerful because the "almost full" state is highly motivating (the near-completion effect). When users see 25 of 30 boxes filled, abandoning feels much more painful than continuing. This is sunk-cost psychology used constructively.

The "intent to make it easier" (intent 2) comes from implementation intention research — specifying HOW you'll do something doubles follow-through rates. The "water bottle at my desk" habit is the environmental design that makes "drink water" possible. Both intents track separately because both behaviors matter.

## Acceptance Criteria

- [ ] Setup screen with two text inputs (intent + ease strategy)
- [ ] Pre-fills from Life Plan COMMIT if available
- [ ] 30-day numbered grid renders in 7-column rows
- [ ] Today's day has teal border visual pointer
- [ ] Tapping a day number marks it complete, fills teal
- [ ] Past days (up to 7 days back) are retroactively tappable
- [ ] Future days are not tappable
- [ ] `intent_start_date` stored and correct day number calculated daily
- [ ] Day 30 completion triggers celebration screen
- [ ] "Set Next 30-Day Intent" resets tracker with new intent
- [ ] Progress summary ("X of 30 days") is accurate

## Source Reference

Workbook: BONUS section — "What's Your Why?" 30-day tracker grids. Two parallel trackers: "Each day I intend to..." and "Each day I intend to make it easier by..."
