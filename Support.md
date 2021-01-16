# Debugger

| Platform | OS | Version | CRT | Version | Debugger | Notes |
|---|---|---|---|---|---|---|
| x86 | Windows | 7-10 | Microsoft | msvcrt 9.0+ | ✔️ | |
|     | macOS   | 10.9-11.0 | Apple | | | |
|     | Linux   | 4.0+ | Glibc | 2.10+ | | |
|     | Linux   | 4.0+ | Musl | | | |
|     | FreeBSD | | BSD libc | | | | |
|     | NetBSD  | | BSD libc | | | |
|     | OpenBSD | | BSD libc | | | |
| AMD64 | Windows | 7-10 | Microsoft | msvcrt 9.0+ | ✔️ | +WoW64 |
|       | macOS | 10.9-11.0 | Apple | | | |
|       | Linux | 4.0+ | Glibc | 2.10+ | ✔️ | |
|       | Linux | 4.0+ | Musl | | ~✔️ | Funky |
|       | FreeBSD | | BSD libc | | | |
|       | NetBSD | | BSD libc | | | |
|       | OpenBSD | | BSD libc | | | |

# Disassembler

| Platform | Extensions | Notes |
|---|---|---|
| x86 | x87, MMX, SSE (2/3/4.1/4.2/4a), AES, SHA, VMX, SVM 1.0, SMX, TSX (RTM), WAITPKG, AVX, AVX2 | Mostly done, still WIP (~70%) |
| arm-t32 | | Planned |
| arm-a32 | | Planned |
| arm-a64 | | Planned |
| risc-v | RVC 2.0, RV32I 2.1 | Only rv32 so far, not ready (~2%) |
| power | | Planned |
| webasm | | Planned |
| msil/cil | | Planned |

# Object Dumper

| Type | ~% | Extensions | Notes |
|---|---|---|---|
| Binary | 50 | | Far from perfect | 
| MZ | 0 | | |
| LE | 0 | | |
| NE | 0 | | |
| PE | 15 | PE32-ROM, PE32, PE32+ | |
| ELF | 0 | | |
| Mach-O | 0 | | |