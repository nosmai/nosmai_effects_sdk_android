# Changelog

All notable public changes to the Nosmai Effects SDK for Android are documented
in this file.

## 3.0.9-beta.1

- **Multi-face effects.** Track up to four faces on supported devices and apply a different look to each, such as glasses on one face and makeup on another.
- **Gender-based effect targeting.** A single effect can apply different looks to different faces based on estimated gender presentation, such as glasses on one face and lipstick on another. The SDK runs this model only when the effect requests it.
- **Avatars.** Browse avatars in the cloud catalog, adjust their position and scale, and enable audio-driven mouth movement when camera frames are unavailable. Head movement and facial expressions now look more natural.
- **Avatar backgrounds.** Use an image, a local video or a solid color behind an avatar.
- **Beauty and makeup.** Improved lipstick stability in close-ups and during speech, refined foundation coverage, and added lip liner, new lip finishes and eyeliner styles.
- **Hand tracking and gestures.** Track both hands and trigger effects with gestures such as a thumbs-up or an open palm.
- **Hair & background effects.** Improved hair and background segmentation, with lighter models for lower-end devices.
- **Face stickers and AR.** Place, resize and rotate multiple stickers, including separate stickers for each eye. Improved alignment as faces move or the camera rotates.
- **Camera performance.** Reduced unnecessary frame copies and GPU-to-CPU readbacks on supported camera and output paths. Lighter models reduce processing on lower-end devices.
- **Interactive effects.** Effects can respond to blinks, head shakes, taps and double taps, giving users new ways to interact with AR filters and games.
- **Face swap.** Supported effects can swap faces between two people in the same camera view.
- **Beauty preparation.** Apps can call `NosmaiBeauty.prepare()` from a background thread after SDK initialization to prepare makeup resources before the first use.
- **3D accessory motion.** Earrings and other supported accessories can swing naturally as the head moves, with collision support to help keep them from passing through the face.
- **Face sculpting.** Supported masks and accessories can follow the reshaped face, keeping the effect aligned as facial proportions change.
- **Skin-aware effects.** Custom filters can apply color or lighting to skin on the primary face while preserving the eyes and lips.
- **Recording consistency.** Improved video mirroring when switching between the front and rear cameras during recording.
- **Beauty controls.** Clearing beauty now removes skin retouching, makeup, face reshaping, hair color and the active beauty effect package while keeping AR effects, stickers, color filters and backgrounds in place.
- **Output color.** Removed automatic color enhancement, so output colors stay closer to the camera image.
- **Stability.** Fixed a crash that could occur at start-up during secure network requests.

## 3.0.8

### Camera, recording and streaming

- Fixed excessive brightness and loss of highlight detail in streams and recordings when beauty settings were neutral.
- Fixed black preview frames that could appear while waiting for the next camera frame.
- Improved YUV frame processing for live streaming, particularly on lower-end Android devices.

### Beauty and AR effects

- Reduced pauses when applying makeup or beauty presets for the first time. Removing a filter now stops its processing and reduces CPU use.
- Added Face Length and Head Size controls and improved face reshaping in external filters.
- External filters, including makeup, now render more consistently across Android and Nosmai Studio.
- An active avatar can now use a solid color, an image, a video, or live frames as its background.
- On lower-end devices, applying a new external filter replaces the active external filter. Compatible built-in beauty controls can still be used alongside the makeup layers in a single external beauty filter.

### Integration notes

- Added `NosmaiSDK.setRenderScale(float)`, `NosmaiSDK.setParallelFaceTracking(boolean)`, and a completion callback for `NosmaiBeauty.warmUpMakeup(...)`. Parallel tracking is opt-in for YUV input and adds one frame of latency.
- Fixed a startup crash in SDK networking and updated the connections used for license verification and Cloud Filters.

Requires Android 7.0 (API 24) or later. The AAR includes `arm64-v8a` and `armeabi-v7a`.

## 3.0.7

- Improved face-tracking consistency for beauty, makeup, and combined effects.
- Improved overall performance and runtime stability.
- General reliability improvements.

## 3.0.6

- Improved beauty filter quality and visual consistency.
- Added new built-in beauty filters.
- Improved overall performance and runtime stability.

## 3.0.5

- Added `armeabi-v7a` support for compatible 32-bit ARM Android devices.
- Improved beauty-effect consistency.
- Improved performance, stability, and reliability.
