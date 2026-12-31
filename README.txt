ENVELOPE QUEST 5050 — ANDROID INSTALL GUIDE

This is an installable Progressive Web App (PWA). It behaves like an app on Android once hosted securely (HTTPS).

WHAT'S INCLUDED
- index.html: the app
- manifest.webmanifest: install/app metadata
- sw.js: offline cache
- icon.svg: app icon

IMPORTANT
A PWA must be served from an HTTPS website to install as an app. Opening index.html directly from the ZIP will let you preview it, but will not enable the Android install flow. The app stores progress in the browser on that device. Use Export backup regularly; clearing browser data can erase progress.

EASIEST FREE HOSTING: GITHUB PAGES
1. On a computer, sign in to GitHub and create a new public repository, e.g. envelope-quest-5050.
2. Extract this ZIP and upload all four app files (index.html, manifest.webmanifest, sw.js, icon.svg) to the repository's root.
3. In the repository, open Settings > Pages.
4. Under Build and deployment, choose Deploy from a branch; select main and /(root), then Save.
5. Wait for GitHub Pages to publish the site. Open the HTTPS URL it provides on your Android phone in Chrome.
6. In Chrome, tap the three-dot menu and choose "Install app" or "Add to Home screen", then confirm.
7. Open Envelope Quest from the new home-screen icon.

ANDROID-ONLY QUICK OPTION
If you do not have a computer, a hosting service with a browser-based file upload can be used, but the site still needs HTTPS. Do not upload private financial information; this app does not ask for bank credentials.

HOW THE GAME WORKS
- Small: £1–£20; Medium: £21–£60; Big: £61–£100.
- Draw 2–8 unique envelopes each payday (suggested every 4 weeks).
- Mark them saved only after moving the money into savings.
- The app remembers progress in local browser storage and supports JSON export/import backups.

LIMITATION
This is a PWA, not a Play Store APK or a native Android home-screen widget. A true Android widget requires a native Android app and Android widget code.
