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
- `docs`: Build documentation using DDOC.
- `ddox`: Build documentation using DDOX.

Configurations (`-c|--config=`):
- `debugger` (default): This builds the debugger.
- `dumper`: This build the dumper.
- `simple`: This builds the simple example.
- `library`: This builds a static library (.a/.lib).
- `shared`: This builds a shared object (.so/.dll).

Compilers (`--compiler=`):
- `dmd`: DigitalMars D compiler.
- `gdc`: GNU D Compiler.
- `ldc2`: LLVM D Compiler.

## Tests

Using `dub test` will run unittests for the `library` configuration
by default.

## Notes

### Profile builds (`-b profile`)

The profile builds are GC-dependant and thus not supported.
