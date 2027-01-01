# MY 2027 — Complete Personal Life Dashboard

## Files
- `index.html` — complete dashboard application
- `manifest.json` — installable PWA metadata
- `service-worker.js` — basic offline caching

## Deploy on GitHub Pages
1. Download and extract this ZIP.
2. Open your GitHub repository.
3. Upload/replace `index.html`, `manifest.json`, and `service-worker.js` in the repository root.
4. Commit the changes.
5. Open the GitHub Pages URL over HTTPS and refresh.

## Important data note
This version stores data in the browser's localStorage under `my-2027-dashboard-v3`.
Export a JSON backup regularly from Settings. Browser storage is local to this device/browser.
Cloud sync is not included; a backend and authentication would be required.

## Features
Dashboard, habit tracking and history, goals, task manager, study log, revision checklist,
personal finance entries, journal, calendar, analytics, focus timer, themes, JSON backup/restore,
and PWA/offline support.

## Limitations
- Notifications and cloud synchronization are not implemented.
- PWA installation availability depends on browser and HTTPS hosting.
- Offline cache works after the first successful online visit.
