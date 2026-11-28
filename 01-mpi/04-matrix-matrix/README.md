# Question 4 · Matrix multiplication

**Assignment** · MPI and sockets, `pc-questions.pdf`, question 4

[Repository home](../../README.md) · [Assignment index](../README.md)

## Question

Implement MPI matrix multiplication and graph performance for the four matrix sizes listed in the PDF and different worker configurations.

## Solution

The program computes (M×K) × (K×N). The root broadcasts the right operand, and each rank calculates its assigned output rows. The PDF gives M and K for the rectangular cases, so the examples use N=M.

Source code · [solution.c](solution.c)

## Build and run

Run these commands from this question's directory in Ubuntu or WSL.

```bash
mpicc -std=c11 -O3 -Wall -Wextra solution.c -lm -o solution
mpirun --oversubscribe -np 4 ./solution matmul 100 100 100
mpirun --oversubscribe -np 4 ./solution matmul 200 100 200
mpirun --oversubscribe -np 4 ./solution matmul 1000 2000 1000
mpirun --oversubscribe -np 4 ./solution matmul 5000 4000 5000
```

## Recorded output

The largest case produces a result-matrix sum of 2400000080020. Each command shows all dimensions. The first numeric field on the output line is M.

```text
matmul,100,4,0.024492090,23995578
matmul,200,4,0.013790776,95992786
matmul,1000,4,0.860483355,48000010009
matmul,5000,4,40.939412387,2400000080020
```

The full terminal record, including the commands, is in [output.txt](output.txt).

## Performance results

[Timing and speedup data](timings.csv) · [Runtime graphs](timings.html)

Open the HTML file in a browser after cloning or downloading the repository. The CSV reports the median of three runs for each size and worker count, with speedup relative to one worker.

These runs use 1, 2, and 4 MPI processes on one PC. Physical cluster measurements remain pending.

## What makes this difficult

The largest input performs about 100 billion multiply-adds and the right matrix is replicated on each rank. It took about 41 seconds in the recorded four-process example. The timing CSV gives the medians from the separate benchmark runs.
