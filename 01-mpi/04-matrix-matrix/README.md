# Matrix multiplication

## Question

Implement MPI matrix multiplication and graph performance for the four matrix sizes listed in the PDF and different worker configurations.

## Solution

The root broadcasts the right operand. Each rank computes a contiguous set of output rows. The arguments M K N multiply an M×K matrix by a K×N matrix. The PDF gives two dimensions, so the recorded runs use them for M and K and set N=M.

## Build and run

Run from this question's directory in Ubuntu or WSL.

```bash
mpicc -std=c11 -O3 -Wall -Wextra solution.c -lm -o solution
mpirun --oversubscribe -np 4 ./solution matmul 100 100 100
mpirun --oversubscribe -np 4 ./solution matmul 200 100 200
mpirun --oversubscribe -np 4 ./solution matmul 1000 2000 1000
mpirun --oversubscribe -np 4 ./solution matmul 5000 4000 5000
```

## Recorded output

The final field is the sum of the result matrix. Each terminal command lists the three dimensions explicitly. The largest case takes tens of seconds on this PC.

[Terminal output](output.txt) · [Timing and speedup data](timings.csv) · [Runtime graphs](timings.html) (open locally in a browser)

Timings are the median of three runs for each tested input and worker count. MPI workers are processes on one PC.
