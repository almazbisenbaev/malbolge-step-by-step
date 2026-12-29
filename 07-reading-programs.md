# Understand the Hello World

## Inspect the Source Without Guessing

Return to the Hello World program from chapter 1. Its first source character is `(`, ASCII 40. At address 0 it decodes to `j`, not to a left parenthesis operation: `(40 - 33 + 0) mod 94 = 7`, and entry 7 in the reference instruction table is `j`.

Do not try to read the rest as ordinary punctuation. Instead ask a sequence of answerable questions: what address is C at, what value is in that cell, what operation does it decode to, what does that operation change, and what happens after it?

## Follow the Execution Path

The first step of the classic program can be traced precisely. Initially `A=0`, `C=0`, `D=0`, and `M[0]=40`. The operation is `j`, so `D` becomes `M[D]`, which is 40. The instruction cell is then transformed by the second translation table; at this position it becomes `y`. Finally C and D advance. The next state begins with `A=0`, `C=1`, `D=41`.

| Before | Decode and effect | After the step |
| --- | --- | --- |
| `A=0, C=0, D=0, M[0]=40` | `j`: set `D=M[0]=40`; transform cell 0 | `A=0, C=1, D=41` |

Try the same method on the next address. Keep a copy of the source nearby and consult the two translation tables when needed. The purpose is not to memorize the whole program; it is to see that a complicated-looking source can still be investigated one deterministic step at a time.

## Connect State to Output

Eventually the program decodes `<`. That operation emits the low byte of A, so an A value of 72 emits `H`; 101 emits `e`. The output characters are produced over many machine steps, with the accumulator being prepared between emissions.

Do not assume the visible source contains one output instruction per printed character. A program can use rotations, crazy operations, pointer changes, and memory writes to prepare values. The Hello World source is an artifact of a search for a valid path through this machine.

## What to Take Away

You can now explain the difference between source text and decoded operations, identify the three registers, and trace a step using a fixed order. That is enough to begin designing a small program with tools, even though decoding the entire Hello World by hand would be a long exercise.

**Practice:** verify the first-step trace above using the translation strings in a reference implementation. Then find one `<` in a trace or debugger and record the value of A at that moment.

---

[← Previous](06-tracing-programs.md) · [Contents](README.md) · [Next →](08-writing-programs.md)
