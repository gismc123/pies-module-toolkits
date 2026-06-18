# TASK_019: Food — Principle Self-Assessment & Habit Integration

**Phase**: PHASE_03 — Core Content Sections
**Category**: UX Flow
**Priority**: High
**Estimated Effort**: 2–3 hours
**Depends On**: TASK_018 (principles display), TASK_030 (habit management — must exist for one-tap add)

---

## Description

After viewing the 5 Principles, prompt the user to identify which they're already doing, which they need help with, and which one to focus on first. Then connect the chosen focus principle directly to the Habit Tracker with a one-tap add. This is the TADA for the Food lesson.

## Implementation Notes

**Screen placement**: Step 2 of 2 within the Food — 5 Principles section (after TASK_018 display)

**Question 1 — "Which principles are you already doing?"**:
- Multi-select checklist, all 5 principles listed by short name
- Selected items get a teal checkmark
- No minimum selection — user may select 0 (they're starting fresh)
- Label: "Check all that apply — be honest with yourself."

**Question 2 — "Which do you need more help with?"**:
- Same 5-item list, multi-select
- Note: user can select same items as Q1 (no conflict enforcement — some overlap is fine)
- Label: "These are the areas to focus on in the weeks ahead."

**Question 3 — "Which 1 principle will you start with?"**:
- Single-select, only the 5 principles as options
- Required before continuing
- Label: "Pick just one. Small steps build lasting habits."

**After Q3 Selection — Habit Tracker Integration**:
Map each principle to a habit name:
- Principle 1 → "No liquid calories today"
- Principle 2 → "Drink [user's water goal] of water"
- Principle 3 → "Low calorie-dense meals"
- Principle 4 → "2 healthy meals (½ plate greens)"
- Principle 5 → "Trigger foods out of the house"

Show: "Add this to your Habit Tracker?"
Card preview of the habit name + teal "Add to Habit Tracker" button

On tap:
1. Call `addHabitToTracker(habitName)` — adds to Habit Tracker in TASK_030
2. Show confirmation: animated checkmark + "Added to your Habit Tracker!"
3. Brief confetti or green pulse

**Save to PocketBase** (`food_principles` collection):
```typescript
const existing = await pb.collection('food_principles')
  .getFirstListItem(`user="${userId}"`).catch(() => null)
const data = { already_doing: selectedQ1, need_help_with: selectedQ2, focus_principle: selectedQ3 }
if (existing) {
  await pb.collection('food_principles').update(existing.id, data)
} else {
  await pb.collection('food_principles').create({ user: userId, ...data })
}
```

**Section Completion**:
- After the habit is added (or skipped with "Not yet"): show AHA/TADA captures
- TADA text is pre-filled: "Start applying Principle [N] today: [habit name]"
- User can edit the pre-fill
- "Complete Section →" marks Food — 5 Principles as complete

## UX & Content Notes

The goal of this screen is to convert awareness into commitment. The user just read the principles — now they make a specific, small choice. A habit name tied to a tracker is much more likely to persist than a vague intention.

The "Not yet" option on the habit add CTA is important — don't force it. Some users aren't ready and forcing them creates resentment. "I'll add it when I'm ready" is a valid position.

## Acceptance Criteria

- [ ] All 3 questions display in order with correct principle names
- [ ] Q1 and Q2 are multi-select; Q3 is single-select
- [ ] Q3 selection maps to a specific habit name
- [ ] "Add to Habit Tracker" adds the habit and shows confirmation animation
- [ ] "Not yet" skips habit add without error
- [ ] `food_principles` table is updated/created with selections
- [ ] Section completion marks Food — 5 Principles complete in `user_module_progress`

## Source Reference

Workbook: Food section — "5 Principles for the Fridge" questions: "Which are you already doing?", "Which do you need more help with?", "What is one thing you will start?"
