Simply.ISA

A C-based simulator for a simplified instruction set architecture (ISA), used to explore concepts of computer architecture and low-level programming.

Overview

This project implements a simulator for a hypothetical CPU capable of executing a custom assembly language called Simply ISA.

The simulator reads machine instructions from a binary file, decodes instruction opcodes, and executes operations using simulated registers, memory, and a program counter.

Includes
Simulated CPU registers and memory
Instruction decoding and execution
Support for arithmetic, memory access, branching, and halt instructions
Five-bit signed immediate values
Assembly, hexadecimal, and binary representations of a sample program
Example Program

The included square.s program demonstrates a sequence of assembly instructions designed to square a value.

The corresponding machine-code representations are provided in square.hex and square.bin.

Technologies
C
Assembly language
Binary and hexadecimal instruction encoding
Files
simfun.c — C implementation of the CPU simulator
square.s — Example assembly program
square.hex — Hexadecimal representation of the machine instructions
square.bin — Binary machine-code input used by the simulator
