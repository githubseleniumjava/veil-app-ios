# VEIL v0.5.0 – Demo fixes and UI update

- Reduced Home feed tabs to For You and You.
- Changed post feed presentation to a continuous vertical stream and removed the Recommended for you heading.
- Added alias/no-alias filtering inside You.
- Moved Like, Comment, Impressions, Share and icon-only Save into a single post action row.
- Added follower count and Follow/Following, Interested and Not interested controls beside the author.
- Added direct camera capture inputs for post photos/videos and story photos.
- Reworked comment identity: stable per-post random name/color/scope, Poster only for same-space post-owner comments, You marker only in the same space, no alias or scope labels, and links only for public comments.
- Replaced prompt-based replies with inline reply composers and enabled dragging the comments-sheet handle down to dismiss.
- Cleared Messages search UI on profile selection and when reopening Messages; improved thread matching and self-chat handling.
- Added a Secondary Space profile-name change control.
- Replaced the complex demo Firestore rules with a clearly documented signed-in-user-only catch-all to eliminate demo permission-rule mismatches. Publish the included rules manually to `veil-test-d78b4`.
- Fixed a stale undefined `deleteDocumentTree` call in post cleanup and added deletion of per-post comment identity records.

## Test status
JavaScript syntax and ZIP integrity were checked. No live Firebase, Cloudinary, camera-hardware, two-account messaging or physical-device tests were possible in this environment. Firestore rules are included but not deployed.
