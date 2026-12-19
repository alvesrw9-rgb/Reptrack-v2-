REPTRACK V2 — INSTALLATION

1. Extract this ZIP.
2. In your GitHub repository, upload index.html, manifest.webmanifest and sw.js to the repository root.
3. Commit changes.
4. Open repository Settings > Pages.
5. Set Source to Deploy from a branch, branch main, folder /(root), then Save.
6. Wait for GitHub Pages to publish. Open the published HTTPS URL in Safari on iPhone.
7. Use Share > Add to Home Screen.

FEATURES
- Live browser camera with MediaPipe pose landmark overlay.
- Basic estimated push-up and squat rep counter.
- Basic alignment feedback and static hold timer (not validated skill recognition).
- Local workout history, progress graph, personal records, muscle-group estimates.
- Workout plan generator, weekly challenge, XP/achievements, calendar and rest timer.

IMPORTANT LIMITATIONS
- This is a browser-based prototype, not a native iOS app.
- Camera requires HTTPS and user permission. Pose model requires an internet connection to load.
- Form tips, rep counting and hold detection are rough estimates. They are not medical advice or a substitute for a qualified coach.
- Advanced skill recognition (elbow lever, one-arm elbow lever, handstand, L-sit) is NOT fully implemented; the hold mode only detects a simple torso-alignment heuristic.
- Data is stored in this browser's localStorage on this device. Clearing website data or switching browsers may erase it. No cloud sync/account backup is included.
- The service worker caches the app shell; AI model files are loaded online.
