# TASK_021: Movement & Fitness — Workout Plan Builder

**Phase**: PHASE_03 — Core Content Sections
**Category**: UI Component
**Priority**: High
**Estimated Effort**: 2–3 hours
**Depends On**: TASK_020 (movement assessment), TASK_030 (habit management)

---

## Description

Build the simple workout plan builder — the actionable output from the Movement & Fitness section. Three fields capture what the user will do, when, and how they'll stay accountable. Connects to the Habit Tracker with a one-tap add for their chosen movement habit.

## Implementation Notes

**Three Input Fields** (from workbook):
1. "What will I do?" — text input + suggestions chip row
2. "When will I do it?" — combined time-of-day + days-per-week inputs
3. "How will I hold myself accountable?" — text input + suggestions

**Field 1 — "What will I do?"**:
- Text input (free form)
- Suggestion chips below (tappable to pre-fill): "Walking", "Yoga", "Lifting weights", "Swimming", "Cycling", "Dancing", "Running", "Home workout", "Group fitness class"
- User can tap a chip to fill the input, then edit it
- Chips come from what the user wrote in TASK_020 prompt 2 (their stated enjoyments) + defaults

**Field 2 — "When will I do it?"**:
- Two sub-fields:
  - Time of day: segmented selector: Morning / Midday / Evening / Flexible
  - Days per week: number stepper 1–7 (default: 3)
- Combined display preview: "3 days a week, in the mornings"

**Field 3 — "How will I hold myself accountable?"**:
- Text input (free form)
- Suggestion chips: "Tell my spouse", "Put it in my calendar", "Workout with a friend", "Habit Tracker in this app", "Post on social media"

**Recommended Resources** (from workbook — display as tappable link cards):
- Garage Gym Athlete (garagegymathlete.com)
- Abundant Yoga (abundantyoga.com)
- Glo Yoga (glo.com)
- Label: "Resources recommended in the Physical Attraction Toolkit"
- These are external links — open in browser, not in-app

**Habit Tracker Integration**:
After completing all three fields:
- Generate habit name: "[What I'll do] — [N] days/week"
- Example: "Morning Walk — 3 days/week"
- Show: "Add this to your Habit Tracker?" + one-tap button
- On add: confirmation animation, same as TASK_019

**Save to `workout_plans`**:
```typescript
{
  user_id: userId,
  activity: field1Value,
  schedule: `${daysPerWeek} days/week, ${timeOfDay}`,
  accountability_method: field3Value
}
```

**AHA/TADA Shell**:
- This is step 2 of 2 in the Movement & Fitness section
- TADA pre-fill: "[Activity name], [N] days/week — starting [next occurrence day]"

## UX & Content Notes

The accountability field is the most research-backed element. Implementation intentions ("I will do X at time Y in situation Z") dramatically increase follow-through vs. vague intentions. Help the user be specific: prompt with: "Name a specific person or system" if the field is empty when they try to advance.

The recommended resources cards should be styled like soft link cards, not generic hyperlinks. They're curated recommendations from the course instructor — they carry authority and should look trustworthy.

## Acceptance Criteria

- [ ] All 3 fields render with text input and suggestion chips
- [ ] Field 2 has time-of-day selector + days-per-week stepper
- [ ] Suggestion chips pre-populate from TASK_020 user responses (if available)
- [ ] Recommended resources display as tappable link cards opening in browser
- [ ] Habit Tracker integration generates correct habit name and adds on tap
- [ ] Plan saves to `workout_plans` table
- [ ] Renders inside ContentSectionShell as step 2 of 2

## Source Reference

Workbook: Movement & Fitness section — "My Plan" fields and resource recommendations. Resources: Garage Gym Athlete, Abundant Yoga, Glo Yoga.
