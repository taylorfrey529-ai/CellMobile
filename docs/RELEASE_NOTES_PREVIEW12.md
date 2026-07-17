# Release Notes: CellMobile 0.13.0 Preview 12

Preview 12 introduces an opt-in clean-room PPU ELFv1 function-pointer model.

## Added

- runtime metadata v4
- ABI flag for PPU ELFv1 descriptors
- per-function 24-byte descriptor emission
- module TOC and entry descriptor metadata
- descriptor-aware lifecycle callbacks
- indirect PPU call instructions in CellASM
- `--ppu-elfv1` linker option
- PPU ELFv1 sample and 22nd native suite

## Changed

- absolute PPU relocations to text symbols resolve to descriptors in ELFv1 mode
- PPU direct branches continue to resolve to code
- process entry verifies the descriptor against ELF `e_entry`
- runtime reports expose metadata version, ELFv1 state, TOC, and entry descriptor

## Compatibility

Runtime metadata versions 1, 2, and 3 remain accepted. ELFv1 mode is opt-in;
existing direct-address PPU images retain their previous behavior.

## Known limitations

- no general C/C++ frontend
- no full TOC-relative relocation family
- no dynamic loader or PRX import/export model
- no TLS or exception unwinding
- no commercial game compatibility claim
