
Spend 30 minutes everyday on this. Start by making a plan for the day based on what has been done the previous day and end by saying what you were able to get done today in the daily note
# 1. ARM7TDMI
- This step involves building out the ARm7TDMI emulator in Rust
## 1.1 ARM7TDMI Documentation
This reference has 6 chapters in total, not sure how much prior knowledge is needed. Go section by section and writeup good docs in the Docs folder for each
- [x] Chapter 1
- [ ] Chapter 2
- [ ] Chapter 3
- [ ] Instruction set docs, make a list of all of the instructions that the ARM7TDMI supports (from sec 1 in the datasheet) and make good docs on the they all do
- [ ] Go through this codebases implementation of the ARM7TDMI emulation [michelhe/rustboyadvance-ng: RustBoyAdvance-NG is a Nintendo™ Game Boy Advance emulator and debugger, written in the rust programming language.](https://github.com/michelhe/rustboyadvance-ng/tree/master)

## 1.2 ARM7TDMI Design
High Level design of the ARM7TDMI emulator in Rust. Design should be based on the final goal of passing all single step and arm7 armwrestler
- [SingleStepTests/ARM7TDMI: EXPERIMENTAL repository for ARM7TDMI single-step tests](https://github.com/SingleStepTests/ARM7TDMI)
- [destoer/armwrestler-gba-fixed: armwrestler for gba with multiple load-store tests working](https://github.com/destoer/armwrestler-gba-fixed)
## 1.3 ARM7TDMI Implementation
Test driven development based on the arm7 single step tests.

## 1.4 ARM7TDMI Testing
Test the ARM7TDMI emulator by running the arm7 armwrestler binary on it