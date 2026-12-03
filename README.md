# VEIL v0.5.2 – UI refinement update

This is the VEIL source project for the existing Android/GitHub Actions workflow. It is a source ZIP, not a prebuilt APK.

## What's included

### Home and feeds
- The Home header has only two feed tabs: **For You** and **You**, centered like Twitter and sticky while scrolling.
- The You feed contains the signed-in user's public posts, with **All**, post-alias and **Without alias** filters.
- Feed posts render as a continuous, Instagram-style vertical stream rather than separate rounded post cards.
- Removed the "Recommended for you" section heading. Feed ranking still places Interested posts first, followed creators next, and other eligible posts after them.
- Reels remain in the dedicated Reels screen and are excluded from For You and You.

### Posts and interactions
- Public and private posts; private posts display the author as Unknown.
- Primary Space post-level aliases; Secondary Space posts use that space's profile name.
- A single **Media** menu for photo/video gallery selection, Camera Photo and Camera Video while creating a post. Public/Private remains beside it.
- Public posts expire after 30 days. Private posts use the selected expiry.
- Like, comment, impressions, share and icon-only Save actions are arranged in one horizontal row below each post; labels are icons only (counts remain where applicable).
- Follow/Following and Interested/Not interested controls appear beside eligible post authors. Follower counts are shown on public profile pages, not beside post usernames.
- Saved Posts are available from Settings.

### Comments and replies
- The comments sheet and comment rows have a cleaner Instagram-style layout. The comment composer has Public/Private scope only when commenting from a different identity on another user's post. The post owner commenting from the same space is shown as **Poster**, with the post's scope.
- A random display name and color are generated once per user per post and saved in `posts/{postId}/comment_identities/{uid}`. Later comments and replies reuse the same identity and the scope selected on that user's first comment on that post.
- A same-space commenter sees a **You** marker on their own random-name comments. That marker is not shown when the same comment is viewed from another space.
- A same-account comment made from a different space is not displayed as Poster; it uses that space's comment identity.
- Public comment names link to the commenter's public-post view in the comment author's own space; private names are not links. Comment alias and Owner/Public/Private labels are removed from the comment display.
- Reply composers open inline below the comment/reply instead of using prompt dialogs. The comment sheet can be dismissed by dragging its handle down.
- Comment likes and the existing private-comment OTM entry points remain present.

### Secondary Space and Messages
- Secondary Space creation requires a profile name and PIN.
- The profile name can later be changed from Secondary Space Settings; the change is synced to the profile directory.
- Messages are available only from Secondary Space Settings.
- Search profile names, start one-to-one conversations (including self-chat), send text or image messages, and receive message updates through Firestore listeners.
- Search results and the search field are cleared when a profile is selected and whenever the Messages screen is reopened.

### Stories, Reels, settings and cleanup
- Stories use one **Media** menu for photo/video gallery selection, Camera Photo and Camera Video. Stories have no alias or expiry controls; the displayed Story author is a generic Profile link to the matching profile/posts page, and Stories expire after 24 hours. Video Stories are limited to 10 seconds and media files to 20 MB.
- Reels are created explicitly and appear only in the dedicated Reels screen.
- Secondary Space Settings hides the profile header, offers Change profile name as a menu item, retains Logout and Exit Secondary Space, and places Username last. Settings includes Saved Posts, Secondary Space, Messages (Secondary Space only), Help, About, Blocked, Privacy & Security and Deleted Media Queue.
- Expired posts/stories/Reels are removed from Firestore by the app's cleanup flow where permissions allow. Post cleanup also removes comment identity documents, comments, replies and likes.
- Cloudinary assets are queued for manual deletion. Firestore deletion does **not** permanently delete the corresponding Cloudinary asset; use Settings → Deleted Media Queue and delete the listed public IDs in Cloudinary.

## IMPORTANT: publish the demo Firestore rules

The root `firestore.rules` file is intentionally a simple demo rule set:

```firestore
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /{document=**} {
      allow read, write: if request.auth != null;
    }
  }
}
```

This allows every authenticated test account to read and write every Firestore document. It is deliberately broad to remove the permission-denied failures caused by restrictive/schema-mismatched rules during this demo. **It is not safe for production or real private user data.**

A new APK does not publish Firestore rules. You must separately:
1. Open Firebase Console for project **`veil-test-d78b4`**.
2. Open **Firestore Database → Rules**.
3. Replace the editor contents with the full contents of this ZIP's `firestore.rules` file.
4. Click **Publish** and wait for confirmation.
5. Confirm Authentication is enabled and sign in to the app with a test account.

The included `google-services.json` and the web Firebase configuration both point to `veil-test-d78b4`; the Android package is `com.veil.social`.

If Messages still reports `Missing or insufficient permissions` after publishing these exact rules, the remaining likely causes are that the app is connected to a different Firebase project, the user is not authenticated, or the rules were not published to the Firestore database used by the app. The error cannot be fixed by rebuilding the APK alone because Firestore rules are server-side.

## Build and install
1. Extract this ZIP.
2. Replace the files in your existing GitHub repository with the extracted project contents, preserving folder paths, especially `.github/workflows/build-apk.yml`.
3. Commit and push.
4. Open GitHub Actions, wait for the Android workflow to finish, and download its APK artifact.
5. Install the new APK over the existing VEIL test app.

## Verification status and limitations
- Inline JavaScript extracted from `www/index.html` passed `node --check` syntax validation in this build session.
- ZIP integrity and expected project files are checked before delivery.
- This environment cannot publish rules to your Firebase project or sign in to your accounts. The new rules are included but **not deployed**.
- Cross-account messaging, self-chat, camera hardware capture, Cloudinary uploads and the complete comment flow have not been live-tested on your Android phone. The code paths are included; please run the test checklist after deployment.
- The demo rules intentionally remove Firestore access restrictions. Do not use this setup for production.
- Cloudinary permanent deletion still requires a trusted server-side operation or manual deletion. Never put the Cloudinary API Secret in the app or GitHub repository.
- Secondary Space PIN verifiers and IDs remain device-local in this prototype; this is not a production security boundary.

## Test checklist
1. Publish `firestore.rules` to `veil-test-d78b4` before opening the new APK.
2. Sign in; check For You and You are the only Home feed tabs.
3. Create public and private posts in both spaces; verify there are no post alias fields or alias tabs and the You screen lists your posts directly.
4. Confirm the Home tabs stay fixed while scrolling, the bottom navigation remains fixed and fully visible, and Home/Comments do not bounce or shift. Test the horizontal multi-media carousel, autoplay, 10-second video limit and 20 MB media limit.
5. Like, follow, mark Interested, comment, save, share and open impressions on a post.
6. On another user's post, choose Public or Private for your first comment. Add another comment and a reply later; confirm the same random name/color and scope persist. Verify comment/reply owners can edit their own text and no alias controls appear.
7. Comment on your own post from the same space (Poster), then switch spaces and check the comment is shown with the stored random name rather than falsely presenting the other space as Poster.
8. Drag the Comments sheet handle down to close it; verify only the comments list scrolls, the composer stays fixed, View replies works, and Android Back closes expanded media/comments before leaving the screen.
9. Create a Secondary Space with a profile name, change that name in Settings, then open Messages, search a profile and send/receive messages between two signed-in test accounts. Test message edit, reaction and delete-for-both.
10. Save the same post in Primary and Secondary independently and verify saving/removing in one space does not affect the other. Test post edit (caption and attachments), owner-only edit/delete, and check Saved Posts and the Deleted Media Queue. Open a story username and confirm it opens the correct space profile. From Secondary Space, open a Primary post username and confirm Primary posts and follower/following counts are shown.

---

## v0.5.3 update – latest requirements

The `RELEASE_NOTES_v0.5.3_DEMO_FEATURE_UPDATE.md` file supersedes earlier UI/feature notes where they conflict. In particular:
- Home You screen no longer shows the You heading or All/Alias/Without Alias filters.
- Post aliases are disabled throughout posts, public profiles, Stories, Reels, comments and replies. Old stored `authorAlias` values are ignored. The Secondary Space profile name remains only as that space's profile name and messaging identity.
- Video duration is now limited to 10 seconds and media file size to 20 MB.
- Multiple post attachments use a horizontal swipe carousel; feed videos autoplay muted while visible and retain their native aspect ratio at full post width.
- The app shell is viewport-fixed; Home and other screens scroll independently, bottom navigation stays fixed, and the comments sheet has its own scrollable body and fixed composer footer.
- Android/browser Back closes expanded images/videos and overlays before leaving the current screen.
- Owners can edit post captions and replace/add/remove post attachments; comment/reply owners can edit their own text; message senders can edit their own messages, react to messages, and delete their own messages for both participants.
- Saved Posts are isolated by Primary/Secondary Space.

The demo Firestore rules remain unchanged from v0.5.2. No new rules need to be published for this package. These rules are still intentionally permissive and must not be used for production.


## v0.5.4 update
See `RELEASE_NOTES_v0.5.3_DEMO_FEATURE_UPDATE.md` for the latest v0.5.4 changes: Secondary Space profile chat/block controls, comment-attached OTM requests and replies, Primary private posts in Secondary For You only, and Primary/Secondary publishing separation.


## v0.5.4
See `RELEASE_NOTES_v0.5.4_SECONDARY_CONNECTIONS_AND_OTM.md` for the latest release notes and demo verification limits.


## VEIL v0.5.5 — Feed, identity, stories, profile and OTM refinement

- Joined the Home For You / You tabs directly to the VEIL header and added a feed refresh control beside notifications. Home navigation returns to the top and refreshes the feed.
- Stories are now shown only for followed authors (follow relationships are resolved by account UID across Primary and Secondary identities), plus the user's own story in its own space.
- Primary posts and Reels can appear in Secondary feeds; Secondary posts and Reels can appear across Secondary feeds but are excluded from Primary feeds. Primary private posts remain Unknown in Secondary For You and excluded from Secondary You.
- Primary authors are labelled Anonymous. Secondary author links use the exact publishing space profile.
- Profile posts use a three-column thumbnail grid. Profile Message and Block controls sit in the identity banner; Message switches to the real chat screen and opens/creates the exact Secondary-profile conversation.
- Added per-profile visit events (repeat visits count; profile-owner visits are excluded) and profile interactions = profile visits + impressions across that profile's posts.
- Added per-user post seen/impression tracking and share counts; the post metrics action displays seen, likes, comments, shares and combined interactions.
- OTM requests on Primary private posts are sent by one tap as “What's your profile?” with no requester text field. The Primary post owner can respond with Link, No, a custom text response, or Delete. Responses are displayed only to the original requester and only in the space from which the request was sent.
- Secondary comments and replies display the exact Secondary profile name; Primary comments retain their random identity behaviour. The post owner is labelled Author. Reply controls are hidden until replies exist.
- Reel cards show the correct author identity and owner-only delete action. Message Edit, React and Delete actions are grouped in the message ellipsis menu.
- Added screen navigation history for Android/browser Back gestures, alongside overlay handling for expanded media, comments and profile-grid posts. Added horizontal spacing to the Create screens.

### v0.5.5 validation notes

JavaScript syntax, HTML parsing, duplicate-ID checks and ZIP integrity are checked. This is still a demo build: no Android APK build, Firebase two-account runtime test, Cloudinary upload/delete test, or device gesture test has been performed. Firestore rules remain the existing permissive signed-in-user demo rules and are not production security rules.


## v0.5.6 Layout / profile / media fixes
See `RELEASE_NOTES_v0.5.6_LAYOUT_PROFILE_MEDIA_FIXES.md`. The For You/You tabs are flush under the header; profile-grid posts open centered; profile actions are below stats; Secondary Space metadata syncs to the signed-in account; media menus close on navigation; chat media opens in the full-screen viewer.

## VEIL v0.5.7 — Light Purple UI + PWA Website

This update keeps the charcoal/black minimal interface and uses a brighter violet-purple accent. It restores captions below the author row, moves the post action row after the caption/media, orders actions Comments → Share → Like → Impressions → Save, reduces media height without changing aspect ratio, hides the top VEIL header while scrolling down the Home feed, adds per-author avatar colours, and removes the dedicated Reels bottom-navigation destination. Opening a feed video launches a full-screen viewer; swipe up/down moves through available feed videos and loaded Reel videos. The Home feed has extra bottom clearance so the last post can scroll above the navigation bar.

The project now includes Firebase Hosting configuration and basic PWA assets (`manifest.webmanifest`, service worker, app icons). The Hosting public directory is `www`; the project alias is `veil-test-d78b4`.

### Publish VEIL as a website (Firebase Hosting)

1. Open Firebase Console and select project `veil-test-d78b4`.
2. Open Build → Hosting and click Get started if Hosting has not been enabled yet.
3. Open Google Cloud Console for the same project and launch Cloud Shell.
4. Upload this project ZIP to Cloud Shell using the Cloud Shell ⋮ menu → Upload.
5. In Cloud Shell, unzip the uploaded ZIP, then `cd` into the extracted `veil-app-next` project directory.
6. Run `firebase deploy --only hosting` (Cloud Shell normally has Firebase CLI available; if prompted, complete Firebase login first).
7. Firebase will print the public `https://veil-test-d78b4.web.app` and `https://veil-test-d78b4.firebaseapp.com` addresses. Test the link before sharing it.
8. In Firebase Console → Authentication → Settings → Authorized domains, confirm the Hosting domain is listed. Add it if it is missing, otherwise email/password or other Firebase sign-in flows may be blocked by the domain allowlist.
9. Share the tested HTTPS website address through WhatsApp.

Hosting deployment publishes only the `www` website assets. It does not publish Firestore rules or change Firebase data. Do not run `firebase deploy` without `--only hosting` unless you intentionally want to deploy other configured Firebase services.

### Add VEIL to an iPhone Home Screen

1. Send the Firebase Hosting HTTPS link to the iPhone user in WhatsApp.
2. Ask them to open the link in Safari (not an in-app WhatsApp browser).
3. In Safari, tap Share → Add to Home Screen.
4. If shown, enable Open as Web App, then tap Add.
5. VEIL appears as an icon on that iPhone Home Screen and opens in a standalone web-app window.

The PWA provides an app-like shortcut, not a native iOS IPA. Safari support for camera, notifications, background behaviour, file uploads and other device integrations differs from the Android Capacitor app and must be tested on real iPhones. The service worker caches the app shell only; Firebase authentication and Firestore still require a network connection.


## iPhone PWA deployment (v0.5.9)

The `www/` directory is the PWA website. Firebase Hosting is configured in `firebase.json` and `.firebaserc` targets `veil-test-d78b4`. From a computer with Node.js and Firebase CLI installed:

1. Run `npm install`.
2. Run `npx firebase-tools login` and sign in to the Google account that owns the Firebase project.
3. Run `npx firebase-tools deploy --only hosting`.
4. Open the HTTPS Hosting URL in Safari on an iPhone, tap Share, then Add to Home Screen.
5. If sign-in reports an unauthorized domain, add the Hosting domain under Firebase Console → Authentication → Settings → Authorized domains.

No Cloudinary change is expected: the existing unsigned image/video upload presets are reused. Verify uploads from Safari before inviting testers. Push notifications are not included. The service worker caches only the app shell; online access is required for Firebase and Cloudinary features.

### Deploy from GitHub Actions (phone-friendly)

A workflow is included at `.github/workflows/deploy-firebase-hosting.yml`. To use it without a computer:

1. In Firebase Console, enable Hosting for project `veil-test-d78b4`.
2. Create/download a deployment service-account JSON key for this Firebase project (Firebase Console → Project settings → Service accounts → Generate new private key). Keep the key private.
3. In GitHub, open the VEIL repository → Settings → Secrets and variables → Actions → New repository secret.
4. Set the secret name exactly to `FIREBASE_SERVICE_ACCOUNT_VEIL_TEST_D78B4` and paste the entire JSON key as its value.
5. Push/commit the project to `main` or `master`, or run the “Deploy VEIL PWA to Firebase Hosting” workflow manually from Actions.
6. Open Firebase Console → Hosting to find the deployed HTTPS URL.

The service-account key is a powerful credential. Store it only as a GitHub Actions secret; never commit it into the repository or share it in chat. If you cannot create a service-account key, stop and ask before changing project permissions.
