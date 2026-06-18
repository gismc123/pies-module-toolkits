# PHASE 04: Daily Habit & Streak System

**Phase Goal**: Build the core daily engagement loop — the Daily PIES Bites check-in, the Habit Tracker monthly grid, the streak engine UI, and push notification system. This phase creates the habit that brings users back every day. It should be BUILT before Phase 03 content sections so that content TADAs can immediately connect to the habit tracker.

**Prerequisite Phases**: PHASE_01 (DB schema, streak engine spec)

**Build Order Note**: This phase should be built BEFORE Phase 03, even though it appears after in numbering. Daily habit infrastructure must exist before content lessons reference it.

**Complexity**: Medium

---

## Tasks in This Phase

| Task ID | Title | Category | Priority |
|---------|-------|----------|----------|
| TASK_028 | Daily PIES Bites Check-In UI | UI Component | Critical |
| TASK_029 | Habit Tracker Monthly Grid UI | UI Component | Critical |
| TASK_030 | Habit Management (Add/Remove/Name Habits) | UX Flow | High |
| TASK_031 | Streak Counter Display & Calculation Logic | Logic + UI Component | Critical |
| TASK_032 | Streak Recovery Mechanic (Grace Period / Freeze) | Logic | High |
| TASK_033 | Daily Check-In Notification System | PWA | High |
| TASK_034 | Progress Dashboard (Streak Stats + Completion) | UI Component | Medium |

---

## Task Descriptions

### TASK_028 — Daily PIES Bites Check-In UI
The primary daily engagement screen. Accessible from: (1) the Module Home CTA, (2) bottom navigation badge, (3) push notification deep link.

The screen presents 7 PIES Bites items as large tappable checkboxes with icons:
- 1 Minute of Breathing
- 2 Healthy Meals
- 3 Good Things (gratitude — user types 3 things)
- 5 Minutes with a Loved One
- 7 Hours of Sleep
- 10 Minutes of Walking
- 1 New Thing

First-time experience: user selects their 3 favorites to track (as the workbook instructs: "Add 3 of these items to your habit tracker"). These become the user's default daily check-in items, though all 7 are always tappable.

After tapping their completed items, a brief optional "How are you feeling today?" text input appears. Submission saves to `daily_pies_bites` and triggers streak update. The completion confirmation should feel like a small celebration — not just a form submission.

**Cue → Routine → Reward loop**:
- Cue: Notification at user's chosen time
- Routine: Open app, tap completed bites (under 60 seconds)
- Reward: Streak increments, encouraging message, today's ring fills

### TASK_029 — Habit Tracker Monthly Grid UI
A digital version of the workbook's physical habit tracker grid. Layout:
- Month/year selector at top
- Each habit = a labeled row (user-named)
- Each day = a column (1–28/29/30/31)
- Cells are tappable squares: tap to mark complete (fills with teal), tap again to undo
- Scrollable horizontally on mobile for the day columns
- Maximum 8 habits visible at once (scroll vertically for more)

The grid must feel satisfying to tap — the visual filling of cells across a month is a key psychological reward. Empty cells should be a gentle gray, not visually alarming. No "X" marks for missed days — simply unfilled.

Design inspiration: The physical workbook grid, Streaks app, Loop Habit Tracker

### TASK_030 — Habit Management (Add/Remove/Name Habits)
Interface for managing which habits appear in the Habit Tracker. Two sources of habits:
1. **Lesson TADAs**: When user completes a lesson and taps "Add to Habit Tracker," the habit name pre-fills
2. **Manual entry**: User can type any custom habit name

Habit management screen: list of active habits, ability to rename, reorder (drag), archive (soft-delete), and add new. Maximum 10 active habits. Archived habits still show historical data. When a lesson TADA adds a habit, show a confirmation animation ("Added to your Habit Tracker!").

### TASK_031 — Streak Counter Display & Calculation Logic
The streak counter appears in:
- Module Home Screen (badge in top right of section header)
- Daily PIES Bites screen (prominent display above the checklist)
- Progress Dashboard

Display format: large number + "day streak" text + flame/fire icon. Below it: "Longest streak: N days."

Calculation rules (from TASK_009 spec):
- A streak day = any day where at least 1 PIES Bite was checked in
- Streak increments when user checks in on consecutive calendar days
- If today is not yet checked in, show "Check in to keep your streak!"
- If yesterday was missed (and no freeze used), show current streak as 0 with recovery message
- Reads from `streaks` table, updated on each check-in

### TASK_032 — Streak Recovery Mechanic (Grace Period / Freeze)
Implements the "streak freeze" from the streak engine spec. Rules:
- Users get 1 streak freeze per 30-day period (resets monthly)
- First missed day after a streak: auto-consume freeze (or prompt user to use it)
- Show the freeze as a UI element: "You have 1 streak freeze available" (small teal shield icon)
- After freeze is used: "Your streak freeze protected your X-day streak last night"
- If freeze is already used and another day is missed: streak resets to 0
- Reset message must be encouraging: "Yesterday was tough — today is a fresh start. Let's rebuild."

This mechanic prevents the "I missed one day so I quit" drop-off pattern seen in habit apps.

### TASK_033 — Daily Check-In Notification System
PWA push notification configuration. User sets their preferred check-in time during onboarding (default: 8:00 AM). Notification content:
- Title: "Your Best Self — Daily Check-In"
- Body: Rotating messages: "How's your body feeling today?" / "Keep your streak alive!" / "1 minute of breathing. That's all it takes."
- Action: Deep-links to the Daily PIES Bites screen

Implementation requirements:
- Request notification permission during onboarding (explain why — never surprise the user)
- Allow user to change notification time in settings
- Allow user to disable notifications
- Use a PocketBase scheduled hook (`pb_hooks/`) or a client-side service worker schedule

Notification must NOT be sent if the user has already checked in today (avoid annoying users who already completed their daily routine).

### TASK_034 — Progress Dashboard (Streak Stats + Completion %)
A dedicated screen showing the user's Physical module progress at a glance:
- Current streak + longest streak (with sparkline history if feasible)
- Module completion percentage (sections completed / total)
- Habit tracker month-at-a-glance mini-view
- PIES Bites completion rate (last 30 days: % of days with any check-in)
- Pre-assessment score (with "Complete the module to see your progress" if post-assessment not yet taken)
- "Days since you started" counter
- Motivational quote (rotating from transcript content)

This screen is the "proof of growth" the user can return to when motivation dips.

---

## Success Criteria

- [ ] Daily PIES Bites UI is completable in under 60 seconds
- [ ] User's 3 chosen PIES Bites are remembered as their defaults
- [ ] Check-in data saves to `daily_pies_bites` and updates streak in `streaks` table
- [ ] Habit Tracker monthly grid renders correctly for all month lengths
- [ ] Tapping a habit grid cell marks it complete and saves to `habit_tracker_entries`
- [ ] A habit added via lesson TADA appears immediately in the Habit Tracker
- [ ] Streak counter accurately reflects consecutive check-in days
- [ ] Streak freeze auto-applies on first missed day if available
- [ ] Missed day recovery message is encouraging, not punishing
- [ ] Push notification is sent at user's chosen time only if not yet checked in today
- [ ] User can opt out of notifications without affecting any other feature
- [ ] Progress Dashboard accurately reflects all user data
