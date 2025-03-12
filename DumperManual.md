# NAME

alicedump — Dumper

# SYNOPSIS

```
  alicedump FILE
  alicedump {-h|--help|--version|--ver|--license}
```

# DESCRIPTION

Alicedump is an object dumper. By default, invoking it with a FILE will attempt
to open, detect its type, and print a summary of the object, like file(1).

By default, when given a file, alicedump writes a summary.

For example:
```
$ alicedump alicedbg
alicedump: Executable and Linkable Format, Dynamic, AMD x86-64, No ABI
$ alicedump alicedbg.exe
alicedump.exe: Portable Executable, Executable, AMD x86-64, Windows Console
```

Many options exist to select the type of information to dump on screen.

To get specific more specific, for example, such as file headers, invoke Alicedump with `--headers`:

```text
$ alicedump --headers alicedump
filename                    : alicedump
filesize                    : 1154856
type                        : Executable and Linkable Format
id                          : elf

# Header
e_ident[0]                  : 0x7f	(\x7f)
e_ident[1]                  : 0x45	(E)
e_ident[2]                  : 0x4c	(L)
e_ident[3]                  : 0x46	(F)
e_ident[EI_CLASS]           : 2	(ELF64)
e_ident[EI_DATA]            : 1	(LSB)
e_ident[EI_VERSION]         : 1
e_ident[EI_OSABI]           : 0	(No ABI)
e_ident[EI_ABIVERSION]      : 0
e_ident[9]                  : 0
e_ident[10]                 : 0
e_ident[11]                 : 0
e_ident[12]                 : 0
e_ident[13]                 : 0
e_ident[14]                 : 0
e_ident[15]                 : 0
e_type                      : 3	(DYN)
e_machine                   : 62	(AMD x86-64)
e_version                   : 1
e_entry                     : 0x000000000000e340
e_phoff                     : 0x0000000000000040
e_shoff                     : 0x00000000001195e8
e_flags                     : 0x00000000
e_ehsize                    : 64
e_phentsize                 : 56
e_phnum                     : 13
e_shentsize                 : 64
e_shnum                     : 37
e_shstrndx                  : 36

# Program Headers

index                       : 0
p_type                      : 6	(PHDR)
p_flags                     : 0x00000004	(PF_R)
p_offset                    : 0x0000000000000040
p_vaddr                     : 0x0000000000000040
p_paddr                     : 0x0000000000000040
p_filesz                    : 0x00000000000002d8
p_memsz                     : 0x00000000000002d8
p_align                     : 0x0000000000000008

index                       : 1
p_type                      : 3	(INTERP)
p_flags                     : 0x00000004	(PF_R)
p_offset                    : 0x0000000000000318
p_vaddr                     : 0x0000000000000318
p_paddr                     : 0x0000000000000318
p_filesz                    : 0x000000000000001c
p_memsz                     : 0x000000000000001c
p_align                     : 0x0000000000000001

index                       : 2
p_type                      : 1	(LOAD)
p_flags                     : 0x00000004	(PF_R)
p_offset                    : 0x0000000000000000
p_vaddr                     : 0x0000000000000000
p_paddr                     : 0x0000000000000000
p_filesz                    : 0x000000000000d500
p_memsz                     : 0x000000000000d500
p_align                     : 0x0000000000001000

index                       : 3
p_type                      : 1	(LOAD)
p_flags                     : 0x00000005	(PF_R,PF_X)
p_offset                    : 0x000000000000e000
p_vaddr                     : 0x000000000000e000
p_paddr                     : 0x000000000000e000
p_filesz                    : 0x000000000001c0d5
p_memsz                     : 0x000000000001c0d5
p_align                     : 0x0000000000001000

index                       : 4
p_type                      : 1	(LOAD)
p_flags                     : 0x00000004	(PF_R)
p_offset                    : 0x000000000002b000
p_vaddr                     : 0x000000000002b000
p_paddr                     : 0x000000000002b000
p_filesz                    : 0x000000000000ebd0
p_memsz                     : 0x000000000000ebd0
p_align                     : 0x0000000000001000

index                       : 5
p_type                      : 1	(LOAD)
p_flags                     : 0x00000006	(PF_R,PF_W)
p_offset                    : 0x0000000000039c20
p_vaddr                     : 0x000000000003ac20
p_paddr                     : 0x000000000003ac20
p_filesz                    : 0x00000000000036c0
p_memsz                     : 0x0000000000003930
p_align                     : 0x0000000000001000

index                       : 6
p_type                      : 2	(DYNAMIC)
p_flags                     : 0x00000006	(PF_R,PF_W)
p_offset                    : 0x0000000000039c30
p_vaddr                     : 0x000000000003ac30
p_paddr                     : 0x000000000003ac30
p_filesz                    : 0x0000000000000200
p_memsz                     : 0x0000000000000200
p_align                     : 0x0000000000000008

index                       : 7
p_type                      : 4	(NOTE)
p_flags                     : 0x00000004	(PF_R)
p_offset                    : 0x0000000000000338
p_vaddr                     : 0x0000000000000338
p_paddr                     : 0x0000000000000338
p_filesz                    : 0x0000000000000020
p_memsz                     : 0x0000000000000020
p_align                     : 0x0000000000000008

index                       : 8
p_type                      : 4	(NOTE)
p_flags                     : 0x00000004	(PF_R)
p_offset                    : 0x0000000000000358
p_vaddr                     : 0x0000000000000358
p_paddr                     : 0x0000000000000358
p_filesz                    : 0x0000000000000044
p_memsz                     : 0x0000000000000044
p_align                     : 0x0000000000000004

index                       : 9
p_type                      : 1685382483	(GNU_PROPERTY)
p_flags                     : 0x00000004	(PF_R)
p_offset                    : 0x0000000000000338
p_vaddr                     : 0x0000000000000338
p_paddr                     : 0x0000000000000338
p_filesz                    : 0x0000000000000020
p_memsz                     : 0x0000000000000020
p_align                     : 0x0000000000000008

index                       : 10
p_type                      : 1685382480	(GNU_EH_FRAME)
p_flags                     : 0x00000004	(PF_R)
p_offset                    : 0x0000000000039b38
p_vaddr                     : 0x0000000000039b38
p_paddr                     : 0x0000000000039b38
p_filesz                    : 0x0000000000000024
p_memsz                     : 0x0000000000000024
p_align                     : 0x0000000000000004

index                       : 11
p_type                      : 1685382481	(GNU_STACK)
p_flags                     : 0x00000006	(PF_R,PF_W)
p_offset                    : 0x0000000000000000
p_vaddr                     : 0x0000000000000000
p_paddr                     : 0x0000000000000000
p_filesz                    : 0x0000000000000000
p_memsz                     : 0x0000000000000000
p_align                     : 0x0000000000000010

index                       : 12
p_type                      : 1685382482	(GNU_RELRO)
p_flags                     : 0x00000004	(PF_R)
p_offset                    : 0x0000000000039c20
p_vaddr                     : 0x000000000003ac20
p_paddr                     : 0x000000000003ac20
p_filesz                    : 0x00000000000003e0
p_memsz                     : 0x00000000000003e0
p_align                     : 0x0000000000000001
```

For a full list, invoke `--help`.

# AUTHOR

[dd86k](https://github.com/dd86k) <dd@dax.moe>
