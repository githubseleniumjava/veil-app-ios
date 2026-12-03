# VEIL v0.5.3 – Demo Feature Update

Based on the recovered v0.5.2 project. Existing Firebase project configuration, Cloudinary unsigned upload presets, package configuration, Firestore demo rules and GitHub Actions workflow are retained.

## UI and navigation stability
- Fixed the app shell to the device viewport; the document/body no longer scroll or overscroll behind the app.
- Home and all other screens scroll within their own viewport; horizontal overflow is clipped at screen level.
- Bottom navigation is fixed to the viewport bottom with safe-area padding and a stable height.
- Home tabs remain sticky at the top of the Home feed.
- Comments sheet uses an independently scrolling comment body and fixed composer footer; drag-down close remains supported.
- Added Android/browser back handling for expanded images, expanded videos, comments, Stories and active chat.

## Media
- Multiple post photos/videos are displayed in a horizontal swipe carousel instead of a vertical stack/collage.
- Feed videos autoplay muted when sufficiently visible and pause when scrolled away.
- Video width follows the media's native aspect ratio while using the full post width.
- Added a dedicated expanded video viewer with Back-to-close handling.
- Media file limit raised to 20 MB for image/video uploads.
- Video duration limit is 10 seconds for posts, Stories and Reels.
- Composer media previews also use horizontal swipe layout.

## Alias removal
- Removed the primary post alias input and the You/profile alias filters.
- Public posts, Stories, Reels and public profile pages no longer display stored legacy post aliases; they use a generic Profile label.
- New post and Story records no longer write authorAlias.
- Comment/reply display continues to use VEIL's per-post random name and colour system; no alias selector is present.
- Existing Secondary Space profile name remains required, editable and available as that space's profile/messaging identity only. Existing legacy Firestore alias fields are not bulk-deleted; they are ignored for post/comment display.

## Comments presentation
- Updated the Comments sheet with a centered title, compact Instagram-inspired comment rows, random-name avatar on the left, timestamp beside the name, comment text below, and Like/count aligned on the right.
- Added a quick emoji reaction row and a compact fixed comment composer. Public/Private selection remains available only where applicable. The sheet closes by dragging down or using Android Back.

## Content editing and actions
- Post options expose Edit and Delete only when the current space is the original post's owner space.
- Post editor supports caption editing and replacing, adding or removing attached photos/videos. Replaced media is queued for manual Cloudinary deletion only after the Firestore update succeeds.
- Comment and reply owners can edit their own text.
- Message senders can edit their own messages, react to individual messages, and delete their own message for both participants. Deleted message media is added to the Cloudinary manual deletion queue.
- View replies controls are restored and hidden when a comment has no replies.
- Saved Posts are stored separately per active space; deleting an underlying post removes its saved reference from all local space lists.
- Follow/Interested actions remain in the post ellipsis menu; cross-space viewing of the user's own post can offer the corresponding space-follow and Interested actions, without exposing Edit/Delete.

## Limits and verification
- JavaScript syntax and archive integrity checks are run for this package.
- No APK build, Firebase live operation, Cloudinary upload, Android hardware Back, camera or two-account messaging test has been performed in this environment. Those require device/backend runtime testing.
- Firestore rules are unchanged from v0.5.2: the 13-line signed-in-user demo rule. It is intentionally permissive and not suitable for production.


## v0.5.4 — Secondary connections, OTM workflow and publishing boundaries

- Added profile-page Message and Block controls only when the viewer is in a Secondary Space and the viewed profile belongs to a Secondary Space. Message opens or creates the exact profile-to-profile conversation using the existing chat screen; it does not show an intermediate prompt.
- Added space-scoped block records and feed filtering for blocked Secondary Space identities; checks also prevent a new conversation when the target has blocked the viewer's Secondary Space.
- Preserved OTM for Primary Space private posts. The OTM action is attached to an eligible comment, the sender submits a private one-time request, and only the post owner sees the highlighted request and an inline reply field.
- Primary Space private posts are now included as Unknown cards in a Secondary Space For You feed. They are excluded from the Secondary Space You tab, Explore/search, Saved Posts, Pinned Posts and History.
- Secondary Space post creation is forced to public/profile-name mode; the Private control is hidden and legacy private Reels are not shown in Secondary Space. Primary Space retains Anonymous/Public and Unknown/Private post modes.
- New Secondary Space posts carry that space's profile name; older Secondary Space posts hydrate the name from the existing Secondary Space profile record.

### Verification limits
Static JavaScript syntax and HTML checks are performed for this ZIP. Firebase multi-user messaging, block permissions, OTM delivery, and Android device behaviour still require live testing. Existing Firestore rules are not expanded by this ZIP; the current demo rules must allow the new `space_blocks` collection and existing `private_otm` reads/writes.
