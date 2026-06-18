# TASK_020: Movement & Fitness — Activity Assessment

**Phase**: PHASE_03 — Core Content Sections
**Category**: UI Component
**Priority**: High
**Estimated Effort**: 2 hours
**Depends On**: TASK_016 (section shell), TASK_006 (journal table)

---

## Description

Build the Movement & Fitness section's opening reflection. Three exploratory prompts help the user take honest stock of their current activity level and identify what kinds of movement actually bring them joy — framing exercise as discovery, not obligation.

## Implementation Notes

**Prompts** (from workbook Movement section):
1. "How are you currently moving and exercising throughout your day?"
2. "What types of movement or exercise do you enjoy doing?"
3. "What movement would you like to do more of?"

**Data Keys** (`section: 'movement'`):
- `prompt_key: 'mv_current_movement'`
- `prompt_key: 'mv_enjoy_movement'`
- `prompt_key: 'mv_want_more_of'`

**Layout**: Paginated (one prompt per screen) within ContentSectionShell, step 1 of 2 (step 2 = TASK_021 workout plan builder).

**Per-Prompt Design**:
- Prompt text in large, easy-to-read typography
- TextArea: auto-grow, minimum 4 lines
- Placeholder text for prompt 2: "Walking, swimming, dancing, yoga, lifting, cycling..." (normalizes all forms of movement)
- No placeholder text for prompts 1 and 3 (those should be blank — don't suggest answers)

**Tone Requirements**:
- No mention of weight loss, calorie burn, or fitness goals
- No "workout routine" language — frame as "movement" and "things you enjoy"
- Prompt 2 includes the note: "Movement can be anything — cleaning the house counts if it raises your heart rate."
- Prompt 3 includes the note: "No idea is too small. '5 more minutes of walking' is a completely valid answer."

**Section Framing Text** (shown before prompt 1):
> "Physical attraction starts with how you FEEL in your body — and nothing affects that more than movement. Let's start by understanding where you are."

**Auto-save** on each keystroke (debounced, same pattern as other journals).

## UX & Content Notes

Many users completing this toolkit have complicated histories with exercise — past failures, gym anxiety, or injury. The framing must be exploratory and non-prescriptive. Prompt 2 specifically invites non-gym movement to lower barriers.

The "movement" vs. "exercise" word choice is intentional. "Exercise" carries baggage for many people. The workbook uses "movement" predominantly — follow that lead.

## Acceptance Criteria

- [ ] All 3 prompts display in order with exact workbook framing
- [ ] Prompt 2 placeholder text normalizes non-gym movement
- [ ] Responses save to `section: 'movement'` with correct `prompt_key` values
- [ ] "This is only for your eyes" label present on each prompt
- [ ] Auto-save works correctly
- [ ] Section renders inside ContentSectionShell as step 1 of 2

## Source Reference

Workbook: Movement & Fitness section — opening reflection questions. Lesson 1 transcript: "feel in your body" philosophy extends to movement choices.
