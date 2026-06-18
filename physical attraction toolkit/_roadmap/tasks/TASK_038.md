# TASK_038: PIES SMART Goal Framework UI

**Phase**: PHASE_05 — Life Plan & Goal Setting
**Category**: UI Component
**Priority**: High
**Estimated Effort**: 2–3 hours
**Depends On**: TASK_006 (pies_goals table), TASK_037 (Life Plan COMMIT — may pre-fill from commit)

---

## Description

Build the PIES SMART Goal grid — the visual, 6-cell goal framework from the workbook's BONUS section. This is a compact but powerful visual summary of the user's goal and how it meets each SMART criterion. It functions as a persistent reference card pinned to the module home screen.

## Implementation Notes

**Goal Grid Layout** (2 rows × 3 columns):

```
┌────────────────┬──────────────┬───────────────┐
│  MY PIES GOAL  │  Specific?   │  Measurable?  │
│                │              │               │
│  [large text   │  [text area] │  [text area]  │
│   input]       │              │               │
├────────────────┼──────────────┼───────────────┤
│  Attainable?   │  Relevant?   │  Time-Based?  │
│  (but not too  │  (matters    │  (by when?)   │
│  easy)         │  to me?)     │               │
│  [text area]   │  [text area] │  [text area]  │
└────────────────┴──────────────┴───────────────┘
```

**Cell Contents**:
- Cell 1 (top-left, largest): "MY PIES GOAL" header + large text input for the goal statement
- Cell 2 (top-center): "How is it Specific?" + text area
- Cell 3 (top-right): "How will I measure it?" + text area
- Cell 4 (bottom-left): "Is it Attainable? (but not too easy)" + text area
- Cell 5 (bottom-center): "Is it Relevant? (does it matter to me?)" + text area
- Cell 6 (bottom-right): "When will I do it by?" + date or text input

**Mobile Adaptation**:
- On mobile (375px): the 2×3 grid is too small to be usable side-by-side
- Render as a vertical card stack instead: MY PIES GOAL card (largest, top) + 5 SMART criterion cards below
- Label at top: "PIES SMART Goal" + a "View as grid" toggle for larger screens
- Each card: header label + text input + brief explanation

**Pre-Fill from Life Plan COMMIT**:
- If TASK_037 is complete: offer to pre-fill the SMART Goal grid
- "Would you like to fill this from your Life Plan commitment?" → Yes / Start fresh
- Maps: Commit statement → Goal, Measurable → Measurable, End date → Time-Based, etc.

**Save to `pies_goals`**:
```typescript
{
  user_id: userId,
  module_id: 'physical',
  goal_text: goalInput,
  specific: specificInput,
  measurable: measurableInput,
  attainable: attainableInput,
  relevant: relevantInput,
  time_based: timeBasedInput
}
```

**Pinned to Module Home**:
- Once completed, a compact "My PIES Goal" card appears on the Physical module home screen
- Shows the goal text and a progress ring or checkbox state
- "Tap to view/edit your goal" → opens this screen

**Share / Export**:
- "Share My Goal" button → native share with the goal text
- Optional: render as an image with the grid layout for sharing (complex — defer to polish phase)

**Editing**:
- All fields editable at any time (UPSERT on save)
- "Last updated: [date]" shown below the grid

## UX & Content Notes

The SMART goal grid is a classic framework that many users will recognize from professional contexts. The workbook applies it to personal self-development, which may feel novel. The "but not too easy" qualifier on Attainable is important — it acknowledges that realistic doesn't mean unchallenging.

The pinned card on the Module Home screen keeps the goal visible without being nagging. It's a quiet reminder of what the user committed to.

## Acceptance Criteria

- [ ] Grid renders as 2×3 on tablet/desktop, vertical card stack on mobile
- [ ] All 6 cells have editable inputs with correct labels
- [ ] "Pre-fill from Life Plan" option appears if TASK_037 is complete and correctly maps fields
- [ ] Goal saves to `pies_goals` table
- [ ] Pinned card appears on module home after goal is saved
- [ ] All fields editable and UPSERT correctly on re-save

## Source Reference

Workbook: BONUS section "What's Your Why?" — PIES SMART Goal 2×3 grid. Exact cell labels used from workbook.
