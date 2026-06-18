# PHASE 06: Rewards, Progress & Polish

**Phase Goal**: Complete the module loop with the post-assessment (showing before/after growth), the rewards system, a celebration experience, and all production-readiness work: PWA installation, offline support, push notification configuration, PocketBase access rules hardening, and the module interface contract that future PIES modules will implement.

**Prerequisite Phases**: All previous phases (this phase wraps up the full module)

**Complexity**: High

---

## Tasks in This Phase

| Task ID | Title | Category | Priority |
|---------|-------|----------|----------|
| TASK_040 | Rewards & Celebrate — Reflection Prompts | UI Component | High |
| TASK_041 | Rewards List Display (4 Categories) | UI Component | High |
| TASK_042 | Reward Selection & Milestone Unlock System | Logic + UX Flow | Medium |
| TASK_043 | Post-Assessment (Post-Test) | UX Flow | Critical |
| TASK_044 | Before/After Assessment Comparison Screen | UI Component | Critical |
| TASK_045 | Module Completion Celebration Screen | UX Flow | High |
| TASK_046 | PWA Manifest & Service Worker (Offline-First) | PWA | Critical |
| TASK_047 | PocketBase Access Rules Hardening | Auth | Critical |

---

## Task Descriptions

### TASK_040 — Rewards & Celebrate — Reflection Prompts
The "Rewards and Celebrate" section from the workbook is a structured reflection on everything completed. Three screens of prompts:

**Screen 1 — Takeaway**:
- "What is your biggest takeaway from Physical Attraction?"
- "How are you going to implement this takeaway in your daily life?"
- "What do you want to start or stop doing based on what you have learned?"

**Screen 2 — Re-Assessment Check-In**:
- "How do you feel about yourself physically NOW?" (vs. the intro prompt)
- "On a scale of 1–10, how would you rate your physical attraction?" (compare to intro rating)
- "What habits do you want to create for your physical attraction?"

**Screen 3 — Reward Planning**:
- "How are you going to reward yourself today?"
- "What is a large reward that you want to work towards?"
- "Which category of rewards motivates you most: social, healthy, tangible, self-care?"

All responses saved to `physical_journal_entries` with `section: 'recap'`. The self-rating on Screen 2 feeds the progress comparison in TASK_044.

### TASK_041 — Rewards List Display (4 Categories)
Display the full Rewards List from the workbook as a beautifully designed browsable screen. Four categories in a 2×2 grid layout (expandable):

**Social**: Go to dinner or coffee with a friend, date night, concert tickets, dance lessons, wine tasting, plan a vacation, art class, volunteer, new movie/play, try something new (zip-lining, kayaking, etc.), + "Add your own"

**Healthy**: Sign up for a 5k, buy a quality oil/spice, try a new workout class, splurge on a personal trainer, meal delivery service, hike with family, new tea/coffee alternative, game night, try a new healthy restaurant, + "Add your own"

**Tangible**: New workout equipment (dumbbells, kettlebell, yoga mat, fitness watch), new workout clothes, nice workout shoes, bottle of wine, new clothing that fits PERFECTLY, new book, $100 into savings, new hobby investment, family/personal photos taken, new magazine subscription, + "Add your own"

**Self-Care**: Massage, facial, solo hike, solo overnight getaway, buy a journal, call a friend, take a day off work, at-home spa experience, declutter and donate, 20 minutes of meditation, + "Add your own"

Each item is tappable — user can mark it as a goal reward. "Add your own" opens a text input. User can favorite/pin their top choice. Saved to `user_rewards`.

### TASK_042 — Reward Selection & Milestone Unlock System
Define the milestones that trigger reward prompts and what happens when one is hit:

**Milestones**:
- Completing the pre-assessment → "Day 1 reward: What small thing will you do for yourself today?"
- 7-day streak → "7 days! Choose a healthy reward from your list."
- Completing any full content section → Small in-app acknowledgment
- Completing the Life Plan → "Major milestone — choose a tangible or self-care reward."
- 30-day streak → "30 days! You deserve a social or tangible reward."
- Module completion (all sections + post-assessment) → "Full celebration — go big on a reward."

When a milestone is hit, show a modal with: congratulations message, suggested reward category, link to Rewards List, and ability to log the reward they chose. Saved to `user_rewards` with `milestone_trigger` field.

### TASK_043 — Post-Assessment (Post-Test)
After completing all module sections and the Rewards/Celebrate reflection, prompt the user to retake the Physical Self-Assessment. The prompt comes from the workbook and Lesson 10 transcript: "Take that PIES assessment again and see how your numbers changed."

The post-assessment UI is identical to the pre-assessment (TASK_011) but:
- Clearly labeled "Post-Assessment — Lesson Complete"
- Introductory framing: "You've worked hard. Let's see your progress. Answer the same 10 questions as honestly as possible."
- Saves to `physical_assessments` with `assessment_type: 'post'`
- Immediately after submission, triggers TASK_044 (comparison screen)

### TASK_044 — Before/After Assessment Comparison Screen
The emotional payoff screen. Shows the user's pre and post assessment scores side by side:

- Two score displays: "Where you started: X/100" and "Where you are now: Y/100"
- Delta: "+Z points" with a celebratory color (if positive) or neutral message (if same/lower)
- Question-by-question breakdown: show each of the 10 questions with before and after scores shown as two bars
- Highlight which areas improved most
- A personalized message based on the delta: (e.g., "You grew 12 points! That's real, measurable progress.")

If any area scored lower on post-assessment: frame it as "honest self-reflection" not failure — "Your awareness of this area grew. That's the first step."

This screen is designed to be screenshot-worthy. Celebrate the user.

### TASK_045 — Module Completion Celebration Screen
The final screen of the Physical module. Triggered when: all content sections complete + post-assessment taken + Rewards/Celebrate reflection saved.

Content:
- "Congratulations! You've completed the Physical Attraction Toolkit."
- Summary of what they accomplished: lessons completed, streak achieved, habits built, life plan written
- Quote from Lesson 10 transcript: "Working on your PIES is a lifelong journey."
- Bridge to the next module: "You're ready for Intellectual Attraction. It's waiting for you when you are."
- Locked preview of the Intellectual module (teal lock icon → "Coming Soon" or "Unlock the next module")
- Option to revisit any section of the Physical module at any time ("Your Physical module stays with you")

Tone: warm, proud, forward-looking. Not "you're done" — "you've begun."

### TASK_046 — PWA Manifest & Service Worker (Offline-First)
Production PWA configuration:

**Web App Manifest** (`manifest.json`):
- `name`: "Your Best Self"
- `short_name`: "YBS"
- `theme_color`: "#1a6b5e" (Marriage Helper teal)
- `background_color`: "#f5f0eb"
- `display`: "standalone"
- `orientation`: "portrait"
- `icons`: multiple sizes (192×192, 512×512, maskable variants)
- `start_url`: "/"
- `scope`: "/"

**Offline Strategy** (Workbox via Vite PWA plugin):
- Cache-first for app shell (HTML, CSS, JS bundles)
- Stale-while-revalidate for static assets (images, fonts)
- Network-first for PocketBase API calls (with offline fallback)
- Background sync for journal writes and check-ins made while offline (sync when back online)

**"Add to Home Screen" Prompt**:
- Show a custom in-app banner after 3rd visit suggesting "Add to your home screen for the full experience"
- Explain the benefit: "Feels like a native app, works offline, gets notifications"
- Never interrupt the user mid-flow — show only on module home screen

### TASK_047 — PocketBase Access Rules Hardening
Security audit and access rule documentation for all PocketBase collections.

**Access rule pattern** (all collections):
```
List/Search rule: @request.auth.id = user.id
View rule:        @request.auth.id = user.id
Create rule:      @request.auth.id = user.id
Update rule:      @request.auth.id = user.id
Delete rule:      @request.auth.id = user.id  (omit to block deletion)
```

**Special rules**:
- `physical_assessments`: Update rule disabled (write-once historical records)
- `daily_pies_bites`: Delete rule disabled (no delete allowed)
- `streaks`: only updated through the streak service, never directly from UI components

**Auth guards** (client-side):
- All module routes require authenticated session (redirect to login if no session)
- No PIES data is exposed in any unauthenticated route
- PocketBase client auto-refreshes tokens before expiry

**Document**: Create a `SECURITY.md` noting all access rule decisions and the rationale (sensitive marriage/personal content requires strict user data isolation).

---

## Success Criteria

- [ ] Rewards & Celebrate reflection prompts save to `section: 'recap'` journal entries
- [ ] All 4 reward categories display correctly with the full workbook reward lists
- [ ] User can tap a reward to mark it as a goal; custom rewards can be added
- [ ] Milestone events trigger reward prompt modals at the correct moments
- [ ] Post-assessment is blocked until all content sections are at least started
- [ ] Before/After comparison screen shows accurate delta with question-by-question breakdown
- [ ] Module completion screen fires only when all completion conditions are met
- [ ] Web App Manifest is valid and the app passes "Add to Home Screen" eligibility checks
- [ ] Offline mode: journaling and check-ins work without connectivity, sync on reconnect
- [ ] Access rules are set on ALL PocketBase collections; no collection accepts cross-user reads
- [ ] Authenticated session is required for ALL module routes (redirect to login if unauthenticated)
- [ ] Security decisions are documented in `SECURITY.md`
