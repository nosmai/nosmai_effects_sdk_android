# Nosmai Effects SDK for Android

[![Android API 24+](https://img.shields.io/badge/Android-API%2024%2B-green)](https://developer.android.com/about/versions/nougat)
[![Version 3.0.7](https://img.shields.io/badge/version-3.0.7-blue)](../../releases/tag/v3.0.7)
[![ABI arm64-v8a and armeabi-v7a](https://img.shields.io/badge/ABI-arm64--v8a%20%7C%20armeabi--v7a-lightgrey)](https://developer.android.com/ndk/guides/abis)

Nosmai Effects SDK for Android is a real-time Android camera effects SDK for AR
face filters, beauty filters, virtual makeup, face reshaping, background
replacement, interactive camera games, filtered video recording, and live
streaming integrations.

It is designed for native Android camera, social media, video, live streaming,
video chat, virtual makeup, and branded AR applications.

Download the release AAR and verify its checksum before adding it to your Gradle app. [Installation guide](https://nosmai.com/docs/effects/installation/android/) · [Camera quickstart](https://nosmai.com/docs/effects/quickstart/android/) · [API reference](https://nosmai.com/docs/effects/reference/api/android/)

## Main features

| Capability | Android SDK features |
| --- | --- |
| Real-time camera filters | GPU-accelerated preview, LUT filters, color grading, brightness, contrast, hue, saturation, RGB, and white balance |
| Beauty filters | Skin smoothing, skin whitening, sharpening, teeth whitening, and adjustable intensity |
| Virtual makeup | Lipstick, blusher, eyeshadow, eyelashes, eyebrows, and eye color |
| Face reshape | Face slimming plus adjustable eyes, nose, chin, jaw, lips, forehead, and brows |
| AR face effects | Face-tracked 2D and 3D masks, stickers, particles, animations, and protected `.nosmai` packages |
| Background effects | Background segmentation, blur, solid color, image, video, and authored background packages |
| Interactive games | Camera-based `.nosmai` games with tap input, lifecycle controls, and game-event callbacks |
| Local and cloud effects | Bundled packages plus catalog browsing, downloading, caching, applying, and removal |
| Recording and streaming | Filtered video recording plus processed texture and frame output for live-streaming integrations |
| Camera controls | Front and back camera switching, preview lifecycle, active-effect state, and typed removal controls |

## Built for

- Camera and photo applications
- Social, live-streaming, and video experiences
- Virtual makeup and beauty experiences
- Branded AR effects and interactive campaigns
- Interactive camera games and gamified experiences
- Background blur, replacement, and segmentation

## On-device processing

Effects and camera frames are processed on the device for responsive previews.
Internet access may still be required for licensing and cloud-delivered effect
packages.

## Android beta 3.0.8-beta.3

Fixed overly bright streams and recordings.

Download the [Android beta AAR](https://github.com/nosmai/nosmai_effects_sdk_android/releases/download/v3.0.8-beta.3/nosmai-sdk-3.0.8-beta.3.aar) and [SHA256SUMS](https://github.com/nosmai/nosmai_effects_sdk_android/releases/download/v3.0.8-beta.3/SHA256SUMS). The beta supports Android API 24 and later on `arm64-v8a` and `armeabi-v7a`. Run `shasum -a 256 -c SHA256SUMS` to verify the download.

| Artifact | Size | SHA-256 |
| --- | ---: | --- |
| `nosmai-sdk-3.0.8-beta.3.aar` | 38,012,983 bytes | `88c47bc9341f7eb61a9d65c44fb1384b4626cdb514413400e57dd8863091eeed` |

## Requirements

| Item | Requirement |
| --- | --- |
| SDK version | `3.0.7` |
| Minimum Android version | Android 7.0, API 24 |
| Supported ABIs | `arm64-v8a`, `armeabi-v7a` |
| Java compatibility | Java 11 |
| Native page size | 16 KB compatible |

A valid Nosmai commercial license and license key are required.

## Download

Download `nosmai-sdk-3.0.7.aar` and `SHA256SUMS` from the
[latest GitHub release](https://github.com/nosmai/nosmai_effects_sdk_android/releases/latest).

| Artifact | Size | SHA-256 |
| --- | ---: | --- |
| `nosmai-sdk-3.0.7.aar` | 40,433,979 bytes (38.6 MiB) | `8e72c0b7a95fd477c3256d67f1c6721fecd3d3cde43d1ca9078eee895425faa8` |

Verify the downloaded artifact before integration:

```bash
shasum -a 256 -c SHA256SUMS
```

## What's new in 3.0.7

- Improved face-tracking consistency for beauty, makeup, and combined effects.
- Improved overall performance and runtime stability.
- General reliability improvements.

See [CHANGELOG.md](CHANGELOG.md) for release history.

## Support

Contact Nosmai for commercial licensing, integration assistance, and support.

## License

Nosmai Effects SDK is proprietary commercial software. Public access to this
repository or its release assets does not grant a license to use, modify,
redistribute, sublicense, reverse engineer, or resell the SDK.

See [LICENSE](LICENSE) for the complete proprietary notice. Third-party
components remain subject to their respective license terms.
