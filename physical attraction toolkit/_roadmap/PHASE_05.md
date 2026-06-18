# PHASE 05: Life Plan & Goal Setting

**Phase Goal**: Implement the 3-step Life Plan Worksheet (Catalog → Calendar → Commit) and the SMART PIES Goal framework. This phase helps users synthesize everything they've learned and create a concrete, time-bound commitment. It is the culminating personal-growth exercise of the module.

**Prerequisite Phases**: PHASE_01 (DB schema), PHASE_03 (content sections should be at least started — the Life Plan builds on earlier reflections)

**Complexity**: Medium

---

## Tasks in This Phase

| Task ID | Title | Category | Priority |
|---------|-------|----------|----------|
| TASK_035 | Life Plan — Step 1: CATALOG | UX Flow | Critical |
| TASK_036 | Life Plan — Step 2: CALENDAR (Priority Ranking) | UX Flow | Critical |
| TASK_037 | Life Plan — Step 3: COMMIT | UX Flow | Critical |
| TASK_038 | PIES SMART Goal Framework UI | UI Component | High |
| TASK_039 | Daily Intent Tracker (30-Day Check-Off) | UI Component | High |

---

## Task Descriptions

### TASK_035 — Life Plan — Step 1: CATALOG
The CATALOG step is adapted from Michaéla C. Schippers and Niklas Ziegler's Life Crafting research (cited in the workbook). It is a deep-dive journaling exercise across four domains. The app presents this as a multi-page guided journal, one question per screen with generous text input space.

**Domain 1: Values & Passions**
- "What do you like to do?"
- "What kind of relationships do you want to have?"
- "What kind of career do you want?"
- "What lifestyle choices would you like? (ideal day, vacations, day-to-day)"

**Domain 2: Current Self**
- "What values and qualities do you admire in others?"
- "What skills or characteristics would you like to have?"
- "What habits of yours do you like? Which do you dislike?"

**Domain 3: Relationships**
- "Which relationships energize you?"
- "Which ones deflate you?"
- "What kinds of friends do you need in your life?"
- "What is your ideal family life?"

**Domain 4: Career/Vocation**
- "What is important to you in a job or vocation?"
- "What do you like to do?" (in a career context)
- "What kind of people do you want to work with?"

**Domain 5: Ideal Self**
- "How would you describe your BEST POSSIBLE self?"
- "Your BEST POSSIBLE future? (Assume ANYTHING is possible.)"
- "On the other hand, if NOTHING changes, then who will you be?"

Design guidance: Present as a focused, calm journaling experience. One question per screen. User can navigate back and forward. Auto-save on each keystroke. Approximate time shown: "This typically takes 20–40 minutes. Take your time." All responses saved to `life_plans.values_passions`, `current_self`, `relationships`, `career_vocation` (jsonb columns).

### TASK_036 — Life Plan — Step 2: CALENDAR (Priority Ranking)
The CALENDAR step takes the user's CATALOG responses and guides them through prioritization. This is a multi-step UI flow:

**Step 2a — Highlight**: Instruct the user to review everything they wrote in Step 1 and identify the 10–12 most important items. In the app: display all Step 1 responses in a scrollable review view, with a "highlight" tap-to-mark mechanic (tapping a response marks it as highlighted in yellow).

**Step 2b — Narrow**: From the highlighted items, narrow down to 6–8 by un-highlighting the least important. The app should display only highlighted items and let the user un-highlight to remove.

**Step 2c — Sentence It**: For each remaining item, the user writes a one-sentence version of it. Input field per item.

**Step 2d — Explain WHY**: Below each sentence, the user writes WHY this is important to them.

**Step 2e — Rank**: Drag-to-reorder the 6–8 items into priority order (most important = #1).

The "if your #1 ranked item is truly most important" check: "Is the item ranked #1 the most important to you right now? Could you combine some items into a better #1 goal?"

All selections and rankings saved to `life_plans.priority_items` and `life_plans.ranked_items` (jsonb).

### TASK_037 — Life Plan — Step 3: COMMIT
The COMMIT step creates the user's formal commitment statement. From the workbook:

**What is your MOST IMPORTANT GOAL right now?** (text input)
**WHY is this important to you?** (text input)
**HOW will this move you towards the person you want to be?** (text input)
**HOW can you make this goal SMART?** (Specific, Measurable, Attainable, Relevant, Time-Based) — brief explanation fields for each dimension
**What DAILY HABIT do you need to have to achieve this goal?** (text input)

Final commit statement builder:
> "I COMMIT TO _________________ (do this specific thing), which I will measure by _________________, by _________________ (end date)."

**My Accountability Partner**: name/contact field.

A note: "Your goal could be a goal you ACHIEVE (like losing 20 pounds) or a HABIT you CREATE (like drinking 8 glasses of water a day)."

On completion: display the commit statement in a beautifully designed "commitment card" UI the user can screenshot/share. Saved to `life_plans.commit_statement`, `measurement_method`, `end_date`, `accountability_partner`.

### TASK_038 — PIES SMART Goal Framework UI
A separate, more visual implementation of the BONUS: "What's Your Why?" goal grid from the workbook. A 2×3 grid:
- MY PIES GOAL (top left, large)
- How is it specific? (top center)
- How will I measure it? (top right)
- It is attainable? (but not too easy) (bottom left)
- Is it relevant? (does it matter to me?) (bottom center)
- When will I do it by? (bottom right)

This is meant to be a quick-reference summary of the user's SMART goal. Saved to `pies_goals`. Can be accessed from the module home screen as a pinned card. Optionally exportable as an image.

### TASK_039 — Daily Intent Tracker (30-Day Check-Off)
From the workbook "What's Your Why?" bonus section. Two parallel 30-day trackers:

**Tracker 1**: "Each day I intend to... [habit text] — Check each day completed" (numbered grid 1–30)
**Tracker 2**: "Each day I intend to make it easier by... [supporting habit text] — Check each day completed"

The user types their daily intent (e.g., "drink 64oz of water") and then each day they tap the day number to mark it complete. The 30-day grid fills in as they go.

This is separate from the main Habit Tracker in Phase 04 — it's specifically tied to the Life Plan goal. Both can coexist. The Daily Intent Tracker is for the ONE most important goal; the Habit Tracker is for all habits.

Show a "days remaining" counter alongside the grid. On day 30 completion: trigger a celebration animation and prompt the user to set a new 30-day intent.

---

## Success Criteria

- [ ] CATALOG step presents all 15+ prompts across 5 domains with auto-save
- [ ] User can return to CATALOG at any time and see their previous responses
- [ ] CALENDAR step correctly filters and displays only the user's highlighted CATALOG items
- [ ] Drag-to-rank reordering works on mobile (touch-friendly)
- [ ] COMMIT step generates a formatted commit statement from user inputs
- [ ] Commit statement is displayed as a "card" that feels shareable/screenshot-worthy
- [ ] PIES SMART Goal grid displays all 6 fields and saves to `pies_goals`
- [ ] 30-Day Intent Tracker correctly marks days and shows completion count
- [ ] Day 30 completion triggers a celebration/acknowledgment screen
- [ ] All Life Plan data is stored in `life_plans` and survives app session restarts
