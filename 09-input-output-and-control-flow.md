# Input, Output, and Repetition

## Read and Emit Characters

In the reference interpreter, `/` reads one character into A, while `<` writes the low byte of A to output. In HeLL, these operations are called `In` and `Out`. Input and output use A as their shared path: input replaces its value; output reads its value.

For ASCII text, `A=65` means `A`, and `A=10` is a line feed. A byte-oriented terminal may display other values differently. At end of input, the reference interpreter stores 59,048 in A. A well-defined interactive program decides what to do with that special value instead of assuming every input is a printable character.

## Jumps and Indirect Data Access

The raw operations `j` and `i` use memory indirectly. `j` replaces D with the value at `M[D]`; `i` replaces C with the value at `M[D]`. HeLL names these operations `MovD` and `Jmp`. Labels make their targets easier to name, but the assembler still has to account for the pointer and encryption rules.

After raw `i`, the reference interpreter transforms the cell at the new C and then increments C and D. This means the next instruction is at the jump destination plus one. HeLL's assembler accounts for the off-by-one behavior when resolving references.

## Repetition and Loops

The echo example from chapter 8 loops by arranging instruction cycles and jumps. A cell does not hold a permanent `In` or `Out`; after execution, it moves to the next operation in its slash-separated cycle. The Nop slots space those operations out so a later visit can reach the intended step in the cycle.

This is the central idea behind many Malbolge loops: plan both the operation that runs now and the operation that the same cell will become. An assembler helps place valid cycles and addresses, while a debugger helps show the changing state.

## End Cleanly

The decoded `v` operation halts. It is different from a program that keeps stepping through no-ops, reaches a problematic memory value, or waits for input. The first echo example is deliberately non-terminating: it is a loop, so use the interpreter's stop control when you are done. For normal use, prefer the LMAO example that halts on end of file.

Before calling an interactive program finished, check ordinary input, empty input, and end-of-file behavior. Also check that it stops for the intended reason and emits no accidental extra characters.

**Practice:** trace one trip through the `IN_OUT` cycle in chapter 8. Mark which operation is active before and after the input step, then explain how the jump returns execution to the loop.

---

[← Previous](08-writing-programs.md) · [Contents](README.md) · [Next →](10-debugging-and-tools.md)
