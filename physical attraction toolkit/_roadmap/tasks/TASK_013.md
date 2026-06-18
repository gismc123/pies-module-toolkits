# TASK_013: Introduction Journal (5 Reflection Prompts)

**Phase**: PHASE_02 — Onboarding & Assessment
**Category**: UI Component
**Priority**: High
**Estimated Effort**: 2–3 hours
**Depends On**: TASK_006 (physical_journal_entries table), TASK_008 (design system)

---

## Description

Build the Introduction section journaling screen — the first opportunity for the user to reflect on where they are and what they hope to gain. These 5 prompts establish the user's baseline self-perception before any lesson content is consumed.

## Implementation Notes

**Prompts** (from workbook Introduction section):
1. "How do you feel about yourself?"
2. "What areas of your life do you wish were different? Why?"
3. "What areas of your life are you satisfied with? Why?"
4. "What do you hope to gain from this course?"
5. "Realistically, how do you wish your life would be different after completing this course?"

**Data Keys** (for `prompt_key` column in `physical_journal_entries`):
1. `intro_feel_about_self`
2. `intro_wish_different`
3. `intro_satisfied_with`
4. `intro_hope_to_gain`
5. `intro_wish_after`

**Layout Options**:
- Option A: One prompt per screen (paginated, like the assessment) — recommended for reflection depth
- Option B: All 5 on a single scrollable page with generous spacing

Recommend Option A for the same reason as the assessment — pacing creates intentionality.

**Per-Prompt Screen**:
- Header: "Your Toolkit — Introduction"
- Prompt question (large, warm typography — this is an invitation, not a form field label)
- Large TextArea (auto-grow, minimum 4 lines visible)
- Auto-save on every keystroke (debounced 1 second) — no "Save" button needed
- "Auto-saved" indicator appears briefly in corner after save
- "This is only for your eyes" badge — small teal text at top of each input field
- Navigation: back/next arrows, progress indicator (1 of 5, 2 of 5, etc.)

**Completion**:
- After prompt 5: "Nice work. Take your time with these — you can come back and add more anytime."
- Button: "Continue to Physical Attraction →" → navigates to TASK_014

**Mark-as-complete Logic**:
- Section is "complete" once at least prompt 1 is answered (not requiring all 5)
- But prompt all 5 be answered before continuing — show "You have X unanswered prompts" if they skip

**Returning to Prompts**:
- These prompts are always accessible from the Module Home screen under "Introduction" section
- User can edit responses at any time — updates `updated_at` in DB

**Upsert Pattern**:
```typescript
// PocketBase: fetch existing record and update, or create if not found
const existing = await pb.collection('physical_journal_entries')
  .getFirstListItem(`user="${userId}" && section="intro" && prompt_key="intro_feel_about_self"`)
  .catch(() => null)
if (existing) {
  await pb.collection('physical_journal_entries').update(existing.id, { response: textValue })
} else {
  await pb.collection('physical_journal_entries').create({
    user: userId, section: 'intro', prompt_key: 'intro_feel_about_self', response: textValue
  })
}
```

## UX & Content Notes

The "This is only for your eyes" label is directly from Lesson 1 transcript. The instructor emphasizes this multiple times when introducing journal exercises — it's a privacy reassurance that lowers the barrier to honest reflection. Display it on every journal prompt in the app.

Prompt 2 and 5 ("wish were different") may surface marriage pain points. The app does not respond to or analyze these — it just holds space. Never suggest what the user should write.

## Acceptance Criteria

- [ ] All 5 prompts display in correct order with exact workbook text
- [ ] Responses auto-save to `physical_journal_entries` with `section: 'intro'` and correct `prompt_key`
- [ ] "This is only for your eyes" text appears on each prompt
- [ ] Auto-save indicator shows and hides correctly
- [ ] User can navigate back and forward between prompts
- [ ] Responses persist between app sessions (loaded from PocketBase on screen open)
- [ ] Section is accessible from module home screen for future editing

## Source Reference

Workbook: Introduction section — 5 reflection prompts listed on the introductory worksheet page.
