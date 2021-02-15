# Why?

I've always wanted to make a debugger ever since my debut with Visual Studio 2010.

Don't get me wrong, GDB and LLDB are awesome debuggers, but are a little
lacking in terms of the experience.

Most debuggers that do provide a nice interface are Windows-only.

The project being in [D](https://dlang.org), I also plan to do an "in-source"
"self-debugger" like [Delve (Go)](https://github.com/go-delve/delve).

Furthermore, making this project allowed me to learn more about varying
aspects of software and system engineering.

# Why D?

I love the D programming language for so many reason I could go on forever
talking about it, so I'll just say that I love it for its practical approach
and technical reasons. It gets the job well done, despite its flaws.

# What about the Garbage Collector?

The project is entirely compiled in the BetterC mode, so no druntime and no GC.
The functions are also marked with a C extern so that hopefully C programs (or
others) use its functions as a library (static or dynamically).