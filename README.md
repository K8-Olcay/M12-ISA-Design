# M-12 Instruction Set Architecture Design

## Project Overview

The M-12 is a custom 12-bit instruction set architecture (ISA) developed as a computer organization design project. The project explores how instruction encoding, registers, memory addressing, and control flow work together to support basic programs within a fixed instruction size.

This is a paper-based architecture design. No physical processor or simulator was built. The design was documented and tested through assembly examples, manual instruction encoding, and hand-execution.

## Design Specifications

| Feature | M-12 Design |
|---|---|
| Instruction Size | Fixed 12-bit instructions |
| Data Size | 12-bit signed integers (two's complement) |
| General-Purpose Registers | 4 |
| Register Encoding | 2 bits per register |
| Addressable Memory | At least 256 words |
| Operand Style | Two-address |
| Instruction Formats | R-Type, I-Type, M-Type, B-Type |
| Memory Addressing | Register-indirect |
| Immediate Values | Signed and unsigned, depending on instruction |
| Control Flow | Status flags and PC-relative branching |

## Instruction Set

The M-12 includes instructions for:

- Arithmetic operations: `ADD`, `SUB`, `ADDI`
- Register operations: `MOV`, `CMP`
- Memory access: `LOAD`, `STORE`
- Immediate values: `LI`
- Conditional and unconditional branching: `BR`
- Bitwise operations: `ANDI`, `SRL`

## Target Programs

The architecture was designed to support four required programs:

1. **max(a, b):** Determine the larger of two values.
2. **sum_array:** Add eight consecutive values stored in memory.
3. **countdown:** Decrease a counter from 7 to 0 using a loop.
4. **abs_value:** Calculate the absolute value of a signed integer, subject to 12-bit overflow limitations.

An additional `count_ones(x)` program was explored to evaluate the flexibility of the instruction set.

## Design and Verification

The project was completed through eight design missions covering:

1. ISA requirements and constraints
2. Operand style selection
3. Instruction encoding and formats
4. Register organization
5. Addressing modes
6. Control flow and branching
7. Assembly syntax and label resolution
8. Manual assembly and execution

The `countdown` program was hand-assembled into 12-bit binary instructions and hexadecimal representations. Its execution was traced manually to verify register updates, branch behavior, and the expected final result.

## Project Documentation

The complete design process, instruction tables, encoding diagrams, assembly examples, experiments, and final reflection are available in the [ISA Design Mission Log](ISA_Design_Mission_Log.md project demonstrates how architectural decisions affect instruction encoding, memory access, and program execution. Designing within a fixed 12-bit instruction size required balancing functionality with limited encoding space and maintaining consistency across the instruction set.