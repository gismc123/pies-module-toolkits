# TASK_016: Content Section Shell (AHA / TADA Framework)

**Phase**: PHASE_03 — Core Content Sections
**Category**: UI Component
**Priority**: Critical
**Estimated Effort**: 3–4 hours
**Depends On**: TASK_008 (design system), TASK_006 (journal table)

---

## Description

Build the reusable layout shell used by every content section in Phase 03. Every lesson follows the same structure: content area → AHA capture → TADA action → Next section. This shell must be a generic container that Phase 03 tasks drop their specific content into.

## Implementation Notes

**`ContentSectionShell`** component props:
```typescript
interface ContentSectionShellProps {
  sectionKey: string           // e.g., 'food', 'movement', 'stress'
  sectionTitle: string         // display name
  totalSteps: number           // how many content steps in this section
  currentStep: number          // current step within section
  children: React.ReactNode    // the section-specific content
  onComplete: () => void       // called when section is completed
  showAHA?: boolean            // default: true
  showTADA?: boolean           // default: true
  tadaHabitName?: string       // pre-fills TADA "add to habit tracker" if provided
}
```

**Layout Structure** (within AppShell's scrollable content area):

```
┌────────────────────────────────────┐
│ ← Back    Food — 5 Principles  2/3 │  ← Section header + step progress
├────────────────────────────────────┤
│                                    │
│         {children}                 │  ← Section-specific content
│                                    │
├────────────────────────────────────┤
│ ✨ AHA Moment                       │  ← AHA card (collapsible/expandable)
│ "What was your key insight from    │
│  this section?"                    │
│ [____________________________]     │
├────────────────────────────────────┤
│ ✅ Your TADA                        │  ← TADA card
│ "What's your one action step?"     │
│ [____________________________]     │
│ [Add to Habit Tracker] (optional)  │
├────────────────────────────────────┤
│         [Complete Section →]       │  ← CTA button
└────────────────────────────────────┘
```

**AHA Card**:
- Icon: ✨ or 💡 (sparkle)
- Label: "AHA Moment"
- Subtitle: "Key insight from this section — write it for yourself, not anyone else."
- TextArea: auto-grow, minimum 3 lines
- "This is only for your eyes" label
- Auto-saves to `physical_journal_entries` with:
  - `section: sectionKey`
  - `prompt_key: 'aha'`
  - `aha_note: value`

**TADA Card**:
- Icon: ✅
- Label: "Your TADA"
- Subtitle: "What is the one action you commit to from this section?"
- TextArea: auto-grow
- If `tadaHabitName` prop is set: show additional CTA button "Add '[habit name]' to Habit Tracker"
  - Tapping this calls `addHabitToTracker(tadaHabitName)` and shows confirmation animation
- Auto-saves to `physical_journal_entries` with `prompt_key: 'tada'`

**"Complete Section" Button**:
- Enabled once user has scrolled through all `totalSteps` (track scroll completion per step)
- On tap: marks section as complete in `user_module_progress.sections_completed`
- Triggers `onComplete()` callback
- Shows brief success animation (confetti or check mark pulse)
- Then navigates to: next section in sequence (or Module Home if it was the last section)

**Step Progress Indicator**:
- "2 of 3" pill at top right of section header
- On single-step sections: hidden
- Progress bar: thin teal bar below the header, fills as user scrolls through steps

**Back Navigation**:
- Back arrow top-left: navigates to previous step OR to Module Home if on step 1

## UX & Content Notes

AHA and TADA are terminology from the course. The "Welcome to the Course" transcript defines:
- AHA = a key takeaway/insight (cognitive)
- TADA = an action step the user will take (behavioral)

These two distinct captures after every lesson are a core part of the Marriage Helper methodology. They should feel like part of the lesson, not an optional afterthought form.

## Acceptance Criteria

- [ ] Shell renders with section title, step counter, content area, AHA card, TADA card, and CTA
- [ ] AHA notes auto-save to correct `prompt_key: 'aha'` and `section` value
- [ ] TADA notes auto-save to correct `prompt_key: 'tada'` and `section` value
- [ ] "Add to Habit Tracker" button triggers correctly when `tadaHabitName` prop is set
- [ ] "Complete Section" button marks section as complete in `user_module_progress`
- [ ] Step counter displays correctly for multi-step sections
- [ ] Single-step sections hide the step counter

## Source Reference

Transcript: "Welcome to the Course.txt" — AHA and TADA definitions. Workbook: every section ends with AHA/TADA capture space.
