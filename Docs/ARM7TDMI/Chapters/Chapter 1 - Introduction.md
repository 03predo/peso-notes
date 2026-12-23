# 1.1 About the ARM7TDMI  Core
## 1.1.1 The instruction pipeline
![[ARM7TDMI Technical Reference Manual.pdf#page=22&rect=231,94,471,207|ARM7TDMI Technical Reference Manual, p.22]]
During normal operation one instruction is being executed, its successor is being decoded, and a third instruction is being fetched from memory.

The program counter (PC) always points to the instruction being fetched, so the PC value used in an executing instruction is always two instructions ahead of the address

## 1.1.2 Memory access
The ARM7TDMI core has a [[Von Neumann Architecture]], with a single 32-bit data bus carrying both instructions and data. Only load, store, and swap instructions can access data from memory. Data can be:
- 8-bits (bytes)
- 16-bits (halfwords)
- 32-bits (words)
Words must be aligned to 4-byte boundaries and halfwords must be aligned to 2-byte boundaries.
## 1.1.3 Memory Interface
The ARM7TDMI core has four basic types of memory cycle:
- Idle cycle
- nonsequential cycle
- sequential cycle
- coprocessor register transfer cycle
These cycles are explained in more detail in [[Chapter 3 - Memory Interface]]

# 1.2 Architecture
The ARM7TDMI processor has two instruction sets:
- the 32-bit ARM instruction set
- the 16-bit Thumb instruction set
## 1.2.1 Instruction compression
Thumb implements a 16-bit instruction set on a 32-bit architecture to provide
- higher performance than a 16-bit architecture
- higher code density that a 32-bit architecture
## 1.2.2 The Thumb instruction set
The Thumb instruction set is a subset of the most commonly used ARM instructions. Each Thumb instruction is 16 bits long and have a corresponding 32-bit ARM instruction that has the same effect on the processor. On execution, 16-bit Thumb instructions are transparently decompressed to full 32-bit ARM instructions in real time, without performance loss.

Thumb as all the advantages of a 32-bit core:
- 32-bit address space
- 32-bit registers
- 32-bit shifter and ALU
- 32-bit memory transfer
# 1.3 Block, core, and functional diagrams
Main processor logic at the core of the ARM7TDMI
![[ARM7TDMI Technical Reference Manual.pdf#page=29&rect=83,94,511,597|ARM7TDMI Technical Reference Manual, p.29]]

# 1.4 Instruction set summary
**I think this section is to confusing with greater context from the ARM architecture ref man, skipping for now, will create a good note for this [[Instruction Set Summary]]**




