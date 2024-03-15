# Debugger

The core of the project.

Debugger features:
- Process management: Spawn, attach, detach.
- Debugger: Continue, step instruction, kill.
- Self: Check if debugged, debugger break.
- Thread context: Read context.
- Exception handling: Read exceptions.
- Memory management: Read and write memory, get memory maps, primitive memory scanner.

Platforms:
- x86-64
  - Windows (supports WoW64)
    - msvcrt
  - Linux
    - glibc, musl
- x86
  - Windows
    - msvcrt
  - Linux
    - glibc, musl

# Disassembler

Disassembler features are provided by the Capstone library.

# Object/Symbol Server

Dumper supports:
- MZ images: header, relocations, disassembly
- NE images: header
- LX/LE images: header
- PE32: header, exports, imports, sections, debug, disassembly
- PDB 2.0: header
- PDB 7.0: header, stream info
- Minidump: header
- Memory crash dumps: header
- Mach-O: header
- ELF: header, sections, disassembly
- COFF: header
- COFF library archive: header
- MS-COFF (anonymous objects): header