# Ternary Values and Operations

## Counting in Base Three

We usually write numbers in base ten, where each place is a power of 10. Malbolge uses base three, where each place is a power of 3. Its digits are called **trits** and can be 0, 1, or 2.

For example, `102` in base three means `1×9 + 0×3 + 2×1 = 11` in decimal. A memory cell has ten trits, so its largest value is `2222222222₃`, which equals 59,048 in decimal. The subscript reminds us which base is being used.

## Read and Convert a Cell Value

To convert `1201₃` to decimal, multiply each digit by its place value:

```text
1×27 + 2×9 + 0×3 + 1×1 = 46
```

To convert decimal 46 back, divide repeatedly by 3 and read the remainders from last to first: 46 gives remainders 1, 0, 2, 1, so the answer is `1201₃`. A real cell has ten places; leading zeroes may be added, so 46 is `0000001201₃` as a cell.

**Practice:** convert `12₃` and `20₃` to decimal, then convert decimal 8 to base three. Answers: 5, 6, and `22₃`.

## Rotation

The `*` operation rotates the trits of `M[D]`. The least-significant (rightmost) trit moves to the left end; all other trits shift one place right. With a short illustration, `1201₃` becomes `1120₃` under that direction of rotation. The ten-trit cell follows the same rule, including its leading zeroes.

If `M[D]` is 46 (`0000001201₃`), its rotation is `1000000120₃`. The result is placed in `M[D]` and copied to `A`. The rotation formula for a cell value `x` is:

```text
rotate(x) = floor(x / 3) + (x mod 3) × 3^9
```

The formula shifts all but the last trit down one place, then puts the last trit in the ten-trit high place.

## The Crazy Operation

The `p` operation combines two cell values one pair of trits at a time. A pair has nine possible values (`00₃` through `22₃`), so the operation uses a 9-by-9 lookup table. It applies that table to the five pairs in each ten-trit word, from the least-significant pair upward, and reassembles the five results.

Here is the table used by the reference interpreter. Rows come from the second operand, `M[D]`; columns come from the first operand, `A`. Each table entry is the resulting two-trit pair, written as a base-nine digit from 0 to 8 (convert it to two trits when interpreting the word):

| `M[D]` row; `A` column | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 0 | 4 | 3 | 3 | 1 | 0 | 0 | 1 | 0 | 0 |
| 1 | 4 | 3 | 5 | 1 | 0 | 2 | 1 | 0 | 2 |
| 2 | 5 | 5 | 4 | 2 | 2 | 1 | 2 | 2 | 1 |
| 3 | 4 | 3 | 3 | 1 | 0 | 0 | 7 | 6 | 6 |
| 4 | 4 | 3 | 5 | 1 | 0 | 2 | 7 | 6 | 8 |
| 5 | 5 | 5 | 4 | 2 | 2 | 1 | 8 | 8 | 7 |
| 6 | 7 | 6 | 6 | 7 | 6 | 6 | 4 | 3 | 3 |
| 7 | 7 | 6 | 8 | 7 | 6 | 8 | 4 | 3 | 5 |
| 8 | 8 | 8 | 7 | 8 | 8 | 7 | 5 | 5 | 4 |

For one pair, if the pair from `M[D]` is 0 and the pair from `A` is 1, the table gives 3, which is `10₃`. Apply the same lookup independently to the other four pairs. The final ten-trit result is written into `M[D]` and `A`.

**Try it:** use one table lookup and convert the result from base nine to two trits. Do not try to perform a whole-cell operation until the pair order feels clear.

---

[← Previous](03-the-instruction-set.md) · [Contents](README.md) · [Next →](05-encryption-and-changing-code.md)
