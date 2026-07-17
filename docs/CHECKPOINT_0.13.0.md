# CellMobile 0.13.0 Preview 12 Checkpoint

## Objective

Establish a bounded, testable PPU ELFv1 function-descriptor and TOC contract
without claiming complete PowerPC64 ABI compatibility.

## Delivered

- Runtime metadata v4
- 24-byte PPU function descriptors
- descriptor-aware absolute text relocations
- direct-code PPU branch relocations
- entry descriptor and TOC initialization
- descriptor-aware constructor and destructor dispatch
- `ld`, `std`, `mr`, `mflr`, `mtlr`, `mfctr`, `mtctr`, `bctr`, and `bctrl`
  CellASM support
- `cellmobile_link --ppu-elfv1`
- two-object indirect-call sample
- malformed-descriptor rejection tests
- metadata v1-v3 compatibility retained

## Validation

- Release build completed
- 22 of 22 native suites passed
- PPU descriptor sample returned 42
- constructor, indirect call, and destructor observed the same TOC
- malformed entry descriptor was rejected
- compiler warning count remained zero

## Boundary

This checkpoint does not implement a general C/C++ frontend, full TOC-relative
relocations, dynamic linking, TLS, exception unwinding, PRX, SELF, or commercial
game execution.
