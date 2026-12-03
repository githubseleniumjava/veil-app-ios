# VEIL v0.5.4 — Secondary Connections, OTM and Publishing Boundaries

## Secondary profile connections
- Added Message and Block controls to a profile page only when the viewer is in a Secondary Space and the viewed profile belongs to a Secondary Space.
- Message opens the existing full chat screen directly. It reuses an existing conversation for the exact viewer-space/profile-space pair or creates one and opens it; no prompt dialog is shown.
- Blocking is scoped to the viewer's current Secondary Space and the exact blocked Secondary Space profile. Blocked profile posts are filtered from that space's feed, and a reverse-block check prevents a new conversation when the target has blocked the viewer's space.
- Primary Space never shows the profile Message or Block controls.

## OTM
- Preserved OTM's existing purpose and Primary private-post-only boundary.
- OTM is offered under an eligible comment, not as a post-level action. The commenter sends a private one-time request to the Primary private-post owner.
- The owner sees a highlighted OTM request only after it has been sent, can open it inline beneath the comment, read the request, and reply in the inline text field.
- The OTM workflow does not create a normal chat or disclose Secondary Space identities automatically.

## Primary private posts in Secondary Space
- Primary Space private posts can appear as Unknown cards in a Secondary Space's For You feed.
- These cross-space Primary private posts are not shown in the Secondary Space You tab, Explore/search, Saved Posts, Pinned Posts, or History.
- Legacy private posts created inside a Secondary Space are excluded from that Secondary Space feed.

## Publishing boundaries
- Primary Space keeps Public/Anonymous and Private/Unknown post modes.
- Secondary Space publishing is profile-name-only. The Private control is hidden and the app enforces public/profile-name mode when publishing.
- Legacy private Reels are hidden in Secondary Space. Newly published Secondary Space posts store the active Secondary Space profile name for display.

## Preserved
- Existing chat screen, conversation history, message actions, comments/replies, saved posts, media handling, feed interactions, screen movement fixes, and previous VEIL functionality remain in the project.

## Verification and limitations
- Static JavaScript syntax check, HTML parsing, duplicate-ID check, ZIP integrity check, and feature-presence assertions are run for this package.
- This is a demo implementation. Firebase multi-user chat, block enforcement, OTM delivery, and Android device behaviour still require live testing.
- Existing demo Firestore rules are retained. They are permissive signed-in-user rules and are not production security rules. The app uses the existing Firestore collections plus `space_blocks` and `private_otm`.
