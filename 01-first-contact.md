# First Contact: Run Hello World

## Set Up an Interpreter

The quickest way to begin is in a browser. Open [Try It Online's Malbolge page](https://tio.run/#malbolge), select the Malbolge language if it is not already selected, and find the source editor and run button. You do not need to install a compiler or understand the source yet.

If you prefer a local interpreter, use one that follows the original reference behavior described in this book. Different implementations can vary in input handling and error reporting, so record which interpreter you use. At first, all we need is a way to paste or save source, run it, and see its output.

## Run a Known Hello World

Paste this known program exactly, including punctuation, then run it:

```text
(=<`#9]~6ZY32Vx/4Rs+0No-&Jk)"Fh}|Bcy?`=*z]Kw%oG4UUS0/@-ejc(:'8dc
```

It should print:

```text
Hello World!
```

This is a generated example documented in the [Malbolge primer](https://wallstop.github.io/malbolge-toolkit/docs/MALBOLGE_PRIMER/).

The source is short, but it is not a good first program to decode by eye. Each character's meaning depends on its address, and executed code changes. For now, success means you can run a real program and recognize its output.

## What the Program Did

The machine started at address zero, ran instructions, and sent characters to standard output until it halted. The program did not contain the plain text `Hello World!`; it arranged machine state so that the output operation emitted those characters one by one.

Keep a copy of the exact source that worked. If you add spaces or line breaks, most interpreters ignore them, but avoid editing any non-whitespace character until you have a second known-good copy. A single punctuation change can completely alter the program.

## A First Tiny Experiment

Replace the source with these two characters and run it:

```text
QP
```

At address zero, `Q` decodes to the halt instruction, so execution stops before reaching `P`. The second character is also valid at its address. This shows that source characters need not look like the operations they represent.

**Try it:** run Hello World again, then run `QP`. Write down what changed: source length, output, and whether the interpreter stopped. In the next chapter, we will name the pieces of the machine that made these results possible.

---

[← Contents](README.md) · [Next →](02-the-machine.md)
