# VEIL v0.5.8 — Media, Chat and About Updates

Base: v0.5.7. Existing app theme, branding and home-screen icon are retained.

## Changes
- Added client-side photo optimization before Cloudinary upload (resize to 1600px maximum and WebP/JPEG quality optimization where supported).
- Added best-effort on-device video transcoding to WebM at up to 1280px/24fps with a moderate bitrate before upload. If the browser/device cannot transcode safely or the result is not smaller, the original video is uploaded instead.
- Applied video optimization to post/Reel, Story, edited-post and Secondary Space chat-media uploads. Chat composer now accepts photo and video attachments.
- Updated feed video rendering to fill the post width while preserving a crop-to-fill presentation; video viewer uses the available full-screen area.
- Reworked the active chat into a full-height conversation layout with a bottom composer, hiding the app bottom navigation while a conversation is open. The conversation partner name in the chat header opens that exact Secondary Space profile.
- Increased feed bottom clearance so post actions have more room above the fixed bottom navigation.
- Added an About VEIL screen describing Anonymous public posts, Unknown private posts, visibility behavior, expiry, impressions, OTM, random comment names and Secondary Spaces.
- Kept the existing VEIL app icon and existing dark theme with purple accent unchanged.

## Notes
- Video compression is browser/device dependent. When MediaRecorder/canvas capture or a compatible WebM encoder is unavailable, VEIL safely falls back to uploading the original video.
- This is a static-source validation build; it has not been tested on a physical Android device or against the user's live Firebase/Cloudinary project.
