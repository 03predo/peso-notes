![[Chapter 1 - Introduction#1.2.2 The Thumb instruction set]]

Based on this piece of info from the ref man, we should first implement all the 32-bit arm instructions in the emulator processor then just translate thumb to arm as we execute.
# Decoding Instructions
- First function is a cascading match case down to function for each Instruction set format (ie. DataProcessing, Branch, etc)
- The instruction set format functions should be inline with more match cases that handle decoding the rest of the frames.
- The output of the first function should be an enum `ArmInstruction`, as every thumb instruction has a corresponding arm instruction
# Testing
I want the arm single step tests and the armwrestler tests to be integration tests. For the single step tests to work as an integration test we need someway to manually set the state of the `ArmProcessor`. A suggestion is given on this site [`pub` only for tests - help - The Rust Programming Language Forum](https://users.rust-lang.org/t/pub-only-for-tests/28153)
It goes as follows

I've done combination of two things:

- Created a `test_support` submodule, documented it that the content should be used only in tests.
- Added a trait (eg `TestFoo`) into the module and implemented it for the `Foo`.

This makes the method directly available on Foo, but only after the `TestFoo` trait is imported from the `test_support` module. I trust the users of the crate not to import that trait by accident.

Not sure how this actually works but I assume the `TestFoo` trait will allow some internal state of the ArmProcessor to be set and get to allow us to test with the Single step tests. Ideally we can add a `TestArmProcessor` trait that returns the exact json format of it's internal state that is needed by the integration test

# Documentation
Document code using the rust doc comments
[Documentation - Rust By Example](https://doc.rust-lang.org/rust-by-example/meta/doc.html)
# Types
## `ArmProcessor`
- The main struct that contains all of the logic to emulate the ARM7TDMI
- Should have a public `step()` or `run()` function
- Should have a templatable memory interface for testing, or maybe just take in a generic memory interface in it's constructor
## `OperatingState`
- Enum with values `Arm` or `Thumb`
- Might not need this, it's already defined in ProgramStatusRegister
## `OperatingMode`
- Enum with the options for the seven modes
	- `User`, `FastInterrupt`, `Interrupt`, `Supervisor`, `Abort`, `System`, `Undefined`
	- The actual values of each option should be based on the bit value of the `M[4:0]` bits in the CPSR
- Might not need this, it's already defined in ProgramStatusRegister
## `RegisterSet`
- Should contain all registers including banked, and PSRs. Should have a function that given a register number returns the value of that number (needs to be based on CPSR as well)
## `ProgramStatusRegister`
- The type that will be used for the CPSR and SPSR. Can be backed by a bitvec of the actual u32 with helper functions to get the different fields. 
## `ArmInstruction`
- An enum of every arm instruction supported by the ARM7TDMI, each enum option should have values for it's arguments (ie. cond, Rm, Rd, etc,)