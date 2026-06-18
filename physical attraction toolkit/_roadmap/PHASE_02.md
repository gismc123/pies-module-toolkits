# PHASE 02: Onboarding & Assessment

**Phase Goal**: Guide the user through their first experience: welcome, initial self-reflection, and the 10-question Physical Self-Assessment baseline. Establish "where they are starting from" before any lesson content. This phase must feel safe, non-judgmental, and energizing.

**Prerequisite Phases**: PHASE_01 (auth, DB schema, navigation shell must exist)

**Complexity**: Medium

---

## Tasks in This Phase

| Task ID | Title | Category | Priority |
|---------|-------|----------|----------|
| TASK_010 | Welcome / Onboarding Flow Screens | UX Flow | Critical |
| TASK_011 | Physical Self-Assessment UI | UI Component | Critical |
| TASK_012 | Assessment Score Storage & Result Screen | Logic + UI Component | Critical |
| TASK_013 | Introduction Journal (4 Reflection Prompts) | UI Component | High |
| TASK_014 | Physical Attraction Baseline Reflection | UI Component | High |
| TASK_015 | Module Home Screen (Progress Overview) | UI Component | High |

---

## Task Descriptions

### TASK_010 — Welcome / Onboarding Flow Screens
3-4 screens that introduce the Physical Attraction module before the user starts. Screen 1: "Welcome to Your Best Self — Physical Attraction Toolkit" with the core message: physical attraction is about how you FEEL, not just how you look. Screen 2: How this module works — AHA moments, TADA actions, habit tracker. Screen 3: Instructions to take the assessment NOW (pre-test) and save it for comparison after completing the course. Screen 4: "Let's start by taking your baseline assessment." Only shown once (gated by `onboarding_complete` flag in user profile).

### TASK_011 — Physical Self-Assessment UI
Interactive 10-question self-rating tool from the workbook. Each question uses a 1–10 slider (labeled "Unattractive" to "Attractive"). Questions:
1. Physical fitness, muscle tone
2. Facial features you could alter (beard, makeup, teeth color, etc.)
3. Personal hygiene (body, teeth, hair, fragrances)
4. Eating habits
5. Posture
6. Way you dress
7. Good manners
8. Weight
9. Visibly healthy
10. Overall physical attractiveness

Score each as perceived by your spouse. Running total out of 100 shown as user answers. Framing text: "This is a baseline, not a judgment. Nearly everyone's score is less than they wish. That's okay — this is where you START."

### TASK_012 — Assessment Score Storage & Result Screen
Save assessment results to `physical_assessments` table with `assessment_type: 'pre'`. Result screen: show total score out of 100 with a warm message (never shame-inducing). Show which areas scored lowest as "areas of opportunity." Show a message like: "Your score of X/100 is your starting point. By the end of this toolkit, you'll take this again and see your growth." Store the assessment date and show it in the module home screen.

### TASK_013 — Introduction Journal (4 Reflection Prompts)
A journaling screen with 4 prompts from the workbook Introduction section:
1. "How do you feel about yourself?"
2. "What areas of your life do you wish were different? Why?"
3. "What areas of your life are you satisfied with? Why?"
4. "What do you hope to gain from this course?"
5. "Realistically, how do you wish your life would be different after completing this course?"

Each prompt has a multi-line text input. Responses are auto-saved to `physical_journal_entries` with `section: 'intro'`. Mark as optional but encourage completion. "This is only for your eyes."

### TASK_014 — Physical Attraction Baseline Reflection
A separate journaling screen with the Physical Attraction-specific prompts from the workbook:
1. "How do you feel about yourself physically?"
2. "On a scale of 1–10, how physically attractive do you feel? Why?"
3. "Not thinking about your looks — how do you FEEL in your body?"
4. "List three things you love about your body."
5. "What is your ideal physical routine?"
6. "How do you want to FEEL?"

This is the "feel-first" framing exercise from Lesson 1. The body scan visualization (close eyes, scan from head to toe, notice tightness/pain) should be prompted before the text inputs. Saved to `physical_journal_entries` with `section: 'body_awareness'`.

### TASK_015 — Module Home Screen (Progress Overview)
The Physical module's home screen. Shows:
- Current streak + last check-in badge
- Progress ring: sections completed / total sections
- "Today's Check-In" CTA (Daily PIES Bites — links to Phase 04)
- Section list with lock/unlock state (lessons unlock in order)
- Pre-assessment completion badge + date taken
- "Continue where you left off" button

This is the user's daily landing point. Must feel like a personal dashboard, not a course list.

---

## Success Criteria

- [ ] First-time user sees onboarding flow and cannot skip the pre-assessment
- [ ] All 10 assessment questions render with 1–10 sliders and running total score
- [ ] Assessment score saves to PocketBase with `assessment_type: 'pre'`
- [ ] Result screen never uses shaming language; frames score as starting point
- [ ] Introduction journal prompts save responses per-user in PocketBase
- [ ] Physical Attraction reflection ("how do you FEEL") is distinct from the assessment
- [ ] Module home screen shows accurate progress state
- [ ] Returning users bypass onboarding and land directly on module home
