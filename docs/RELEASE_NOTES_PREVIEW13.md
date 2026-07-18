# Release Notes: CellMobile 0.14.0 Preview 13

Preview 13 establishes the Android developer APK checkpoint with an API 35
Gradle application, NDK r27d C++20 integration, `arm64-v8a` JNI packaging,
built-in PPU and SPU samples returning 42, modern document selection, and
private-cache file handling.

## Added

- reproducible Gradle 8.9 wrapper
- guarded JNI library loading and visible load status
- architecture self-test action
- built-in PPU and SPU sample runner
- firmware and PowerPC64 ELF document pickers
- private-cache document import through the Storage Access Framework
- Android checkpoint regression suite

## Fixed

- corrected the Android CMake repository-root path
- aligned Java and Kotlin bytecode targets to Java 17
- pinned API 35 build tools and NDK r27d
- made the C API handle construction explicit for Clang/NDK compatibility

## Validation

- debug APK assembly succeeded
- v2 debug signature verification succeeded
- zip alignment succeeded
- AArch64 JNI ELF inspection succeeded
- 23 of 23 host suites passed
- PPU and SPU fixtures each returned 42
- no firmware or proprietary assets were bundled

Installation, native loading, and crash-free cold launch require an attached
Android 17 device. No device was available in the build environment, so those
device-only gates remain pending rather than being creatively redefined as
complete.
