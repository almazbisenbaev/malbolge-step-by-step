# Grow Beyond the First Program

## Improve a Working Program

Once a program works, make one improvement at a time. You might remove an unwanted extra newline, add a second input case, or make the program stop cleanly at end of input. Define the behavior first, then regenerate or reassemble and compare the result.

Do not measure progress only by shorter source. Malbolge programs can be compared by output, reliability, clarity of explanation, and size, but a compact source may be much harder to understand. Choose a goal that matters for the exercise.

## Move from Tool-Assisted to Direct Source

There is a useful ladder between “I ran a program” and “I can write raw source by hand”:

1. Run and preserve a known program.
2. State the behavior you want in plain language.
3. Use an assembler or generator to produce valid source.
4. Trace selected sections and explain their machine effects.
5. Make a controlled edit or write a small encoded fragment.
6. Build larger programs with a tool, then inspect and verify them.

The last step is a meaningful form of programming. Malbolge was designed so that automated search and assembly are practical ways to create programs; requiring yourself to hand-encode every character is not a useful test of understanding.

## Practice Challenges

Try these in order:

1. Run the tiny encoded halt program and explain its decode.
2. Run Hello World and explain the first step.
3. Use a generator to print a different short phrase, then verify the output.
4. Ask for a program that reads one character and echoes it.
5. Trace a jump or a memory operation in a generated program.
6. Make an input-driven program that handles at least two cases and halts cleanly.

For each challenge, keep the specification and result. The goal is to become better at predicting, checking, and explaining behavior. Collecting strange source strings is not enough by itself.

## Quick Glossary

| Term | Meaning |
| --- | --- |
| `A` | Accumulator; the value used by data operations and input/output. |
| `C` | Code pointer; selects the memory cell used for instruction decoding. |
| `D` | Data pointer; selects the memory cell used by data operations. |
| `M[x]` | The value stored at memory address `x`. |
| Trit | One base-three digit: 0, 1, or 2. |
| Tryte | In this book, one ten-trit Malbolge memory word. |
| Encoded source | A printable source character whose meaning depends on its address and translation table. |
| HeLL | A low-level assembly language that describes Malbolge code and data with labels and mnemonics. |
| LMAO | An assembler that translates HeLL programs into raw Malbolge source. |

## What You Can Do Now

You can run a Malbolge program, describe its machine state, decode a source cell, explain how ternary operations and self-modification work, and use HeLL plus an assembler to build and test a program. That is a solid first understanding of Malbolge; raw source still takes careful tracing and practice.

---

[← Previous](10-debugging-and-tools.md) · [Contents](README.md) · [Next →](12-capstone-project.md)
