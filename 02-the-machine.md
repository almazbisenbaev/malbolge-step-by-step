# The Malbolge Machine

## Memory, Addresses, and Cells

Imagine a row of numbered boxes. Malbolge has 59,049 memory cells, numbered from 0 through 59,048. Each cell holds a value from 0 through 59,048. The number is ten ternary digits wide, because `3^10 = 59,049`.

There is one memory space for both code and data. A cell can be read as part of the program when the machine fetches an instruction, and can also be read or changed as data. This shared space is one reason it is possible for the program to change itself.

At startup, the source characters are placed at the beginning of memory. Unfilled cells are initialized from earlier cells by repeatedly applying the crazy operation; chapter 4 explains that operation. You can usually ignore this tail of memory when looking at a short program, but it matters if execution reaches it.

## The Three Registers: A, C, and D

The machine has three special values called registers:

| Register | Name | Job |
| --- | --- | --- |
| `A` | Accumulator | Holds a value used by operations and input/output. |
| `C` | Code pointer | Selects the memory cell used to decode the next instruction. |
| `D` | Data pointer | Selects the memory cell used by data operations. |

All three begin at zero. At the beginning, therefore, the machine looks at cell 0 for code and cell 0 for data, and the accumulator contains 0. `C` and `D` are addresses; `A` is a value. They happen to use the same numeric range, but have different jobs.

When an instruction says `M[D]`, read that as “the value in the memory cell whose address is in D.” For example, if `D = 12`, then `M[D]` means cell 12, not the number 12 itself.

## Values and Wrapping

Because memory has 59,049 cells, an address increment past 59,048 wraps back to 0. In notation, the next address is `(address + 1) mod 59049`. Malbolge's data operations also produce values in the cell range.

The accumulator can hold any cell value. Output uses the low byte of `A`, so the character emitted corresponds to `A mod 256`. Input places a character code in `A`; at end of input, the reference interpreter places 59,048 there.

## A Picture of One Moment

When explaining execution, write a small state snapshot like this:

```text
step 0: A=0, C=0, D=0
M[0]=81, M[1]=...
```

You do not need to copy all 59,049 cells. Record the values the next instruction may read or change. `M[0]` is 81 because the first source character, `Q`, has ASCII value 81. The next chapter shows why that value decodes as a halt at address 0.

**Try it:** take the Hello World source from the previous chapter. Count its non-whitespace characters and write down the first three source characters and their ASCII values. Do not try to guess the instructions yet.

---

[← Previous](01-first-contact.md) · [Contents](README.md) · [Next →](03-the-instruction-set.md)
