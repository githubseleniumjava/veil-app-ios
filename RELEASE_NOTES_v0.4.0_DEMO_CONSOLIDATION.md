# VEIL v0.4.0 — Demo consolidation

## Included in this package
- Based on the last working v0.3.4 archive.
- Added You tab: continuous feed of the current space's own public posts; private posts are excluded.
- Added local Saved Posts and replaced the post-card Pin action with Save.
- Public posts now receive a 30-day expiry; private post expiry remains configurable as before.
- Expiry sweep attempts cascading Firestore cleanup for expired posts, stories, Reels, comments, replies and likes; Cloudinary assets are queued for manual deletion.
- Renamed visible Extra Space labels to Secondary Space.
- Messages entry is shown only while in Secondary Space; Primary has no Messages shortcut.
- Eligible Primary public posts can appear in a Secondary Space feed; private Primary posts are excluded.
- Generic notification message wording.
- Clear text fields when navigating away; clear comment fields when closing the comment sheet.
- Normal post video validation: up to 15 seconds and 10 MB; Reel video remains 5 seconds.
- Firestore demo rules include signed-in test-user access to resolve permission denials across messages and comments.

## Critical demo-only warning
The broad Firestore rule is deliberately permissive for testing and is NOT production security. Every authenticated account can read/write the database. Do not use this ruleset for real users or private data.

## Not verified / remaining work
- No live Firebase emulator/project test was available; message/comment permission repair is addressed by demo rules but not live-verified.
- No Android APK build was run here; use the preserved GitHub Actions workflow.
- Cloudinary permanent deletion remains manual through Deleted Media Queue.
- Server-enforced identity isolation is intentionally out of scope for this demo.
- Reply/nested-reply composer still uses the existing prompt-based flow; the requested inline visibility/alias controls have not been converted yet.
- Impressions are not a true server-side impression counter; the UI displays the existing interaction count alongside the impressions indicator.
- Blocked, Help and About entries are demo placeholders, not complete backend features.
- Follower count remains the existing demo approximation; no real follower graph was added.
