# Rust and SPARK

TeKTXU OS uses two languages, each where it is strongest.

| | Rust | SPARK |
|---|---|---|
| **Used for** | The kernel, BC | Programs, most drivers, and the toolkit for building them |
| **What it prevents** | Most memory faults, already when the code is compiled | Run-time faults such as reading past the end of a list or a number that grows too large, shown by proof |
| **Why there** | A kernel has to talk to the processor directly, and Rust can do that | A program with clear inputs and outputs can be proved |

## What SPARK is

SPARK is a part of the Ada language, made for software that must not fail, such as in aircraft and railways. The programmer writes down what a piece of code needs and what it promises. A tool then tries to prove that the promise holds for every possible input. A test tries some inputs, a proof covers all of them.

## What a proof does and doesn't say

- It says that the proved kinds of faults can't happen in that program.
- It doesn't say that the program is what the user wanted.
- It doesn't cover the hardware, the firmware or the Rust kernel.

So the proof isn't the only fence. Each program also runs in its own protected memory, and each new version is tested and reviewed before it goes in.

## Why not one language

The kernel does work that no proof tool handles well, such as switching the processor between programs. Rust fits there. Everything that can live outside the kernel does, and that part is SPARK. The kernel stays small that way.


---

[All pages](Home.md) | [Front page](../README.md)
