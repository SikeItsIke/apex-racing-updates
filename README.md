# Apex racing updates

Update files for the Apex racing Android app. The app reads `version.json`:

- `web` - the game page (`app/index.html`). Phones download it quietly and use it the next time the game opens, online or not.
  Raise `ver` with every change; `PAGE` in `Updater.java` is the version built into the app.
- `apk` - the newest installable app (`apk/`), built in Android Studio. Phones with an older version see "Install" in Settings.
- The same fields at the top level are for app 1.2, which reads them there.

Change `version.json` last, after the files it points to are in place.
