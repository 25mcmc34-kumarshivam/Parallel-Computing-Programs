# Calculate π

## Question

Use OpenMP to estimate π and graph performance for different input sizes and thread counts.

## Solution

The midpoint rule integrates 4/(1+x²) over [0, 1]. An OpenMP reduction combines the contributions.

## Build and run

Run from this question's directory in Ubuntu or WSL.

```bash
gcc -std=c11 -O3 -Wall -Wextra -fopenmp solution.c -lm -o solution
export OMP_WAIT_POLICY=PASSIVE
./solution pi 1000000 4
```

## Recorded output

The final field is the estimate of π.

[Terminal output](output.txt) · [Timing and speedup data](timings.csv) · [Runtime graphs](timings.html) (open locally in a browser)

Timings are the median of three runs for each tested input and worker count. CPU workers are threads.
