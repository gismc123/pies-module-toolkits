# TASK_032: Streak Recovery Mechanic (Grace Period / Freeze)

**Phase**: PHASE_04 — Daily Habit & Streak System
**Category**: Logic
**Priority**: High
**Estimated Effort**: 2 hours
**Depends On**: TASK_031 (streak counter), TASK_005 (streaks table with freeze fields)

---

## Description

Implement the streak freeze mechanic — the single most important retention feature in the app. When a user misses a day, the freeze auto-applies to protect their streak. Without this, a single missed day ends the streak and causes "why bother" abandonment.

## Implementation Notes

**Freeze Rules** (from TASK_009 spec):
1. Users get 1 freeze per 30-day period
2. Freeze auto-applies on the first missed day
3. After freeze is used, a second missed day resets the streak to 0
4. Freeze refills 30 days after last use (rolling, not calendar-month reset)
5. Maximum 1 freeze at any time (no stacking)

**Freeze Check Logic** (runs on app open OR on check-in):
```typescript
async function checkAndApplyFreeze(userId: string, moduleId: string) {
  const streak = await getStreak(userId, moduleId)
  const today = format(new Date(), 'yyyy-MM-dd')
  const yesterday = format(subDays(new Date(), 1), 'yyyy-MM-dd')
  
  if (!streak.last_check_in_date) return  // no streak to protect
  if (streak.last_check_in_date === today) return  // checked in today, all good
  if (streak.last_check_in_date === yesterday) return  // only missed today, not yet broken
  
  // Missed at least 1 day before yesterday
  const missedDays = differenceInDays(new Date(today), new Date(streak.last_check_in_date))
  
  if (missedDays === 2 && streak.streak_freeze_available) {
    // Exactly 1 missed day — apply freeze
    await pb.collection('streaks').update(streak.id, {
      streak_freeze_available: false,
      streak_freeze_last_reset: today,
      last_check_in_date: yesterday  // treat as if checked in yesterday
    })
    
    // Set a flag to show "freeze saved you" notification to user
    return { freezeApplied: true, savedStreak: streak.current_streak }
  }
  
  if (missedDays > 2 || (missedDays === 2 && !streak.streak_freeze_available)) {
    // Streak is broken
    await pb.collection('streaks').update(streak.id, {
      current_streak: 0,
      last_check_in_date: null
    })
    
    return { streakBroken: true, previousStreak: streak.current_streak }
  }
}
```

**Freeze Refill Logic** (runs on app open):
```typescript
async function checkFreezeRefill(userId: string, moduleId: string) {
  const streak = await getStreak(userId, moduleId)
  
  if (streak.streak_freeze_available) return  // already has freeze
  if (!streak.streak_freeze_last_reset) return  // never used
  
  const daysSinceReset = differenceInDays(new Date(), new Date(streak.streak_freeze_last_reset))
  if (daysSinceReset >= 30) {
    await pb.collection('streaks').update(streak.id, {
      streak_freeze_available: true
    })
  }
}
```

**Freeze UI Elements**:

1. **Freeze Badge** (shown on Daily PIES Bites screen, below streak counter):
   - When freeze available: 🛡️ "Streak freeze available — protects you on 1 missed day"
   - When freeze used: 🛡️ "Freeze used — stay consistent!" (grayed out shield)
   - When streak broken: no badge

2. **Freeze Saved Banner** (shown on first app open after freeze auto-applied):
   - Full-width teal banner: "🛡️ Your streak freeze saved your [N]-day streak last night. Check in today to keep going!"
   - Dismissable after 5 seconds or on tap
   - Shown once per freeze use, then cleared

3. **Streak Broken Message** (shown when streak resets to 0):
   - Not a banner — instead shown as the streak counter state with messaging
   - "Yesterday was tough. Today is a fresh start. Let's rebuild." (exact message from TASK_009)
   - The "0 day streak" counter shows in gray
   - Quick CTA: "Start your new streak →" (links to Daily PIES Bites check-in)

**Freeze Refill Notification** (shown after 30-day refill):
- On next app open after refill: subtle toast — "🛡️ Your streak freeze has refreshed!"
- Not a push notification — in-app only

## UX & Content Notes

The freeze mechanic is psychologically powerful precisely because it removes the all-or-nothing trap. Research from Duolingo and Snapchat shows that users who lose streaks have much higher churn rates — the freeze is a direct retention intervention.

The auto-apply behavior (rather than requiring the user to manually "use" the freeze) reduces friction and ensures it works even when the user doesn't open the app to see they missed a day.

## Acceptance Criteria

- [ ] Freeze auto-applies when exactly 1 day has been missed and freeze is available
- [ ] Freeze does NOT apply when 2+ days have been missed (streak resets)
- [ ] `streak_freeze_available` sets to `false` after use
- [ ] `streak_freeze_last_reset` records the date of use
- [ ] Freeze refills after 30 days (checked on app open)
- [ ] "Freeze saved you" banner shows on first open after freeze applied
- [ ] "Streak broken" state shows recovery message with correct previous streak
- [ ] Freeze badge shows correct state (available / used)
- [ ] All streak updates are idempotent (safe to call multiple times)

## Source Reference

TASK_009 — Streak Engine spec, freeze rules section. ROADMAP.md — Engagement Mechanics, Streak System with "recovery mechanic."
