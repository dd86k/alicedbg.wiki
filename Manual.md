# NAME

alicedbg — Debugger

# SYNOPSIS

```
  alicedbg
  alicedbg FILE
  alicedbg --attach PID
  alicedbg --dump FILE
  alicedbg {-h|--help|--version|--ver|--license}
```

# DESCRIPTION

alicedbg is a debugger, memory scanner, and object dumper.

The default mode of operation is the debugger shell.

When given FILE, FILE is a file path to an executable, that will be loaded by
the debugger. Otherwise, if given a Process ID with the `--attach` option, the
debugger attempts to attach to the given PID.

The `--dump` option will dump the given path to FILE to the stdout.

# AUTHOR

dd86k <dd@dax.moe>

# HISTORY

This project started in December 2019.
