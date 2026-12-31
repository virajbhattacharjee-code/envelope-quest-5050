ENVELOPE QUEST 5050 — UPDATED ANDROID PWA

Files:
- index.html
- manifest.webmanifest
- sw.js
- icon.svg

The app includes:
- A 100-envelope savings tracker (£1–£100, £5,050 total).
- Random draws from Small (£1–£20), Medium (£21–£60), and Big (£61–£100).
- A fixed 48-hour purchase waiting timer.

48-hour timer:
- The deadline is saved as an absolute timestamp in this device's browser storage.
- Closing the app or restarting the phone does not reset the countdown.
- The countdown updates when the app is reopened.
- Timer and envelope data are stored locally in the browser on this device.

PUBLISH:
Upload the files to the root of your existing GitHub repository, replacing the old files. Keep the repository's GitHub Pages setting on branch main and folder /(root). Wait for the deployment, then reopen your GitHub Pages URL in Chrome. If the old version remains, close the app/tab and refresh; if installed, reopen after the service worker updates.

BACKUP:
Use Export backup in the savings tab regularly. Clearing browser/app data may erase locally stored progress.
