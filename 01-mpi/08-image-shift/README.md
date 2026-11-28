# Shift an image right

## Question

Read an uncompressed image and use MPI to shift it N pixels right, where N is supplied at run time.

## Solution

Scatter image rows and shift each row with zero fill on the left. Gather the rows and write the output. The input is a binary P5 PGM with a plain header and maxval 255.

## Build and run

Run from this question's directory in Ubuntu or WSL.

```bash
mpicc -std=c11 -O3 -Wall -Wextra solution.c -lm -o solution
mpirun --oversubscribe -np 4 ./solution shift input.pgm shifted.pgm 1
```

## Recorded output

The sample input rows are [1, 2, 3] and [4, 5, 6]. Shifting right by one gives [0, 1, 2] and [0, 4, 5]. The last field is the pixel sum.

[Terminal output](output.txt)


[input.pgm](input.pgm) · [shifted.pgm](shifted.pgm) · [shifted.png](shifted.png)
