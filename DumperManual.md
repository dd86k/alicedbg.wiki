# NAME

alicedump — Dumper

# SYNOPSIS

```
  alicedump FILE
  alicedump {-h|--help|--version|--ver|--license}
```

# DESCRIPTION

alicedump is an object dumper.

By default, when given a file, alicedump writes a summary.

For example:
```
$ alicedump alicedump
alicedump: Executable and Linkable Format (elf), Shared Object, for AMD x86-64 (amd64) machines
$ alicedump alicedump.exe
alicedump.exe: Portable Executable (pe32), Executable, for AMD x86-64 (amd64) machines
```

# AUTHOR

dd86k <dd@dax.moe>
