# CellMobile

CellMobile is a clean-room, mobile-first PlayStation 3 execution-model research
project built around a portable C++20 core. It targets deterministic homebrew
experiments, toolchain validation, and emulator architecture work. It is not a
game-compatible emulator.

## Current milestone

**Version:** `0.13.0-preview.12`

Preview 12 adds an opt-in PPU ELFv1 execution model:

- 24-byte function descriptors containing entry, TOC, and environment words
- absolute function-pointer relocations to descriptors
- direct branch relocations to executable code
- runtime metadata v4 with ABI flags, TOC base, and entry descriptor
- TOC initialization at process entry and lifecycle callback entry
- indirect calls through `mtctr` and `bctrl`
- strict malformed-descriptor rejection
- metadata v1, v2, and v3 compatibility
- twenty-two native regression suites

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
- Twenty-two native regression suites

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
