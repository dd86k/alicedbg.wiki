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
alicedbg: Executable and Linkable Format, Executable, AMD x86-64
$ alicedump alicedbg.exe
alicedbg.exe: Portable Executable, Executable, AMD x86-64
```

Many options exist to select the type of information to dump on screen.

To get specific fields, for example, such as headers, invoke Alicedump with `--headers`.

For a full list, invoke `--help`.

# AUTHOR

[dd86k](https://github.com/dd86k) <dd@dax.moe>
