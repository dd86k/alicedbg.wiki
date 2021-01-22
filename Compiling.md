# Using DUB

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

## Tests

Apart from `dub test`, there are special build types for certain unittests (with `-b`):
- `disasm-loop`
- `sys-setjmp`
- `term-readline`
- `utils-argv`

# Using make(1)

Planned.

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