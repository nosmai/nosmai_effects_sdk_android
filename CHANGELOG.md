# Changelog

All notable public changes to the Nosmai Effects SDK for Android are documented
in this file.

## 3.0.8

### Camera, recording and streaming

- Fixed excessive brightness and loss of highlight detail in streams and recordings when beauty settings were neutral.
- Fixed black preview frames that could appear while waiting for the next camera frame.
- Improved YUV frame processing for live streaming, particularly on lower-end Android devices.

### Beauty and AR effects

- Reduced pauses when applying makeup or beauty presets for the first time. Removing a filter now stops its processing and reduces CPU use.
- Added Face Length and Head Size controls and improved face reshaping in `.nosmai` packages.
- Improved the match between packaged makeup and effects on Android and their appearance in Nosmai Studio.
- An active avatar can now use a solid color, an image, a video, or live frames as its background.
- On lower-end devices, applying a new `.nosmai` package replaces the active package. Compatible built-in beauty controls and makeup layers in a single beauty package can still be used together.

### Integration notes

- Added `NosmaiSDK.setRenderScale(float)`, `NosmaiSDK.setParallelFaceTracking(boolean)`, and a completion callback for `NosmaiBeauty.warmUpMakeup(...)`. Parallel tracking is opt-in for YUV input and adds one frame of latency.
- Fixed a startup crash in SDK networking and updated the connections used for license verification and Cloud Filters.
- Remove any workaround that darkens the input to compensate for overly bright streams or recordings.
- Removed the `getDebugFilters(...)` methods and their discovery callback. Apps that called them must update those calls before upgrading. Use `NosmaiEffects.getLocalFilters()` to list bundled filters.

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
