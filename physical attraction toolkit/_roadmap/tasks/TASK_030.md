# TASK_030: Habit Management (Add/Remove/Name Habits)

**Phase**: PHASE_04 — Daily Habit & Streak System
**Category**: UX Flow
**Priority**: High
**Estimated Effort**: 2–3 hours
**Depends On**: TASK_029 (habit grid), TASK_006 (tables)

---

## Description

Build the habit management interface — how users add, rename, reorder, and archive habits. This screen is accessed from the Habit Tracker and serves as the control panel for the user's personal habit system. Habits come from two sources: lesson TADAs (auto-populated) and manual entry.

## Implementation Notes

**Entry Points**:
1. "Add Habit" button on Habit Tracker (TASK_029 header)
2. Tap on habit name in the Habit Tracker → habit settings
3. Lesson TADA "Add to Habit Tracker" button (triggers an add + confirmation, bypasses this screen)

**Habit List Screen** (`/physical/habits`):
- List of active habits in user's current display order
- Each habit row:
  - Drag handle icon (left) — drag to reorder
  - Habit name
  - Tap to open habit settings
  - Source badge: "from lesson" (if source = 'lesson_tada') or blank (if manual)
- Bottom: archived habits section (collapsed by default, expandable)
- Top-right: "Add habit" CTA

**Add Habit Flow**:
- Simple bottom sheet with one input: "Habit name"
- Suggested habits chip row: "Morning Walk", "Drink Water", "Read 10 Pages", "Meditate", "Stretch" + any lesson TADAs not yet added
- "Add" button — creates entry in `habits` table, closes sheet
- Maximum 10 active habits enforced — if at 10, show "Archive one habit to add more"

**Habit Settings Screen** (tap on habit name):
- Editable habit name field (inline edit)
- Source label: "Added from: [lesson name]" or "Added manually"
- "Archive this habit" button (soft delete — sets `is_active = false`)
  - Archived habits still appear in historical month views (data preserved)
  - Confirmation: "Archive [habit name]? Your progress history is saved."
- "Delete permanently" (hard delete — separate, more hidden CTA with confirmation dialog)

**Lesson TADA Auto-Add**:
When a user taps "Add to Habit Tracker" from a lesson TADA:
1. Check if habit already exists (name match) — if yes, show "Already in your Habit Tracker"
2. If no: insert into `habits` table with `source: 'lesson_tada'`
3. Show in-app toast: "Added to your Habit Tracker! Check it in the Habit Tracker →"
4. Do NOT navigate away from the lesson — user stays in their lesson flow

**Reordering**:
- Drag-and-drop using HTML5 drag events or a touch-friendly drag library
- Updates `display_order` in `habits` table on drop

**Archive Behavior**:
- Archived habits: `is_active = false`
- Not shown in active habit list or daily tracker
- Still shown in monthly grid for past months (historical data preserved)
- Can be re-activated from the archived list

**`habits` Table** (defined here for clarity — cross-reference with TASK_006):
```sql
INSERT INTO habits (user_id, module_id, name, source, display_order)
VALUES (userId, 'physical', 'Morning Walk', 'lesson_tada', 0)
```

## UX & Content Notes

The maximum of 10 habits is a deliberate constraint borrowed from habit research — too many habits tracked at once leads to overwhelm and abandonment. If the user hits the limit, the nudge to archive one habit is also a useful review: "Which habit am I not actually doing?" is a valuable question.

The drag-to-reorder must be smooth and feel native on mobile. The drag handle icon (three horizontal lines) should be large enough to grab easily (44px touch target).

## Acceptance Criteria

- [ ] Active habits list displays with drag handles for reordering
- [ ] Drag-to-reorder works on mobile touch
- [ ] "Add habit" bottom sheet shows with text input + suggestion chips
- [ ] Maximum 10 active habits enforced with informative message
- [ ] Lesson TADA auto-add creates habit without navigating away from lesson
- [ ] Duplicate habit detection prevents adding the same name twice
- [ ] Archive hides habit from active list but preserves historical data
- [ ] Archived habits are viewable and can be re-activated
- [ ] All changes persist in `habits` table

## Source Reference

ROADMAP.md — Habit Tracker description. Workbook instruction: "Add 3 of these to your Habit Tracker."
