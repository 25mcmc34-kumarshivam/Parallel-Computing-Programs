# Question 3 · Vector–matrix multiplication

**Assignment** · MPI and sockets, `pc-questions.pdf`, question 3

[Repository home](../../README.md) · [Assignment index](../README.md)

## Question

Implement MPI vector–matrix multiplication using row, column, and block decomposition, then graph timings.

## Solution

The row version splits the input rows, the column version splits the output columns, and the block version splits both dimensions with a two-dimensional process grid. A reduction combines the partial output vectors.

Source code · [solution.c](solution.c)

## Build and run

Run these commands from this question's directory in Ubuntu or WSL.

```bash
mpicc -std=c11 -O3 -Wall -Wextra solution.c -lm -o solution
mpirun --oversubscribe -np 4 ./solution vecmat-row 512
mpirun --oversubscribe -np 4 ./solution vecmat-col 512
mpirun --oversubscribe -np 4 ./solution vecmat-block 512
```

## Recorded output

All three decompositions give an output-vector sum of 6282348 for the 512×512 example.

```text
vecmat-row,512,4,0.006080396,6282348
vecmat-col,512,4,0.000661729,6282348
vecmat-block,512,4,0.012225666,6282348
```

The full terminal record, including the commands, is in [output.txt](output.txt).

## Performance results

[Timing and speedup data](timings.csv) · [Runtime graphs](timings.html)

Open the HTML file in a browser after cloning or downloading the repository. The CSV reports the median of three runs for each size and worker count, with speedup relative to one worker.

These runs use 1, 2, and 4 MPI processes on one PC. Physical cluster measurements remain pending.

## What makes this difficult

Row and block partitions can contribute to the same output element. Column partitions still need to keep each result in its original position. Using the same input makes all three versions comparable.
