# TASK_012: Assessment Score Storage & Result Screen

**Phase**: PHASE_02 — Onboarding & Assessment
**Category**: Logic + UI Component
**Priority**: Critical
**Estimated Effort**: 2–3 hours
**Depends On**: TASK_011 (assessment UI), TASK_006 (physical_assessments table)

---

## Description

After the user completes the 10-question assessment, save their scores to PocketBase and display a result screen that celebrates their honesty without judgment and frames the score as a starting point, not a grade.

## Implementation Notes

**Save Logic**:
```typescript
async function saveAssessment(userId: string, scores: AssessmentScores, type: 'pre' | 'post') {
  const total = scores.q1 + scores.q2 + scores.q3 + scores.q4 + scores.q5 +
                scores.q6 + scores.q7 + scores.q8 + scores.q9 + scores.q10
  await pb.collection('physical_assessments').create({
    user: userId,
    assessment_type: type,
    q1_fitness: scores.q1,
    q2_facial: scores.q2,
    q3_hygiene: scores.q3,
    q4_eating: scores.q4,
    q5_posture: scores.q5,
    q6_dress: scores.q6,
    q7_manners: scores.q7,
    q8_weight: scores.q8,
    q9_healthy: scores.q9,
    q10_overall: scores.q10,
    total_score: total  // computed client-side (no generated columns in PocketBase)
  })
}
```

**After Save**:
- For `'pre'` assessment: navigate to result screen (this task)
- For `'post'` assessment: navigate to before/after comparison (TASK_044)

**Pre-Assessment Result Screen Layout**:

Section 1 — Score display:
- Large circular score display: "X / 100"
- Ring fills proportionally in teal (e.g., 68/100 = 68% ring fill)
- No grade letter, no color-coding based on score (e.g., no "red = bad")

Section 2 — Framing message:
- Fixed message regardless of score: "This is your starting point. Not your ceiling."
- Body: "Most people score between 50–75 on this assessment. Your score reflects where you are today — and that's exactly what this toolkit is designed to work with."
- Do NOT say "Good score!" or "You have room to improve" — neither frames the score correctly.

Section 3 — "Areas of Opportunity" (lowest 3 questions):
- List the 3 lowest-scored questions by name
- Label them: "Areas of Opportunity" (never "weaknesses" or "low scores")
- Show their score in a neutral way: "Eating habits — 6/10"
- Brief: "These are the areas where this toolkit will help the most."

Section 4 — What's next:
- "You'll retake this same assessment at the end of the toolkit. Then you'll be able to see exactly how much you've grown."
- CTA: "Start the Toolkit →"

**After CTA**:
- Set `user_profiles.onboarding_complete = true`
- Navigate to Physical module home screen (TASK_015)

**Edge Case**: If PocketBase save fails, show a retry option. Do not lose the user's scores.

## UX & Content Notes

The moment a user sees their score is emotionally charged. The app must catch them if the number feels low. The "Most people score 50–75" context-setting is important — it normalizes a "low" score immediately. This is one of the most critical UX moments in the entire module.

Never say: "Your score of 62 is below average." Never say: "You have significant room for improvement."

Do say: "Your score of 62 is your honest starting point — and honesty is the foundation of everything you're about to build."

## Acceptance Criteria

- [ ] Assessment scores are correctly saved to `physical_assessments` with `assessment_type: 'pre'`
- [ ] `total_score` matches the sum of all 10 questions
- [ ] Result screen shows the score as a circular ring (no grade/letter/color grading)
- [ ] "Areas of Opportunity" shows exactly the 3 lowest-scored questions
- [ ] Framing text is non-judgmental regardless of score value
- [ ] "Start the Toolkit →" sets `onboarding_complete = true` and navigates to Physical home
- [ ] PocketBase save error is caught and a retry option is shown

## Source Reference

Workbook: Physical Self-Assessment section. Transcript: "Welcome to the Course.txt" — pre-test/post-test comparison framing, "take the pre-test now."
