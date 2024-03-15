# Prerequisites

- A D compiler
  - DMD >=2.068.1
  - LDC >=0.17.1
  - GDC >=8.4.0
- (Optional, recommended) DUB >=0.9.24

# Using DUB

DUB often comes alongside a D compiler and is the recommended way to build the
project. Otherwise it can be installed manually.

A compiler can be chosen with the `--compiler=` option. Available options are
DMD, GDC, and LDC (via `ldc2`).

Do note that the `betterC` mode is activated for normal builds, when available.

Unittesting (and the rest) uses the druntime library so any Phobos functions may
be used.

Usage: `dub COMMAND [-b|--build BUILDTYPE] [-c|--config CONFIG] [--compiler=COMPILER]`

Common commands:
- `run` (default): Build project and run it.
- `build`: Compile and link project.
- `test`: Compile and run unittests.

Important build types (`-b|--build=`):
- `debug`: The default build type.
- `debugv`: Emit GC/TLS usage.
- `release`: Release build with boundchecking.
- `release-nobounds`: Release build without boundchecking.
- `docs`: Build documentation using DDOC
- `ddox`: Build documentation using DDOX

Configurations (`-c|--config=`):
- `executable` (default)
- `library` (when creating libraries)

Compilers (`--compiler=`):
- `dmd`
- `gdc`
- `ldc2`

## Tests

Most unittests are tested using `dub test`.

## Notes

### Profile builds (`-b profile`)

The profile builds are GC-dependant and thus not supported.
