## Debugger Support

| Platform | OS | CRT | Debugging core |
|---|---|---|:-:|
| x86 | Windows 7 and up | Microsoft | ✔️ (+WOW64) |
| | Linux | Glibc | WIP |
| | Linux | Musl | WIP |
| ARM | Windows 10 | Microsoft | Planned |
| | Linux | Glibc | Planned |

## Disassembler Support

| Platform | Extensions | Notes |
|---|---|---|
| x86 | x87, MMX, SSE (2/3/4.1/4.2/4a), AES, SHA, VMX, SVM 1.0, SMX, WAITPKG, AVX, AVX2 | Mostly done, still WIP |
| arm-t32 | | Planned |
| arm-a32 | | Planned |
| arm-a64 | | Planned |
| risc-v | RVC 2.0, RV32I 2.1 | Only rv32 so far, not ready |
| power | | Planned |
| webasm | | Planned |
| msil/cil | | Planned |

## Object Dump Support

| Type | ~% | Extensions | Notes |
|---|---|---|---|
| Binary | 50 | | Far from perfect | 
| MZ | 0 | | |
| LE | 0 | | |
| NE | 0 | | |
| PE | 15 | PE32-ROM, PE32, PE32+ | |
| ELF | 0 | | |
| Mach-O | 0 | | |