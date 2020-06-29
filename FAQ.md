# Why this?

I've always wanted to make a debugger. Don't get me wrong, GDB and LLDB, among
other stars like x64dbg and decompilers like Ghidra, are excellent tools.

However, making this project allowed me to learn further more about varying
aspects of the underlaying operating system and platform.

# Why D?

I love the D programming language for so many reason I could go on forever
talking about it, so I'll just say that I love it for its practical approach
and technical reasons. It gets the job well done.

# What about the Garbage Collector?

The project is compiled with the BetterC mode, so no druntime and no GC. The
functions are also marked with a C extern so that hopefully C programs (or
others) use its functions as a library (static or dynamically).