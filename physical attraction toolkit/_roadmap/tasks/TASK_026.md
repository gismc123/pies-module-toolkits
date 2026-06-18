# TASK_026: Sunlight — Outdoor Time Commitment

**Phase**: PHASE_03 — Core Content Sections
**Category**: UI Component
**Priority**: Medium
**Estimated Effort**: 1.5 hours
**Depends On**: TASK_016 (section shell), TASK_030 (habit management)

---

## Description

Build the Sunlight section — a brief but impactful commitment to get more daily outdoor time. This is the lightest content section in the module. One reflection prompt, a commitment input, and a Habit Tracker integration.

## Implementation Notes

**Why Sunlight Card** (shown first):
- Title: "Sunlight — Why it matters"
- Content (from lesson transcripts): "Natural sunlight regulates your circadian rhythm, boosts serotonin, improves sleep, and raises energy levels. Even 10 minutes of direct outdoor light in the morning has measurable effects."
- Key point: "You don't need to be 'outdoors' in a dramatic sense. Sitting by an open window, walking to your mailbox, stepping outside for 5 minutes — all of it counts."

**Reflection Prompt** (from workbook):
- "How will you get outside more during the day?"
- TextArea, auto-grow
- Placeholder: "e.g., 'Morning coffee on the back porch,' 'Walk around the block at lunch'"
- `section: 'sunlight'`, `prompt_key: 'sunlight_how_plan'`

**Commitment Cards** (pre-built options):
Show 4 tappable commitment card options below the text area:
- ☀️ "Morning coffee or tea outside (10 min)"
- 🚶 "Lunchtime walk (15–20 min)"
- 🌳 "Evening stroll or dog walk"
- 🪟 "Open window + sit in natural light"

Tapping a card pre-fills or appends to the reflection text area. Multiple can be selected.

**Habit Tracker Integration**:
- After the reflection: "Add daily outdoor time to your Habit Tracker?"
- Generated habit name based on their answer or selected card
- Default habit name: "Daily outdoor time"
- One-tap add with confirmation animation

**Section Structure**:
- This section is combined with Sleep (TASK_027) in the workbook
- In the app, Sunlight appears as step 1 of 2, Sleep as step 2 of 2
- Both within a section called "Sunlight & Sleep" in the module home list

**AHA/TADA Shell**: Present at end of step 1, but since this section flows directly to sleep, the full AHA/TADA captures happen at the end of step 2 (sleep).

Actually — reconsider: Keep Sunlight and Sleep as separate, lightweight sections or combine them. Separate is better for content clarity and section completion tracking.

**Revised Structure**: Sunlight is its own section (1 step), Sleep is its own section (1 step). Both are visible in the module home section list. This matches the workbook's grouping but gives them individual completion tracking.

## UX & Content Notes

Sunlight is often dismissed as "obvious" health advice. The framing needs to make it feel actionable and fresh. The emphasis on "even 5 minutes counts" removes the "I don't have time" objection. The commitment card options give the user a quick path to a concrete plan without requiring a lot of cognitive effort.

## Acceptance Criteria

- [ ] "Why it matters" card displays before the prompt
- [ ] Reflection prompt saves to `section: 'sunlight'`, `prompt_key: 'sunlight_how_plan'`
- [ ] Commitment cards pre-fill the text area on tap
- [ ] Multiple cards can be selected and combined in the text area
- [ ] Habit Tracker integration adds "Daily outdoor time" with confirmation animation

## Source Reference

Workbook: Sunlight and Sleep section — "How will you get outside more?" prompt. Lesson transcripts: sunlight and circadian rhythm content.
