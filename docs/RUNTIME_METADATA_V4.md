# Runtime Metadata v4

Runtime metadata v4 extends the 104-byte lifecycle record to 128 bytes while
retaining parser compatibility with versions 1, 2, and 3.

| Offset | Width | Field |
|---:|---:|---|
| 0 | 8 | `CMRT0001` magic |
| 8 | 4 | Metadata version, value 4 |
| 12 | 4 | Target, 0 PPU or 1 SPU |
| 16 | 8 | Stack base |
| 24 | 8 | Stack size |
| 32 | 8 | Initial stack pointer |
| 40 | 8 | Heap base |
| 48 | 8 | Heap size |
| 56 | 8 | Argument area base |
| 64 | 8 | Argument area size |
| 72 | 8 | Constructor table address |
| 80 | 8 | Constructor count |
| 88 | 8 | Destructor table address |
| 96 | 8 | Destructor count |
| 104 | 8 | ABI flags |
| 112 | 8 | PPU TOC base |
| 120 | 8 | PPU entry descriptor |

## ABI flags

Bit 0, `runtime_abi_ppu_elfv1`, declares that PPU function pointers and
lifecycle entries use 24-byte ELFv1 descriptors.

Unknown ABI bits are rejected. SPU metadata must leave all ABI extension fields
zero.

## Compatibility

- v1: stack and heap fields only, 56 bytes
- v2: adds argument area, 72 bytes
- v3: adds lifecycle arrays, 104 bytes
- v4: adds ABI flags, TOC, and entry descriptor, 128 bytes

The parser keys compatibility on both version and exact record size. A record
with mismatched version and size is rejected rather than guessed.
