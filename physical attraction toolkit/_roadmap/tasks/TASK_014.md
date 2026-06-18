# TASK_014: Physical Attraction Baseline Reflection

**Phase**: PHASE_02 — Onboarding & Assessment
**Category**: UI Component
**Priority**: High
**Estimated Effort**: 2–3 hours
**Depends On**: TASK_006 (physical_journal_entries table), TASK_013 (intro journal pattern established)

---

## Description

Build the Physical Attraction section's foundational reflection — the "feel-first" journaling exercise that establishes the user's embodied self-awareness before diving into content. This is distinct from the Introduction Journal: it focuses specifically on the body, physical feelings, and the user's relationship with how they feel (not look).

## Implementation Notes

**Pre-Reflection Activity — Body Scan**:
Before the prompts appear, guide the user through a brief body scan:
- Screen: "Let's start with a body check-in."
- Instructions: "Find a comfortable position. Close your eyes if you can. Slowly scan your body from the top of your head to the tips of your toes. Notice any areas of tension, tightness, or discomfort — without judgment."
- 30-second timer (optional, user can skip) with a calm progress bar
- After: "Now open your eyes. Let's reflect." → proceed to prompts

**Prompts** (from workbook, Lesson 1 / Physical Attraction section):
1. "How do you feel about yourself physically?"
2. "On a scale of 1–10, how physically attractive do you feel? Why?"
3. "Not thinking about your looks — how do you FEEL in your body?"
4. "List three things you love about your body."
5. "What is your ideal physical routine?"
6. "How do you want to FEEL?"

**Data Keys** (for `physical_journal_entries`):
- `section: 'body_awareness'`
- `prompt_key`: `ba_feel_physically`, `ba_attractiveness_rating`, `ba_feel_in_body`, `ba_love_about_body`, `ba_ideal_routine`, `ba_how_want_to_feel`

**Special Input — Prompt 2**:
- 1–10 slider for the rating (same Slider component as the assessment)
- Plus a TextArea below: "Why did you give yourself that rating?" (the "why" is the valuable part)
- Save both the numeric rating and the text explanation under the same `prompt_key` using JSON: `{"rating": 7, "explanation": "I feel..."}`

**Special Input — Prompt 4**:
- Three separate text inputs labeled "1.", "2.", "3."
- User must fill all three before continuing (this exercise requires specificity)
- The act of finding three positive things is therapeutic — don't let users skip it with "N/A"
- Gentle nudge if left blank: "Take a moment. Even small things count — a strong handshake, clear eyes, a warm smile."

**Prompt 3 — "FEEL in your body" emphasis**:
- Visually emphasize FEEL (bold or teal color) in the prompt text
- This is the core philosophical distinction of Lesson 1: physical attraction is about how you feel, not how you look
- Brief explanation below the prompt: "This might be energy, pain, stiffness, ease, vitality, heaviness — whatever is true for you right now."

**Completion**:
- After prompt 6: "Beautiful. This is your baseline — where you're starting from today."
- CTA: "Go to Physical Module Home →" → navigates to TASK_015

## UX & Content Notes

Prompt 4 ("List three things you love about your body") can be the most powerful exercise in the module for some users. Many people haven't done this since childhood, if ever. The gentle nudge if fields are left blank must be warm, not demanding. The app cannot force love — it can only create space for it.

Framing from Lesson 1 transcript: "fearlessly and wonderfully made." This phrase can appear as a quiet watermark or footer text on this section.

## Acceptance Criteria

- [ ] Body scan intro screen appears before the prompts
- [ ] Body scan timer is optional (user can skip forward)
- [ ] All 6 prompts display in order with exact workbook text
- [ ] Prompt 2 includes both a 1–10 slider and a "Why?" text area
- [ ] Prompt 4 has three numbered text inputs and nudges gently if left blank
- [ ] All responses save to `section: 'body_awareness'` with correct `prompt_key` values
- [ ] "This is only for your eyes" label appears on each prompt
- [ ] Section is accessible from module home for future editing

## Source Reference

Workbook: Physical Attraction section — 6 reflection questions. Transcript: "Lesson 1 - What is Physical Attraction.txt" — body scan exercise, "fearlessly and wonderfully made," "feel vs. look" framework.
