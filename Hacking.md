# Prerequisites

- A D compiler
  - DMD >=2.068.1
  - LDC >=0.17.1
  - GDC >=8.4.0
- (Optional, recommended) DUB >=0.9.24

# Using DUB

DUB often comes alongside a D compiler and is the recommended way to build the
project. Otherwise it can be installed manually.

A compiler can be chosen with the `--compiler=` option. DMD, GDC, and LDC
support are on an best-effort basis.

Do note that the `betterC` mode is activated for normal builds and
documentation. Unittesting (and the rest) uses the druntime library so any
Phobos functions may be used.

Usage: `dub COMMAND [-b|--build BUILDTYPE] [-c|--config CONFIG] [--compiler=COMPILER]`

Common commands:
- `run` (default): Build project and run it.
- `build`: Compile and link project.
- `test`: Compile and run unittests.

Defined build types (`-b|--build=`):
- `plain`: No debug information is added, and no optimization is performed.
- `debug`: The default build type.
- `debugv`: Emit GC/TLS usage.
- `debugv0`: Like `debugv`, but aimed for older compilers.
- `debugvv`: Make the compiler verbose.
- `release`: Release build with boundchecking.
- `release-nobounds`: Release build without boundchecking.
- `docs`: Build documentation using DDOC
- `ddox`: Build documentation using DDOX
- `syntax`: Can be use to perform manual linting. Does not emit compilation objects.

Configurations (`-c|--config=`):
- `executable` (default)
- `library` (default when imported via DUB to your project)

Compilers (`--compiler=`):
- `dmd`
- `gdc`
- `ldc2`

# Architecture

TODO

# Tests

Most unittests are tested using `dub text`.

However, because some tests require user input, or are prone to crashing,
some tests are defined externally.

These tests can be invoked using `dub text -b BUILDTEST`.

Defined dedicated test types:
- `setjmp`
- `readkey`
- `readline`

# Notes

## Profile builds (`-b profile`)

The profile builds are GC-dependant and thus not supported.

## Generating D headers

Currently, D compilers are not the best suited to generate "headers" (.di,
D Import files), so there are some manual tweaks to do.

1. Generate headers: `dub build -b headers`
2. Delete non-library files: `main.d`, `cmd.d`, `tui.d`, `json.d`, `common.d`, `loop.d`
3. Navigate to `dinclude`: `cat * > adbg.di` (Windows: `type * > adbg.di`)
4. Match and remove (js regex): `module.+\n|//.+\n|.+import adbg.+\n|import adbg.+\n`