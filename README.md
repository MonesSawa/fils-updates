# Fils updates

Release files for the Fils app's over-the-air updates. The app checks `latest.json` in the newest release.

Each release holds:
- `fils-web-b<build>.zip`: the app's screens (HTML, CSS, JavaScript). The app checks its SHA-256 before using it.
- `latest.json`: version, build, the zip's SHA-256, and the oldest app install it works with.
- Sometimes `Fils-<version>.apk`, when an update needs a new install.

No source code, personal data or signing keys live here.
