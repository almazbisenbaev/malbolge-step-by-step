# Trace Execution One Step at a Time

## The Fetch, Execute, Update Cycle

For a non-halting instruction, use this checklist:

1. **Fetch and decode:** use `C`, `M[C]`, and the position-dependent table rule.
2. **Execute:** apply the operation, including changes to A, C, D, or memory.
3. **Transform:** apply the post-instruction translation in the reference interpreter.
4. **Advance:** increment C and D, wrapping at 59,049.

For `v`, stop at the execute stage. It halts immediately, so do not transform its cell or advance the pointers. For `i`, update C during execution before applying the reference interpreter's later steps.

## Build a Trace Table

Use one row per executed instruction. A compact table might look like this:

| Step | C before | D before | A before | Decoded op | Important effect | Output | C, D after |
| --- | ---: | ---: | ---: | --- | --- | --- | --- |

Add a column for `M[C]` when instruction decoding is unclear, and a column for changed memory whenever `*`, `p`, or a pointer interaction affects a cell. Write `halt` in the final row instead of inventing an “after” state.

## Trace a Tiny Program

Trace the first step of `QP`, the source from chapter 1:

| Step | C before | D before | A before | M[C] | Index | Operation | Result |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| 0 | 0 | 0 | 0 | 81 | 48 | `v` | Halt |

The source character `Q` has value 81. The table index is `(81 - 33 + 0) mod 94 = 48`, which maps to `v`. The halt operation returns immediately. There is no output, memory transformation, or pointer increment.

This is intentionally a tiny trace. The point is to practice a correct method before the source gets complicated. Do not use the raw source character as if it were already the decoded operation.

## Check the Trace Against an Interpreter

When an interpreter offers step mode, compare one row at a time. If it does not, compare final output and try a program that stops quickly. The first mismatch is more useful than the final mismatch: it narrows the cause to one decode, operation, or update.

Common mistakes include using the previous value of C after an `i` jump, forgetting that D also increments after ordinary instructions, rotating trits in the wrong direction, and transforming a halt instruction even though execution has already stopped.

**Practice:** make a trace table for `Q` without looking at the completed table. Then change only your starting address in the formula and see why the decode is position dependent.

---

[← Previous](05-encryption-and-changing-code.md) · [Contents](README.md) · [Next →](07-reading-programs.md)
