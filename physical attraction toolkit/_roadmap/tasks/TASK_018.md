# TASK_018: Food — Five Principles for the Fridge Display

**Phase**: PHASE_03 — Core Content Sections
**Category**: Content
**Priority**: Critical
**Estimated Effort**: 2–3 hours
**Depends On**: TASK_016 (section shell), TASK_008 (design system)

---

## Description

Build the "5 Principles for the Fridge" display — a beautifully designed, browsable reference card screen showing the 5 food principles from the workbook. These principles are meant to be internalized, not just read once. The screen should feel like a keepsake reference card users return to.

## Implementation Notes

**The 5 Principles** (exact workbook text):
1. Stop drinking your calories (sugar, milk, coffee-based drinks, smoothies)
2. Drink 50% of your body weight in ounces of water daily
3. Focus on low calorie-dense foods
4. Eat 2 healthy meals a day (plate: ½ greens, ¼ protein, ¼ starch/fruit)
5. Throw away your trigger foods — and don't buy them again

**Card Design** (one card per principle):
- Numbered circle at top-left: large teal circle with white number (matches workbook's bubble design)
- Principle text: large, bold headline
- Expandable "Why this works" section (tap to expand):
  - Principle 1 explanation: "Liquid calories don't trigger satiety like solid food. Switching beverages is the fastest, least-painful nutrition change."
  - Principle 2: "Most people are chronically dehydrated. Hunger is often thirst. This single habit changes energy levels noticeably within days."
  - Principle 3: "Low calorie-dense foods (vegetables, fruits, lean protein) fill your plate and stomach without overloading calories. You can eat MORE and feel MORE satisfied."
  - Principle 4: "Half your plate greens = guaranteed fiber and micronutrients with minimal calories. The ¼ protein and ¼ starch structure prevents over-eating any one macro."
  - Principle 5: "Willpower is finite. Removing temptation is more effective than resisting it. If the food isn't in the house, you won't eat it at 10pm."

**Layout Options**:
- Option A: Horizontal scroll carousel (one card fills the screen, swipe to next)
- Option B: Vertical scroll with all 5 cards stacked (expandable accordion)

Recommend Option A (carousel) — it creates a deliberate "one at a time" reading experience that mirrors how you'd read each principle before putting it on your fridge.

**Share Button** (on each card):
- Native share sheet: shares the principle text as plain text
- No special design needed — use browser's native share API
- For users who literally want to print/text it to a partner

**Plate Diagram** (Principle 4):
- Simple visual showing ½ green + ¼ protein + ¼ starch
- SVG or CSS illustration (no image dependencies)
- Pie/pie-like circle divided into sections with colors

**Navigation**:
- This screen is Step 1 of the Food — 5 Principles section within ContentSectionShell
- Step 2 = TASK_019 (principle self-assessment)
- Progress: "1 of 2"

## UX & Content Notes

These principles should feel approachable, not clinical. The workbook intentionally keeps them practical and un-preachy — "take it or leave it" is the tone. The expandable "why it works" sections honor users who want more rationale without imposing it on users who just want the rule.

Principle 5 ("throw away trigger foods") is the boldest/most behavioral. The "why" expansion should acknowledge this takes courage: "This one is hard. But the research on willpower depletion shows it's easier to remove temptation than to resist it consistently."

## Acceptance Criteria

- [ ] All 5 principles displayed with exact workbook text
- [ ] Numbered teal circles match workbook visual style
- [ ] Each principle has an expandable "Why this works" section
- [ ] Plate diagram (½ / ¼ / ¼) appears on Principle 4
- [ ] Share button uses native share API with principle text as share content
- [ ] Screen renders correctly inside ContentSectionShell as step 1 of 2
- [ ] User can swipe/scroll through all 5 and navigate back to any

## Source Reference

Workbook: Food section — "5 Principles for the Fridge" (titled list with teal numbered bubbles). All 5 principles listed verbatim.
