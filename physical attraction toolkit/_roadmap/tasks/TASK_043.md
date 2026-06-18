# TASK_043: Post-Assessment (Post-Test)

**Phase**: PHASE_06 — Rewards, Progress & Polish
**Category**: UX Flow
**Priority**: Critical
**Estimated Effort**: 1.5 hours
**Depends On**: TASK_011 (assessment UI component — reuse it), TASK_040 (Rewards & Celebrate — this unlocks post-assessment)

---

## Description

Implement the post-assessment flow — the same 10-question self-rating taken at the start, now retaken after completing the module. The moment of comparison (TASK_044) is the emotional climax of the entire Physical module. This task configures and sequences the post-assessment correctly.

## Implementation Notes

**Access Gate**:
- Post-assessment is NOT accessible until:
  - All content sections are at least "started" (at least 1 prompt answered in each)
  - The Rewards & Celebrate section (TASK_040) is complete
- If user tries to access it before: "Complete all sections and the Rewards & Celebrate section first."

**Triggering the Post-Assessment**:
- CTA appears at the bottom of the Rewards & Celebrate section (TASK_040): "Take My Post-Assessment →"
- Also shown on Module Home screen when gate conditions are met
- Deep link: `/physical/assessment/post`

**Introduction Screen** (before the 10 questions):
- Title: "Post-Assessment — See Your Growth"
- Body: "You took this same assessment at the beginning of your journey. Now it's time to see how far you've come. Answer each question as honestly as you can — with fresh eyes."
- Quote from Lesson 10 transcript: "Take that PIES assessment again and see how your numbers changed."
- Note: "Don't look at your original answers yet. Answer based on how you feel about yourself today."
- CTA: "Begin →"

**Assessment Component**:
- Reuse the `PhysicalAssessmentUI` component from TASK_011
- Pass prop: `assessmentType: 'post'`
- The component shows "Post-Assessment — Lesson Complete" in the header instead of "Pre-Assessment"
- Same 10 questions, same slider UI, same running total display
- All UX is identical to the pre-assessment except the framing text

**On Completion**:
- Save to `physical_assessments` with `assessment_type: 'post'`
- Immediately navigate to Before/After Comparison screen (TASK_044)
- No intermediate result screen — go directly to comparison

**Edge Cases**:
- If user already has a post-assessment: show existing result + "Retake?" option
  - Retake creates a new record (don't overwrite; preserve history)
  - For comparison in TASK_044: use most recent pre and most recent post
- If user has no pre-assessment (somehow): show pre-assessment first, then post

## UX & Content Notes

The transition from post-assessment submission to the comparison screen (TASK_044) should feel like a reveal. Consider a brief 1–2 second transition screen ("Calculating your growth...") with a subtle animation before showing the before/after numbers. This creates a moment of anticipation.

The "don't look at your original answers" note is important — some users will have their original answers in memory, but the reminder reinforces honest reflection.

## Acceptance Criteria

- [ ] Post-assessment is blocked until all content sections started + Rewards section complete
- [ ] Introduction screen shows correct transcript quote and "fresh eyes" framing
- [ ] Assessment component reuses TASK_011 with `assessmentType: 'post'` prop
- [ ] Post-assessment saves to `physical_assessments` with `assessment_type: 'post'`
- [ ] Navigates directly to comparison screen (TASK_044) on submit
- [ ] Existing post-assessment shows result + "Retake?" option
- [ ] Retake creates new record rather than overwriting

## Source Reference

Workbook: Physical Self-Assessment (same 10 questions). Transcript: "Welcome to the Course.txt" — "Take the post-test after you've watched all the videos and completed the workbook." Transcript: "Lesson 10" — "Take that PIES assessment again."
