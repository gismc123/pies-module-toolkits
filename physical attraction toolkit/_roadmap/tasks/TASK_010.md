# TASK_010: Welcome / Onboarding Flow Screens

**Phase**: PHASE_02 — Onboarding & Assessment
**Category**: UX Flow
**Priority**: Critical
**Estimated Effort**: 3–4 hours
**Depends On**: TASK_007 (app shell), TASK_008 (design system), TASK_002 (auth)

---

## Description

Build the 4-screen welcome/onboarding flow shown to first-time users of the Physical Attraction Toolkit. This flow sets expectations, introduces the "FEEL not LOOK" philosophy, explains how the module works, and gates the user into taking the pre-assessment before accessing any content.

## Implementation Notes

**Gate Logic**:
- Check `user_profiles.onboarding_complete` on every app open
- If `false` → show onboarding flow (cannot be skipped)
- If `true` → navigate directly to Physical module home screen
- Set `onboarding_complete = true` after user completes the pre-assessment (not at end of this flow — at end of TASK_012)

**Screen 1 — Welcome**:
- Large headline: "Welcome to Your Best Self"
- Sub-headline: "Physical Attraction Toolkit"
- Body text: "This isn't about how you look. It's about how you FEEL in your body — and becoming the person your spouse is attracted to, starting from the inside out."
- Illustration or icon: body/leaf/wellness icon in teal
- CTA: "Let's Begin →"

**Screen 2 — How This Works**:
- Headline: "Your journey, your pace"
- Three feature callouts (icon + text):
  1. 🔥 "AHA Moments — Key insights from each lesson you'll capture for yourself"
  2. ✅ "TADA Actions — Specific steps you commit to after each section"
  3. 📅 "Daily PIES Bites — 7 micro-habits that take under 2 minutes a day"
- Body: "Work through each section at your own pace. There's no timer, no grade, no judgment."
- CTA: "Got it →"

**Screen 3 — The Assessment**:
- Headline: "First: Take Your Baseline"
- Body: "Before you start, we need to know where you are right now. You'll answer 10 quick questions rating yourself. There's no wrong answer — this is just your starting point."
- Important note: "You'll take this same assessment again at the END of the course to see how much you've grown. Save your honest answers now so the comparison means something."
- Quote box: "Nearly everyone scores lower than they wish. That's completely normal. This is where you START." (teal bordered callout)
- CTA: "Take the Assessment →"

**Screen 4 — Notifications** (optional, shown before assessment):
- Headline: "Stay accountable with daily reminders"
- Body: "We'll send you a daily nudge to check in. You can change the time or turn this off anytime."
- Time picker: default 8:00 AM
- CTA: "Allow Notifications" → requests push permission → saves to `user_profiles.preferred_check_in_time`
- Secondary: "Maybe Later" → skip without requesting permission
- Saves `notifications_enabled: false` if skipped

**Navigation**:
- No back button on Screen 1
- Back navigation allowed on Screens 2–4
- Progress indicator: 4 dots at bottom, active dot in teal
- No "skip" button — this flow is required

**Animation**: Simple slide-in from right between screens. Nothing complex.

## UX & Content Notes

Tone: warm, calm, welcoming. The user is entering emotionally vulnerable territory (marriage struggles). Nothing should feel high-pressure or clinical. The "This is where you START" framing must land clearly — the pre-assessment score is not a judgment.

Avoid using "course" language in the onboarding — say "toolkit" or "journey."

## Acceptance Criteria

- [ ] Flow appears exactly once per user (gated by `onboarding_complete` flag)
- [ ] Returning users bypass onboarding entirely
- [ ] Progress dots at bottom update per screen
- [ ] "Allow Notifications" screen requests permission correctly on mobile
- [ ] Notification time is saved to `user_profiles.preferred_check_in_time`
- [ ] "Maybe Later" sets `notifications_enabled = false` without requesting permission
- [ ] Flow transitions smoothly to the Assessment screen (TASK_011)

## Source Reference

Workbook: Introduction and Welcome sections. Transcript: "Welcome to the Course.txt" — pre-test framing, "AHA" and "TADA" terminology definitions.
