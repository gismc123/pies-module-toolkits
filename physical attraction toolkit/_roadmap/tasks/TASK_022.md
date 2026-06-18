# TASK_022: Style — Primp, Posture, Posh Assessment

**Phase**: PHASE_03 — Core Content Sections
**Category**: UI Component
**Priority**: Medium
**Estimated Effort**: 2 hours
**Depends On**: TASK_016 (section shell), TASK_006 (journal table)

---

## Description

Build the Style section reflection — three prompts covering the workbook's Primp / Posture / Posh framework. The Style section is about confidence and self-presentation, not appearance competition. No photos, no comparisons.

## Implementation Notes

**Framework Introduction** (shown before prompts):
Three category cards presented as an intro:
- **Primp**: "Personal grooming and presentation — how you prepare and care for your physical appearance"
- **Posture**: "How you carry yourself — the physical confidence your body communicates"
- **Posh**: "How you dress — not expensive, but intentional and well-fitted to your body and life"

Each card: icon + category name + 1-sentence description. Swipeable carousel or stacked cards.

**Prompts** (from workbook Style section):
1. "How do you feel about your style and posture?"
2. "Which of these areas are you doing well in: primp, posture, posh? Which do you need to work on?"
3. "What are you going to do to feel more confident in how you look and present yourself to others?"

**Data Keys** (`section: 'style'`):
- `prompt_key: 'style_feel_about'`
- `prompt_key: 'style_strengths_gaps'`
- `prompt_key: 'style_action_plan'`

**Prompt 2 — Strengths & Gaps** (special layout):
Two side-by-side chip panels:
- Left: "Doing well:" — checkboxes for Primp / Posture / Posh
- Right: "Need to work on:" — same three checkboxes
- User can check the same item in both panels (e.g., "I'm decent at Primp but want to improve")
- Plus the open text area for elaboration

**Prompt 3 — Action Plan**:
Text area + suggestion chips (style-specific):
- "Get a haircut / new style"
- "Buy one well-fitted outfit"
- "Practice standing with shoulders back"
- "Ask my spouse what they find attractive in style"
- "Declutter my closet"

**TADA for this section**: Default suggestion "One style change I'll make this week: ___"

**No Photo Features**: Privacy-first — no before/after photo uploads, no camera access. Style reflection is entirely text-based.

**AHA/TADA Shell**: Single step within ContentSectionShell.

## UX & Content Notes

"Posture" is the single highest-leverage item in the Style section for most people — it costs nothing and improves perceived attractiveness immediately. The section can gently note this: "Posture is free — and it has an instant effect on how attractive you feel and appear."

"Posh" does NOT mean expensive. This must be stated clearly in the intro card. "Posh means intentional — clothes that fit, that you feel good in, that match the person you're becoming."

## Acceptance Criteria

- [ ] Primp/Posture/Posh intro cards display before prompts
- [ ] Prompt 2 includes side-by-side "doing well" vs. "need to work on" selectors for all 3 categories
- [ ] All 3 prompts save to `section: 'style'` with correct `prompt_key` values
- [ ] No camera access or photo upload features anywhere in this section
- [ ] TADA captures correctly within ContentSectionShell

## Source Reference

Workbook: Style section — "Primp, Posture, Posh" framework + 3 reflection questions.
