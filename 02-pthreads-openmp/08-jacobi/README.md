# Jacobi iteration

## Question

Use OpenMP to solve A x = b with Jacobi iteration and graph performance.

## Solution

The program uses a diagonally dominant tridiagonal system. Each iteration reads the previous vector and writes a different buffer, allowing independent updates.

## Build and run

Run from this question's directory in Ubuntu or WSL.

```bash
gcc -std=c11 -O3 -Wall -Wextra -fopenmp solution.c -lm -o solution
export OMP_WAIT_POLICY=PASSIVE
./solution jacobi 10000 4
```

## Recorded output

The final field is the sum of the solution vector entries. The test problem has a solution of all ones.

[Terminal output](output.txt) · [Timing and speedup data](timings.csv) · [Runtime graphs](timings.html) (open locally in a browser)

Timings are the median of three runs for each tested input and worker count. CPU workers are threads.
