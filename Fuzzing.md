# Fuzzing with AFL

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

# Fuzzing with zzuf

zzuf is a transparent application input fuzzer (source: man page). zzuf
remains a good tool for its deterministic behavior.

To use zzuf, you will require a valid binary program, either flat for the
disassembler or an image-type for the dumper. The main parameters are `-r`
(rate) and `-s` (seed). A basic one-time fuzz can be written as
`zzuf -r 0.10 -s 47289 ./alicedbg --dump --raw --march x86 bin/x86`, zzuf will
automatically pick up the file opening operating and start fuzzing.

A way to automate this would be using a combination of `--seed=START:STOP`
(seed range, most important part) and `-j` (number of jobs), or perhaps
supplying $RANDOM as a seed number.

Recommended options

| Option | Value |
|---|---|
| `-r` | 0.10 (higher produces irrelevant instructions) |
| `-s` | $RANDOM (be sure to save it) |