# NAME

alicedbg — Debugger

# SYPNOSYS

```
  alicedbg {--pid ID|[--file] FILE|--dump FILE} [OPTIONS]
  alicedbg {-h|--help|--version|--license}
```

# DESCRIPTION

Currently a simple debugger.

| Option | Possible values | Default | Module | Description |
|---|---|---|---|---|
| `-f`, `--file` | File path | | | Set file path |
| `-p`, `--pid` | Process ID | | Debugger | Set mode to debugger and set its process ID to attach to |
| `-u`, `--ui` | `loop`, `cmd`, `tui` | `cmd` | Debugger | Select user interface |
| `-m`, `--march` | See `--march help` | Platform | Disassembler | Set machine architecture |
| `-s`, `--syntax` | See `--syntax help` | Platform | Disassembler | Select syntax style |
| `-D`, `--dump` | | | Dumper | Selects the mode to dump file |
| `--raw` | | | Dumper | Skip file format detection and process as raw blob |
| `-S`, `--show` | `A`,`h`,`s`,`i`,`d` | `h` | Dumper | Include item(s) into output |

The only default argument, one that does not need an option switch, is the file
path. This file path argument can be used in any modes (debugger, dumper, and
profiler). Example: `alicedbg putty.exe --dump --show s`

# AUTHOR

dd86k <dd@dax.moe>

# HISTORY

This project started in December 2019.

# SEE ALSO

GDB, LLDB