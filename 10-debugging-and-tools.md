# Debugging and Program Tools

## Pick Tools That Show Their Work

An interpreter only needs to run source, but a learning interpreter is more useful if it can show the current A, C, D, decoded operation, and changed memory. A step limit protects you from accidentally waiting forever. An assembler or generator should say what dialect it targets and how it represents output.

Keep the roles of tools clear:

| Tool | Job |
| --- | --- |
| Interpreter | Runs Malbolge source. |
| Trace/debugger | Shows machine state while it runs. |
| Assembler | Converts a symbolic instruction plan into Malbolge source. |
| Generator | Searches for a source program that meets a requested behavior. |

One application may combine several roles, but the distinction helps you identify where a problem occurred.

## Debug from the First Wrong Step

When expected and actual behavior differ, compare states from the start. Find the first step where the values differ, then ask whether the cause was source loading, instruction decoding, operation semantics, transformation, or pointer advance. Do not change several source characters at once; that destroys the evidence about which change mattered.

For a generated program, record the request, tool version or name, source, interpreter, input, and output. If the tool can export a trace, save it. A reproducible case is much easier to investigate than “it printed something strange.”

## Diagnose Common Failures

| Symptom | First checks |
| --- | --- |
| Source rejected before running | Check for a changed punctuation mark, unsupported characters, or a dialect mismatch. |
| No output | Check whether the program halts before output, is waiting for input, or needs a different run mode. |
| Wrong character | Compare A at the output step and check whether the terminal is showing bytes as expected. |
| It runs for a long time | Check for a missing halt, a loop, or a step-limit setting. |
| Two tools disagree | Compare their documented input/output rules and exact source bytes. |

Remember that whitespace is ignored by the reference interpreter, but arbitrary edits to non-whitespace source are not safe formatting changes.

## Keep a Reproducible Example

For every program, save a small note with its purpose, exact source, input, expected output, actual output, and which interpreter ran it. For generated programs, also save the generator request. This record lets you reproduce the result later and gives other learners enough information to help.

**Practice:** take the Hello World source and write a six-line run record: interpreter, source file, input, expected output, actual output, and whether it halted.

---

[← Previous](09-input-output-and-control-flow.md) · [Contents](README.md) · [Next →](11-next-steps.md)
