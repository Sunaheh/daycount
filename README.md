# Daycount PWA

Installable, offline-capable version of Daycount with local notifications.

## Deploy (GitHub Pages)

Upload `index.html`, `manifest.webmanifest`, `service-worker.js` and the
`icons/` folder to the root of the repository, then set repo
**Settings → Pages → Build and deployment → Source: Deploy from a branch**
(`main`, `/ (root)`).

Important: entries are stored in `localStorage`, which is tied to the exact
origin (domain) and path. If you deploy to the **same URL** as your current
Daycount, your existing entries carry over automatically. If you deploy to a
new domain/path, export a JSON backup from the old version first, then import
it in the new one (Backup → Replace All).

PWAs require HTTPS (or `localhost` for testing). Opening `index.html` as a
local file still works as a plain web app, but install/offline/notifications
won't be available.

## Install

- **Android / Chrome / Edge:** open the site, tap **Install** in the top bar
  (or browser menu → Install app).
- **iPhone / iPad (iOS 16.4+):** open in Safari → Share → **Add to Home Screen**.
  Notifications only work from the installed app on iOS.

## Notifications — how they work, honestly

Turn them on in **Settings → Notifications**. Reminders are scheduled for
9:00am on your alert-window day, the day before, and the day itself.
Dismissing an alert also cancels its reminders.

There is no server behind Daycount, so these are *local* notifications: the
app pre-computes a schedule, stores it in IndexedDB, and the service worker
fires anything due when it wakes — when you open the app, hourly while it's
open, and via Periodic Background Sync on Android where the browser allows it.

That means delivery while the app is fully closed for days is **best-effort,
not guaranteed**. Guaranteed reminders need a Web Push server (VAPID keys +
a backend that sends pushes on schedule). The service worker already has a
`push` handler ready for that if you add one later: send JSON
`{"title": "...", "body": "...", "url": "./?tab=alerts"}`.

## Updating

The service worker caches the app shell (`daycount-v1` in `service-worker.js`).
When you change `index.html`, bump `CACHE_VERSION` so installed copies pick up
the new version. Pages are network-first, so online users get updates on next
open regardless; the cache is the offline fallback.
