# Platforms

| Platform (machine triplet) | Tier | OS Versions | CRT Versions | Notes |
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
