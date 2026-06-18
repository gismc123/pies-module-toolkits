# TASK_017: Food — Daily Food Journal

**Phase**: PHASE_03 — Core Content Sections
**Category**: UI Component
**Priority**: Critical
**Estimated Effort**: 3–4 hours
**Depends On**: TASK_016 (section shell), TASK_006 (food_journal_entries table)

---

## Description

Build the Daily Food Journal — a digital version of the workbook's physical food log. This is both a one-time lesson tool AND a recurring daily tracker that the user returns to throughout the module. The journal captures time, what was eaten/drunk, and how the user felt.

## Implementation Notes

**Two Entry Points**:
1. From the Food section in module content (first-time journaling experience)
2. From the Daily PIES Bites check-in "2 Healthy Meals" item (daily recurring use)

**Layout**:
- Date selector at top: today's date by default, tappable to change date (DatePicker)
- Day of week display: "Tuesday, June 18"
- Section label: "Daily Food Journal" + "No judgment. Just awareness."

**Journal Table** (mobile-optimized — NOT a literal HTML table):
- 8–10 rows, each row: time input + food input + drink input
- On mobile: stack vertically per row: time → ate → drank (3 fields per entry)
- Or use an accordion: tap "Add entry" to reveal a new time-stamped row
- Time input: dropdown or picker (Breakfast 7–9am, Mid-Morning, Lunch, Afternoon, Dinner, Evening, etc.)
- "What I Ate": text input, single line
- "What I Drank": text input, single line

**"How I Feel" Section** (below the entries):
- Label: "How do you feel? (energy, mood, digestion, anything)"
- TextArea, auto-grow
- This field is optional but encouraged

**Save Behavior**:
- "Save Journal" button at bottom
- Or: auto-save on any field change (debounced)
- Data saved to `food_journal_entries`:
  ```typescript
  {
    user_id: userId,
    entry_date: selectedDate, // 'YYYY-MM-DD'
    entries: [
      { time: 'breakfast', ate: 'eggs and toast', drank: 'black coffee' },
      // ...
    ],
    how_i_feel: 'Felt energized in the morning, sluggish after lunch'
  }
  ```
- `UNIQUE (user_id, entry_date)` — UPSERT on each save

**History View**:
- Small "Past Journals" section at bottom (last 7 days)
- Each past day shows as a compact card: date + first entry + "View" link
- Keeps users engaged with the pattern of daily logging

**First-Time Experience** (inside ContentSectionShell):
- Section step 1: Introduction to food tracking framing (from workbook)
- Section step 2: The journal itself
- Step 2 is the AHA/TADA shell — AHA prompt after filling it in

**Framing Text** (from workbook):
> "The first step is simply awareness. Fill out your food journal for one day without changing anything. No judgment. Just notice."

## UX & Content Notes

The food journal should feel like a simple, private notepad — not a calorie tracker. Do not add calorie counts, macros, or nutritional data. The Marriage Helper approach to food is about awareness and sustainable habits, not optimization or tracking.

Never suggest what the user "should" be eating as they log. The reflective question ("How do you feel?") is what creates the insight, not the data itself.

## Acceptance Criteria

- [ ] Journal renders with date selector defaulting to today
- [ ] At least 8 entry slots (time + ate + drank) available
- [ ] "How I Feel" text area present and saves to `how_i_feel` field
- [ ] Data saves to `food_journal_entries` with correct date format
- [ ] Same date entry UPSERTs correctly (no duplicate for same user/date)
- [ ] Past 7 days history shows at bottom with links to view past entries
- [ ] Accessible from both the Food section and the Daily PIES Bites "2 Healthy Meals" tap

## Source Reference

Workbook: Food section — Daily Food Journal template (3-column grid: Time / What I Ate / What I Drank + How I Feel). Page shows a full week of journal grids.
