## With DUB

DUB often comes alongside a D compiler and is the recommended way to build the
project.

A compiler can be chosen with the `--compiler=` option. DMD, GDC, and LDC
support are on an best-effort basis.

Do note that the `betterC` mode is activated for normal builds and
documentation. Unittesting (and the rest) uses the druntime library so any
Phobos functions may be used.

Usage: `dub COMMAND [-b TYPE] [-c CONFIG] [--compiler={dmd|gdc|ldc2}]`

Common commands:
- `run` (default): build and run
- `build`
- `test`: run unittests

Build types (`-b|--build=`):
- `plain`
- `debug` (default)
- `debugv` (custom): emit GC/TLS usage
- `debugvv` (custom): make compiler verbose
- `release`
- `release-debug`
- `release-nobounds`
- `unitest`: use `dub test` instead
- `docs`: build documentation using DDOC
- `ddox`: build documentation using DDOX
- `profile`: currently not applicable
- `profile-gc`: currently not applicable
- `cov`
- `unittest-cov`
- `syntax`
- `afl` (custom): requires LDC to be invoked

Configurations (`-c|--config=`):
- `executable` (default)
- `library`

**NOTE**: On Windows, DMD and LDC come with the MinGW libraries, and so these
libraries are used when compiling and linking.

## With make(1)

Planned.

## Fuzzing with AFL

In order to preform a fuzz, ldc version 1.0.0 or newer and AFL 2.50 or newer
are required, additionally the LLVM version that ldc and the library
`afl-llvm-pass.so` have been built with must be the same.

To fuzz, export the environment variable `AFL_ROOT` to the location where
`afl-llvm-pass.so` is located, then build with `dub -d afl`.

Then create two directories, `findings` and `testcases`, after that populate
`testcases` with files you wish to test with. It takes the files in this
directory and applies various transformations to them in order to explore new
code paths and attempt to find crashes, so it's important that all of these
input files be valid and correct.

After that, to fuzz, simply run
`afl-fuzz -i testcases -o findings ./alicedbg --DRT-trapExceptions=0 <OPTIONS> @@`
where `<OPTIONS>` are the various alicedbg options you wish to test with.

## Fuzzing with zzuf

zzuf is a transparent application input fuzzer (source: man page). zzuf
remains a good tool for its deterministic behavior.

To use zzuf, you will require a valid binary program, either flat for the
disassembler or an image-type for the dumper. The main parameters are `-r`
(rate) and `-s` (seed). A basic one-time fuzz can be written as
`zzuf -r 0.10 -s 47289 ./alice --dump --raw --march x86 bin/x86`, zzuf will
automatically pick up the file opening operating and start fuzzing.

A way to automate this would be using a combination of `--seed=START:STOP`
(seed range, most important part) and `-j` (number of jobs), or perhaps
supplying $RANDOM as a seed number.

Recommended options

| Option | Value |
|---|---|
| `-r` | 0.10 (higher produces irrelevant instructions) |
| `-s` | $RANDOM (be sure to save it) |

## Profile builds (`-b profile`)

Profiling depends on special functions from druntime and D's main function (not
the main function externed as C), therefore making D's embedded profiling
feature unavailable to profile alicedbg internals.

For the time being, you will have to use existing profiling tools (ltrace,
strace, gdb, lldb, etc.). alicedbg's profiling feature (operation mode, not a
build type) is planned.

## Generating headers

Currently, D compilers are not the best suited to generate "headers" (.di,
D Import files), so there are some manual tweaks to do.

1. Generate headers: `dub build -b headers`
2. Navigate to `dinclude`: `cat * > adbg.di` (Windows: `type * > adbg.di`)
3. Match and remove: `module.+\n|//.+\n|.+import adbg.+\n|import adbg.+\n`