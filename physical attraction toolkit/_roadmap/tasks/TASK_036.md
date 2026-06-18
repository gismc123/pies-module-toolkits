# TASK_036: Life Plan — Step 2: CALENDAR (Priority Ranking)

**Phase**: PHASE_05 — Life Plan & Goal Setting
**Category**: UX Flow
**Priority**: Critical
**Estimated Effort**: 4–5 hours
**Depends On**: TASK_035 (CATALOG complete — Step 2 requires Step 1 data)

---

## Description

Build the CALENDAR step — a multi-stage prioritization process that takes the user's CATALOG responses and guides them through highlighting, narrowing, sentence-building, explaining, and ranking their most important life priorities. This is the analytical complement to CATALOG's expansive brainstorm.

## Implementation Notes

**Entry Point**: After CATALOG completion OR from Life Plan home if CATALOG already done

**Step 2 Overview Screen** (shown first):
- Title: "Step 2: CALENDAR — Prioritize What Matters Most"
- Body: "You've written down what matters. Now we'll identify the most important things and rank them. This takes about 10–15 minutes."
- Sub-steps shown: Highlight → Narrow → Sentence → Why → Rank
- "Let's Start →"

**Step 2a — HIGHLIGHT**:
- Show all user's CATALOG responses in a scrollable review
- Each response appears as a text block with a "Highlight" toggle (tap to highlight, turns yellow/amber)
- Instruction: "Tap the responses that feel most important to you. Try to highlight 10–12 items."
- Items can be whole paragraphs or key phrases (the app highlights the entire response block)
- Counter: "Highlighted: X items"
- "Continue with these highlights →" CTA (enabled when at least 3 highlighted)
- Saves `life_plans.priority_items` as array of selected response keys

**Step 2b — NARROW**:
- Show only highlighted items (from step 2a)
- Instruction: "Now narrow down to your 6–8 most important. Tap items to un-highlight them."
- Items start highlighted; tapping removes them
- Counter: "Keeping: X items" (with visual indicator when below 6 or above 8)
- If user tries to continue with >8: soft warning "Try to narrow to 8 or fewer for the next step to work well."
- "These are my top priorities →" CTA

**Step 2c — SENTENCE IT**:
- Show each remaining item (6–8) as a card
- Each card: original text (collapsible/small) + one text input: "In one sentence: ___"
- Instruction: "Condense each priority into a single clear sentence."
- Auto-save per input
- All inputs required before continuing (show which are empty)

**Step 2d — EXPLAIN WHY**:
- Same cards as 2c, now with a second text area per card: "Why this is important to me: ___"
- Instruction: "Below each sentence, briefly explain why this matters to you. The 'why' creates commitment."
- Auto-save per input
- Optional but encouraged — soft nudge if left blank

**Step 2e — RANK**:
- Show all items (with their 1-sentence summaries) as a drag-to-reorder list
- Instruction: "Drag to rank your priorities. Most important = #1."
- Number badges on left: 1, 2, 3... update as user drags
- Question at bottom: "Is the item ranked #1 truly your most important priority right now? Could any of these be combined?"
- TextArea: optional "Notes on my ranking" field
- "My ranking feels right →" CTA

**Save Final Ranking** to `life_plans`:
```typescript
{
  priority_items: ['values.p1_like_to_do', 'relationships.p3_friends', ...],  // highlighted keys
  ranked_items: [
    { key: 'relationships.p3_friends', sentence: '...', why: '...', rank: 1 },
    { key: 'values.p1_like_to_do', sentence: '...', why: '...', rank: 2 },
    ...
  ]
}
```

**Completion**:
- "Step 2 complete! Your top priority is: [#1 ranked item sentence]"
- Show the #1 ranked item prominently
- "Continue to Step 3: Commit →"

**Technical Note — Drag to Rank on Mobile**:
- Use a touch-friendly drag library (react-beautiful-dnd or dnd-kit)
- The ranked list must have long-press to initiate drag on mobile (not tap, which conflicts with selection)
- Auto-scroll when dragging near top or bottom of list

## UX & Content Notes

Step 2 is cognitively demanding — the most complex UX flow in the module. The sequential sub-steps (Highlight → Narrow → Sentence → Why → Rank) are intentional cognitive scaffolding from the Life Crafting research. Each sub-step primes the user for the next.

The narrowing from 10–12 → 6–8 is important — users who must choose feel more committed than users who pick from a pre-set number. The experience of deliberate elimination creates investment.

## Acceptance Criteria

- [ ] HIGHLIGHT step shows all CATALOG responses with tap-to-highlight mechanic
- [ ] Highlighted items count shown, minimum 3 required to continue
- [ ] NARROW step shows only highlighted items, with tap-to-remove mechanic
- [ ] SENTENCE step shows input for each remaining item, all required before continuing
- [ ] WHY step shows second input per item, optional but nudged
- [ ] RANK step uses drag-to-reorder with rank numbers that update during drag
- [ ] Mobile drag works via long-press-to-initiate
- [ ] Final ranking saves to `life_plans.ranked_items` as ordered array
- [ ] Completion screen shows #1 ranked item prominently

## Source Reference

Workbook: Life Plan Worksheet — CALENDAR step (Highlight → Narrow → Sentence → Rank process).
