# CellMobile

CellMobile is a clean-room, mobile-first PlayStation 3 execution-model research
project built around a portable C++20 core. It targets deterministic homebrew
experiments, toolchain validation, and emulator architecture work. It is not a
game-compatible emulator.

## Current milestone

**Version:** `0.14.0-preview.13`

Preview 13 establishes the Android developer APK checkpoint:

- API 35 Gradle application module
- Android NDK r27d C++20 integration
- `arm64-v8a` JNI packaging
- guarded native library loading
- architecture self-test action
- built-in PPU and SPU samples returning 42
- Storage Access Framework firmware and ELF selection
- private-cache handling without broad storage permissions
- twenty-three native regression suites

## Execution and toolchain pipeline

```text
CellASM source
    -> relocatable PPU/SPU ELF object
    -> optional System V static archive
    -> symbol resolution and relocation
    -> executable ELF with runtime metadata
    -> constructor pass
    -> guest entry point
    -> destructor pass
```

Supported object formats:

- PPU: big-endian ELF64 `ET_REL`, PowerPC64
- SPU: big-endian ELF32 `ET_REL`, SPU

Supported executable formats:

- PPU: big-endian ELF64 `ET_EXEC`
- SPU: big-endian ELF32 `ET_EXEC`

The linker supports sectioned runtime images, static archives, lifecycle arrays,
absolute data relocations, PPU and SPU relative branches, guest allocation
stubs, and opt-in PPU ELFv1 descriptors.

## Runtime contract

Linked executables may carry runtime metadata describing:

- heap region
- argument and environment region
- stack region and initial stack pointer
- `.init_array`
- `.fini_array`
- PPU ABI flags, TOC base, and entry descriptor

PPU launch registers use `r1`, `r3`, `r4`, and `r5` for stack, `argc`, `argv`,
and `envp`. ELFv1 images additionally initialize `r2` from the entry function
descriptor. SPU launch uses the preferred words of `r1`, `r3`, `r4`, and `r5`.

Guest runtime allocation calls return the pointer in `r3` and an explicit status
in `r4`. The supplied CellASM stubs use 16-byte alignment by default.

## Implemented layers

- Big-endian guest memory
- Strict PUP structure and package-catalog inspection
- SHA-1 and HMAC-SHA1
- TAR and SCE metadata classification
- PPU ELF64 loader and scalar interpreter subset
- PPU ELFv1 function descriptors and TOC initialization
- SPU ELF32 loader and interpreter subset
- SPU mailboxes, channels, signals, queued DMA, and scheduler
- Initial LV2 process, time, allocation, and event services
- Reclaiming PPU and SPU runtime heaps
- Automatic constructor and destructor discovery
- CellASM assembler, object emitter, static linker, and archive tooling
- Guest-linked runtime allocation stubs
- Host compile, object, archive, link, run, inspection, and self-test tools
- Android and iOS bridge source
- Twenty-three native regression suites

## Android APK checkpoint

The Preview 13 debug artifact is built for `arm64-v8a` with Android Gradle
Plugin 8.7.3, Gradle 8.9, API 35 build tools, and Android NDK r27d. The APK is
debug-signed, v2-signature verified, and four-byte zip-alignment verified. It
contains no firmware, game data, decryption material, or proprietary SDK assets.

Host-side validation proves the architecture self-test and built-in PPU/SPU
fixtures. Installation, native loading, and cold-launch behavior must still be
confirmed on an attached Android 17 device; those device-only gates are not
claimed from the build container.

## Build and test

```bash
cmake -S . -B build/host -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build/host
ctest --test-dir build/host --output-on-failure
```

## Current boundary

Not implemented:

- General C or C++ frontend
- libc or the C++ standard library
- TOC-relative small-data relocations beyond descriptor initialization
- TLS and exception unwinding
- SPU overlays
- PRX import/export linking
- SELF decryption or loading
- Full PPU, VMX, floating-point, or privileged execution
- Full SPU ISA, atomics, reservations, or interrupts
- Complete LV2 threading, filesystem, synchronization, or PRX services
- RSX rendering, audio, controller emulation, or GameOS boot
- Commercial game execution

## Clean-room boundary

The repository contains no Sony firmware, decryption keys, copyrighted
executables, SDK headers, or game content. Test modules and runtime objects are
compiled from project-authored CellASM source.
