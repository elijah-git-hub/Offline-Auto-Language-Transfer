# Language Transfer Italian Player

Offline-first iPhone web app for numbered Italian audio tracks. The app shell is cached by a service worker. Imported audio is stored in IndexedDB on the iPhone; playback positions and preferences use local storage.

## Files

- `index.html`, `styles.css`, `app.js`: app interface and player.
- `sw.js`, `manifest.webmanifest`: offline shell and Home Screen metadata.
- When enabled, the player analyzes the playing audio and pauses after an adjustable low-volume delay from 0.3 to 4 seconds in 0.1-second steps; it then listens for the learner to speak and resumes after detected speech ends. Manual pause markers remain available. A marker backup can be exported from Settings.

## Local development

Run `py -m http.server 8000` from this folder and open `http://localhost:8000` on the Windows laptop. Microphone access requires a secure origin, so test on iPhone only after serving from HTTPS. The production app does not load external fonts, libraries, APIs, or media.

## iPhone setup constraints

To add this web app to the iPhone Home Screen, publish the static files to an HTTPS origin, open that origin in Safari on the phone, choose Share → Add to Home Screen, open the installed app once online to cache the app shell, and then import MP3/M4A files using the Files picker. Once cached and imported, normal use needs no network or laptop.

This is a web app, not an App Store native binary. iOS controls web app storage; the app requests persistent storage where supported, but the user should retain the original audio files as a backup. Audio silence and microphone detection are intended for use while the app is foregrounded and may be interrupted by calls or OS audio routing. Keep headphones connected to reduce the lesson audio triggering the microphone detector.

The current 45 tracks appear as “Lesson 1” through “Lesson 45”. Their original filenames are retained in the local database. The one-second low-volume rule is intentionally broad and will also pause at short gaps between phrases; adjust it in Settings or turn it off if it interrupts too often.
