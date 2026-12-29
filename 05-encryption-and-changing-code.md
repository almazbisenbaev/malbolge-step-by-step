# Decoding and Self-Modifying Memory

## Decode the Current Instruction

At each step, `C` chooses a cell. The interpreter calculates `(M[C] - 33 + C) mod 94`, then uses that index in a translation table to get an operation. This calculation is done again every time the machine reaches a cell, because both the cell and its address can matter.

Use a trace table rather than trying to keep several changing values in your head:

| Step | C | M[C] | Index mod 94 | Operation |
| --- | ---: | ---: | ---: | --- |
| 0 | 0 | 81 (`Q`) | 48 | `v` |

That is the complete decode for the two-character halt program. It halts before any further changes.

## The Encryption Step

After every non-halting instruction, the reference interpreter transforms the printable value at the current `M[C]` through a second fixed 94-character translation table. It uses `M[C] - 33` as the table index. Usually C still points at the instruction that just ran; after `i`, it points at the jump destination. This changes the stored character, so a later visit can decode differently.

Here is that second translation string, again wrapped only to fit the page:

```text
5z]&gqtyfr$(we4{WP)H-Zn,[%\3dL+Q;>U!pJS72FhOA1C
B6v^=I_0/8|jsb9m<.TVac`uY*MK'X~xDl}REokN:#?G"i@
```

For a printable value `x`, the replacement is the character at index `x - 33` in the joined string. For the first Hello World character, cell 0 starts as `(` (40), so index 7 in this table is `y`.

The operation can also modify memory as part of its own effect. For example, `*` writes to `M[D]`. When the code and data pointers refer to the same cell, that write may affect the cell that is then transformed as part of the instruction's post-step behavior. Real programs are arranged with these interactions in mind.

There is a subtle jump case: the `i` operation first sets `C = M[D]`; in the reference interpreter, the following transformation uses the resulting `C`, and then the normal increment happens. Therefore a jump target is followed by its own encryption and the next fetch is at target plus one. Other interpreters or informal descriptions may explain this differently; use one interpreter consistently.

## Code That Changes as It Runs

This is self-modifying code in a literal sense. The source is loaded into memory, but memory is not a read-only listing. Operations can write to it, and each executed instruction is transformed. A useful mental model is:

1. Look at the cell selected by `C` and decode it.
2. Perform the decoded operation.
3. Apply the post-instruction transformation.
4. Advance pointers, unless the instruction halted.

The exact order matters. A and D may change during the operation, and `i` can change C before the transformation. Chapter 6 will use this order to trace a program.

## Loading the Rest of Memory

The source occupies the first cells after whitespace is ignored. The reference interpreter fills every remaining cell by repeatedly applying the crazy operation to the preceding two cells. The full machine is thus initialized, not left as arbitrary unknown memory.

The initial source also has a loading rule: printable characters must decode to one of the eight recognized operations at their positions. That is why simply typing a mnemonic such as `v` does not necessarily make a halt program. `Q` is the right encoded character at address zero for `v` in the reference translation table.

**Try it:** explain why an encoded source character is not the same thing as a decoded operation. Then identify which part of the state can make a revisit decode differently.

---

[← Previous](04-ternary-operations.md) · [Contents](README.md) · [Next →](06-tracing-programs.md)
