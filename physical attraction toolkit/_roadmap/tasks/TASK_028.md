# TASK_028: Daily PIES Bites Check-In UI

**Phase**: PHASE_04 — Daily Habit & Streak System
**Category**: UI Component
**Priority**: Critical
**Estimated Effort**: 4–5 hours
**Depends On**: TASK_006 (daily_pies_bites table), TASK_008 (design system), TASK_031 (streak counter)

---

## Description

Build the core daily engagement screen — the Daily PIES Bites check-in. This is the single most important screen for user retention. It must be completable in under 60 seconds and feel like a small daily celebration, not a form. The Cue → Routine → Reward loop is built into the design.

## Implementation Notes

**The 7 PIES Bites** (exact names from workbook):
1. 🫁 1 Minute of Breathing
2. 🥗 2 Healthy Meals
3. 🌟 3 Good Things (gratitude)
4. 💕 5 Minutes with a Loved One
5. 😴 7 Hours of Sleep
6. 🚶 10 Minutes of Walking
7. ✨ 1 New Thing

**First-Time Setup** (shown once):
- Headline: "Choose your 3 Daily PIES Bites"
- Body: "The workbook recommends starting with 3 habits. Choose the 3 that feel most doable for you right now. You can change these anytime."
- Checklist of all 7, select exactly 3 (enforce min/max)
- "Start with these 3 →"
- Saves user's selections to `user_profiles` or a separate `pies_bites_preferences` field
- Their 3 chosen bites get a visual "your default" indicator going forward

**Daily Check-In Screen** (recurring):

**Header area**:
- Streak counter (flame icon + number) — large, prominent
- "Today: [Day name], [Date]"
- If already checked in: "✓ Checked in today!" green header

**Bites List**:
- All 7 items rendered as large tappable rows (full-width)
- Row layout: large icon (left) + bite name + number (e.g., "7 Hours of Sleep") + checkbox (right)
- Minimum row height: 60px for easy tapping
- User's 3 chosen defaults: shown with a subtle teal tint background to highlight their personal set
- Tap to check: checkbox fills teal, row gets a soft green success animation (scale + fade in)
- Tap again: unchecks (allows correction)
- All 7 are always tappable — not just the user's 3 defaults

**Special Bite — "3 Good Things" (Gratitude)**:
- When user taps this bite, it expands inline:
  - Three text inputs: "Good thing 1:", "Good thing 2:", "Good thing 3:"
  - These are optional (user can check the bite without filling in text, but encourage it)
  - Text saves to `daily_pies_bites.three_good_things` as JSON: `["Had a great coffee", "Sunny morning", "Spouse made me laugh"]`

**"How are you feeling today?"** (optional, shown after at least 1 bite is checked):
- Single-line text input (appears at bottom, doesn't interrupt the checklist)
- Placeholder: "energy, mood, body — anything on your mind..."
- Saves to `daily_pies_bites.how_i_feel`

**Submit Button**:
- Label: "Log Check-In" (changes to "✓ Logged!" after submit)
- Enabled as soon as 1 bite is checked (don't require all 3)
- On submit:
  1. Saves to `daily_pies_bites` table
  2. Calls streak update function
  3. Shows celebration animation (confetti burst, streak increments with a +1 animation)
  4. Displays a rotating motivational message

**Post-Submit State**:
- All 7 checkboxes remain visible (checked items stay checked, grayed out)
- Streak counter shows new value with animation
- Motivational message (rotating, from transcript content):
  - "One day at a time. You're showing up."
  - "Fearlessly and wonderfully made — keep going."
  - "Your best self is being built, one check-in at a time."
  - "Small habits. Big change. Keep it up."

**Cue → Routine → Reward**:
- Cue: Push notification deep-links here
- Routine: Tap completed bites (under 60 seconds of interaction)
- Reward: Streak counter animation, confetti, motivational message

## UX & Content Notes

The 7 PIES Bites are directly from the workbook. The numbers (1 minute, 2 meals, 3 good things, 5 minutes, 7 hours, 10 minutes, 1 new thing) are intentional — each is a specific, achievable micro-commitment. The increasing numbers create a sense of cadence without feeling like a ladder of difficulty.

"1 New Thing" is the most open-ended. The app can hint at this: "Try a new food, take a different route, learn one fact, say something you've never said before." Display this hint on hover/tap-and-hold.

## Acceptance Criteria

- [ ] First-time setup flow lets user choose exactly 3 default bites
- [ ] All 7 bites render as full-width tappable rows with icons
- [ ] User's 3 defaults have visual distinction (teal tint background)
- [ ] "3 Good Things" bite expands with 3 inline text inputs
- [ ] Tapping a bite toggles the checkbox with success animation
- [ ] "How are you feeling today?" input appears after first check
- [ ] Submit saves all checked bites + feel note to `daily_pies_bites` for today's date
- [ ] Post-submit shows streak animation + motivational message
- [ ] Same-day re-submit UPSERTs correctly (does not create duplicate)
- [ ] Already-checked-in state shows on return visits today

## Source Reference

Workbook: Daily PIES Bites section (7-item list with specific numbers). The workbook explicitly says: "Choose 3 of these to add to your Habit Tracker."
