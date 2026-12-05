SHIFT FINDER — PWA PACKAGE

Files:
- index.html: your original Duty Roster Finder, with PWA setup added
- manifest.webmanifest: app name, icon and display settings
- service-worker.js: offline cache
- icon-192.png and icon-512.png: app icons

IMPORTANT:
A PWA must be opened from a secure HTTPS website (or localhost) for installation.
A file opened directly from phone storage (file://) cannot register the service worker.

INSTALL:
1. Upload all files in this folder to one HTTPS host, keeping them together.
   GitHub Pages is one free option.
2. Open the published HTTPS link in Chrome on Android.
3. Open Chrome menu (three dots) and choose "Install app" or "Add to Home screen".
4. Open Shift Finder once while online. It will then be cached for offline use.

The roster data and existing app logic have been preserved.
