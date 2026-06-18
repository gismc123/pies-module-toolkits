# PHASE 03: Core Content Sections

**Phase Goal**: Build the interactive screens for all 8 content pillars from the workbook: Food, Movement & Fitness, Style, Stress, Breath, Sunlight, and Sleep. Each section combines reflection prompts, named frameworks, and habit tracker integration ("add to your habit tracker!"). This phase is the largest content phase.

**Prerequisite Phases**: PHASE_01 (DB schema), PHASE_02 (module home screen), PHASE_04 (habit tracker — build Phase 04 before Phase 03 content sections so "add to habit tracker" CTAs can function)

**Complexity**: High

---

## Tasks in This Phase

| Task ID | Title | Category | Priority |
|---------|-------|----------|----------|
| TASK_016 | Content Section Shell (AHA / TADA Framework) | UI Component | Critical |
| TASK_017 | Food — Daily Food Journal | UI Component | Critical |
| TASK_018 | Food — Five Principles for the Fridge Display | Content | Critical |
| TASK_019 | Food — Principle Self-Assessment & Habit Integration | UX Flow | High |
| TASK_020 | Movement & Fitness — Activity Assessment | UI Component | High |
| TASK_021 | Movement & Fitness — Workout Plan Builder | UI Component | High |
| TASK_022 | Style — Primp, Posture, Posh Assessment | UI Component | Medium |
| TASK_023 | Stress — MACRO Stressor Identifier | UI Component | High |
| TASK_024 | Stress — Digital Detox Challenge | UX Flow | Medium |
| TASK_025 | Breath — Guided Breathing Exercise UI | UI Component | High |
| TASK_026 | Sunlight — Outdoor Time Commitment | UI Component | Medium |
| TASK_027 | Sleep — Quality Rating & Sleep Principles | UI Component | High |

---

## Task Descriptions

### TASK_016 — Content Section Shell (AHA / TADA Framework)
A reusable layout shell used by every content section. Contains: section title, progress indicator (step X of N within this section), content area (varies by section), an "AHA" callout box (appears at end of each lesson — space to write the user's key insight), a "TADA" action box (the specific action item from the lesson — e.g., "Add your top principle to your habit tracker"), and a "Next Section" button that unlocks on completion. The AHA and TADA boxes are editable text areas saved to `physical_journal_entries`. Every lesson ends with a TADA that connects to either the habit tracker or a specific action in the app.

### TASK_017 — Food — Daily Food Journal
Digital version of the workbook's Daily Food Journal. Layout:
- Date selector (defaults to today) + day of week display
- Table with columns: Time | What I Ate | What I Drank
- 8–10 time-slot rows (user can fill any)
- "How I Feel" text area (right side / below table on mobile)
- CTA: "Track your first day — no judgment."

Data saved to `food_journal_entries`. Accessible as a recurring daily tool (not just once). Link to this from the Daily PIES Bites "2 Healthy Meals" item. Workbook framing: "No judgment. Just awareness."

### TASK_018 — Food — Five Principles for the Fridge Display
A dedicated screen presenting the 5 Food Principles from the workbook in a visually engaging format (numbered cards matching the workbook's teal bubble design):
1. Stop drinking your calories (sugar, milk, coffee-based drinks, smoothies)
2. Drink 50% of your body weight in ounces of water daily
3. Focus on low calorie-dense foods
4. Eat 2 healthy meals a day (plate: ½ greens, ¼ protein, ¼ starch/fruit)
5. Throw away trigger foods — and don't let them come back

Each principle card should expand to show the "why" (brief explanation + optional research reference link). Tappable, shareable (user can share the principle list to keep themselves accountable). This screen should feel like a reference card the user can return to anytime.

### TASK_019 — Food — Principle Self-Assessment & Habit Integration
Three-question reflection after reviewing the 5 Principles:
1. "Which of the 5 principles are you already doing?" (multi-select)
2. "Which do you need more help with?" (multi-select)
3. "What is the 1 principle you want to focus on implementing first?" (single select)

Selection is saved to `food_principles`. The selected focus principle is then offered as a habit to add to the Habit Tracker with a one-tap "Add to My Habit Tracker" CTA. This is the TADA for the Food lesson.

### TASK_020 — Movement & Fitness — Activity Assessment
Three reflection prompts from the workbook:
1. "How are you currently moving and exercising throughout your day?"
2. "What do you enjoy doing?" (movement/activity)
3. "What do you want to do more of?"

Multi-line text inputs, saved to `physical_journal_entries` with `section: 'movement'`. Tone: curious, exploratory, non-judgmental. No mention of "workout goals" or weight loss targets. Frame as joy and energy, not obligation.

### TASK_021 — Movement & Fitness — Workout Plan Builder
A structured but simple plan builder. Three fields:
- "What will I do?" (activity type, e.g., walking, yoga, lifting)
- "When will I do it?" (time of day + days per week)
- "How will I hold myself accountable?" (accountability method)

Optional: link to recommended resources (Garage Gym Athlete, Abundant Yoga, Glo Yoga). Saved to `workout_plans`. TADA: "Add your movement plan to your habit tracker." One-tap to add the workout habit to the Habit Tracker.

### TASK_022 — Style — Primp, Posture, Posh Assessment
The Style section from the workbook introduces three sub-categories: Primp (personal grooming/presentation), Posture, Posh (how you dress/present). Three reflection prompts:
1. "How do you feel about your style & posture?"
2. "Which of these areas are you doing well in: primp, posture, posh? Which do you need to work on?"
3. "What are you going to do to feel more confident in how you look and present yourself to others?"

Saved to `physical_journal_entries` with `section: 'style'`. No before/after photo features (privacy-first). Style is framed as confidence and self-presentation, not appearance competition.

### TASK_023 — Stress — MACRO Stressor Identifier
Two reflection prompts from the workbook Stress section:
1. "What are the MACRO stresses in your life (things causing you stress that you have no control over — e.g., chronic pain, work, a life situation)?"
2. "How will you eliminate stresses from your daily life?"

The MACRO concept is important: these are stressors the user cannot directly control, so the framing is about managing response, not fixing the stressor. Saved to `stress_inventory` and `physical_journal_entries`.

### TASK_024 — Stress — Digital Detox Challenge
The workbook asks: "Was it difficult for you to go 30 minutes without your phone or a screen?" and "What emotions or feelings might you be trying to avoid by turning to technology?"

This maps to a mini-challenge in the app: a 30-minute screen-free timer. User taps "Start my 30 minutes" and the app starts a countdown. When complete, two reflection prompts appear. This is a one-time challenge (not recurring), but the insight from it feeds the stress management section. The irony of using a phone app to do this should be acknowledged with light humor in the UX copy.

### TASK_025 — Breath — Guided Breathing Exercise UI
A simple guided breathing exercise screen. The workbook references a "guided breathing exercise" and asks how the user felt after. Design a visual breathing guide:
- Inhale circle expands over 4 seconds
- Hold for 4 seconds
- Exhale circle contracts over 6 seconds
- Default: 5 rounds (~70 seconds total)
- Optional: extend to 10 rounds

After the exercise, three reflection prompts from the workbook:
1. "Are you mindful of your breath on a daily basis?"
2. "When you checked in with your breath today, did you notice if it was deep and full or short and choppy?"
3. "How did you feel after the guided breathing exercise?"

TADA: "Add '1 Minute of Breathing' to your habit tracker." This maps directly to the Daily PIES Bites item.

### TASK_026 — Sunlight — Outdoor Time Commitment
The workbook groups Sunlight and Sleep. The sunlight portion asks:
- "How will you get outside more during the day?"

A simple commitment input with common suggested formats (morning walk, lunch outside, evening stroll). One-tap to add "Daily outdoor time" to the Habit Tracker. Include brief explanation of why sunlight matters (energy, circadian rhythm, mood) derived from lesson transcript content.

### TASK_027 — Sleep — Quality Rating & Sleep Principles
Three reflection prompts from the workbook:
1. "How would you rate the quality of sleep you are currently getting?" (1–10 slider)
2. "Which of the sleep principles will you start applying tonight?" (multi-select from a list)
3. "How will you get outside more during the day?" (links back to TASK_026)

The "sleep principles" list should be derived from the Lesson 9 transcript content (the instructor covers specific sleep hygiene principles). Display as a checklist with brief explanations. TADA: "Add any of these sleep habits to your habit tracker."

Recommended resources (from workbook): Sleep Smarter by Shawn Stevenson, Why We Sleep by Matthew Walker. Display as resource cards at the bottom of this section.

---

## Success Criteria

- [ ] All content sections use the AHA/TADA shell and save AHA notes to PocketBase
- [ ] Daily Food Journal saves date-stamped entries and is accessible daily (not just once)
- [ ] Five Principles display is visually engaging and each principle is expandable
- [ ] Food principle selection saves to PocketBase and connects to Habit Tracker
- [ ] Movement and Style sections save reflections to correct `section` keys
- [ ] Stress section correctly explains MACRO vs. controllable stressors
- [ ] Digital Detox 30-minute timer is functional and records completion
- [ ] Breathing exercise animates correctly and records reflection responses
- [ ] Sleep quality rating saves as a data point (for future progress tracking)
- [ ] Every content section ends with a TADA that connects to the Habit Tracker or a concrete app action
- [ ] All sections are gated (unlock in order, previous section must be started to unlock next)
