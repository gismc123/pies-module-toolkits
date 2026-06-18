# TASK_034: Progress Dashboard (Streak Stats + Completion %)

**Phase**: PHASE_04 — Daily Habit & Streak System
**Category**: UI Component
**Priority**: Medium
**Estimated Effort**: 3 hours
**Depends On**: TASK_031 (streak), TASK_005/006 (all tables), TASK_028 (daily check-ins)

---

## Description

Build the Progress Dashboard — a dedicated screen showing the user's Physical module progress holistically. This is the "proof of growth" screen users visit when motivation dips. It consolidates streak data, completion stats, habit consistency, and the pre-assessment baseline into a single encouraging view.

## Implementation Notes

**Screen Location**: Accessible from Module Home screen (progress ring CTA or a dedicated "My Progress" tab)

**Layout (top to bottom)**:

**1. Streak Summary Card** (teal header card):
- Current streak: large 🔥 number
- Longest streak: secondary display
- Streak freeze status: 🛡️ badge
- Days since started: "You've been on this journey for X days"

**2. Module Completion Ring**:
- Large circular progress indicator (TASK_008 ProgressRing, 'lg' size)
- Center: "X / 12 sections"
- Below: section status mini-list (each section name + ✓ or ○)
- "Keep going — you're X% of the way through"

**3. PIES Bites Consistency** (last 30 days):
- Headline: "Daily Check-In Consistency"
- Mini calendar grid (compact, 6×5 dots for past 30 days)
  - Green dot: checked in
  - Gray dot: no check-in
- Below grid: "X of 30 days with at least 1 check-in"
- "Your most consistent bite: [name of most frequently logged bite]"

**4. Pre-Assessment Baseline**:
- Card title: "Your Starting Point"
- Score: "X / 100" with date taken
- Bar chart: all 10 questions as mini bars showing their starting scores
- Tagline: "Complete the toolkit to take your post-assessment and see your growth."
- If post-assessment taken: show both scores inline (this becomes the comparison teaser)

**5. Habit Tracker Snapshot** (current month):
- Mini version of the monthly grid (read-only, shows current month only)
- "See full tracker →" link to Habit Tracker screen
- "Habits being tracked: X"

**6. Motivational Quote** (bottom):
- Rotating quote from lesson transcripts, changes daily
- Example quotes:
  - "Working on your PIES is a lifelong journey." — Physical Attraction Toolkit
  - "Your best self is built one day at a time."
  - "Fearlessly and wonderfully made."
- Subtle, not cluttered

**Data Sources**:
- `streaks` table → sections 1, freeze status
- `user_module_progress.sections_completed` → section 2
- `daily_pies_bites` (last 30 days) → section 3
- `physical_assessments` (pre + post if exists) → section 4
- `habit_tracker_entries` (current month) → section 5

**Loading State**:
- Skeleton screens for each card while data loads
- Stagger load: show cards as data arrives (not all-or-nothing)

**Empty State** (brand new user with no data):
- Show the layout with placeholder values and encouragement
- "Start your first check-in to see your stats come to life →"

## UX & Content Notes

This screen needs to make the user FEEL their progress, not just see metrics. The visual density of a green-filled calendar grid, a growing streak number, and section checkmarks all contribute to a felt sense of accomplishment. Avoid making it feel like an analytics dashboard — it should feel like a personal growth journal.

Keep the tone human: "You've been on this journey for X days" rather than "Account age: X days." These small word choices matter for users in a vulnerable emotional space.

## Acceptance Criteria

- [ ] All 6 data sections render with live data from PocketBase
- [ ] Streak card shows current + longest streak with freeze badge
- [ ] Module completion ring shows correct section count
- [ ] PIES Bites mini-calendar shows correct past-30-days check-in pattern
- [ ] Pre-assessment card shows score + question breakdown bars
- [ ] Habit tracker snapshot shows current month correctly
- [ ] Motivational quote rotates daily (or on each screen load)
- [ ] Skeleton loading state shows while data fetches
- [ ] Empty state encourages first check-in

## Source Reference

ROADMAP.md — Engagement Mechanics section. Transcript: "Lesson 10 - Physical Attraction Recap.txt" — "working on your PIES is a lifelong journey."
