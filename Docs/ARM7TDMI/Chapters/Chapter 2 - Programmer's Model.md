
# 2.2 Processor operating state
The ARM7TDMI processor has two operating states.
**ARM** - 32-bit, word aligned, ARM instructions are executed in this state
**Thumb** - 16-bit, half-word aligned, Thumb instructions are executed in this state

In Thumb state, the Program Counter (PC) uses bit 1 to select between alternate halfwords. 

A transition between ARM and Thumb state does not affect the processor mode or the register contents.

## 2.2.1 Switching state
The operating state can be switched using the BX instruction, if bit 0 of the destination register (Rm) is 0 we switch to ARM state and if it is 1 then we switch to Thumb state.

All exception handling is entered in ARM state. If an exception occurs in Thumb state then the processor reverts to ARM state. The transition back to Thumb state occurs automatically on return. An exception handler can change to Thumb state but it must return to ARM state to enable the exception handler to terminate correctly.

# 2.3 Memory formats
The ARM7TDMI processor views memory as a linear collection of bytes numbered in ascending order from zero. For example:
- Bytes zero to three hold the first stored word
- Bytes four to seven hold the second stored word

The ARM7TDMI processor is bi-endian so it supports both little-endian and big-endian.
## 2.3.1 Little-endian
![[ARM7TDMI Technical Reference Manual.pdf#page=50&rect=55,128,488,205|ARM7TDMI Technical Reference Manual, p.50]]
## 2.3.2 Big-endian
![[ARM7TDMI Technical Reference Manual.pdf#page=51&rect=86,392,516,463|ARM7TDMI Technical Reference Manual, p.51]]
# 2.4 Data types
The ARM7TDMI processor supports the following data types:
- words, 32-bit
- halfwords, 16-bit
- bytes, 8-bit
You must align these as follows
- word quantities must be aligned to four-byte boundaries
- halfword quantities must be aligned to two-byte boundaries
- byte quantities can be placed on any byte boundary
# 2.5 Operating modes
The ARM7TDMI processor has 7 modes of operation:
- User mode is the usual ARM program execution state, and is used for executing most application programs.
- Fast Interrupt (FIQ) mode supports a data transfer or channel process.
- Interrupt (IRQ) mode is used for general purpose interrupt handling.
- Supervisor mode is a protected mode for the operating system.
- Abort mode is entered after a data or instruction Prefetch Abort.
- System mode is a privileged user mode for the operating system. 
	- You can only enter System mode from another privileged mode by modifying the mode bit of the Current Program Status Register (CPSR).
- Undefined mode is entered when an undefined instruction is executed.

Modes other than User mode are collectively known as privileged modes. Privileged modes are used to service interrupts or exceptions, or to access protected resources. 

Each register has a mode identifier
![[ARM7TDMI Technical Reference Manual.pdf#page=53&rect=368,102,519,271|320]]

# 2.6 Registers
The ARM7TDMI processor has a total of 37 registers:
- 31 general-purpose 32-bit registers
- 6 status registers
These registers are not all available at the same time. The processor state and operating mode determine which registers are available to the programmer

## 2.6.1 The ARM-state register set
In ARM state, 16 general registers and one or two status registers are accessible at any one time. In privileged modes, mode-specific banked registers become available.

The ARM-state register set contains 16 directly-accessible registers r0 to r15. A further register, the CPSR, contains condition code flags and current mode bits. Registers r0 to r13 are general purpose registers used to hold either data or address values. Registers  r14 and r15 have the following special functions. 

**Link Register:** 
- Register r14 is used as the subroutine Link Register (LR).
- Register r14 receives a copy of r15 when a Branch and Link (BL) instruction is executed.
- At all other times you can treat r14 as a general purpose register. The corresponding bank registers, r14_svc, r14_fiq, r14_irq, r14_abt, r14_und are similarly used to hold the return values of r15 when interrupts and exceptions arise, or when BL instructions are executed within interrupt or exception routines
**Program Counter:**
- Register r15 holds the Program Counter (PC)
- In ARM state, bits `[1:0]` are undefined and must be ignored. Bits `[31:2]` contain the PC
- In Thumb state, bit `[0]` is undefined and must be ignored. Bits `[31:1]` contain the PC

By convention r13 is the Stack Pointer (SP).

In privileged modes, another register, the Saved Program State Register (SPSR), is accessible. This contains the condition code flags and the mode bits saved as a result of the exception which caused entry to the current mode.

Banked registers are discrete physical registers in the core that are mapped to the available registers based on the current operating mode of the processor. Banked register contents are preserved across operating mode changes.

FIQ mode has seven banked registers mapped to r8-r14 (r8_fiq-r14_fiq). The User, IRQ, Supervisor, Abort, and undefined modes each have two banked registers mapped to r13 and r14, allowing a private SP and LR for each mode. System mode shares the same registers as User mode.
![[ARM7TDMI Technical Reference Manual.pdf#page=55&rect=114,116,517,462|ARM7TDMI Technical Reference Manual, p.55]]
## 2.6.2 The Thumb-state register set
The Thumb-state register set is a subset of the ARM-state set. The programmer has access to:
- 8 general registers: r0-r7
- the PC
- the SP
- the LR
- the CPSR
There are banked SPs, LRs, and SPSRs for each privileged mode.
![[ARM7TDMI Technical Reference Manual.pdf#page=56&rect=45,138,485,415|ARM7TDMI Technical Reference Manual, p.56]]
## 2.6.3 The relationship between ARM-state and Thumb-state registers
The Thumb-state registers relate to the ARM-state registers in the following way:
- Thumb-state and ARM-state r0-r7 are identical
- Thumb-state and ARM-state CSPR and SPSRs are identical.
- Thumb-state SP maps onto the ARM-state r13
- Thumb-state LR maps onto the ARM-state r14
- Thumb-state PC maps onto the ARM-state r15
![[ARM7TDMI Technical Reference Manual.pdf#page=57&rect=210,113,517,454|ARM7TDMI Technical Reference Manual, p.57|500]]

## 2.6.4 Accessing high registers in Thumb state
Registers r0-r7 are known as the low registers. Registers r8-r15 are known as the high registers. In Thumb state, the high registers are not part of the standard register set. The assembly language programmer has limited access to them, but can use them for fast temporary storage.

You can use special variants of the MOV instruction to transfer a value from a low register to a high register and back. The CMP instruction enables you to compare high register values with low register values. The ADD instruction enables you to add high register values to low register values.

# 2.7 The program status registers
The ARM7TDMI processor contains a CPSR and five SPSRs for exception handlers to use. The program status registers:
- hold information about the most recently performed ALU operation
- control the enabling and disabling of interrupts
- set the processor operating mode
![[ARM7TDMI Technical Reference Manual.pdf#page=59&rect=188,329,515,471|ARM7TDMI Technical Reference Manual, p.59]]
## 2.7.1 Condition code flags
The N, Z, C, and V bits are the condition code flags, you can set them by arithmetic and logical operations. They can also be set by MSR or LDM instructions. The ARM7TDMI processor tests these flags to determine whether to execute an instruction.

All instructions can execute conditionally in ARM state. In Thumb state, only the Branch instruction can be executed conditionally.
## 2.7.2 Control bits
The bottom 8 bits of the PSR are collectively known as the control bits. They are the:
- interrupt disable bits
- T bit
- mode bits
The control bits change when an exception occurs. When the processor is operating in a privileged mode, software can manipulate these bits.

**Interrupt disable bits**
The I and F bits are the interrupt disable bits:
- when the I bit is set, IRQ interrupts are disabled
- when the F bit is set, FIQ interrupts are disabled

**T bit**
The T bit reflects the operating state:
- when the T bit is set, the processor is executing in Thumb state
- when the T bit is clear, the processor is executing in ARM state
Never use an MSR instruction to force a change to the state of the T bit in the CPSR. If you do this the processor enters an unpredictable state.

**Mode bits**
Bits `M[4:0]` determine the processor operating mode. Not all combinations of the bits are a valid mode, only use the combinations shown in the table below
![[ARM7TDMI Technical Reference Manual.pdf#page=61&rect=79,288,514,510|ARM7TDMI Technical Reference Manual, p.61]]
An illegal value programmed into `M[4:0]` causes the processor to enter an unrecoverable state.

## 2.7.3 Reserved bits
The remaining bits in the PSR are unused, but reserved. Do not alter them or rely on them to be any particular value.
# 2.8 Exceptions
Exceptions arise whenever the normal flow of a program has to be halted temporarily, for example, to service an interrupt from a peripheral. Before attempting to handle the exception, the ARM7TDMI processor preserves the current processor state so that the original program can resume when the handler routine has finished. 
## 2.8.1 Exception entry and exit summary
This table summarizes the PC value preserved in the relevant r14 on exception entry, and the recommended instruction for exiting the exception handler. If two or more exceptions arise simultaneously, the exceptions are dealt with in the fixed order given in this table.
![[ARM7TDMI Technical Reference Manual.pdf#page=62&rect=31,141,482,255|ARM7TDMI Technical Reference Manual, p.62]]
![[ARM7TDMI Technical Reference Manual.pdf#page=63&rect=61,433,511,538|ARM7TDMI Technical Reference Manual, p.63]]
## 2.8.2 Entering an exception
The ARM7TDMI processor handles an exception as follows:
1. Preserves the address of the next instruction in the appropriate LR.
	- When an exception entry is from the ARM state, the ARM7TDMI processor copies the address of the next instruction into the LR, current PC+4 or PC+8 depending on the exception
	- When the exception entry is from the Thumb state, the ARM7TDMI processor copies the address of the next instruction into the LR, current PC+4 or PC+8 depending on the exception. that causes the program to resume from the correct place on return
	- The exception handler does not have to determine the state when entering an exception. For example, in the case of SWI, `MOVS PC, R14_svc` always returns to the next instruction regardless of whether the SWI was executed in ARM or Thumb state. 
2. Copies the CPSR into the appropriate SPSR
3. Forces the CPSR mode bits to a value that depends on the exception
4. Forces the PC to fetch the next instruction from the relevant exception vector. 

The ARM7TDMI processor can also set the interrupt disable flags to prevent otherwise unmanageable nesting of exceptions.

Exceptions are always entered in ARM state. When the processor is in Thumb state and an exception occurs, the switch to ARM state takes place automatically when the exception vector address is loaded into the PC. An exception handler might transition to Thumb state but must return to ARM state to enable the exception handler to terminate correctly.

## 2.8.3 Leaving an exception
When an exception is completed, the exception handler must: 
1. Move the LR, minus an offset to the PC. The offset varies according to the type of exception. The offset is not needed for SWI of UNDF as we don't need to go back to those instructions we want to go to the next one. For the other exceptions we want to retry whatever instruction was executing when the exception occured. 
2. Copy the SPSR back to the CPSR
3. Clear the interrupt disable flags that were set on entry

The action of restoring the CPSR from the SPSR automatically resets the T bit to whatever value it held immediately prior to the exception. 
## 2.8.4 Fast interrupt request
The Fast Interrupt Request (FIQ) exception supports data transfers or channel processes. In ARM state, FIQ mode has eight banked registers to remove the requirement for register saving. This minimizes the overhead of context switching. 