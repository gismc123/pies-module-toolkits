# TASK_025: Breath — Guided Breathing Exercise UI

**Phase**: PHASE_03 — Core Content Sections
**Category**: UI Component
**Priority**: High
**Estimated Effort**: 3 hours
**Depends On**: TASK_016 (section shell), TASK_030 (habit management)

---

## Description

Build the guided breathing exercise screen with a visual animation, configurable rounds, and post-exercise reflection prompts. The exercise is simple: 4 seconds inhale, 4-second hold, 6-second exhale. The TADA connects to the "1 Minute of Breathing" Daily PIES Bites item.

## Implementation Notes

**Breathing Animation**:
- Central circle that expands and contracts
- States and timings:
  1. INHALE (4s): circle expands from base to full size, teal fill
  2. HOLD (4s): circle stays full size, color shifts to slightly lighter teal, pulses gently
  3. EXHALE (6s): circle contracts back to base size, fade
  4. PAUSE (1s): brief rest before next inhale
- Total cycle: ~15 seconds per round
- Default: 5 rounds (~75 seconds total)
- Text overlay in center of circle: "Inhale" / "Hold" / "Exhale" (changes per phase)
- Countdown seconds shown below circle: "4... 3... 2... 1..."

**Controls**:
- Below animation: round counter "Round 2 of 5"
- "+ 5 More Rounds" button appears when user is on round 4 (extends session)
- "Pause" button (pauses the cycle, shows "Resume")
- "End Early" link (allows stopping and going to reflection — no penalty)

**Round Settings** (shown before starting):
- Small selector: "5 rounds (~75 seconds)" / "10 rounds (~2.5 minutes)"
- Default: 5 rounds
- This appears on a pre-exercise screen along with brief instructions

**Pre-Exercise Screen**:
- Title: "Guided Breathing"
- Body: "Check in with your breath right now. Is it deep and full, or short and choppy?"
- Instructions: "Follow the circle. Inhale as it grows. Hold when it pauses. Exhale as it shrinks."
- "How many rounds?" selector
- CTA: "Begin →"

**On Completion**:
- Brief: "How do you feel?" — a moment of transition before jumping to reflection

**Reflection Prompts** (post-exercise, from workbook):
1. "Are you mindful of your breath on a daily basis?" (Yes / Sometimes / Rarely — segmented selector + optional text)
2. "Before this exercise, was your breath deep and full or short and choppy?" (text area)
3. "How did you feel after the guided breathing exercise?" (text area)

**Data Keys** (`section: 'breath'`):
- `prompt_key: 'breath_mindfulness'`
- `prompt_key: 'breath_before_quality'`
- `prompt_key: 'breath_after_feel'`

**TADA — Habit Tracker Integration**:
- TADA suggestion: "1 minute of breathing each morning"
- This maps to the "1 Minute of Breathing" Daily PIES Bites item
- One-tap to add to Habit Tracker

**Animation Technical Notes**:
- Use CSS animations or Framer Motion for the circle scaling
- Use a React `useEffect` timer loop, not `setInterval` in a class (prevents leaks)
- Ensure animation is accessible: add `prefers-reduced-motion` media query support (reduce to simple text state changes if motion is reduced)

## UX & Content Notes

The breathing animation should be calm and unhurried. The circle should move slowly and smoothly — not snap or jump. Think of meditation app aesthetics (Calm, Headspace), but simpler and more grounded.

The "short and choppy" vs. "deep and full" language comes directly from the transcript. The instructor uses these exact words to describe how most stressed people breathe — short, shallow chest breathing. The exercise teaches users to notice the difference.

## Acceptance Criteria

- [ ] Breathing animation cycles correctly: 4s inhale → 4s hold → 6s exhale
- [ ] Text overlay ("Inhale" / "Hold" / "Exhale") changes with each phase
- [ ] Round counter increments correctly
- [ ] "End Early" stops animation and proceeds to reflection
- [ ] "+ 5 More Rounds" extends session correctly
- [ ] `prefers-reduced-motion` reduces animation to text-only mode
- [ ] All 3 reflection prompts save to correct `section: 'breath'` keys
- [ ] "1 minute of breathing" habit adds to Habit Tracker on tap

## Source Reference

Workbook: Breath section — guided breathing activity and 3 reflection questions. Lesson transcript on breath awareness.
