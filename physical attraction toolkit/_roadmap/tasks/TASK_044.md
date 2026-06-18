# TASK_044: Before/After Assessment Comparison Screen

**Phase**: PHASE_06 — Rewards, Progress & Polish
**Category**: UI Component
**Priority**: Critical
**Estimated Effort**: 3–4 hours
**Depends On**: TASK_043 (post-assessment), TASK_012 (pre-assessment data)

---

## Description

Build the emotional payoff screen — the before/after comparison of the user's Physical Self-Assessment scores. This is the single most powerful moment of measured growth in the module. Every design decision must serve the goal of making the user FEEL their progress, not just see numbers.

## Implementation Notes

**Data Loading**:
```typescript
const preAssessment = await pb.collection('physical_assessments')
  .getFirstListItem(`user="${userId}" && assessment_type="pre"`, { sort: '+taken_at' })

const postAssessment = await pb.collection('physical_assessments')
  .getFirstListItem(`user="${userId}" && assessment_type="post"`, { sort: '-taken_at' })
```

**Screen Layout**:

**Hero Section** (full-width, above the fold):
- Two large score circles side by side:
  - Left: "Where You Started" / pre-score / 100 circle (gray ring)
  - Right: "Where You Are Now" / post-score / 100 circle (teal ring)
- Between them: large delta: "+12" in green (if positive) or "Same" (if no change) or "-2" in gray (neutral, non-judgmental)
- Positive delta: show a subtle celebration (animated confetti or pulsing teal glow)

**Delta Message** (personalized, below hero):
- +20 or more: "Remarkable growth. You put in the work and it shows."
- +10 to +19: "Real, measurable progress. That's what this toolkit is built for."
- +1 to +9: "Growth is growth. Every point represents real change in how you see yourself."
- 0: "Your self-awareness may have deepened more than your score reflects. That's growth too."
- Negative: "Your honesty today may be different than your honesty then — and that's insight in itself. Your awareness grew."

**Never show**:
- Red color for any score
- Percentage labels like "below average" or "poor"
- Comparison to other users

**Question-by-Question Breakdown** (below hero):
- Each of the 10 questions as a row:
  - Question name (abbreviated)
  - Pre score: gray bar
  - Post score: teal bar
  - Change: +N in green, -N in gray, = in light gray
- Sort by: most improved first (default), or original order (toggle)
- "Most improved" question gets a subtle ⭐ badge

**Highlight Box** (below question list):
- "Your biggest growth areas:"
- List the top 3 most improved questions by name
- Or if no improvement: "Every journey starts somewhere. Your awareness is your foundation."

**"Your Journey" Summary** (final section):
- Days since you started: "You've been on this journey for X days"
- Sections completed: "X of 12 sections completed"
- Check-in consistency: "You checked in X of the last 30 days"
- Total habits tracked: "X habits in your Habit Tracker"

**CTA**:
- "Continue to Module Completion →" → TASK_045 celebration screen

**Share**:
- Optional "Share My Progress" button
- Shares delta message and score improvement as text (no sensitive data in share)
- Example share text: "I just completed the Your Best Self Physical Attraction Toolkit and grew +12 points on my self-assessment. Working on yourself works. 🔥"

## UX & Content Notes

Users who score LOWER on the post-assessment than the pre-assessment are not failures — they may have become more honest, or they may have had a harder period. The messaging MUST be non-judgmental regardless of delta. A negative delta is not a bad outcome and must never be framed that way.

The two-circle hero layout is deliberately designed to feel like a "before and after" reveal — the visual impact of seeing the two scores side by side is emotionally resonant in a way that a single number cannot be.

## Acceptance Criteria

- [ ] Pre and post scores display side by side in matching circle components
- [ ] Delta is calculated correctly and displayed with appropriate color/copy
- [ ] Positive delta ≥20: shows celebration animation
- [ ] Negative delta: non-judgmental gray delta with "honesty insight" copy
- [ ] Question-by-question breakdown shows all 10 questions with pre/post bars
- [ ] Top 3 most improved questions shown in highlight box
- [ ] Negative-delta questions show in gray, never red
- [ ] "Your Journey" summary shows accurate stats
- [ ] "Continue to Module Completion" CTA navigates to TASK_045
- [ ] Share button uses native share with achievement text (no sensitive data)

## Source Reference

Workbook: Physical Self-Assessment (pre and post). Transcript: "Welcome to the Course.txt" — "Compare your pre and post scores." Transcript: "Lesson 10" — "See how your numbers changed."
