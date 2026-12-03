# VEIL v0.5.5 — Feed, profile, story and OTM refinement

## Behaviour updates

- Home tabs are flush with the VEIL header; refresh sits beside notifications; Home returns to the latest feed position.
- Stories are follower-only across Primary and Secondary follows; own stories remain visible in their own space.
- Primary posts/Reels can appear in Secondary feeds. Secondary posts/Reels can appear in other Secondary feeds but never in Primary. Primary private posts remain Unknown in Secondary For You only, never Secondary You.
- Primary author label is Anonymous; Secondary profiles resolve to the exact space identity.
- Profile uses a three-column grid. Message and Block controls are in the identity banner. Message opens the actual chat screen for the exact Secondary profile.
- Profile interactions = repeat profile visits by non-owners + total post impressions. Owner visits are excluded.
- OTM is one-tap “What's your profile?”; author can choose Link, No, custom text, or Delete. Requester has no input field. Responses are restricted to the original requester and requesting space.
- Secondary comments/replies use the Secondary profile name; Primary comment identities remain random. Post owner label is Author. Show/Hide replies appears only when replies exist.
- Reels have correct author labels and owner delete. Chat message actions are in an ellipsis menu. Create screens have side margins. Back navigation tracks screens and overlays.

## Validation / limitations

JavaScript syntax and HTML/ZIP structural checks are performed. No APK compilation or on-device Firebase/Cloudinary/two-account testing has been completed. Existing Firestore demo rules are unchanged and are not production-secure.
