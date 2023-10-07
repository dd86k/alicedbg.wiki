# Debugger

The core of the project.

Debugger features:
- Process management: Spawn, attach, detach.
- Debugger: Continue, step instruction, kill.
- Self: Check if debugged, debugger break.
- Thread context: Read context.
- Exception handling: Read exceptions.
- Memory management: Read and write memory, get memory maps, primitive memory scanner.

# Disassembler

Disassembler features are provided by the Capstone library.

# Object/Symbol Server

At the moment of writing, the symbol server is rather plain.