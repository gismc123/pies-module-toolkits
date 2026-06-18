# TASK_041: Rewards List Display (4 Categories)

**Phase**: PHASE_06 — Rewards, Progress & Polish
**Category**: UI Component
**Priority**: High
**Estimated Effort**: 2–3 hours
**Depends On**: TASK_006 (user_rewards table), TASK_008 (design system)

---

## Description

Build the Rewards List screen — a browsable, beautifully designed catalogue of reward ideas organized into 4 categories. Users can tap rewards to mark them as goals, add custom rewards, and pin their top choice. The list comes directly from the workbook.

## Implementation Notes

**Screen Layout**:
- Title: "Your Rewards List"
- Sub-title: "You've earned these. Choose how to celebrate."
- Category filter tabs at top: All / Social / Healthy / Tangible / Self-Care (defaults to "All" or filters by user's preferred category from TASK_040)
- Rewards displayed as a scrollable card list (not a grid — list reads better on mobile for text items)

**The 4 Categories and Rewards** (from workbook, verbatim):

**🤝 Social**:
- Go to dinner or coffee with a friend
- Date night
- Concert tickets
- Dance lessons
- Wine tasting
- Plan a vacation
- Art class
- Volunteer somewhere
- New movie or play
- Try something new (zip-lining, kayaking, etc.)
- *(Add your own)*

**🥦 Healthy**:
- Sign up for a 5k
- Buy a quality oil, spice, or ingredient
- Try a new workout class
- Splurge on a personal trainer (even just one session)
- Meal delivery service for one week
- Hike with your family
- New herbal tea or coffee alternative
- Game night with people you love
- Try a new healthy restaurant
- *(Add your own)*

**🎁 Tangible**:
- New workout equipment (dumbbells, kettlebell, yoga mat, fitness watch)
- New workout clothes
- Nice workout shoes
- A bottle of good wine
- New clothing that fits perfectly (one special piece)
- A new book you've wanted
- $100 into savings
- An investment in a new hobby
- Family or personal photos professionally taken
- New magazine subscription
- *(Add your own)*

**🧖 Self-Care**:
- Massage
- Facial
- Solo hike
- Solo overnight getaway
- Buy a journal
- Call a friend you haven't spoken to in a while
- Take a day off work
- At-home spa experience
- Declutter and donate a bag of items
- 20 minutes of uninterrupted meditation
- *(Add your own)*

**Reward Item Card Design**:
- Category color-coded left border (Social: blue, Healthy: green, Tangible: amber, Self-Care: purple)
- Reward text
- Right side: heart/star icon (tap to goal) + check icon (tap to mark completed)
- "Goal" state: filled heart, card gets subtle highlight
- "Completed" state: check with strikethrough on text + completed date

**"Add Your Own" Items**:
- Last item in each category
- Tap → opens a bottom sheet with text input: "Enter your custom reward"
- Custom rewards saved to `user_rewards` with correct category and `source: 'custom'`

**Goal Selection**:
- User can mark any reward as their goal: saves to `user_rewards.is_goal = true`
- Multiple goals allowed
- Pinned "My Goal Reward" card at top of list showing all goal rewards

**Mark as Completed**:
- Tap check icon → `user_rewards.is_completed = true`, `completed_at = now()`
- Completed rewards show at bottom of list (or in a "Completed" tab)
- Show completion date: "Completed on June 18"

**Seeded Data**:
The workbook rewards are "system" rewards — shown to all users as defaults but not stored per-user until they interact with one (goal or complete). Pre-populate the display from a static list, only insert into DB on interaction.

## UX & Content Notes

The rewards list is one of the most emotionally positive screens in the app. It should feel generous and abundant — not a thin feature. The variety across categories is intentional: some users are motivated by experiences (Social), some by self-care, some by tangible purchases. Offering all four ensures everyone finds something resonant.

The "one clothing piece that fits perfectly" reward under Tangible is brilliant coaching — it reframes shopping as celebrating the body you have NOW, not the body you want. No "reward yourself when you lose weight" framing anywhere.

## Acceptance Criteria

- [ ] All 4 categories display with correct workbook-sourced reward items
- [ ] Category filter tabs work (tap to filter list)
- [ ] Reward cards have category-colored left border
- [ ] Heart/goal icon toggle works: saves `is_goal = true` to `user_rewards`
- [ ] Check/complete icon works: saves `is_completed = true` with `completed_at` timestamp
- [ ] "Add your own" opens bottom sheet and saves custom reward with correct category
- [ ] Goal rewards appear in pinned "My Goal Reward" section at top
- [ ] Completed rewards sort to bottom with completion date
- [ ] Category filter pre-selects based on TASK_040 reward category preference

## Source Reference

Workbook: "Rewards List" section — all 4 categories (Social, Healthy, Tangible, Self-Care) with their items listed verbatim.
