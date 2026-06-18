# TASK_024: Stress — Digital Detox Challenge

**Phase**: PHASE_03 — Core Content Sections
**Category**: UX Flow
**Priority**: Medium
**Estimated Effort**: 2 hours
**Depends On**: TASK_023 (stress MACRO section)

---

## Description

Build the Digital Detox mini-challenge — a 30-minute screen-free timer that directly references the workbook's stress section activity. The user starts the timer, puts down the app, and returns to reflect on the experience. The irony of using a phone app to do this is acknowledged with light, self-aware humor.

## Implementation Notes

**Challenge Introduction Screen**:
- Headline: "The 30-Minute Digital Detox Challenge"
- Body: "The workbook asks: Can you go 30 minutes without your phone or a screen? We know — you're on your phone right now. That's okay. Start the timer, set the phone face-down, and come back in 30 minutes."
- Light humor note: "Yes, we're aware of the irony. A phone app asking you to put down your phone. But you're here, so let's use this moment."
- CTA: "Start My 30 Minutes →"

**Timer Screen**:
- Large countdown timer: 30:00 → 0:00
- Format: MM:SS, large typography
- Simple progress ring around the time (fills as time completes)
- Below timer: "Put the phone down. We'll be here when you return."
- Small: "Skip" link (for users who've already done this or are in a situation where they can't)
- No audio alerts mid-timer (they put the phone down — silent experience)
- Timer continues if app is backgrounded (use Web Workers or Page Visibility API)
- Completion: vibration + sound + notification when 30 minutes completes

**On Timer Complete (or Skip)**:
- "Welcome back!" heading
- Transition to reflection prompts (same screen, smooth scroll or next step)

**Reflection Prompts** (from workbook):
1. "Was it difficult to go 30 minutes without your phone or a screen?"
   - Slider: 1 (Very Easy) to 10 (Extremely Difficult)
2. "What emotions or feelings might you be trying to avoid by turning to technology?"
   - TextArea

**Data Keys** (`section: 'stress'`):
- `prompt_key: 'detox_difficulty_rating'` — save the slider value (1–10)
- `prompt_key: 'detox_avoiding_feelings'` — save the text response
- Also update `stress_inventory.digital_detox_completed = true` and `digital_detox_completed_at = now()`

**Section Completion**:
- This is step 2 of 2 in the Stress section
- AHA/TADA shell appears after the reflection prompts
- TADA suggestion: "30 minutes of screen-free time each day" → one-tap add to Habit Tracker

**Technical Note — Timer Background**:
- Use the Page Visibility API to track when the page is hidden
- Store timer start time in localStorage, not just React state
- On return: calculate elapsed time from stored start timestamp
- Handle case where user is gone > 30 min: show "It's been over 30 minutes — nice work extending the challenge!"

## UX & Content Notes

The self-aware humor about the irony (phone app → put down your phone) is essential. Without acknowledging it, the screen feels tone-deaf. With it, the screen becomes endearing and earns trust.

Prompt 2 ("what feelings are you avoiding?") is psychologically rich — many people use screens to numb anxiety, loneliness, or marital tension. The app holds space for this honestly without pushing the user toward any specific interpretation.

## Acceptance Criteria

- [ ] Intro screen acknowledges the irony with appropriate light humor
- [ ] Timer counts down from 30:00, visible countdown display
- [ ] Timer continues when app is backgrounded (localStorage-backed)
- [ ] Vibration/notification fires on timer completion
- [ ] Skip option available (does not save detox as "failed")
- [ ] Both reflection prompts appear after timer completes or is skipped
- [ ] Slider (1–10 difficulty) and text area both save to correct `prompt_key` values
- [ ] `stress_inventory.digital_detox_completed` updates to `true` on completion

## Source Reference

Workbook: Stress section — "Digital Detox" prompt ("Was it difficult to go 30 minutes without your phone?") and "What emotions might you be avoiding?" reflection.
