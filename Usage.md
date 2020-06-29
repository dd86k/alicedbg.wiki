```
Usage:
  alicedbg [OPTIONS]
  alicedbg {-h|--help|--version|--license}
```

| Option | Possible values | Default | Description |
|---|---|---|---|
| `-f`, `--file` | File path | | Set file path |
| `-p`, `--pid` | Process ID | | Set mode to `debugger` and its process ID |
| `-u`, `--ui` | `loop`, `cmd` (WIP), `tui` (WIP) | `loop` (will change) | (Debugger) User interface |
| `-m`, `--march` | See `-march ?` | Compilation target | (Disassembler) Set machine architecture |
| `-s`, `--syntax` | `intel`, `nasm`, `att` | Platform-dependant | (Disassembler) Syntax style |
| `-D`, `--dump` | | | Enables dump operation mode, depends on file path |
| `--raw` | | | (Dumper) Skip file format detection and process as raw blob |
| `-S`, `--show` | `A`,`h`,`s`,`i`,`d` | `h` | (Dumper) Include item(s) into output |

The only default argument, one that does not need an option switch, is the file
path. This file path argument can be used in any modes (debugger, dumper, and
profiler). Example: `alicedbg putty.exe --dump --show s`

## loop UI

The loop UI is the simplest implementation, featuring simple output on
exceptions. On an exception, a prompt asks if you wish to continue,
step, or quit.

```
-------------------------------------
* EXCEPTION #0: BREAKPOINT (0x80000003)
* PID=1768 TID=9288
> 7FF8B9FF2DBC / cc / int3
     RIP=00007ff8b9ff2dbd  RFLAGS=00000246
     RAX=0000000000000000     RBX=0000000000000010
     RCX=00007ff8b9fbfc04     RDX=0000000000000000
     RSP=000000445dcff0a0     RBP=0000000000000000
     RSI=00007ff8ba04d100     RDI=000000445dbaf000

Action [S=Step,C=Continue,Q=Quit]
```

Which features the exception counter, process ID, thread ID, short exception
messsage, OS-specific code, memory location, a brief disassembly (when
available), and register list (when available).

## cmd UI

The command interpreter is currently in development, and is currently not ready for use.

## tui UI

The text UI is currently in development, and is currently not ready for use.