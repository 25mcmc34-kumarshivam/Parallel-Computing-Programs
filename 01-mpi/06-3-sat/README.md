# Question 6 · 3-SAT with cyclic allocation

**Assignment** · MPI and sockets, `pc-questions.pdf`, question 6

[Repository home](../../README.md) · [Assignment index](../README.md)

## Question

Solve 3-SAT with MPI by allocating jobs cyclically and evaluate performance across problem and worker sizes.

## Solution

A candidate assignment is a bitmask. Rank r checks masks r, r+p, r+2p, and so on for p processes, then reductions count satisfying assignments and choose the smallest witness. An optional clause file contains twice as many triples as variables. Each triple contains signed, one-based variable IDs.

Source code · [solution.c](solution.c)

## Build and run

Run these commands from this question's directory in Ubuntu or WSL.

```bash
mpicc -std=c11 -O3 -Wall -Wextra solution.c -lm -o solution
mpirun --oversubscribe -np 4 ./solution sat 20
```

## Recorded output

For the generated 20-variable formula, the program prints witness bitmask 0 and finds 2 satisfying assignments.

```text
witness bitmask=0
sat,20,4,0.040683274,2
```

The full terminal record, including the commands, is in [output.txt](output.txt).

## Performance results

[Timing and speedup data](timings.csv) · [Runtime graphs](timings.html)

Open the HTML file in a browser after cloning or downloading the repository. The CSV reports the median of three runs for each size and worker count, with speedup relative to one worker.

These runs use 1, 2, and 4 MPI processes on one PC. Physical cluster measurements remain pending.

## What makes this difficult

The number of assignments doubles with each additional variable. The benchmark uses 12, 16, and 20 variables to keep the exhaustive search practical.
