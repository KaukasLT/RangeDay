# RangeDay — Installable Web App

This folder is a installable Progressive Web App (PWA). It works on both iOS and Android
straight from a browser — no App Store / Play Store needed.

## 1. Host it somewhere with HTTPS
Browsers only allow "install" and offline caching over HTTPS. Easiest free options:
- **GitHub Pages**: create a repo, upload these files, enable Pages in repo Settings.
- **Netlify / Vercel**: drag-and-drop this folder in their dashboard.
- Any existing web host you already have also works — just upload the folder as-is.

## 2. Install on a phone
Once it's live at a URL:

**iOS (Safari):**
1. Open the URL in Safari.
2. Tap the Share icon (square with an arrow).
3. Tap "Add to Home Screen."

**Android (Chrome):**
1. Open the URL in Chrome.
2. Tap the ⋮ menu.
3. Tap "Install app" (or "Add to Home screen").

The app icon will appear on the home screen and open full-screen, like a native app.

## Important: data storage
This standalone version stores data in the phone's local browser storage (`localStorage`).
That means:
- Each phone/device has its **own separate data** — nothing is shared between users.
- Clearing browser data/cache on that phone will erase it.
- If you need everyone's team roster, exercises, and session history to sync live between
  multiple phones, that requires a real backend (e.g. Firebase). The link-based Claude
  artifact version of RangeDay does support live shared sync — this installable version
  intentionally does not, since it has to work without any server.
