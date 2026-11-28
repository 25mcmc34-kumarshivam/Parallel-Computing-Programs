# Vector–matrix multiplication

## Question

Implement MPI vector–matrix multiplication using row, column, and block decomposition, then graph timings.

## Solution

Each rank computes its contribution using the chosen partition. A reduction adds contributions to each output column. The optional last argument gives the number of columns.

## Build and run

Run from this question's directory in Ubuntu or WSL.

```bash
mpicc -std=c11 -O3 -Wall -Wextra solution.c -lm -o solution
mpirun --oversubscribe -np 4 ./solution vecmat-row 512
mpirun --oversubscribe -np 4 ./solution vecmat-col 512
mpirun --oversubscribe -np 4 ./solution vecmat-block 512
```

## Recorded output

The final field is the sum of the output vector. All three decompositions should agree.

[Terminal output](output.txt) · [Timing and speedup data](timings.csv) · [Runtime graphs](timings.html) (open locally in a browser)

Timings are the median of three runs for each tested input and worker count. MPI workers are processes on one PC.
