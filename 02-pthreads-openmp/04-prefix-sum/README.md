# Prefix sum

## Question

Implement a parallel prefix sum with OpenMP and graph performance across input sizes and thread counts.

## Solution

Each thread scans a contiguous block, publishes its total at a barrier, and adds the sum of the earlier blocks to each of its entries.

## Build and run

Run from this question's directory in Ubuntu or WSL.

```bash
gcc -std=c11 -O3 -Wall -Wextra -fopenmp solution.c -lm -o solution
export OMP_WAIT_POLICY=PASSIVE
./solution prefix 100000 4
```

## Recorded output

The final field is the sum of all inclusive prefix totals.

[Terminal output](output.txt) · [Timing and speedup data](timings.csv) · [Runtime graphs](timings.html) (open locally in a browser)

Timings are the median of three runs for each tested input and worker count. CPU workers are threads.
