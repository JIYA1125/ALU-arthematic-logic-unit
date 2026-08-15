# 4-Bit ALU Using Verilog HDL on Nexys A7 FPGA

## Overview

This project implements a **4-bit Arithmetic Logic Unit (ALU)** using **Verilog HDL** and is designed for implementation on the **Digilent Nexys A7 FPGA** using **Xilinx Vivado**.

An ALU is a fundamental component of a digital processor that performs arithmetic and logical operations on binary data. The designed ALU accepts two 4-bit inputs and uses a 3-bit select signal to choose the required operation.

The design also generates **Carry** and **Zero** status flags to provide additional information about the operation result.

## Features

* 4-bit arithmetic operations
* 4-bit logical operations
* 3-bit operation selection
* Addition and subtraction
* AND, OR, NAND, NOR, NOT, and XOR operations
* Carry flag generation
* Zero flag generation
* Fully combinational design
* Verilog HDL implementation
* Vivado simulation and verification
* FPGA hardware implementation

## ALU Operations

| Select | Operation   | Expression  |
| ------ | ----------- | ----------- |
| `000`  | Addition    | `A + B`     |
| `001`  | Subtraction | `A - B`     |
| `010`  | AND         | `A & B`     |
| `011`  | OR          | `A \| B`    |
| `100`  | NAND        | `~(A & B)`  |
| `101`  | NOR         | `~(A \| B)` |
| `110`  | NOT         | `~A`        |
| `111`  | XOR         | `A ^ B`     |

## Working Principle

The ALU receives two 4-bit inputs, `A` and `B`, along with a 3-bit `sel` input. Based on the selected operation, the ALU performs the corresponding arithmetic or logical function and produces a 4-bit result.

For arithmetic operations, the Carry flag indicates an additional carry/borrow condition as implemented by the design. The Zero flag becomes active when the resulting ALU output is zero.

```text
        A[3:0] ─────┐
                    │
                    ▼
               ┌─────────┐
        B[3:0] ─►  4-Bit  │
               │   ALU   │
     sel[2:0] ─►         │
               └────┬────┘
                    │
              ┌─────┴─────┐
              ▼           ▼
          Result[3:0]   Flags
                       Carry
                       Zero
```

## Tools and Technologies

| Component   | Specification      |
| ----------- | ------------------ |
| Language    | Verilog HDL        |
| Design Tool | Xilinx Vivado      |
| Simulator   | Vivado Simulator   |
| FPGA Board  | Digilent Nexys A7  |
| FPGA Device | Artix-7 XC7A100T   |
| Part Number | `xc7a100tcsg324-1` |

## Verification

The ALU can be verified using Vivado simulation by applying different combinations of input values and select signals. Each operation can be checked by observing the resulting output and status flags.

After successful simulation, synthesis and implementation can be performed in Vivado, followed by programming the Nexys A7 FPGA for hardware verification.

## Applications

* Digital processors
* Microcontrollers
* FPGA-based computing systems
* Arithmetic and logic circuits
* Digital electronics laboratories
* Computer architecture demonstrations
* Embedded systems
* RTL and Verilog learning

## Conclusion

The 4-bit ALU demonstrates the practical implementation of **arithmetic and logical processing using Verilog HDL**. The project combines multiple operations into a single combinational circuit and introduces important processor concepts such as **operation selection, result generation, Carry flags, and Zero flags**.

The project provides hands-on experience with **RTL design, combinational logic, Verilog programming, simulation, synthesis, FPGA implementation, and hardware verification** using the Nexys A7 development board.
