# TASK_035: Life Plan — Step 1: CATALOG

**Phase**: PHASE_05 — Life Plan & Goal Setting
**Category**: UX Flow
**Priority**: Critical
**Estimated Effort**: 4–5 hours
**Depends On**: TASK_006 (life_plans table), TASK_016 (section shell pattern)

---

## Description

Build the CATALOG step of the Life Plan Worksheet — a deep, guided journaling exercise across 5 domains adapted from Life Crafting research (Schippers & Ziegler). This is the most extensive journaling exercise in the module: 15+ prompts across values, current self, relationships, career, and ideal self.

## Implementation Notes

**Entry Point**: Life Plan section on module home → Step 1 of 3

**Introduction Screen** (before prompts):
- Title: "Life Plan Worksheet — Step 1: CATALOG"
- Body: "This exercise is adapted from Life Crafting — a research-backed method for personal visioning. Take your time. There are no wrong answers. You'll use this in Step 2 to prioritize, and Step 3 to commit."
- Estimated time: "This typically takes 20–40 minutes. You can save and return at any time."
- "Begin Cataloging →" CTA

**Domain Navigation**:
- 5 domains, presented as a stepper/progress bar: Values → Current Self → Relationships → Career → Ideal Self
- User completes one domain, taps "Next Domain →" to advance
- Can return to any domain via the stepper to edit
- Within each domain: prompts shown one at a time (paginated)

**Domain 1 — Values & Passions** (`life_plans.values_passions` jsonb):
- Prompt 1.1: "What do you like to do?"
- Prompt 1.2: "What kind of relationships do you want to have?"
- Prompt 1.3: "What kind of career or vocation do you want?"
- Prompt 1.4: "What lifestyle choices would you like? (ideal day, vacations, day-to-day life)"

**Domain 2 — Current Self** (`life_plans.current_self` jsonb):
- Prompt 2.1: "What values and qualities do you admire in others?"
- Prompt 2.2: "What skills or characteristics would you like to have?"
- Prompt 2.3: "What habits of yours do you like? Which do you dislike?"

**Domain 3 — Relationships** (`life_plans.relationships` jsonb):
- Prompt 3.1: "Which relationships in your life energize you?"
- Prompt 3.2: "Which relationships deflate you?"
- Prompt 3.3: "What kinds of friends do you need in your life?"
- Prompt 3.4: "What is your ideal family life?"

**Domain 4 — Career/Vocation** (`life_plans.career_vocation` jsonb):
- Prompt 4.1: "What is important to you in a job or vocation?"
- Prompt 4.2: "What do you like to do in a career context?"
- Prompt 4.3: "What kind of people do you want to work with?"

**Domain 5 — Ideal Self** (`life_plans.ideal_self` jsonb):
- Prompt 5.1: "How would you describe your BEST POSSIBLE self?"
- Prompt 5.2: "What is your BEST POSSIBLE future? (Assume anything is possible.)"
- Prompt 5.3: "On the other hand, if NOTHING changes — who will you be?"

**Storage per domain** (jsonb object):
```typescript
// life_plans.values_passions
{
  "p1_like_to_do": "I love cooking, hiking with my family...",
  "p2_relationships": "Deep, trusting friendships...",
  "p3_career": "Something creative and independent...",
  "p4_lifestyle": "Morning routine, travel 2x year..."
}
```

**Auto-Save Pattern**:
- Auto-save after each prompt as the user types (1-second debounce)
- UPSERT to `life_plans` table — always safe to call multiple times
- "Auto-saved" indicator appears after each save
- User can close the app mid-domain and return to find exactly where they left off

**Return State**:
- On opening the Life Plan section: detect which domains are complete (any response in that domain's jsonb)
- Show a resume screen: "You've completed Domains 1–3. Resume with Domain 4?"
- User can choose to resume or review earlier domains

**"Skip" Behavior**:
- Prompts can be left blank — no forced responses
- "Skip this prompt" link at bottom of each prompt (subtle, small text)
- Skipped prompts saved as empty string in jsonb
- Domain counted as "visited" even if all prompts skipped

**Completion**:
- After Domain 5: "Step 1 complete! You've cataloged your values, relationships, and vision."
- CTA: "Continue to Step 2: Prioritize →"
- Mark `life_plans` record as step 1 complete via a `catalog_complete` boolean field (add to schema)

## UX & Content Notes

Domain 5 Prompt 5.3 ("if NOTHING changes") is deliberately confrontational — it uses contrast to motivate. The app should frame it gently: "Sometimes imagining the alternative helps clarify what we actually want. Answer honestly — there's no judgment here."

Domain 3 Prompt 3.2 ("which relationships deflate you?") may surface marriage tension. The app holds space — no response, no analysis, no suggestions. Just the question and blank space.

Prompt spacing is important: each prompt should have generous vertical space, a large text area, and nothing visually cluttered around it. This is a contemplative exercise.

## Acceptance Criteria

- [ ] 5-domain navigation stepper visible and functional
- [ ] All 15 prompts display in correct domain/order with exact text
- [ ] Responses auto-save to correct domain's jsonb in `life_plans`
- [ ] User can close app mid-exercise and resume from correct position
- [ ] "Skip" link available on every prompt
- [ ] Domain 5 completion triggers "Continue to Step 2" CTA
- [ ] UPSERT is idempotent (multiple saves don't create duplicate records)
- [ ] "This is only for your eyes" label present on all prompts

## Source Reference

Workbook: Life Plan Worksheet — CATALOG step, all 5 domains listed. Research cited: "Life Crafting as a way to find purpose and meaning in life" — Schippers & Ziegler.
