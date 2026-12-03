# VEIL v0.5.6 — Layout, Profile Identity & Media Fixes

## Changes
- Priority 1: Home For You/You tabs now span the full content width and sit flush directly under the VEIL header; removed conflicting side margins and padding.
- Profile-grid post opens in a centered, viewport-fitted dialog with independent scrolling and constrained media height.
- Profile actions (Message, Block, Follow/Unfollow) are grouped below Followers, Following and Interactions.
- Added the You marker beside the identity name when viewing the exact profile owned by the signed-in user.
- Secondary Space Follow/Block controls can target another identity belonging to the same account, while exact self-profile actions remain hidden. Message remains limited to other Secondary Space profiles.
- Secondary Space PIN verifier and salt are synchronized to the signed-in account's profile record; legacy local spaces are backfilled so the same spaces can be restored after reinstall or on another device using the same account.
- Create media menus close when navigating away from their screen.
- Images and videos in chat messages can be opened in VEIL's expanded media viewers.

## Verification
- Static JavaScript syntax, HTML parsing, duplicate-ID and ZIP integrity checks performed.
- No Android APK build, Firestore multi-device test, or physical-device UI test performed.

## Account sync note
- PIN verifiers are salted PBKDF2 hashes, not raw PINs. This demo implementation stores verifier metadata in Firestore and still requires production security review and tighter Firestore rules before public release.
