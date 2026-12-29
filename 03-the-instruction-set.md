# From Source Character to Instruction

## Source Text and Loaded Memory

The source file is not a list of words such as `print` or `jump`. It is a sequence of characters. Under the reference interpreter, whitespace is skipped; each other character occupies the next memory cell. Thus, adding a space or newline does not change the address of later characters, but inserting a printable character does.

The interpreter expects printable source characters to be valid at their positions. A character that is legal at address 0 may be invalid at address 1. The first character in `QP` works at address 0 because it is encoded for that position; the second character is also valid at address 1.

## Why Position Matters

To decode an instruction at `C`, take the value in `M[C]`, subtract 33, add `C`, and take the result modulo 94. Use that as an index into the interpreter's first translation table:

```text
index = (M[C] - 33 + C) mod 94
operation = instruction_table[index]
```

For `Q` at address 0, `M[C]` is 81. The index is `(81 - 33 + 0) mod 94 = 48`; table entry 48 is `v`, the halt operation. That is why the source character `Q` does not look like its decoded meaning.

The second character in the halt example, `P` at address 1, has value 80. Its index is `(80 - 33 + 1) mod 94 = 48` as well, so it would also decode as `v` if execution reached it.

Here is the reference interpreter's first translation string. The line break is only for readability; join the lines before counting positions. Indexing starts at 0.

```text
+b(29e*j1VMEKLyC})8&m#~W>qxdRp0wkrUo[D7,XTcA"lI
.v%{gJh4G\-=O@5`_3i<?Z';FNQuY]szf$!BS/|t:Pn6^Ha
```

To check the calculation, count to index 48 in the joined string: the character there is `v`. This table maps a calculated index to an operation; it does not directly map every source character to an operation independent of address.

This is also why moving a character to another position can change what it does. Malbolge source is position encoded.

## The Eight Operations

The reference interpreter recognizes these decoded operation characters:

| Decoded character | Effect |
| --- | --- |
| `j` | Set `D` to `M[D]`. |
| `i` | Set `C` to `M[D]`. |
| `*` | Rotate `M[D]` by one ternary digit; write the result to both `M[D]` and `A`. |
| `p` | Apply the crazy operation to `A` and `M[D]`; write the result to both. |
| `<` | Output the character represented by `A`'s low byte. |
| `/` | Read one input character into `A`. |
| `o` | Do nothing as an operation. The normal post-instruction steps still happen. |
| `v` | Halt immediately. |

For example, `j` is an indirect data-pointer update: if `D` is 10 and `M[10]` is 25, after `j`, `D` becomes 25. `i` similarly changes the code pointer, which has an important interaction with the later encryption step.

## No-Op, Halt, and Invalid Input

A no-op is still an executed instruction. Its memory cell is transformed, and the pointers advance. A halt stops execution immediately. Invalid source is rejected while loading; it is not the same as a no-op.

Some references reverse the symbols for input and output. This book consistently follows Ben Olmstead's reference interpreter: `<` outputs and `/` inputs. If another tool gives different behavior, check its documented dialect before comparing results.

**Try it:** use the `Q` calculation above to decode it yourself. Then explain why the same `Q` at address 1 would use a different table index.

---

[← Previous](02-the-machine.md) · [Contents](README.md) · [Next →](04-ternary-operations.md)
