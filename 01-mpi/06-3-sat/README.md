# 3-SAT with cyclic allocation

## Question

Solve 3-SAT with MPI by allocating jobs cyclically and evaluate performance across problem and worker sizes.

## Solution

Rank r evaluates bitmasks r, r+p, r+2p, and so on for p ranks. The result counts satisfying assignments and prints the smallest witness. The optional filename takes exactly twice as many clause triples as variables. Each clause is three signed 1-based variable IDs.

## Build and run

Run from this question's directory in Ubuntu or WSL.

```bash
mpicc -std=c11 -O3 -Wall -Wextra solution.c -lm -o solution
mpirun --oversubscribe -np 4 ./solution sat 20
```

## Recorded output

The witness is printed as a decimal bitmask. The final CSV field is the number of satisfying assignments.

[Terminal output](output.txt) · [Timing and speedup data](timings.csv) · [Runtime graphs](timings.html) (open locally in a browser)

Timings are the median of three runs for each tested input and worker count. MPI workers are processes on one PC.
