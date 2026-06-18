# TASK_046: PWA Manifest & Service Worker (Offline-First)

**Phase**: PHASE_06 — Rewards, Progress & Polish
**Category**: PWA
**Priority**: Critical
**Estimated Effort**: 4–5 hours
**Depends On**: TASK_003 (Vite PWA plugin configured), TASK_033 (notifications — service worker must be compatible)

---

## Description

Configure the full PWA capabilities: web app manifest (for "Add to Home Screen"), service worker with offline caching strategy (Workbox), background sync for offline data, and the in-app "Add to Home Screen" prompt. After this task, the app is a fully installable PWA that works without an internet connection for core features.

## Implementation Notes

**Web App Manifest** (`vite.config.ts` → `VitePWA` plugin manifest section):
```typescript
manifest: {
  name: 'Your Best Self',
  short_name: 'YBS',
  description: 'Physical, Intellectual, Emotional, Spiritual growth toolkit.',
  theme_color: '#1a6b5e',
  background_color: '#f5f0eb',
  display: 'standalone',
  orientation: 'portrait',
  start_url: '/',
  scope: '/',
  icons: [
    { src: '/icons/icon-192.png', sizes: '192x192', type: 'image/png' },
    { src: '/icons/icon-512.png', sizes: '512x512', type: 'image/png' },
    { src: '/icons/icon-512-maskable.png', sizes: '512x512', type: 'image/png', purpose: 'maskable' }
  ],
  screenshots: [
    { src: '/screenshots/home.png', sizes: '390x844', type: 'image/png', form_factor: 'narrow' }
  ]
}
```

**Required Icon Assets** (to be created by design):
- `public/icons/icon-192.png` — 192×192px app icon
- `public/icons/icon-512.png` — 512×512px app icon
- `public/icons/icon-512-maskable.png` — 512×512px with safe area padding for Android adaptive icons
- `public/screenshots/home.png` — home screen screenshot (used in install dialog on some Android devices)

**Workbox Configuration** (within `VitePWA` plugin):
```typescript
workbox: {
  globPatterns: ['**/*.{js,css,html,ico,png,svg,woff,woff2}'],
  runtimeCaching: [
    {
      // App Shell: Cache-First
      urlPattern: /^https:\/\/your-app\.com\/((?!api\/).)*$/,
      handler: 'CacheFirst',
      options: { cacheName: 'app-shell', expiration: { maxEntries: 20, maxAgeSeconds: 86400 * 7 } }
    },
    {
      // PocketBase API: Network-First with fallback
      urlPattern: /\/api\/collections\/.*/,
      handler: 'NetworkFirst',
      options: {
        cacheName: 'pocketbase-api',
        networkTimeoutSeconds: 5,
        expiration: { maxEntries: 50, maxAgeSeconds: 86400 }
      }
    },
    {
      // PocketBase Auth: Network-Only (never cache tokens)
      urlPattern: /\/api\/collections\/users\/auth.*/,
      handler: 'NetworkOnly'
    }
  ]
}
```

**Offline Strategy Summary**:
- HTML/JS/CSS/images: Cache-First (app loads instantly even offline)
- PocketBase data API (`/api/collections/*`): Network-First (fresh data when online, cached data when offline)
- PocketBase auth (`/api/collections/users/auth*`): Network-Only (never cache auth tokens)

**Background Sync** (for offline writes):
When user writes journal entries or submits a check-in while offline:
1. Attempt normal PocketBase create/update — if fails (network error), catch the error
2. Save to IndexedDB queue: `{ operation: 'create', collection: 'physical_journal_entries', data: {...} }`
3. Register background sync: `navigator.serviceWorker.ready.then(sw => sw.sync.register('sync-offline-writes'))`
4. Service worker listens for `sync` event: processes queue and retries inserts
5. On successful sync: clear queue entry
6. Show toast when sync completes: "Your offline entries have been saved."

**Offline UI**:
- Detect offline: `window.addEventListener('offline', ...)` and `window.addEventListener('online', ...)`
- When offline: show persistent banner at top: "You're offline. Your changes will sync when you reconnect."
- No features should completely break offline — journal writing, habit tapping, and reading cached content all work

**"Add to Home Screen" Prompt**:
- Listen for `beforeinstallprompt` event (Chrome/Android)
- Store the event: `deferredPrompt = event`
- Show in-app banner after user's 3rd session (tracked in localStorage)
- Banner placement: Module Home screen, below the daily check-in CTA, non-intrusive
- Banner content: "📱 For the best experience, add this to your home screen." + "Add →" button
- On "Add →": `deferredPrompt.prompt()` → shows native install dialog
- On dismiss: `localStorage.setItem('install-prompt-dismissed', 'true')` — never show again

**iOS "Add to Home Screen" Instructions**:
- iOS Safari does not support `beforeinstallprompt`
- Detect iOS Safari: show a custom instruction sheet on 3rd session
- Sheet content: "Add to Home Screen: Tap the Share button (↑) → tap 'Add to Home Screen'"
- With screenshots/illustrations
- Dismissable, not shown again after dismissed

## UX & Content Notes

The PWA installation is what transforms this from "a website I visit" to "my personal growth app on my phone." This is the key to daily habit formation — app icon on home screen = better retention than mobile web bookmark.

The offline banner must be visible but not alarming. Journal writing and habit tracking are emotional activities — technical error messages should feel calm and reassuring, not concerning.

## Acceptance Criteria

- [ ] Web App Manifest is valid (`manifest.json` passes Lighthouse PWA audit)
- [ ] All required icon sizes exist (192, 512, maskable)
- [ ] App passes Chrome's "Add to Home Screen" eligibility criteria (HTTPS, service worker, manifest)
- [ ] Service worker is registered and Workbox caching is active
- [ ] App loads from cache when offline (after first online visit)
- [ ] PocketBase data reads return cached data when offline
- [ ] Auth routes use Network-Only (tokens never cached)
- [ ] Background sync queues offline writes and processes on reconnect
- [ ] Offline banner appears when network is lost
- [ ] In-app "Add to Home Screen" prompt shows after 3rd session on Android
- [ ] iOS instruction sheet shows after 3rd session on iOS Safari
- [ ] Both banners are dismissable and not shown after dismiss

## Source Reference

ROADMAP.md — PWA installability requirement. Vite PWA plugin documentation. Workbox caching strategies. Web Push specification for background sync.
