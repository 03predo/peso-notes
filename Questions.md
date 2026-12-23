Open questions to be answered later:
- [[ARM7TDMI Technical Reference Manual.pdf#page=53&selection=19,0,21,54&color=yellow|Fast Interrupt (FIQ) mode supports a data transfer or channel process]] -> What is a channel process?
- [[ARM7TDMI Technical Reference Manual.pdf#page=63&selection=19,0,22,16&color=yellow|When the exception entry is from Thumb state, the ARM7TDMI processor writes the value of the PC into the LR, offset by a value, current PC+4 or PC+8 depending on the exception, that causes the program to resume from the correct place on return.]] -> Why is PC+2 not an option here?
- How should bitfields be handled in rust? There are a lot of operations so want something performant
	- Maybe go with [bitvec - Rust](https://docs.rs/bitvec/latest/bitvec/)