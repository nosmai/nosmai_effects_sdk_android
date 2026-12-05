# Changelog

All notable public changes to the Nosmai Effects SDK for Android are documented
in this file.

## 3.0.8-beta.3

- Fixed overly bright streams and recordings.

## 3.0.8-beta.2

- Fixed a start-up crash in the SDK's network code.
- Reduced pauses when beauty presets or makeup are applied for the first time.
- Fixed black frames in the preview while the next camera frame is pending.
- Improved frame rate on low-end devices for raw-frame (YUV) input and streaming output.
- Removing a filter now releases its processing, so CPU use drops after removal.
- Fixed package effects that use face-reshape brushes.
- Package effects now render as they do in Nosmai Studio.
- Low-end devices run one external package at a time and select a lighter background mode automatically.
- Added `setRenderScale`, `setParallelFaceTracking` and a completion callback for `warmUpMakeup`.
- Updated the license and Cloud Filter service endpoints.

## 3.0.8-beta.1

- Updated face shaping with Face Length, Head Size, and additional controls.
- Improved live preview performance on Android devices.
- Existing morphing methods remain available.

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
