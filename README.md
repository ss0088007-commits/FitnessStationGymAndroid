# Fitness Station Gym Management — updated starter

## App icon and changeable gym logo
- The supplied Fitness Station Gym artwork is included as the default app icon (`icon-192.png`, `icon-512.png`, `apple-touch-icon.png`).
- In the app, open **Settings → Gym Logo & App Icon** to choose a replacement PNG/JPG/WEBP image (up to 5 MB), or restore the default. The in-app logo is stored locally on this device.
- The installed Android home-screen/PWA icon comes from the manifest files. Changing the in-app logo does not automatically replace an already-installed launcher icon; update the icon files/manifest and refresh or reinstall the PWA to change that icon.

## Run
Serve this folder over HTTPS (or localhost for testing) and open `index.html` in a modern browser. Use the browser's Install app / Add to Home Screen option where supported.

## Existing starter features
Owner PIN, member records, membership plans, paid/pending status, manual attendance, supported QR scanning, expiry alerts, and JSON backup/restore. Data is stored locally in the browser on this device; it is not cloud-synced.

This remains a starter PWA, not a native Android APK.
