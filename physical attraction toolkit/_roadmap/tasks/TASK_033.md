# TASK_033: Daily Check-In Notification System

**Phase**: PHASE_04 — Daily Habit & Streak System
**Category**: PWA
**Priority**: High
**Estimated Effort**: 3–4 hours
**Depends On**: TASK_028 (daily check-in), TASK_046 (service worker — coordinate timing)

---

## Description

Implement push notifications that remind users to complete their daily PIES Bites check-in at their chosen time. The notification deep-links to the check-in screen. Critically: notifications must NOT fire if the user already checked in today.

## Implementation Notes

**Permission Request** (from TASK_010 onboarding flow):
- Asked during onboarding Screen 4 ("Stay accountable with daily reminders")
- Copy: "We'll nudge you once a day at your chosen time. You can turn this off anytime."
- On allow: `Notification.requestPermission()` → if granted, save permission state + register subscription
- On deny: set `user_profiles.notifications_enabled = false`, never ask again

**User Time Preference**:
- Saved to `user_profiles.preferred_check_in_time` (e.g., `08:00:00`)
- Changeable in Settings (not built in Phase 04, but the data model supports it)

**Notification Content** (rotating messages):
```typescript
const notificationMessages = [
  {
    title: "Your Best Self — Daily Check-In",
    body: "How's your body feeling today? 60 seconds to check in. 🔥"
  },
  {
    title: "Your Best Self",
    body: "Keep your streak alive! Your daily check-in is waiting. 🛡️"
  },
  {
    title: "Daily PIES Bites",
    body: "1 minute of breathing. 2 healthy meals. It's check-in time."
  },
  {
    title: "Your Best Self",
    body: "Fearlessly and wonderfully made — check in to keep that streak."
  }
]
```

**Notification Technical Implementation Options**:

**Option A — Service Worker Scheduled Notification** (simpler, works offline):
- Service worker checks localStorage for `lastCheckInDate` on a recurring basis
- If today's date !== last check-in date AND current time >= preferred_check_in_time: fire notification
- Limitation: service worker scheduling is unreliable on iOS (not supported)

**Option B — PocketBase Hook + Web Push** (more reliable):
- PocketBase scheduled hook (`pb_hooks/daily_notification.pb.js`) runs on a cron schedule
- For each user with `notifications_enabled = true`: check if they've checked in today
  - If not: send Web Push notification via their stored subscription endpoint
- Store push subscription in `users.push_subscription` (json field)
- Store subscription on permission grant: `pushManager.subscribe()` → save subscription object

**Recommendation**: Option B for production reliability. Option A as fallback for iOS.

**Push Subscription Save**:
```typescript
async function savePushSubscription(userId: string, subscription: PushSubscription) {
  await pb.collection('users').update(userId, {
    push_subscription: subscription.toJSON(),
    notifications_enabled: true
  })
}
```

**Notification Tap → Deep Link**:
- Notification `url` field: `/physical/daily`
- Service worker `notificationclick` event: `clients.openWindow('/physical/daily')`

**"Not Today" Intelligence** (check before sending):
- Before sending notification: query `daily_pies_bites` for today's entry for this user
- If entry exists: skip notification (user already checked in)
- This query runs in the Edge Function before sending each notification

**Settings Controls** (document for future Settings screen):
- Toggle: Notifications on/off
- Time selector: change preferred_check_in_time
- "Test notification" button (sends immediately)

**iOS Limitations**:
- iOS 16.4+ supports Web Push on PWA installed to home screen
- iOS Safari < 16.4: no push support — show informational message: "For daily reminders on iPhone, install this app to your home screen and update to iOS 16.4+"

## UX & Content Notes

The notification is the Cue in the Cue → Routine → Reward habit loop. Without the cue, many users will forget to open the app daily. This is not a "nice to have" — it's a core retention mechanism.

The notification copy should feel personal, not spammy. Rotating messages prevent banner blindness. Connecting to the streak ("Keep your N-day streak") is more motivating than generic reminders.

## Acceptance Criteria

- [ ] Permission is requested during onboarding and user choice is saved
- [ ] Push subscription is saved to `user_profiles.push_subscription`
- [ ] Notifications send at user's preferred time (±5 minutes acceptable)
- [ ] Notification does NOT fire if user has already checked in today
- [ ] Notification tap deep-links to `/physical/daily` check-in screen
- [ ] Notification copy rotates through the 4 defined messages
- [ ] User can disable notifications without affecting any other app feature
- [ ] iOS 16.4+ push works when app is installed to home screen

## Source Reference

ROADMAP.md — Engagement Mechanics: daily notifications. TASK_009 — Streak Engine: Cue → Routine → Reward loop definition.
