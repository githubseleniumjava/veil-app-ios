# VEIL v0.5.7 — Light Purple PWA + Feed Refinement

- Adopted a minimalist charcoal/black theme with a brighter violet-purple accent.
- Restored caption directly beneath the author row.
- Placed the post action row after the caption and media, ordered Comments, Share, Like, Impressions, Save.
- Reduced post media maximum vertical size while preserving natural aspect ratio with `object-fit: contain`.
- Made the Home header collapse while scrolling down; the For You / You tabs scroll away with feed content.
- Added deterministic per-author avatar colours.
- Removed the dedicated Reels bottom-navigation destination. Feed video opens a full-screen video viewer with vertical swipe navigation across loaded feed videos and loaded Reel videos.
- Added additional bottom safe-area clearance for the last feed post.
- Added Firebase Hosting configuration targeting `www`, PWA manifest, service worker, and VEIL icons for browser installation.
- Added iOS Safari Add to Home Screen and Firebase Hosting instructions to README.

## Validation

Static syntax and HTML/ZIP integrity checks only. No Firebase Hosting deployment, APK build, iPhone Safari test, or live two-account test was performed. PWA service-worker offline caching covers the static app shell only; Firebase data operations still require connectivity.
