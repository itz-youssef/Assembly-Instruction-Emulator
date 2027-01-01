# Assembly Instruction Parser | Virtual Machine UI

A C++ prototype for the input and display layer of a hexadecimal instruction machine. It separates instruction loading, opcode extraction and printable state from full CPU execution.

## What it implements

- Load instructions from a text file or terminal, with C000 as a stop marker.
- Extract opcode and operand substrings.
- Render 16 registers and a 256-cell hexadecimal memory grid.
- Use an ALU helper for hexadecimal address formatting.

## Source layout

- [`UI.cpp`](UI.cpp) — Get, ALU and UI classes; no standalone main function.

## Getting started

Compile the translation unit for integration in a larger application:

```bash
g++ -std=c++17 -c UI.cpp -o UI.o
```

A driver calling the UI functions is required to run it interactively.

## Scope and limitations

This repository contains the parser/UI prototype, not a complete executing CPU. See [Vole-Machine](https://github.com/itz-youssef/Vole-Machine) for the fuller implementation.
