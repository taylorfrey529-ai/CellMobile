# Release Notes: CellMobile 0.12.0 Preview 11

Preview 11 introduces guest-visible runtime allocation services and linkable
allocation stubs for both modeled processors.

## Added

- PPU private runtime syscall namespace `0x434D0001` through `0x434D0003`
- SPU private runtime traps `0x1F0` through `0x1F2`
- Explicit runtime service status codes
- Service dispatch counters and last-status reporting
- Runtime services during constructor and destructor execution
- Guest-linked `malloc`, `free`, and `realloc` CellASM stubs
- Runtime service samples
- Runtime service ABI documentation
- `cellmobile_runtime_service_tests`

## Toolchain changes

- Added PPU `bl` encoding.
- Added cross-object PPU `bl` relocation support.
- Added cross-object SPU `brsl` relocation support.
- Preserved branch link bits and SPU link-register fields while creating
  relocatable objects.

## Runtime behavior

- Guest allocation failures return status instead of faulting the host.
- Invalid free and reallocate pointers return `invalidPointer`.
- Heap exhaustion returns `outOfMemory` without consuming heap state.
- `free(0)` is a successful no-op.
- Reallocation preserves payload and zeroes growth and released bytes.

## Validation

All twenty-one native test suites pass in a clean Release build.
