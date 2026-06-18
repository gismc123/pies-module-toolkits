# TASK_007: App Navigation Shell

**Phase**: PHASE_01 — Foundation & Module Architecture
**Category**: UI Component
**Priority**: High
**Estimated Effort**: 3–4 hours
**Depends On**: TASK_003 (scaffold), TASK_004 (module registry), TASK_008 (design system)

---

## Description

Build the persistent app shell: bottom navigation bar (PIES tabs), top header, and the layout container that wraps all module content. This shell renders on every authenticated screen and adapts based on which modules are registered and unlocked.

## Implementation Notes

**`AppShell`** component (`src/shared/components/AppShell.tsx`):
```
┌─────────────────────────────────┐
│  Your Best Self  🔥12  [avatar] │  ← TopHeader
├─────────────────────────────────┤
│                                 │
│      <Outlet /> (module page)   │  ← Content area
│                                 │
├─────────────────────────────────┤
│  [P]  [I]  [E]  [S]             │  ← BottomNavBar
└─────────────────────────────────┘
```

**`TopHeader`** (`src/shared/components/TopHeader.tsx`):
- Left: App name "Your Best Self" (logo or wordmark)
- Center: nothing (or contextual page title passed as prop)
- Right: Streak badge (flame icon + current streak number) + profile avatar tap area
- Height: 56px, fixed at top, safe area aware (iOS notch)
- Background: white/cream, subtle shadow

**`BottomNavBar`** (`src/shared/components/BottomNavBar.tsx`):
- Reads registered modules from module registry
- 4 tab positions: Physical (P), Intellectual (I), Emotional (E), Spiritual (S)
- Physical tab: active, teal icon + label, full opacity
- I/E/S tabs: locked state — gray icon + lock overlay, reduced opacity
- Tapping a locked tab: shows a bottom sheet "This module is coming soon. Stay focused on Physical Attraction for now."
- Active tab: teal color, slightly larger icon, label visible
- Inactive tabs: gray color, label hidden (icon only on mobile to save space)
- Height: 64px + safe area bottom, fixed at bottom

**Mobile considerations**:
- 44px minimum tap target for all nav tabs
- `padding-bottom: env(safe-area-inset-bottom)` for iPhone home indicator area
- Content area: `padding-top: 56px; padding-bottom: 64px + safe-area` to avoid overlap

**Locked Module Bottom Sheet**:
- Title: "Intellectual Attraction — Coming Soon"
- Body: "Complete the Physical Attraction Toolkit first. You're building your best self, one step at a time."
- CTA: "Back to Physical" → closes sheet

**TypeScript**: `AppShell` accepts no props — reads all state from context/hooks. Module route awareness via `useLocation()`.

## UX & Content Notes

The navigation is the user's constant anchor. It should be clean, uncluttered, and calming. The teal color on the active Physical tab is the primary brand touchpoint users see every session.

Physical tab icon idea: a simple human figure silhouette or a leaf/body icon.

## Acceptance Criteria

- [ ] AppShell renders with top header, scrollable content area, and bottom nav bar
- [ ] Physical tab is active with teal color when on any `/physical/*` route
- [ ] Streak badge in top header shows current streak number from `streaks` table
- [ ] Tapping I, E, S tabs shows "coming soon" bottom sheet instead of navigating
- [ ] All touch targets are minimum 44×44px
- [ ] Safe area insets apply correctly on iOS (test in mobile Safari)
- [ ] Content does not overlap with top header or bottom nav bar when scrolling

## Source Reference

ROADMAP.md — Module Interface Contract and navigation shell description. PIESModuleInterface's `isUnlocked()` method determines locked/active state for each tab.
