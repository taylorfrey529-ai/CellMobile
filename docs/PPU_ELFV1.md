# PPU ELFv1 Function Descriptors

CellMobile 0.13.0 Preview 12 adds an opt-in clean-room model of the PowerPC64
ELFv1 function-pointer convention.

## Descriptor layout

Every linked PPU text symbol receives one 24-byte descriptor:

| Offset | Width | Meaning |
|---:|---:|---|
| 0 | 8 | Executable entry address |
| 8 | 8 | Module TOC base installed in `r2` |
| 16 | 8 | Environment word installed in `r11` |

Descriptors are emitted in writable runtime data. Their addresses are stable
within the fixed-address executable image.

## Relocation law

When `LinkOptions::ppu_elfv1_descriptors` or `cellmobile_link --ppu-elfv1` is
enabled:

- `R_PPC64_ADDR32` and `R_PPC64_ADDR64` relocations targeting PPU text resolve
  to function descriptors.
- `R_PPC64_REL24` branch relocations continue to resolve directly to code.
- `.init_array` and `.fini_array` entries resolve to descriptors.
- non-text symbols continue to resolve to their ordinary section addresses.

This separation prevents function pointers from being confused with executable
addresses while preserving efficient direct calls.

## Process entry

The ELF header entry remains the executable code address. Runtime metadata v4
also records the entry descriptor and module TOC. `System::load_executable`
resolves the descriptor, verifies that its code address matches `e_entry`, then
installs `r2` and `r11` before constructors and program entry.

## Lifecycle callbacks

For ELFv1 images, lifecycle tables contain descriptor addresses. The runtime:

1. validates descriptor alignment and bounds;
2. loads entry, TOC, and environment words;
3. installs `r2` and `r11` for the callback;
4. executes the callback with a bounded instruction budget;
5. restores the original architectural state while retaining memory effects.

## Indirect calls

CellASM now exposes the minimum instruction surface needed to call a descriptor:

```text
ld r12,0(rPointer)
ld r2,8(rPointer)
ld r11,16(rPointer)
mtctr r12
bctrl
```

The sample under `samples/elfv1` performs this sequence across two linked
objects and leaves decimal 42 in `r5`.

## Validation

Malformed descriptors are rejected when:

- the descriptor is not eight-byte aligned;
- any of its three words lies outside guest memory;
- the entry is null or not instruction aligned;
- the entry cannot be read as guest code;
- the TOC is null or misaligned;
- the entry descriptor disagrees with runtime metadata;
- a lifecycle descriptor uses an unexpected TOC.

## Current boundary

Preview 12 does not yet implement full ABI-generated prologues, TOC-relative
small-data relocations, symbol-versioning, dynamic linking, TLS, exception
unwinding, or proprietary PRX conventions.
