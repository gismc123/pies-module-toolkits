# TASK_011: Physical Self-Assessment UI

**Phase**: PHASE_02 — Onboarding & Assessment
**Category**: UI Component
**Priority**: Critical
**Estimated Effort**: 3–4 hours
**Depends On**: TASK_008 (Slider component), TASK_006 (physical_assessments table)

---

## Description

Build the interactive 10-question Physical Self-Assessment. This is the pre-test users complete before starting the module — and the post-test they'll retake at the end to see their growth. The UI must be clear, non-judgmental, and show a running total as the user answers.

## Implementation Notes

**Questions** (from workbook, in order):
| # | Question | Max |
|---|----------|-----|
| 1 | Physical fitness, muscle tone | 10 |
| 2 | Facial features you could alter (beard, makeup, teeth color, etc.) | 10 |
| 3 | Personal hygiene (body, teeth, hair, fragrances) | 10 |
| 4 | Eating habits | 10 |
| 5 | Posture | 10 |
| 6 | Way you dress | 10 |
| 7 | Good manners | 10 |
| 8 | Weight | 10 |
| 9 | Visibly healthy | 10 |
| 10 | Overall physical attractiveness | 10 |

**Rating instruction**: "Rate yourself as your spouse might rate you."

**Layout — one question per "card"** (or all on one scrollable page):
- Option A: Paginated — one question per full screen, swipe forward, progress bar at top (recommended for emotional pacing)
- Option B: Single page scroll with all 10 sliders visible

Recommend Option A — it creates a deliberate, one-at-a-time reflection pace. Less overwhelming.

**Per-Question Component**:
- Question number pill: "1 of 10"
- Question text (large, easy to read)
- Slider: 1–10, thumb labeled with current value
- Slider labels: "1 — Needs Work" on left, "10 — Excellent" on right
- Default: no default selection — user must drag the slider (prevents accidental defaults)

**Running Total**:
- Visible throughout (sticky header or footer): "Your Score: XX / 100"
- Updates in real time as sliders are dragged
- Shown at the bottom of each question card, not just at the end

**Framing Text** (shown before question 1):
> "Answer as honestly as you can. Rate yourself the way your spouse would rate you — not how you see yourself in the mirror. There are no wrong answers. This is just your starting point."

**Navigation**:
- "Next →" button (disabled until slider is touched)
- "← Back" on questions 2–10
- Progress bar: teal fill, 10 segments

**Completion**:
- After question 10: show brief "Thank you for your honesty" screen with total score
- Automatically proceed to TASK_012 (result screen)

**Reuse for Post-Assessment**:
- The same component receives a prop `assessmentType: 'pre' | 'post'`
- Post-assessment shows: "You're retaking this with fresh eyes. Answer honestly — no peeking at your old answers."
- Post-assessment navigation flows to TASK_044 (before/after comparison) instead of TASK_012 (onboarding result)

## UX & Content Notes

Question 8 ("Weight") may feel uncomfortable for some users. Framing note in the UI: "This question is about how you feel about your weight, not your actual weight." Consider adding a brief (i) info tooltip on this question.

The slider should require an active drag — no "tap to select" snapping. The user's intentional drag signals deliberate reflection.

## Acceptance Criteria

- [ ] All 10 questions display in correct order with their exact text from the workbook
- [ ] Sliders are 1–10 with visible value label
- [ ] "Next" button is disabled until the slider has been interacted with (non-zero value)
- [ ] Running total score is visible throughout and updates in real time
- [ ] Back navigation works correctly between questions
- [ ] Progress bar fills in as questions are answered
- [ ] Component accepts `assessmentType: 'pre' | 'post'` prop and adjusts framing text
- [ ] Results are passed to the save screen (TASK_012) on completion

## Source Reference

Workbook: Physical Self-Assessment section (page with 10-question grid). Workbook instruction: "Rate yourself as your spouse might rate you."
