# VEIL v0.5.2 — Feed and Post Actions Refinement

This update is based on v0.5.1. Existing app screens, Firebase configuration, Cloudinary configuration, GitHub Actions workflow, messaging, comments, stories, reels, settings, saved posts, expiry cleanup and demo Firestore rules are retained.

## Changes

1. Home tabs now divide the available width evenly: For You is centered in the left half and You in the right half. The tabs remain sticky while the Home feed scrolls.
2. In Secondary Space, the You feed no longer shows the You heading, post count or primary-style alias/no-alias filter row. It displays that Secondary Space's own public posts directly. Alias filters are not applied to Secondary Space posts.
3. Post action row now uses inline SVG outline icons for Like, Comment, Impressions, Share and Save. Like/comment counts remain next to their icons; Save is right-aligned.
4. Removed the separate shaded/bordered action strip and the post-card separator treatment so posts read as one continuous feed. Post text and header padding remain aligned while media can span the feed width.
5. Follow/Unfollow and Interested/Not interested controls were moved into the post ellipsis menu. The menu shows the inverse action for the current state rather than duplicate Follow and Unfollow choices.
6. Follow relationships for the same account's other space are now persisted in Firestore under `users/{uid}/spaceFollowing/{ownerUid__spaceId}`. The transaction also updates the author's `followersCount`, so following the account's Primary identity from its Secondary Space changes the visible follower count. These are demo-level identity follows, not separate authenticated account identities.
7. Public author profile pages show a Follow or Unfollow button for other users only; the button is hidden on the current user's own profile.
8. Not-interested state is stored per post and is mutually exclusive with Interested. Not-interested posts are ranked after other For You content instead of being removed, allowing the preference to be reversed from the ellipsis menu.

## Firebase rules

No Firestore rule changes are required. Continue using the 13-line authenticated-user demo rules already published for v0.5.0/v0.5.1. These rules are intentionally broad and are not suitable for production.

## Verification limits

JavaScript syntax and ZIP integrity are checked. The APK has not been built here and live Firestore transactions, account-to-account following, device layout and feed behavior still require testing on the user's device.
