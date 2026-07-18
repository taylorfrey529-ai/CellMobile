# CellMobile 0.14.0 Preview 13 Checkpoint

## Classification

Android Developer APK Checkpoint

## Delivered

- Android Gradle application module targeting API 35
- Gradle 8.9 wrapper and Android Gradle Plugin 8.7.3
- Android NDK r27d C++20 integration
- `arm64-v8a`-only JNI packaging
- guarded native-library loading and cold-launch status
- architecture self-test action
- built-in PPU and SPU execution fixtures returning 42
- Storage Access Framework firmware and homebrew pickers
- private-cache document handling without broad storage permissions
- Android checkpoint native regression suite
- explicit construction fix for Clang/NDK compatibility

## Validation completed

- debug APK assembled successfully
- APK Signature Scheme v2 verification passed
- four-byte zip-alignment verification passed
- package targets API 35 with minimum API 29
- APK advertises only `arm64-v8a` native code
- JNI library is AArch64 and built by NDK r27d
- all nine declared JNI entry points are exported
- 23 of 23 host regression suites passed
- built-in PPU fixture returned 42
- built-in SPU fixture returned 42
- archive inspection found no bundled firmware or proprietary payloads

## Device-only gates

The build environment had no attached Android device. Installation on Android
17, runtime JNI loading, and crash-free cold launch remain pending device
verification and are not represented as completed.

## Clean-room boundary

The APK contains no Sony firmware, game content, decryption keys, proprietary SDK
headers, or proprietary assets.
