# Language Transfer Italian Player

An offline first iPhone web app for listening to numbered Language Transfer Italian audio tracks. The app shell and transcript based prompt timestamps are cached for offline use. Imported MP3/M4A audio and playback progress are stored locally on the iPhone.

## Automatic prompt pauses

The included `pausepoints.js` file contains candidate timestamps for learner response prompts in lessons 1–45. The data is loaded as a local script so it works both from a web host and when `index.html` is opened directly from a folder. The cues are generated on Windows from the volunteer transcript and local audio alignment. The full transcript and speech model are not included in the app. Because transcripts can be imperfect, check the pauses while listening; you can add or remove personal markers and shift all built in cues in Settings with “Pause timing adjustment”.

At a cue the player pauses. If microphone listening is enabled, it detects the learner speaking and resumes after the configured silence interval. Microphone processing stays in the browser on the iPhone; speech is not recorded or sent. Automatic prompt pauses and microphone listening can be disabled separately. A manual resume button is always available at a pause.

## Local development

Run `py -m http.server 8000` from this folder and open `http://localhost:8000` on the laptop to inspect the interface. Microphone access requires HTTPS on the iPhone. The production app does not load external fonts, libraries, APIs, or media.

## Install on iPhone

Publish the static files to an HTTPS origin, open it in Safari on the iPhone, choose Share → Add to Home Screen, then open the installed app once while online so the service worker can cache the app shell and `pausepoints.js`. Import the MP3/M4A files using the Files picker. The audio stays in iPhone storage; normal playback and cue use then work offline without the laptop.

iOS manages web app storage and microphone behavior. The app requests persistent storage where supported, but keep the source audio files as a backup. Microphone silence detection requires the app to remain in the foreground and can be interrupted by calls or audio routing. Headphones help prevent the lesson audio from triggering the microphone detector.

Tracks appear as “Lesson 1” through “Lesson 45”; original filenames are retained in the local database. Progress lists cumulative listening time and completed full listens per lesson and overall. Lessons start at 0:00 whenever selected or when the app is reopened; the last selected lesson opens automatically. Progress can be cleared for selected lessons or all lessons without removing imported audio.
