# Channel Soundboard – Background Audio / Lockscreen Fix

## Files changed
- `index.html`
- `android.yml`

## Root-cause fixes included
1. Native Android auto-next playback (`startFromBeginning`) previously started a MediaPlayer without requesting Android audio focus. It now requests and verifies audio focus before starting. This could leave the lockscreen metadata in PLAYING state while audible output was not active.
2. Audio focus transient-loss and regain states are now tracked consistently.
3. Dismissing the Android media card is now treated as an explicit stop: the JS side pauses all active tracks, the native side clears automatic next-track links and stops all native players, and automatic playback remains suppressed until the user manually presses Play in the app.
4. Android MediaSession `onStop` and notification delete-intent handling both route card dismissal into the same stop handler.

## Build
This archive contains the project source/configuration used by the GitHub Actions workflow. It does not contain a prebuilt APK or the generated `android/` Gradle project. Push these files to the repository (or upload the archive contents) and run the **Build Android APK** workflow to generate the APK artifact.

## Important test cases after installing the APK
- Set Page Timer and Song Timer to 30 minutes, 1 hour, and 2 hours; lock the phone and verify audible playback at the deadline.
- Repeat with Battery Saver/Doze and with the app in background.
- While a song is playing, dismiss the lockscreen media card; verify all playback stops and no next song starts automatically.
- Press Play manually inside the app; verify playback is allowed again.

The workflow source was YAML-parsed and the inline JavaScript passed `node --check`. An Android APK build/device runtime test was not performed in this environment.
