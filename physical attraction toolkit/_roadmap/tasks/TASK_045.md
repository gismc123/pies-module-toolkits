# TASK_045: Module Completion Celebration Screen

**Phase**: PHASE_06 — Rewards, Progress & Polish
**Category**: UX Flow
**Priority**: High
**Estimated Effort**: 2–3 hours
**Depends On**: TASK_044 (before/after comparison), TASK_042 (final milestone reward)

---

## Description

Build the module completion celebration screen — the final screen of the Physical Attraction Toolkit. It celebrates what the user accomplished, summarizes their journey, bridges to the next PIES module, and fires the final milestone reward prompt. Tone: warm, proud, forward-looking.

## Implementation Notes

**Completion Conditions** (check before showing):
- All content sections complete (`sections_completed` jsonb contains all section keys)
- Post-assessment submitted (`physical_assessments` has a 'post' row)
- Rewards & Celebrate section complete

**Entry**: Navigated to automatically from TASK_044's "Continue to Module Completion" CTA

**Screen Flow**:

**Section 1 — Confetti Reveal**:
- Full-screen confetti animation (5 seconds, then subsides)
- Centered text appears: "🎉 You Did It!"
- Sub-text: "Physical Attraction Toolkit — Complete"
- User's name if available: "Congratulations, [first name]!"

**Section 2 — What You Accomplished** (scrollable, appears after confetti):
- Headline: "Here's what you built:"
- Stat cards (horizontal scroll):
  - 📅 "Started: [date started]" / "Completed: [date]"
  - 🔥 "Best Streak: X days"
  - ✅ "Sections Completed: 12 of 12"
  - 📓 "Journal Entries: X"
  - 💪 "Habits Tracked: X"
  - 📊 "Assessment Growth: +X points"
- Visual: the completed monthly habit tracker grid(s) shown as a mini thumbnail

**Section 3 — Course Quote**:
Large typography block:
> "Working on your PIES is a lifelong journey."
> — Physical Attraction Toolkit

Below: "This isn't the end. This is where your journey becomes a daily practice."

**Section 4 — Your Life Plan** (brief):
- Show the user's commit statement from TASK_037 as a styled card
- "Remember what you committed to:"
- The commitment statement in teal bordered box
- "View Your Full Life Plan →" link

**Section 5 — Bridge to Next Module**:
- Headline: "Ready for what's next?"
- Body from Lesson 10 transcript: "The next toolkit focuses on Intellectual Attraction — what draws your spouse to your mind, your creativity, your curiosity."
- Locked module preview card:
  - Title: "Intellectual Attraction Toolkit"
  - Lock icon + "Coming Soon" label
  - Brief teaser: "Curiosity is attractive. Build yours."
- "Notify Me When It's Ready" → saves interest flag (email notification when available)

**Section 6 — Stay with Physical**:
- Body: "Your Physical module is always here. Come back to your habits, your journal, your check-ins."
- "Return to Physical Attraction →" link → navigates to Module Home

**Final Milestone Modal** (TASK_042):
- After the screen loads: fire the "Module Completion" milestone modal
- The highest-tier reward prompt: "You've completed the Physical Attraction Toolkit! This deserves a real celebration. Go big on a reward."
- Category: All (user chooses from full Rewards List)

**Mark Module Complete**:
- Update `user_module_progress.completed_at = now()` for physical module

## UX & Content Notes

The transition from the before/after comparison (which may have been emotionally charged) to this celebration screen needs to feel like a breath — a moment of exhale and pride. The confetti should be joyful but not overwhelming.

"You Did It" needs to feel personal, not corporate. If we have the user's display name, use it. The entire screen must feel like a human congratulations, not a product notification.

The bridge to Intellectual Attraction is important: it sets up the next module without creating pressure. "When you're ready" gives the user agency.

## Acceptance Criteria

- [ ] Screen only accessible when all completion conditions are met
- [ ] Confetti animation plays for 5 seconds on load
- [ ] Stat cards show accurate data (streak, sections, journal entries, assessment growth)
- [ ] Course quote displays with correct text from transcript
- [ ] Commit statement card shows user's actual commitment from TASK_037
- [ ] Intellectual module preview is locked with "Coming Soon" label
- [ ] "Notify Me When It's Ready" saves a flag for future notification
- [ ] "Return to Physical Attraction" navigates to Module Home
- [ ] Final milestone modal (TASK_042) fires after screen loads
- [ ] `user_module_progress.completed_at` is set

## Source Reference

Transcript: "Lesson 10 - Physical Attraction Recap.txt" — "working on your PIES is a lifelong journey," "next module is Intellectual Attraction," "Your Best Self collection."
