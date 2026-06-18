# TASK_008: Design System & Brand Theme

**Phase**: PHASE_01 — Foundation & Module Architecture
**Category**: UI Component
**Priority**: High
**Estimated Effort**: 4–6 hours
**Depends On**: TASK_003 (scaffold)

---

## Description

Define the complete design system for "Your Best Self": color tokens, typography, spacing, and primitive UI components. All visual decisions documented here become the single source of truth for every screen in the app. Mobile-first with 44px minimum touch targets.

## Implementation Notes

**Color Tokens** (`src/shared/styles/tokens.css`):
```css
:root {
  /* Brand */
  --color-teal:        #1a6b5e;
  --color-teal-light:  #2d8c7a;
  --color-teal-pale:   #e8f5f2;
  --color-cream:       #f5f0eb;
  --color-cream-dark:  #ede7df;

  /* Text */
  --color-text-primary:   #1a1a1a;
  --color-text-secondary: #5c5c5c;
  --color-text-muted:     #8a8a8a;
  --color-text-inverse:   #ffffff;

  /* State */
  --color-success:  #2d8c4e;
  --color-warning:  #d97706;
  --color-error:    #c0392b;

  /* Neutral */
  --color-gray-50:  #fafafa;
  --color-gray-100: #f4f4f5;
  --color-gray-200: #e4e4e7;
  --color-gray-400: #a1a1aa;
  --color-gray-600: #52525b;

  /* Spacing (4px base grid) */
  --space-1:  4px;
  --space-2:  8px;
  --space-3:  12px;
  --space-4:  16px;
  --space-5:  20px;
  --space-6:  24px;
  --space-8:  32px;
  --space-10: 40px;
  --space-12: 48px;
  --space-16: 64px;

  /* Typography */
  --font-sans: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
  --text-xs:   0.75rem;   /* 12px */
  --text-sm:   0.875rem;  /* 14px */
  --text-base: 1rem;      /* 16px */
  --text-lg:   1.125rem;  /* 18px */
  --text-xl:   1.25rem;   /* 20px */
  --text-2xl:  1.5rem;    /* 24px */
  --text-3xl:  1.875rem;  /* 30px */
  --font-normal:   400;
  --font-medium:   500;
  --font-semibold: 600;
  --font-bold:     700;

  /* Border radius */
  --radius-sm:   6px;
  --radius-md:   12px;
  --radius-lg:   16px;
  --radius-xl:   24px;
  --radius-full: 9999px;

  /* Shadows */
  --shadow-sm: 0 1px 2px rgba(0,0,0,0.05);
  --shadow-md: 0 4px 6px rgba(0,0,0,0.07);
  --shadow-lg: 0 10px 15px rgba(0,0,0,0.10);
}
```

**Primitive Components** (define as TypeScript + CSS Modules):

`Button` — variants: `primary` (teal fill), `secondary` (teal outline), `ghost` (transparent), `danger` (red). Sizes: `sm`, `md` (default, 44px height), `lg`. Always full-width on mobile. Loading state with spinner.

`Card` — white background, `--radius-lg`, `--shadow-sm`. Variants: `elevated` (shadow-md), `flat` (no shadow), `tinted` (cream bg).

`Input` — text input with label above, error text below, focus ring in teal, 44px height.

`TextArea` — multi-line input, auto-grow, character count optional.

`Slider` — range 1–10, teal fill, large thumb (44px tap target), value display above thumb. Used for assessment questions.

`ProgressBar` — horizontal bar, teal fill, rounded. Shows % complete.

`ProgressRing` — circular SVG progress indicator. Used for module completion %. Sizes: `sm` (32px), `md` (64px), `lg` (96px).

`Badge` — small pill, variants: `streak` (flame icon + number), `section` (section name), `locked` (lock icon).

`BottomSheet` — slides up from bottom, dismiss on backdrop tap or swipe down. Backdrop overlay.

`Modal` — centered dialog with backdrop. Used for milestones, celebrations.

`Checkbox` — large tappable area (full row), custom teal checkmark. Used for Daily PIES Bites.

`Toast` — transient notification at bottom of screen, above BottomNavBar. Types: success (teal), info, warning.

**Typography Scale** (`src/shared/styles/typography.css`):
- Heading 1: 30px bold — page titles
- Heading 2: 24px semibold — section headers
- Heading 3: 20px semibold — card headers
- Body: 16px regular — default text (never below 16px for readability)
- Caption: 14px — secondary labels, timestamps
- Overline: 12px uppercase tracking-wide — section labels, categories

**Dark Mode**: Optional stretch goal — CSS custom property overrides in `[data-theme="dark"]` selector.

## UX & Content Notes

Warmth is the dominant design mood. The teal + cream palette feels calming, not clinical. Avoid harsh whites and stark blacks. All interactive elements should feel slightly soft — the app handles emotionally vulnerable content.

Typography note: Use larger line heights (1.6–1.7) for journal prompts and long text, since users are writing introspective content and need visual comfort.

## Acceptance Criteria

- [ ] All color tokens defined in CSS custom properties and accessible project-wide
- [ ] All 10+ primitive components are implemented and accept their documented props/variants
- [ ] All interactive elements meet 44px minimum touch target
- [ ] Button loading states work correctly (spinner, disabled during load)
- [ ] BottomSheet and Modal components work with tap-to-dismiss
- [ ] Design system is documented in a `DESIGN.md` or Storybook (if time permits)
- [ ] No hardcoded colors or font sizes in component files — all use tokens

## Source Reference

ROADMAP.md — UX Copy Guidelines section, brand philosophy. Marriage Helper brand reference: teal primary color. "Fearlessly and wonderfully made" — warmth and encouragement over precision and structure.
