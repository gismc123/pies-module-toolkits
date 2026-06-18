# TASK_037: Life Plan — Step 3: COMMIT

**Phase**: PHASE_05 — Life Plan & Goal Setting
**Category**: UX Flow
**Priority**: Critical
**Estimated Effort**: 3–4 hours
**Depends On**: TASK_036 (CALENDAR complete — COMMIT uses top-ranked priority)

---

## Description

Build the COMMIT step — where the user transforms their #1 ranked priority into a specific, time-bound, measurable commitment. The output is a beautifully designed "commitment card" that the user can screenshot and share. This is the culminating personal commitment of the entire module.

## Implementation Notes

**Entry Point**: After CALENDAR completion OR from Life Plan home if steps 1–2 are done

**Pre-Fill from Step 2**:
- Load user's `life_plans.ranked_items[0]` (their #1 priority)
- Pre-fill "What is your most important goal?" with the Step 2 sentence for rank #1
- User can edit the pre-fill

**Input Fields** (sequential, one per screen):

**Screen 1 — The Goal**:
- "What is your MOST IMPORTANT goal right now?"
- Pre-filled from Step 2 rank #1 sentence
- TextArea (editable)
- Note: "Your goal could be something you ACHIEVE (like losing 20 pounds) or a HABIT you CREATE (like drinking water consistently)."

**Screen 2 — The Why**:
- "WHY is this goal important to you?"
- Pre-filled from Step 2 "why" for rank #1
- TextArea (editable)

**Screen 3 — The Connection**:
- "HOW will achieving this goal move you toward the person you want to be?"
- Open TextArea

**Screen 4 — Make it SMART**:
- Label: "Make your goal SMART:"
- 5 sub-inputs:
  - "Specific — What exactly will you do?" (text input)
  - "Measurable — How will you measure success?" (text input)
  - "Attainable — Is this challenging but achievable?" (text input, brief)
  - "Relevant — Why does this matter now?" (text input, brief)
  - "Time-Based — By when will you achieve it?" (date picker or text input)

**Screen 5 — Daily Habit**:
- "What is the daily habit you need to build to achieve this goal?"
- TextArea
- CTA below: "Add this to your Habit Tracker" → adds as a habit (TASK_030)

**Screen 6 — Accountability Partner**:
- "Who will hold you accountable?"
- Text input: name + optional note on how they'll support
- Suggested response: "I'll tell [name] about my goal and check in monthly"

**Commit Statement Builder** (Screen 7 — final):
Auto-generate the commit statement from inputs:
> "I COMMIT TO **[goal text]**, which I will measure by **[measurable metric]**, by **[end date]**."

Display this in a large, typographically designed box. Below it:
- "My accountability partner: [partner name]"
- "My daily habit: [daily habit]"

Then: CTA "Finalize My Commitment →"

**Commitment Card Display** (after finalize):
A beautifully designed full-screen card:
- "Your Best Self — Physical Attraction Toolkit" header
- Large type: "I COMMIT TO..."
- The commitment statement in elegant typography
- Accountability partner name
- A subtle background pattern or teal watermark
- "Share My Commitment" button → native share sheet (share as image if possible, or as text)
- "Save to My Life Plan" button → saves and returns to Life Plan home

**Save to PocketBase** (`life_plans` collection):
```typescript
{
  commit_statement: generated statement text,
  measurement_method: measurable input,
  end_date: date selected,
  accountability_partner: partner name,
  daily_habit: habit text
}
```

**Life Plan Module Completion**:
After COMMIT is saved, mark the Life Plan section as complete in `user_module_progress`.

## UX & Content Notes

The commitment card is designed to be screenshot-worthy. Many users will want to share it with their spouse, a friend, or save it as a phone wallpaper. The design should feel personal and aspirational — not corporate or clinical.

The "your goal could be something you ACHIEVE or a HABIT you CREATE" note is important — it normalizes both types of goals and prevents users from feeling like they need a dramatic transformation goal. A commitment to "drink water consistently" is as valid as "lose 20 pounds."

## Acceptance Criteria

- [ ] All 7 input screens display in sequence with back navigation
- [ ] Screen 1 pre-fills from Step 2 rank #1 sentence
- [ ] Screen 4 SMART sub-inputs all save individually
- [ ] Screen 5 "Add to Habit Tracker" works via TASK_030 integration
- [ ] Commit statement auto-generates with correct fill-in from inputs
- [ ] Commitment card displays as a share-worthy full-screen design
- [ ] Share button triggers native share API
- [ ] All inputs save to correct `life_plans` fields
- [ ] Life Plan section marks as complete in `user_module_progress`

## Source Reference

Workbook: Life Plan Worksheet — COMMIT step. The exact commit statement format: "I COMMIT TO ___, which I will measure by ___, by ___." Accountability partner field.
