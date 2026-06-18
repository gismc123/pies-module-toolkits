# TASK_031: Streak Counter Display & Calculation Logic

**Phase**: PHASE_04 — Daily Habit & Streak System
**Category**: Logic + UI Component
**Priority**: Critical
**Estimated Effort**: 3 hours
**Depends On**: TASK_009 (streak engine spec), TASK_005 (streaks table), TASK_028 (check-in submits streak update)

---

## Description

Implement the streak calculation logic and build the streak counter UI component that appears in three locations: the module home screen, the Daily PIES Bites screen, and the Progress Dashboard. The streak counter is the primary psychological hook of the app.

## Implementation Notes

**Streak Service** (`src/shared/hooks/useStreak.ts`):
```typescript
export function useStreak(moduleId: string) {
  // Loads streak data from PocketBase for current user + moduleId
  // Calculates the current UI state per TASK_009 spec
  // Returns:
  return {
    currentStreak: number,           // from streaks.current_streak
    longestStreak: number,           // from streaks.longest_streak
    lastCheckInDate: Date | null,
    freezeAvailable: boolean,
    status: StreakStatus,            // see states below
    loading: boolean
  }
}
```

**StreakStatus enum** (from TASK_009 spec):
```typescript
type StreakStatus =
  | 'CHECKED_IN_TODAY'   // user already checked in today
  | 'PENDING_TODAY'      // streak active, today not yet checked in
  | 'FREEZE_USED'        // freeze was consumed last night
  | 'STREAK_BROKEN'      // streak reset to 0
  | 'NO_STREAK'          // new user, never checked in
```

**Streak Calculation** (client-side, per TASK_009 algorithm):
```typescript
function calculateStreakStatus(streak: StreakRow, today: string): StreakStatus {
  if (!streak.last_check_in_date) return 'NO_STREAK'
  if (streak.last_check_in_date === today) return 'CHECKED_IN_TODAY'
  
  const yesterday = subDays(new Date(today), 1)
  if (streak.last_check_in_date === format(yesterday, 'yyyy-MM-dd')) {
    return 'PENDING_TODAY'
  }
  
  // Missed more than yesterday — check if freeze was used
  if (streak.streak_freeze_available) {
    // freeze can still be applied — status is still pending with freeze note
    return 'PENDING_TODAY'  // freeze will auto-apply on next check-in
  }
  
  return 'STREAK_BROKEN'
}
```

**StreakCounter Component** (`src/shared/components/StreakCounter.tsx`):

Props: `{ moduleId: string, size: 'sm' | 'md' | 'lg' }`

**Size: 'lg'** (Daily PIES Bites screen, main focus):
```
  🔥  12
  day streak
  
  Longest: 18 days
```
- Flame emoji: 32px
- Number: 48px bold
- "day streak" label: 14px secondary
- "Longest: N days" below: 12px muted

**Size: 'md'** (Module Home header badge):
```
  🔥 12 day streak
```
- Inline, horizontal layout
- Flame: 20px, number: 20px bold, text: 14px

**Size: 'sm'** (Top header in AppShell):
```
  🔥 12
```
- Compact, just flame + number

**Status-Dependent Display**:
- `CHECKED_IN_TODAY`: teal color, full opacity, "✓ Checked in!"
- `PENDING_TODAY`: amber/orange color, "Keep your streak!"
- `FREEZE_USED`: teal with shield icon, "Freeze saved your streak!"
- `STREAK_BROKEN`: gray, 0, "Fresh start today"
- `NO_STREAK`: neutral, "Start your streak!"

**Streak Update on Check-In** (called from TASK_028 submit):
```typescript
async function updateStreak(userId: string, moduleId: string, today: string) {
  const streak = await getStreak(userId, moduleId)
  
  if (streak.last_check_in_date === today) return  // idempotent
  
  let newStreak = calculateNewStreak(streak, today)
  
  await pb.collection('streaks').update(streak.id, {
    current_streak: newStreak,
    longest_streak: Math.max(newStreak, streak.longest_streak),
    last_check_in_date: today
  })
}
```

## UX & Content Notes

The streak number is the primary psychological anchor. It should feel earned and visible. On the Daily PIES Bites screen, the streak counter should be the FIRST thing users see — above the checklist, large.

The transition animation when a streak increments (e.g., 11 → 12) should be a quick number odometer roll-up. Not too dramatic, just satisfying.

## Acceptance Criteria

- [ ] `useStreak` hook loads from `streaks` table and returns correct status
- [ ] All 5 StreakStatus values produce different display states
- [ ] Three size variants render correctly in their contexts
- [ ] `PENDING_TODAY` state shows amber/orange urgency color
- [ ] `CHECKED_IN_TODAY` state shows teal with "Checked in!" confirmation
- [ ] `STREAK_BROKEN` state resets to 0 with recovery message
- [ ] `updateStreak` is idempotent (same-day duplicate check-in doesn't increment)
- [ ] Streak counter animation plays when streak increments after check-in

## Source Reference

TASK_009 — Streak Engine Data Model & Service Definition (all algorithm details). ROADMAP.md — Engagement Mechanics: Streak System section.
