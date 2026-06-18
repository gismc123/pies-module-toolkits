# TASK_029: Habit Tracker Monthly Grid UI

**Phase**: PHASE_04 — Daily Habit & Streak System
**Category**: UI Component
**Priority**: Critical
**Estimated Effort**: 4–5 hours
**Depends On**: TASK_006 (habit_tracker_entries table), TASK_030 (habit management)

---

## Description

Build the Habit Tracker monthly grid — a digital version of the physical habit tracker grid from the workbook. Users see all their habits in rows, and tap each day's cell to mark it complete. The visual satisfaction of filling a month with teal cells is the core psychological reward of this screen.

## Implementation Notes

**Grid Layout**:
```
                  1  2  3  4  5  6  7  8  ... 31
──────────────────────────────────────────────
Morning Walk      ■  ■  □  ■  ■  □  ■  ■  ...
2 Healthy Meals   □  ■  ■  ■  □  ■  ■  ■  ...
1 Min Breathing   ■  ■  ■  ■  ■  ■  ■  ■  ...
7 Hours Sleep     □  □  ■  □  ■  □  □  ■  ...
──────────────────────────────────────────────
■ = complete (teal filled square)
□ = not logged (light gray square)
```

**Header**:
- Month/year display: "June 2026"
- Left/right arrows to navigate months
- "Add Habit" button (top right)

**Habit Rows**:
- Each row: habit name (left, 120px width, truncated if long) + day cells (scrollable right)
- Habit name taps: opens habit settings (rename, archive, reorder — TASK_030)
- Day cells: 30px × 30px squares, 4px gap, scrollable horizontally

**Cell States**:
- Complete: filled teal square with rounded corners
- Not logged: light gray square (#e4e4e7)
- Today: subtle border highlight (teal border, unfilled if not yet logged)
- Future days: slightly more gray / muted (cannot be tapped to mark complete)
- Past days: can be retroactively marked (allow editing up to 7 days back, no further)

**Scrolling**:
- Vertical: habit rows scroll vertically (up to ~10 habits before scrolling)
- Horizontal: day columns scroll horizontally within the grid
- Sticky header: day numbers stay fixed while habit rows scroll
- Sticky habit names: habit names stay fixed while day columns scroll
- This creates a frozen pane effect like Excel/Sheets — critical for usability

**Interaction**:
- Tap a cell: marks complete, cell fills teal with a satisfying scale animation (0.9 → 1.1 → 1.0)
- Tap again: marks incomplete, cell unfills
- Haptic feedback on tap (mobile vibration API if available)

**Data Loading**:
- Load all `habit_tracker_entries` for `user_id` + current month
- Load user's active habits (from a `habits` table or from the `habit_tracker_entries` unique habit names)

**Habits Table** (supplement to TASK_006 — may need a separate `habits` table):
```sql
CREATE TABLE habits (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id uuid NOT NULL REFERENCES auth.users(id) ON DELETE CASCADE,
  module_id text NOT NULL DEFAULT 'physical',
  name text NOT NULL,
  is_active boolean NOT NULL DEFAULT true,
  display_order integer NOT NULL DEFAULT 0,
  source text,  -- 'lesson_tada', 'manual', 'pies_bites'
  created_at timestamptz NOT NULL DEFAULT now()
);
```

**Empty State** (no habits yet):
- Show the 3 PIES Bites the user selected in TASK_028 as pre-populated habits
- Or show: "No habits yet. Complete a lesson to get your first habit, or add one manually."
- "Add Your First Habit" CTA

**Month Summary** (below grid):
- "Month total: X days with at least 1 habit logged"
- Show the most-completed habit for the month: "Your most consistent habit: [habit name] — X days"

## UX & Content Notes

The visual density of the filled grid is the reward. By the end of a good month, the user sees a nearly full grid of teal squares and feels proud. This is the "GitHub commit graph" effect applied to personal growth.

Empty cells should never feel alarming. No "X" marks. No red. Just the absence of teal. The contrast between filled and unfilled should be soft, not judgmental.

The sticky pane effect (frozen habit names + day numbers) is technically complex but essential for usability on mobile — otherwise the habit names scroll off screen and the grid becomes unusable.

## Acceptance Criteria

- [ ] Monthly grid renders with correct days for current month (28/29/30/31)
- [ ] Habit names are sticky (don't scroll with day columns)
- [ ] Day numbers are sticky (don't scroll with habit rows)
- [ ] Tapping a cell marks complete and saves to `habit_tracker_entries`
- [ ] Tap animation (scale pulse) plays on mark complete
- [ ] Retroactive editing works for up to 7 days back
- [ ] Future day cells are tappable but greyed out appropriately
- [ ] Month navigation (prev/next) loads correct data
- [ ] Month summary shows total days logged + most consistent habit
- [ ] Empty state shows correct first-time experience

## Source Reference

Workbook: Habit Tracker grid (physical paper grid in the workbook). Monthly grid layout directly mirrors the workbook's printed tracker design.
