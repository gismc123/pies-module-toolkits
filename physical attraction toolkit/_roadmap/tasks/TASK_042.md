# TASK_042: Reward Selection & Milestone Unlock System

**Phase**: PHASE_06 — Rewards, Progress & Polish
**Category**: Logic + UX Flow
**Priority**: Medium
**Estimated Effort**: 2–3 hours
**Depends On**: TASK_041 (rewards list), TASK_031 (streak), TASK_005/006 (progress tables)

---

## Description

Define and implement the milestone system that triggers reward prompts at meaningful moments in the user's journey. When a milestone is hit, a celebratory modal appears suggesting a reward category and linking to the Rewards List. This converts achievement moments into intentional self-care actions.

## Implementation Notes

**Milestones** (in chronological order):

| Milestone | Trigger | Suggested Reward Category | Modal Message |
|-----------|---------|--------------------------|---------------|
| Pre-assessment complete | `physical_assessments` row with `type: 'pre'` inserted | Self-Care | "Day 1! Your journey begins. How will you celebrate starting?" |
| 7-day streak | `streaks.current_streak >= 7` | Healthy | "7 days! A real week of showing up. You deserve a healthy treat." |
| First content section complete | Any section marked complete | Social | "First section done! Tell someone who supports you." |
| Food section complete | `sections_completed` includes 'food' | Healthy | "You've committed to better nutrition. Celebrate with a healthy reward." |
| Life Plan CATALOG complete | `life_plans.catalog_complete = true` | Tangible | "You've done deep self-reflection. Invest in something for your future self." |
| 30-day streak | `streaks.current_streak >= 30` | Social | "30 days straight! You've built a real habit. Celebrate with someone you love." |
| Life Plan COMMIT saved | `life_plans.commit_statement` saved | Self-Care | "You've made a commitment to yourself. Honor it with a self-care reward." |
| Module completion | All sections + post-assessment + Rewards section complete | All (user chooses) | "You've completed the Physical Attraction Toolkit! Go big — you've earned it." |

**Milestone Detection**:
- Checked on each of: check-in submit, section completion, life plan save, post-assessment submit
- Store which milestones have been triggered in `user_module_progress.milestones_triggered` (jsonb array)
- Idempotent: each milestone fires exactly once (checked before triggering)

**Milestone Modal Design**:
- Appears after the triggering action completes (not during)
- Layout:
  - 🎉 Confetti animation (brief, tasteful — 2 seconds)
  - Milestone title: "7-Day Streak!"
  - Message (from table above)
  - Suggested reward category badge (color-coded)
  - "Choose a Reward →" CTA → opens Rewards List filtered to suggested category
  - "Maybe Later" → dismisses modal, milestone saved as triggered
- Backdrop overlay, dismissable by tapping backdrop

**"Choose a Reward" CTA Flow**:
1. Opens Rewards List (TASK_041) pre-filtered to suggested category
2. User marks a reward as their goal
3. Returns to previous screen with toast: "Added to your reward goals!"

**Milestone History** (optional, can be deferred):
- A "Milestones" section on the Progress Dashboard (TASK_034) showing all earned milestones
- Each with icon, title, date earned, and reward chosen (if any)
- Visual: timeline or badge wall layout

**Implementation Note — Avoid Modal Overload**:
- Maximum 1 milestone modal per app session (if multiple milestones hit at once, queue them)
- Show the highest-priority one first; defer others to next session
- Never interrupt a flow mid-entry (always wait until user has tapped a "Continue/Complete" button)

## UX & Content Notes

The milestone system turns progress milestones into self-care prompts. This is the "reward" in the Cue → Routine → Reward loop at a macro level (session-to-session). Users who receive rewards at milestones are significantly more likely to continue to the next milestone.

The "Maybe Later" option is critical — never make the reward feel mandatory. The purpose is to create a habit of intentional self-celebration, not to add another obligation.

## Acceptance Criteria

- [ ] All 8 milestones defined with correct triggers and suggested reward categories
- [ ] Milestone detection runs after each relevant action (check-in, section completion, etc.)
- [ ] Each milestone fires exactly once (idempotent — stored in `milestones_triggered`)
- [ ] Milestone modal appears after the triggering action with confetti animation
- [ ] "Choose a Reward" opens Rewards List filtered to suggested category
- [ ] "Maybe Later" dismisses modal and saves milestone as triggered
- [ ] Maximum 1 modal per session (additional milestones queued)
- [ ] Modals never appear mid-user-input (only after CTA taps)

## Source Reference

ROADMAP.md — Rewards System, Engagement Mechanics. Workbook: Rewards and Celebrate section — milestone context for when rewards are appropriate.
