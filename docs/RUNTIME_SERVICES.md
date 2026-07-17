# Runtime Services ABI

CellMobile 0.12.0 Preview 11 defines a private, clean-room guest runtime service
ABI for allocation. These identifiers are intentionally separate from retail
LV2 syscall numbering.

## Status values

| Value | Name | Meaning |
|---:|---|---|
| 0 | `ok` | Operation completed |
| 1 | `invalidArgument` | Size or alignment is invalid |
| 2 | `unavailable` | Runtime heap metadata is absent |
| 3 | `outOfMemory` | No suitable free block exists |
| 4 | `invalidPointer` | Address is not an active allocation |
| 5 | `internalError` | Host-side operation failed unexpectedly |

All services return the result pointer in `r3` and the status value in `r4`.
A failed operation returns pointer zero and leaves the heap transactionally
unchanged.

## PPU services

The service number is placed in `r11`, followed by `sc`.

| Service | Number | Inputs |
|---|---:|---|
| allocate | `0x434D0001` | `r3=size`, `r4=alignment` |
| free | `0x434D0002` | `r3=address` |
| reallocate | `0x434D0003` | `r3=address`, `r4=new size`, `r5=alignment` |

The `0x434D` prefix is the private CellMobile namespace. Unknown syscall values
continue to the LV2 dispatcher.

## SPU services

SPU services use reserved stop-and-signal values. The interpreter advances the
program counter, the runtime services the request, clears the stopped state, and
continues execution.

| Service | Stop code | Inputs |
|---|---:|---|
| allocate | `0x1F0` | preferred `r3=size`, preferred `r4=alignment` |
| free | `0x1F1` | preferred `r3=address` |
| reallocate | `0x1F2` | preferred `r3=address`, preferred `r4=new size`, preferred `r5=alignment` |

The lifecycle return trap remains separate at `0x1FE`.

## C-like semantics

- `free(0)` succeeds and performs no operation.
- `reallocate(0, size)` behaves like allocation.
- `reallocate(pointer, 0)` frees the allocation and returns zero.
- released bytes are zeroed before reuse.
- newly exposed growth bytes are zeroed.
- invalid pointers do not fault the emulator process.

## Guest-linked stubs

Project-authored CellASM objects export `malloc`, `free`, and `realloc`.
They use 16-byte default alignment and are linked through standard relative
branch relocations:

- PPU: `bl` with `R_PPC64_REL24`
- SPU: `brsl` with `R_SPU_REL16`

See `samples/runtime_services`.

## Lifecycle behavior

Constructors and destructors may issue the private runtime services. Processor
register state is still restored after the lifecycle pass, while heap and memory
effects remain visible. Unsupported retail or arbitrary syscalls in lifecycle
callbacks remain rejected.
