
Plant Water Log — PWA
=====================

What it does
------------
- Lets you add plants with a watering frequency (every N days or hours).
- Tap **Water now** to log the timestamp.
- Shows status badges: OK / due soon / overdue.
- Works offline (PWA). Data is saved locally (localStorage).
- Exports/Imports your data as JSON.
- Optional: download a Calendar (.ics) reminder for each plant's next due date.

iPhone setup (no developer account)
-----------------------------------
1) Host these files on a static site (GitHub Pages or Netlify are free).
   - Root must include: index.html, manifest.webmanifest, sw.js, /icons/…
2) Visit the site in Safari on iPhone, tap **Share → Add to Home Screen**.
3) Open the app from the Home Screen. It works offline.

Notes on notifications
----------------------
- The app can show **foreground** notifications when it's open.
- True background scheduled push on iOS requires server-side push and Apple keys.
  This project avoids that by design. Use the Calendar (.ics) button for reliable
  background reminders on iPhone.

Local development
-----------------
- Serve locally with any static server, e.g.:
    python3 -m http.server 8000
  Then open http://localhost:8000
