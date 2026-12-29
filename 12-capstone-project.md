# Build a Useful Capstone

## Define the Program's Job

For a first capstone, build a finite echo program: it reads characters and writes them back unchanged, then halts when input ends. LMAO includes an example named `example_cat_halt_on_eof.hell`. This project combines input, output, repetition, and a stopping condition without asking you to invent a new raw Malbolge encoding scheme.

Before opening the example, write its specification:

```text
Input: zero or more characters
Output: the same characters, in the same order
At end of input: halt
```

This says what must happen and gives you clear tests.

## Design, Build, and Trace

Open [`example_cat_halt_on_eof.hell`](https://github.com/esoteric-programmer/LMAO/blob/master/example_cat_halt_on_eof.hell) from the LMAO examples. Identify the input, output, loop, and end-of-file handling. From the LMAO repository directory, build it with `./lmao example_cat_halt_on_eof.hell`, then run the generated `.mb` file in your Malbolge interpreter.

Test three cases: empty input, a single character, and a short line containing punctuation. For each, compare the output byte for byte with the input. Then use the HeLL IDE or another debugger to inspect one input step, one output step, and the decision that ends the loop. Record the A, C, and D values you can observe.

If your version of the example behaves differently, check the interpreter and assembler versions and the exact input convention. Do not silently change the specification to match a surprising result; first find out whether the tool treats end of file as a special value or keeps waiting for more input.

## Verify and Present the Result

Your project note should include the purpose, the exact HeLL source, the generated Malbolge source, the assembler and interpreter used, and a table of test inputs with expected and actual outputs. Add a short explanation of how the loop works and what happens at end of file.

A good Malbolge program is more than a valid string. It has a clear purpose, produces the promised behavior, terminates under the stated conditions, and can be reproduced and explained. This capstone demonstrates all four.

## Where to Go Next

Try the Hello World example with a loop, then study LMAO's digital-root or adder example. When you want to go deeper, follow the linked HeLL tutorial through its manual translation steps. You can then connect the assembly plan to raw source characters and the changing cells in the reference interpreter.

---

[← Previous](11-next-steps.md) · [Contents](README.md)
