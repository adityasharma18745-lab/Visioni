# SK Vision — Android-friendly build

This build updates the on-screen setup instructions for Android Chrome and adds a clear HTTPS/camera support check.

## Run it on Android
1. Host the contents of this folder on an HTTPS static host (for example, GitHub Pages).
2. Open the HTTPS page in Chrome on your Vivo phone.
3. Allow camera and location permissions when prompted.
4. Tap Start and wait for hand tracking to load.

Do not open `index.html` directly as a `file://` URL: browsers generally block camera access for local files.

The app uses browser camera APIs and MediaPipe hand tracking. Actual performance and motion sensor support depend on the phone and browser.
