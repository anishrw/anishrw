[← All projects](https://github.com/anishrw/anishrw#project-directory)

# Computer architecture · CS 429

I worked from a command interpreter up to a team simulation of a pipelined processor.

## Command interpreter

I parsed commands and used a label map to direct control flow. This connected the text of a branch instruction to its effect on simulated program state.

## Dynamic memory allocator

I organized free blocks into four size bins and aligned payloads to 16 bytes. I split large blocks to satisfy smaller requests, merged adjacent free space and checked heap consistency.

## AArch64 assembly

I wrote routines for Hamming distance, bit-matrix transposition, record comparison and case conversion. These exercises turned operations on structured data into register and bit operations.

## Processor emulator

Our team modeled fetch, decode, execute, memory and writeback. We worked on forwarding and hazard handling for instructions that depend on earlier results, along with a cache model for memory access.

Class restrictions require me to keep the source code private. If you’d like to see a project, contact me at [anish.nishr@gmail.com](mailto:anish.nishr@gmail.com) or [linkedin.com/in/anishroy123](https://www.linkedin.com/in/anishroy123/) for a walkthrough of what I can share.
