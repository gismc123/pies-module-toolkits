# TASK_015: Module Home Screen (Progress Overview)

**Phase**: PHASE_02 — Onboarding & Assessment
**Category**: UI Component
**Priority**: High
**Estimated Effort**: 3–4 hours
**Depends On**: TASK_007 (app shell), TASK_005 (streaks table), TASK_006 (physical tables)

---

## Description

Build the Physical Attraction module home screen — the user's daily landing page and progress dashboard. This is the most frequently visited screen in the app. It must communicate progress at a glance, invite the daily check-in, and provide easy access to any section.

## Implementation Notes

**Screen Layout** (top to bottom):

**1. Header Card** (teal background):
- Module title: "Physical Attraction Toolkit"
- Tagline: "Fearlessly and wonderfully made."
- Top-right: streak badge (🔥 N days)
- Progress metric: "X of 11 sections complete"
- Large circular progress ring (96px, teal fill) showing completion %

**2. Daily Check-In CTA** (prominent, below header):
- If NOT checked in today: teal filled button "Today's Check-In — 60 seconds →"
- If already checked in today: green "✓ Checked in today! Great work." message
- This CTA deep-links to Daily PIES Bites screen (TASK_028)

**3. Pre-Assessment Badge**:
- Small card showing: "Baseline Assessment — Taken [date] — Score: X/100"
- Lock/unlock state: pre-assessment always visible once completed
- Tapping opens the assessment result screen (read-only)
- If not yet taken: shows "Take your baseline →" CTA

**4. Section List** (the main content navigation):
Sections displayed as a vertical card list, in order. Each card shows:
- Section name + icon
- Lock state: unlocked (white card), locked (gray, lock icon)
- Completion indicator: empty/in-progress/complete dot
- Estimated time: e.g., "~10 min"

**Section order and names**:
| # | Section Name | Locked Until |
|---|-------------|--------------|
| 1 | Introduction | Pre-assessment complete |
| 2 | Physical Attraction | Introduction started |
| 3 | Food — Daily Journal | Phys. Attr. started |
| 4 | Food — 5 Principles | Food journal started |
| 5 | Movement & Fitness | 5 Principles started |
| 6 | Style | Movement started |
| 7 | Stress | Style started |
| 8 | Breath | Stress started |
| 9 | Sunlight & Sleep | Breath started |
| 10 | Daily PIES Bites | Always unlocked (from Day 1) |
| 11 | Life Plan & Goals | Sleep section started |
| 12 | Rewards & Celebrate | Life Plan started |

**5. "Continue Where You Left Off" Button**:
- Smart button that knows the user's last accessed section
- Text: "Continue — [Section Name]"
- Navigates directly to where they left off
- Hidden if module is complete

**6. Post-Assessment Prompt** (shown only when all content sections complete):
- Card: "You've completed all sections! Time to retake your assessment."
- CTA: "Take Post-Assessment →"

**Data Loading**:
- Load `user_module_progress.sections_completed` to determine lock/unlock state
- Load `streaks` for streak badge
- Load `physical_assessments` for pre-assessment badge
- Load `daily_pies_bites` for today's check-in state (check if entry exists for `CURRENT_DATE`)

**Loading State**:
- Show skeleton cards while data loads
- Never show a blank screen

## UX & Content Notes

This screen must feel like a personal dashboard, not a course curriculum. Avoid language like "Lesson 1, Lesson 2" — use the section names directly. The user should feel like they're visiting their own wellness space, not taking a class.

The daily check-in CTA is the single most important element on this screen. It should be the first interactive element the eye lands on after the header.

## Acceptance Criteria

- [ ] Screen loads with all correct section lock/unlock states
- [ ] Streak badge shows correct current streak from `streaks` table
- [ ] Daily check-in CTA changes state correctly (pending vs. complete)
- [ ] Pre-assessment badge shows date taken and score
- [ ] Section cards show correct completion indicators
- [ ] "Continue where you left off" navigates to the correct section
- [ ] Post-assessment prompt appears only after all content sections are started
- [ ] Screen works correctly for a brand-new user (pre-assessment badge shows prompt)
- [ ] Skeleton loading state shown while data fetches

## Source Reference

ROADMAP.md — Module Home Screen description and section list. All 11 content pillars (mapped to 12 sections in the home screen list).
