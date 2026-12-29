# Malbolge Step by Step

**Author:** [Almaz](https://helloalmaz.com)

Welcome. This book takes you from your first Malbolge run to a small program you can build and test. You do not need prior Malbolge knowledge. The quickest route is to run Hello World first, then read the pages in order; each chapter introduces only the machinery needed for the next step.

Malbolge was designed to be difficult to program directly. A practical learner can still write programs by stating a goal, using an assembler or generator to produce source, running it, and tracing the parts they want to understand. This book teaches both the machine model and that workflow.

## Read in Order

1. [First Contact: Run Hello World](01-first-contact.md): Set up an interpreter, run a known program, and try a tiny encoded halt program.
2. [The Malbolge Machine](02-the-machine.md): Learn memory, cell values, and the A, C, and D registers.
3. [From Source Character to Instruction](03-the-instruction-set.md): Understand position-dependent decoding and the eight operations.
4. [Ternary Values and Operations](04-ternary-operations.md): Learn base three, rotation, and the crazy operation.
5. [Decoding and Self-Modifying Memory](05-encryption-and-changing-code.md): Follow the transformations that make code change as it runs.
6. [Trace Execution One Step at a Time](06-tracing-programs.md): Use a repeatable method to explain execution.
7. [Understand the Hello World](07-reading-programs.md): Trace the first step and connect machine state to output.
8. [Plan and Build a First Program](08-writing-programs.md): Specify a small behavior and use a builder carefully.
9. [Input, Output, and Repetition](09-input-output-and-control-flow.md): Plan interactive programs, jumps, loops, and clean endings.
10. [Debugging and Program Tools](10-debugging-and-tools.md): Find failures and keep runs reproducible.
11. [Grow Beyond the First Program](11-next-steps.md): Practice a path from tool-assisted programming toward direct source.
12. [Build a Useful Capstone](12-capstone-project.md): Build and verify a finite echo program.

## What You Need

To begin, use a Malbolge interpreter such as [Try It Online](https://tio.run/#malbolge). Chapters 8–12 use [LMAO](https://github.com/esoteric-programmer/LMAO), an assembler for the HeLL assembly language. Building it requires a C compiler, Flex, Bison, and Make; its repository has the current build instructions. The assembler produces standard Malbolge source, which you can run with the interpreter.

## References and Conventions

This book follows the behavior of Ben Olmstead's [reference interpreter](https://github.com/esovm/malbolge-1/blob/master/malbolge.c) for instruction decoding, input/output symbols, and post-instruction updates. Lou Scheffer's [Malbolge specification](https://www.lscheffer.com/malbolge_spec.html) describes the machine model. The [HeLL tutorial](https://malbolge.org/tutorial/cat.html) provides a step-by-step assembly and debugger example. Some secondary references reverse the input and output symbols or simplify the jump update; where descriptions differ, the chapters identify the convention used here.

