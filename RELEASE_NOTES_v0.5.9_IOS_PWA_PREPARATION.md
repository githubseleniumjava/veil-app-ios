# VEIL v0.5.9 — iPhone PWA preparation

Base: v0.5.8. Existing Android project, theme, branding, and icons are retained.

## PWA changes
- Updated the web app manifest with root scope/start URL, standalone display mode, and the existing VEIL icons.
- Added explicit iOS Home Screen metadata and icon sizing.
- Updated the service worker version and caching strategy: network-first for the app shell, offline fallback for the cached shell, and no caching of Firebase/Cloudinary requests or social data.
- Added Firebase Hosting cache headers so updated app code and service workers are picked up promptly.
- Added deployment scripts for Firebase Hosting.

## Important behaviour and limitations
- The hosted PWA requires an HTTPS domain. Firebase Hosting supplies HTTPS.
- Sign-in, feeds, chat, posts, and media uploads still require an internet connection and the existing Firebase/Cloudinary services. The service worker caches only the app shell; it does not make VEIL's live social data available offline.
- iPhone users should open the HTTPS URL in Safari and choose Share → Add to Home Screen.
- iOS camera and media capture are browser-controlled. The existing file inputs request camera capture where supported; exact behaviour varies by iPhone/iOS version.
- Video transcoding is best-effort. Safari may not support the same WebM MediaRecorder path as Chromium, so VEIL falls back to the original video when needed.
- Push notifications are not configured by this PWA update. iOS Web Push requires a Home Screen-installed web app, user permission, a push service/server, and additional implementation.

## Firebase account action required
The project is configured for Firebase Hosting project `veil-test-d78b4`. An account owner must authenticate Firebase CLI and deploy (`firebase login`, then `firebase deploy --only hosting`). After deployment, check Firebase Authentication → Settings → Authorized domains and add the deployed `*.web.app` or custom domain if it is not already listed. No Firebase project credentials or Cloudinary API secret are added to the client.

## Validation
This package has been checked for ZIP integrity and static configuration consistency. It has not been deployed to the user's Firebase project or tested on a physical iPhone.
- Added a GitHub Actions workflow to deploy `www/` to Firebase Hosting on pushes to `main`/`master` or manual workflow dispatch. It requires a GitHub Actions secret named `FIREBASE_SERVICE_ACCOUNT_VEIL_TEST_D78B4` containing a Firebase deployment service-account JSON key.
