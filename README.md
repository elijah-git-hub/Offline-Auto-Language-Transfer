# Language Transfer Italian Player

Offline-first iPhone web app for numbered Italian audio tracks. The app shell is cached by a service worker. Imported audio is stored in IndexedDB on the iPhone; playback positions and preferences use local storage.

## Files

- `index.html`, `styles.css`, `app.js`: app interface and player.
- `sw.js`, `manifest.webmanifest`: offline shell and Home Screen metadata.
- Pause points are added during playback, then stored per lesson. A marker backup can be exported from Settings.

## Local development

Run `py -m http.server 8000` from this folder and open `http://localhost:8000` on the Windows laptop. Microphone access requires a secure origin, so test on iPhone only after serving from HTTPS. The production app does not load external fonts, libraries, APIs, or media.

## iPhone setup constraints

To add this web app to the iPhone Home Screen, publish the static files to an HTTPS origin, open that origin in Safari on the phone, choose Share → Add to Home Screen, open the installed app once online to cache the app shell, and then import MP3/M4A files using the Files picker. Once cached and imported, normal use needs no network or laptop.

This is a web app, not an App Store native binary. iOS controls web app storage; the app requests persistent storage where supported, but the user should retain the original audio files as a backup. Microphone silence detection is intended for use while the app is foregrounded and may be interrupted by calls or OS audio routing. Keep headphones connected to reduce the lesson audio triggering the microphone detector.

The current 45 tracks appear as “Lesson 1” through “Lesson 45”. Their original filenames are retained in the local database. Prompt points are not prefilled: the course audio does not include a machine-readable prompt timeline. Use “Add pause marker here” while listening, and export marker backups periodically.
