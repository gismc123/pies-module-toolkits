# TASK_027: Sleep — Quality Rating & Sleep Principles

**Phase**: PHASE_03 — Core Content Sections
**Category**: UI Component
**Priority**: High
**Estimated Effort**: 2 hours
**Depends On**: TASK_016 (section shell), TASK_030 (habit management)

---

## Description

Build the Sleep section with a quality self-rating, a checklist of sleep principles, and TADA habit connections. Sleep is grouped with Sunlight in the workbook but treated as a separate section in the app for cleaner progress tracking and content clarity.

## Implementation Notes

**Sleep Quality Rating** (Prompt 1):
- "How would you rate the quality of sleep you currently get?"
- Slider: 1–10 (1 = "Terrible — I wake up exhausted" / 10 = "Excellent — I wake up refreshed")
- Value label updates as slider moves
- Brief description per range: 1–3 "Significantly impacts daily life", 4–6 "Room for improvement", 7–9 "Generally good", 10 "Exceptional"
- `section: 'sleep'`, `prompt_key: 'sleep_quality_rating'`

**Sleep Principles Checklist** (Prompt 2):
- Headline: "Which sleep principles will you start applying?"
- Multi-select checklist (checkboxes), each item tappable
- Principles (derived from lesson transcript content for Lesson 9):
  - 🌙 Get 7–9 hours of sleep per night
  - 📱 No screens 30–60 minutes before bed
  - 🕗 Go to bed and wake up at the same time daily (even weekends)
  - ☀️ Get morning sunlight to set your circadian rhythm
  - 🌡️ Keep your bedroom cool (65–68°F / 18–20°C)
  - ☕ No caffeine after 2 PM
  - 🍷 Limit alcohol before bed (disrupts deep sleep)
  - 🧘 Create a wind-down routine: stretching, reading, breathing
- `section: 'sleep'`, `prompt_key: 'sleep_selected_principles'` — save as array of selected principle names

**Book Recommendations** (from workbook):
Two resource cards at bottom of checklist:
- 📚 "Sleep Smarter — Shawn Stevenson" (external link)
- 📚 "Why We Sleep — Matthew Walker" (external link)
- Brief description: "Two of the most impactful books on sleep science. The toolkit instructor recommends both."

**Reflection Prompt** (Prompt 3 — optional):
- "What one sleep change will make the biggest difference for you?"
- TextArea, optional, saved to `prompt_key: 'sleep_focus_change'`

**Habit Tracker Integration**:
- After selections: "Add your chosen sleep habits to your Habit Tracker?"
- Show selected principles as individual habit options (multi-select which to add)
- One-tap add all selected
- Default habit names: "7+ hours of sleep", "No screens before bed", etc.

**AHA/TADA Shell**:
- AHA: "What was your key insight about sleep?"
- TADA default: "Tonight I will ___" (user fills in their chosen sleep change)

## UX & Content Notes

Sleep is undervalued by most people working on physical attraction — yet it affects weight, energy, skin, mood, and libido more than almost any other factor. The section needs to establish this credibility first (the "why" card) before diving into the checklist.

The book recommendations carry weight because they come from the course instructor. Frame them as: "These books changed how I think about sleep." Don't just list them as generic resources.

The quality rating (1–10 slider) becomes a baseline data point. If the user returns and retakes the rating (manually, not a formal post-assessment), they can see if sleep quality improved. Future feature: track sleep rating over time.

## Acceptance Criteria

- [ ] Quality slider (1–10) saves to `prompt_key: 'sleep_quality_rating'`
- [ ] All 8 sleep principles display as a multi-select checklist
- [ ] Selected principles save as an array to `prompt_key: 'sleep_selected_principles'`
- [ ] Both book recommendation cards display with external links
- [ ] "Add to Habit Tracker" adds each selected principle as a separate habit
- [ ] AHA and TADA captures work within ContentSectionShell

## Source Reference

Workbook: Sunlight and Sleep section — quality rating prompt, "which principles will you apply?" Resources: Sleep Smarter and Why We Sleep book recommendations.
