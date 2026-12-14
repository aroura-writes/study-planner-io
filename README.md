# Study Planner IO

A calm, mobile-friendly study and daily task planner that works as a Progressive Web App (PWA).

## Features
- Daily overview and weekly progress
- Task capture with subject, date, time, duration, priority, status, and notes
- Monthly calendar
- Pomodoro-style focus timer and focus session log
- Subject management
- Progress insights
- Automatic local saving with browser storage
- Offline app shell through a service worker
- Installable PWA on supported browsers

## Publish with GitHub Pages
1. Open **Settings → Pages** in this repository.
2. Under **Build and deployment**, choose **GitHub Actions** as the source.
3. The included workflow deploys the site automatically whenever changes are pushed to `main`.
4. Your site will be available at `https://aroura-writes.github.io/study-planner-io/` after the first successful deployment.

## Data and privacy
Tasks, subjects, focus logs, and notes are saved in this browser on this device using `localStorage`. They are not automatically synced to other devices or backed up to a server. Clearing browser/site data can erase this information. Use the app's browser/device backup options if you need a separate copy.

## Limitations
GitHub Pages hosts static files. This version does not include account sign-in, cloud synchronization, server-backed reminders, or push notifications. The focus timer runs while the app is open; browser background throttling may affect timer accuracy.

## Run locally
Open `index.html` in a browser for basic use. For service-worker/offline/PWA testing, serve the folder through a local HTTP server (service workers require localhost or HTTPS).
