# Dog walk weather

One-page weather app for four dog-walking spots around Prince Rupert, BC. Forecast data from Open-Meteo (Environment Canada GEM/HRDPS).

Landing page shows the Prince Rupert forecast; the Dog walks tab lists shared walks (stored in Firebase Firestore, rules in `firestore.rules`), with per-phone favourites and an Add walk button that uses GPS.

Installable as an app (PWA): open the GitHub Pages link in Chrome on Android and tap **Install app** (or menu > Add to Home screen > Install). It then opens full screen from its own icon, shows up in the app drawer, and shows the last forecast when there's no signal.

Files: `index.html` (the app), `manifest.webmanifest` + icons (install details), `sw.js` (offline support; bump `CACHE` when changing which files are cached).
- `archive/`: earlier versions, kept for reference.
