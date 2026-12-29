# Video Streak — Keep the Fire Alive

A lightweight, installable, offline-first PWA for tracking one YouTube long video every five days.

## Included
- Five flexible checklist steps: Research, Script, Shoot, Edit, Upload & Publish.
- Five-calendar-day deadline, starting from the chosen start date (default: first visit date).
- Streak increases only when all five tasks are checked and the video is completed before the deadline.
- If the deadline passes unfinished, the streak resets automatically.
- Best streak, total published videos, completion history.
- Local-only storage in the browser; no accounts, analytics, or server database.
- Export/import JSON backup.
- PWA manifest and service worker for install/offline use.

## Publish with GitHub Pages
1. Extract this ZIP.
2. Create a public GitHub repository (for example `video-streak`).
3. Upload `index.html`, `manifest.webmanifest`, `sw.js`, and `icon.svg` to the repository root.
4. Open **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
5. Open the published HTTPS URL on your phone.
6. In Chrome/Edge use **Install app** or **Add to Home screen**. On iPhone Safari use **Share → Add to Home Screen**.

## Important
Progress is stored only on the current browser/device. Clearing site data or switching devices can remove or separate progress. Use **Export backup** regularly and import it on another device if needed.

The five-day cycle is rolling: after a video is completed, the next five-day window begins the following calendar day. Tasks can be checked in any order and on the same day. The app does not require one task per day.
