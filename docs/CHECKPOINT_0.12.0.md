# CellMobile 0.12.0 Preview 11 Checkpoint

## Objective

Provide a guest-visible allocation ABI that can be called from linked PPU and
SPU programs without exposing host pointers or overloading retail LV2 numbers.

## Completed

- Added private PPU allocate, free, and reallocate syscall services.
- Added private SPU allocate, free, and reallocate stop traps.
- Added explicit guest status values.
- Added service dispatch and reporting.
- Enabled runtime services inside constructors and destructors.
- Added guest-linked CellASM `malloc`, `free`, and `realloc` objects.
- Added PPU `bl` support and link-preserving relative relocations.
- Added SPU external `brsl` relocations.
- Updated `cellmobile_spu_run` to service allocation traps.
- Added runtime service samples and documentation.
- Added a twenty-first native test suite.

## Validation

- Release configuration builds successfully.
- Twenty-one of twenty-one native suites pass.
- PPU constructor allocation and destructor cleanup pass.
- SPU constructor allocation and destructor cleanup pass.
- PPU and SPU guest-linked allocation stubs return 42 after clean teardown.
- Invalid pointers return `invalidPointer` without faulting execution.
- Exhaustion returns `outOfMemory` transactionally.

## Boundary

This is a private CellMobile runtime ABI, not Sony LV2 behavior and not an
implementation of a retail PS3 libc. The supplied symbols are CellASM stubs,
not a general C library. General C/C++ compilation, ABI descriptors, TLS,
exception unwinding, and standard-library integration remain future work.
