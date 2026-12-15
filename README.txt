KAGOJ POTRO PWA PACKAGE

Deploy on GitHub Pages:
1. Extract this ZIP.
2. Upload the CONTENTS of the kagoj-potro-pwa folder to the root of your GitHub Pages repository (index.html, manifest.webmanifest, sw.js, icons/).
3. Commit and wait for GitHub Pages deployment.
4. Open the HTTPS GitHub Pages URL in Chrome on Android.
5. Open browser menu > Install app / Add to Home screen. On iPhone Safari: Share > Add to Home Screen.

Important:
- Keep manifest.webmanifest, sw.js and the icons folder beside index.html. Do not upload only index.html.
- The service worker caches the app shell and same-origin files. Firebase authentication and cloud sync still need internet access.
- This update adds the Settings calculator, improves friend-sharing fallbacks, uses the new custom app icon, and provides a proper static PWA manifest/service worker.
- Existing Scanner/OCR/PDF, Kham/Vault, Notes, expiry, Resume and backup features are preserved from the supplied source file.
- This package does NOT claim that all 15 planned productivity tools are fully implemented yet. Task/Expense/Password/QR/Invoice/Calendar and other missing tools need their own feature implementation and testing in a follow-up build.
