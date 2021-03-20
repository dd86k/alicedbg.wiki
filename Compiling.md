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
- `run` (default): build and run
- `build`
- `test`: run unittests

Build types (`-b|--build=`):
- `plain`
- `debug`: The default build type
- `debugv`: Emit GC/TLS usage
- `debugv0`: Emit GC/TLS usage, aimed for old compilers
- `debugvv`: Make the compiler verbose
- `release`: Release build with boundchecking
- `release-debug`: TODO
- `release-nobounds`
- `unitest`: Use `dub test` instead
- `docs`: Build documentation using DDOC
- `ddox`: Build documentation using DDOX
- `cov`: TODO
- `unittest-cov`: TODO
- `syntax`: Can be use to perform manual linting
- `afl` (custom): Requires LDC to be invoked

Configurations (`-c|--config=`):
- `executable` (default)
- `library`

Compilers:
- `dmd`
- `gdc`
- `ldc2`

## Tests

While most unittests, tested using `dub test`, are within the library source,
there exist extra build types to test specific modules. These have to be used
alongside the test DUB command: `dub test -b BUILDTYPE`.

Unittest build types:
- `disasm-loop`
- `setjmp`
- `readline`
- `expand`

## Notes

### Windows, D, and MSVC

On Windows, DMD and LDC binaries come with the MinGW libraries, which are
likely to interfere if a MSVC-compiled library is used in the linking phase.

### Profile builds (`-b profile`)

The profile builds are GC-dependant and thus not supported.

### Generating D headers

Currently, D compilers are not the best suited to generate "headers" (.di,
D Import files), so there are some manual tweaks to do.

1. Generate headers: `dub build -b headers`
2. Delete non-library files: `main.d`, `cmd.d`, `tui.d`, `json.d`, `common.d`, `loop.d`
3. Navigate to `dinclude`: `cat * > adbg.di` (Windows: `type * > adbg.di`)
4. Match and remove (js regex): `module.+\n|//.+\n|.+import adbg.+\n|import adbg.+\n`

# Using make(1)

Planned.