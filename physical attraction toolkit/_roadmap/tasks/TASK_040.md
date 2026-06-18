# TASK_040: Rewards & Celebrate — Reflection Prompts

**Phase**: PHASE_06 — Rewards, Progress & Polish
**Category**: UI Component
**Priority**: High
**Estimated Effort**: 2 hours
**Depends On**: TASK_016 (section shell), TASK_006 (physical_journal_entries)

---

## Description

Build the Rewards & Celebrate section reflection — the final lesson in the module, structured in three screens: key takeaways, a self-rating re-check, and reward planning. This section frames completing the module not as an ending but as a transition to intentional celebration and continued growth.

## Implementation Notes

**Section Placement**: Second-to-last section in the module home list (before the post-assessment and module completion). Unlocks when the Life Plan section is started.

**Screen 1 — Takeaway Reflection**:
Three prompts:
1. "What is your biggest takeaway from the Physical Attraction Toolkit?"
2. "How are you going to implement this takeaway in your daily life?"
3. "What do you want to START or STOP doing based on what you've learned?"

`section: 'recap'`, `prompt_key`: `recap_biggest_takeaway`, `recap_implement_takeaway`, `recap_start_stop`

Each as a separate paginated screen within the section shell.

**Screen 2 — Self-Rating Re-Check**:
Return to the same "how do you feel about yourself physically?" prompts from TASK_014, but frame them as a comparison:
1. "How do you feel about yourself physically NOW?" (vs. how you answered at the start)
2. "On a scale of 1–10, how would you rate your physical attraction?" → Slider (same as TASK_014 prompt 2)
3. "What habits do you want to create for your physical attraction going forward?"

Contextual reminder (collapsible): "At the start, you said: '[show user's TASK_014 response 1]'"
This creates a natural before/after moment even before the formal post-assessment.

`prompt_key`: `recap_feel_now`, `recap_attractiveness_now`, `recap_habits_going_forward`

**Screen 3 — Reward Planning**:
Three prompts:
1. "How are you going to reward yourself today?" (small, immediate reward)
2. "What is a larger reward you're working toward?" (milestone reward)
3. "Which category of rewards motivates you most?" → Single select: Social / Healthy / Tangible / Self-Care

After question 3: show a preview of the Rewards List filtered to their chosen category (from TASK_041) with a "See Full Rewards List →" CTA

`prompt_key`: `recap_todays_reward`, `recap_large_reward`, `recap_reward_category`

**AHA / TADA Shell**:
This section uses ContentSectionShell with:
- AHA: "What was your key insight from the Rewards & Celebrate section?"
- TADA: "My reward for completing this toolkit: ___" (pre-fill from Screen 3 responses)

**Completion**:
After AHA/TADA are saved: "You've completed the Rewards & Celebrate section! You're ready to take your post-assessment."
CTA: "Take My Post-Assessment →" → TASK_043

## UX & Content Notes

The self-rating re-check on Screen 2 is a preview of the before/after comparison. Seeing their own words from the beginning ("at the start, you said...") creates a moment of reflection that is more emotionally resonant than any metric. This micro-comparison is intentional and powerful.

Screen 3 question 1 ("reward yourself TODAY") is important — it creates an immediate, tangible action. Don't let the user leave this section with only a vague future plan. Today's reward is small, concrete, and immediate.

## Acceptance Criteria

- [ ] All 9 prompts across 3 screens display in correct order
- [ ] Screen 2 shows the user's TASK_014 response 1 as a collapsible reference
- [ ] Screen 2 slider (1–10) saves to `recap_attractiveness_now` prompt key
- [ ] Screen 3 reward category selection (single select 4 options) saves correctly
- [ ] Category selection shows filtered rewards preview from TASK_041 data
- [ ] AHA/TADA captures work within ContentSectionShell
- [ ] Section completion triggers "Take Post-Assessment" CTA

## Source Reference

Workbook: "Rewards and Celebrate" section — all 9 reflection questions across 3 groups. Transcript: "Lesson 10 - Physical Attraction Recap.txt" — "Take that PIES assessment again and see how your numbers changed."
