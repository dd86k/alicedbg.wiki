# Debugger

| Platform | Tier | OS Versions | CRT Versions | Notes |
|---|---|---|---|---|
| x86-windows-msvcrt | A | 7 to 11 | 13.0 and up | |
| x86-linux-glibc | B | 4.0 and later | 2.10 and up | |
| x86-linux-musl | B | 4.0 and later | 1.2.2 and up | Has debugger irregularities |
| x86_64-windows-msvcrt | A | 7 and later | 13.0 and up | Supports WoW64 |
| x86_64-linux-glibc | A | 4.0 and later | 2.10 and up | |
| x86_64-linux-musl | A | 4.0 and later | 1.2.2 and up | Has debugger irregularities |

Support tiers:
- A: Officially tested with release builds available.
- B: Officially tested, community packages may be available.
- C: Community effort.

# Disassembler

The disassembler is an optional feature powered by Capstone 4.0 wherever available.

# Object Server

The object server recognizes several format, but most formats aren't directly usable.

| Format | Supported parts | Disassemble? |
|---|---|---|
| mz | Header, Relocations | Yes |
| ne | Header | No |
| lx | Header | No |
| pe | Headers, Sections, Exports, Imports, Debug | Yes |
| elf | Headers, Sections | Yes |
| mach-o | Header | No |
| pdb | Header | No |
| coff | | No |
| mscoff | | No |