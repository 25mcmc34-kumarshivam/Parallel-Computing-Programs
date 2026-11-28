# Question 8 · Shift an image right

**Assignment** · MPI and sockets, `pc-questions.pdf`, question 8

[Repository home](../../README.md) · [Assignment index](../README.md)

## Question

Read an uncompressed image and use MPI to shift it N pixels right, where N is supplied at run time.

## Solution

The root reads an uncompressed binary P5 PGM with a plain header and maxval 255, scatters rows, and gathers the shifted rows. Each rank moves its pixels to the right and fills the exposed columns with zeros.

Source code · [solution.c](solution.c)

## Build and run

Run these commands from this question's directory in Ubuntu or WSL.

```bash
mpicc -std=c11 -O3 -Wall -Wextra solution.c -lm -o solution
mpirun --oversubscribe -np 4 ./solution shift input.pgm shifted.pgm 1
```

## Recorded output

The sample input rows [1, 2, 3] and [4, 5, 6] become [0, 1, 2] and [0, 4, 5] after a one-pixel shift. Their total is 12.

```text
shift,1,4,0.078347475,12
```

The full terminal record, including the commands, is in [output.txt](output.txt).

Files used or produced by the example

- [input.pgm](input.pgm)
- [shifted.pgm](shifted.pgm)
- [shifted.png](shifted.png)


## What makes this difficult

Splitting by rows keeps each shift local. The code moves overlapping pixels safely and handles shifts at least as wide as the image.
