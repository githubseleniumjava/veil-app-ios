# VEIL v0.5.1 – UI refinement update

Applied on top of the v0.5.0 demo project. Existing Firebase configuration, Cloudinary configuration, package name and GitHub Actions workflow are retained.

## Changes
- Centered the For You / You Home tabs and made them sticky below the app header.
- Kept Home's two feed tabs only.
- Replaced separate post and story media controls with a single Media menu: gallery photo/video, Camera Photo and Camera Video.
- Removed Story alias and expiry controls. Stories use the active space's public display name and a fixed 24-hour expiry.
- Added story video upload and playback support (up to 15 seconds and 10 MB, using the existing Cloudinary video upload path).
- Made story usernames open the matching profile/posts view.
- Fixed public profile routing to retain the post/story's originating space, so a Primary post opened from Secondary Space displays the Primary author's posts.
- Added follower and following counts to public profile pages.
- Removed follower counts from post headers and the You screen.
- Kept Follow/Interested controls visible for posts from another space; a same-account other-space Follow toggle is demo-local and space-scoped.
- Changed post actions to icon-only controls and moved expiry time beside the ellipsis menu; removed the interactions footer and the word “left”.
- Updated comment sheet and comment row styling toward Instagram's compact, flat layout, including small colored identity avatars.
- Secondary Space Settings hides the profile header, adds Change profile name and Logout menu items, retains Exit Secondary Space, and places Username last.
- Normalized screen horizontal spacing so screens use the available mobile width consistently.

## Verification
- Inline JavaScript syntax checked with Node.js.
- HTML IDs checked for duplicates.
- ZIP integrity checked before delivery.
- No Firebase deployment, APK build, Android camera hardware test or live Cloudinary upload test was performed in this environment.
