# Plan and Build a First Program

## Choose a Small Goal

Your first goal should be observable and limited. “Read one character and echo it” is a better first project than “make a text adventure.” State what goes in, what should come out, and when the program should stop.

Raw Malbolge is so position-dependent and self-modifying that even a short useful program is difficult to encode directly. A practical way to learn program structure is to write **HeLL**, a low-level assembly language for Malbolge, and use the LMAO assembler to produce raw Malbolge source. HeLL still exposes Malbolge operations and memory; it does not turn the machine into a conventional high-level language.

## Install the Assembler

LMAO is an open-source assembler. Its build needs a C compiler, Flex, Bison, and Make. From a terminal, clone and build it using the current instructions in the [LMAO repository](https://github.com/esoteric-programmer/LMAO). The basic commands are:

```sh
git clone https://github.com/esoteric-programmer/LMAO.git
cd LMAO
make
./lmao example_simple_hello_world.hell
```

The assembler writes a `.mb` Malbolge source file. Run that file with a Malbolge interpreter. Keep the `.hell` input and generated `.mb` output; the first is the program you work on, and the second is what the virtual machine executes.

## Read a First HeLL Program

Here is a small input/output loop from the [HeLL tutorial](https://malbolge.org/tutorial/cat.html):

```text
.CODE
MOVD:
    Nop/MovD
    Jmp

IN_OUT:
    In/Nop/Out/Nop/Nop/Nop/Nop/Nop/Nop
    Jmp

.DATA
ENTRY:
    IN_OUT ?-
    R_MOVD
    MOVD ENTRY
```

`.CODE` and `.DATA` separate instructions from values for the assembler's benefit; the final Malbolge machine still has one shared memory. Labels such as `IN_OUT` and `ENTRY` let you refer to positions without writing raw addresses. `In` reads a character into A, `Out` writes A, `Jmp` redirects execution, and `MovD` changes the data pointer. The slash-separated names describe how a cell's instruction changes after each execution. The `Nop` slots are part of that cycle, not comments. In HeLL, `?` reserves a cell whose initial value does not matter; `?-` marks a cell as unused so the assembler may reuse its space. This example uses `?-` as layout padding.

The complete example is an echo loop. The assembler handles the memory placement and the initialization code needed to make the requested cells exist in raw Malbolge. Read the linked tutorial alongside the code if you want to follow its debugger screenshots and complete state trace.

## Test One Change at a Time

Build the example, run it, and enter a few characters. Then change one behavior in the HeLL source or start with one of LMAO's included examples. Reassemble after each change, and test the generated `.mb` file rather than assuming the assembly itself ran.

**Practice:** write down a specification for an echo program: what it reads, what it writes, and how it handles end of input. Compare that specification with `example_cat_halt_on_eof.hell` in the LMAO examples.

---

[← Previous](07-reading-programs.md) · [Contents](README.md) · [Next →](09-input-output-and-control-flow.md)
