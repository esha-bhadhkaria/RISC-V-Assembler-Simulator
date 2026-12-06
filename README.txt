# RISC-V Assembler and Simulator

A Python-based **RV32I Assembler and Simulator** that translates RISC-V assembly instructions into 32-bit machine code and simulates their execution, providing visibility into register and memory state throughout program execution.

The project explores instruction encoding, assembly parsing, label resolution, and the execution of low-level instructions based on the RISC-V instruction set architecture.

## Key Features

### 1. Assembly Parsing and Label Resolution
- Parses RISC-V assembly instructions and extracts their operands.
- Resolves labels to support control-flow instructions and branching.
- Processes instruction formats and operands for machine-code generation.

### 2. Machine Code Generation
- Converts supported assembly instructions into their corresponding **32-bit machine code representations**.
- Handles instruction encoding based on RISC-V instruction formats.
- Supports arithmetic, logical, memory access, and control-flow instructions.

### 3. Instruction-Level Simulation
- Simulates program execution one instruction at a time.
- Maintains and updates register and memory states during execution.
- Supports control-flow changes through conditional branches and jump instructions.
- Enables step-wise tracking of program execution and state transitions.

## Supported Instructions

The simulator supports the following instructions:

| Category | Instructions |
|---|---|
| Arithmetic | `ADD`, `SUB`, `ADDI` |
| Logical | `AND`, `OR` |
| Memory Access | `LW`, `SW` |
| Branching | `BEQ`, `BNE` |
| Jump | `JALR` |
| Comparison | `SLT` |
| Shift | `SRL` |

## Technology Stack

- **Programming Language:** Python
- **Architecture:** RISC-V RV32I
- **Core Concepts:** Assembly Language, Instruction Encoding, Register Management, Memory Management, Control Flow, Instruction-Level Simulation

## Project Objectives

- Understand the relationship between assembly instructions and their machine-code representations.
- Explore instruction formats and encoding within the RISC-V architecture.
- Implement label resolution and control-flow handling.
- Simulate instruction execution while tracking register and memory state.

## Learning Outcomes

Developed practical understanding of **RISC-V instruction set architecture, assembly-to-machine-code translation, instruction execution, and low-level computer organization** through the implementation of an assembler and simulator.
