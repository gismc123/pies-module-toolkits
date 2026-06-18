# TASK_023: Stress — MACRO Stressor Identifier

**Phase**: PHASE_03 — Core Content Sections
**Category**: UI Component
**Priority**: High
**Estimated Effort**: 2 hours
**Depends On**: TASK_016 (section shell), TASK_006 (stress_inventory table)

---

## Description

Build the Stress section's MACRO stressor identification exercise. The key conceptual distinction is MACRO stressors = things outside the user's control (chronic situations, life circumstances) vs. micro-stressors = daily hassles. The app helps users identify and name their MACRO stressors and create an elimination plan for manageable stressors.

## Implementation Notes

**Concept Introduction** (before prompts):
A brief framing card:
> "MACRO stressors are the big, chronic stresses in your life — the ones that don't go away easily. Chronic pain, financial stress, a difficult relationship, a demanding job. These are REAL. You're not meant to 'just relax.' But naming them gives you power over how you respond."

Second framing note:
> "Below MACRO stressors are daily micro-stressors: traffic, a rude email, a bad sleep night. These are where you have the most control. Let's look at both."

**Prompt 1 — MACRO Stressors**:
- Label: "What are the MACRO stresses in your life?"
- Sub-label: "Things causing you chronic stress that you cannot immediately control"
- TextArea: auto-grow, minimum 4 lines
- Placeholder: "e.g., 'My marriage relationship is a constant source of anxiety,' 'I have ongoing back pain,' 'My job is unstable'"
- "This is only for your eyes" label

**Prompt 2 — Elimination Plan**:
- Label: "What stresses in your daily life will you eliminate?"
- Sub-label: "Focus on things you CAN control — even small changes matter"
- TextArea: auto-grow
- Suggestion chips: "Turn off news notifications", "Set phone down at dinner", "Reduce social media to 20 min/day", "Say no to one commitment", "Schedule buffer time between meetings"

**Save to `stress_inventory`**:
```typescript
const existing = await pb.collection('stress_inventory')
  .getFirstListItem(`user="${userId}"`).catch(() => null)
const data = { macro_stressors: prompt1Value, elimination_plan: prompt2Value }
if (existing) {
  await pb.collection('stress_inventory').update(existing.id, data)
} else {
  await pb.collection('stress_inventory').create({ user: userId, ...data })
}
```

Also save to `physical_journal_entries` with `section: 'stress'`:
- `prompt_key: 'stress_macro'` and `prompt_key: 'stress_elimination'`

**Section flow**: Step 1 of 2 (step 2 = TASK_024 Digital Detox Challenge)

**Tone guidance**:
- Acknowledge that MACRO stressors are REAL and valid — do not minimize them
- Do not offer solutions to the named MACRO stressors — the app holds space, it doesn't advise
- The elimination plan focuses on what the user CAN change
- Frame elimination as subtraction, not willpower: "What can you remove from your plate?"

## UX & Content Notes

This section touches on deeply personal territory — marriage stress, financial worry, health issues. The distinction between "things I can't control" (MACRO) and "things I can control" (daily habits) is therapeutically valuable and comes directly from the workbook's approach.

The user may write painful things here. The app's job is to hold it safely and without judgment. The "This is only for your eyes" label is especially important on the MACRO stressors prompt.

## Acceptance Criteria

- [ ] MACRO stressor concept is explained before the prompts with the correct framing
- [ ] Prompt 1 is clearly labeled for things outside the user's control
- [ ] Prompt 2 suggestion chips target controllable daily stressors
- [ ] Both prompts save to `stress_inventory` AND `physical_journal_entries`
- [ ] Section renders as step 1 of 2 within ContentSectionShell

## Source Reference

Workbook: Stress section — "MACRO Stressors" heading + "What stresses will you eliminate?" prompt. Lesson transcript on stress management.
