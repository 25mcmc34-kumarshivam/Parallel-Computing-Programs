# Question 4 · Prefix sum

**Assignment** · Pthreads and OpenMP, `pc-questions-2.pdf`, question 4

[Repository home](../../README.md) · [Assignment index](../README.md)

## Question

Implement a parallel prefix sum with OpenMP and graph performance across input sizes and thread counts.

## Solution

Each thread computes an inclusive prefix scan over a consecutive block. After a barrier, it adds the totals of earlier blocks to each value in its own block.

Source code · [solution.c](solution.c)

## Build and run

Run these commands from this question's directory in Ubuntu or WSL.

```bash
gcc -std=c11 -O3 -Wall -Wextra -fopenmp solution.c -lm -o solution
export OMP_WAIT_POLICY=PASSIVE
./solution prefix 100000 4
```

## Recorded output

For 100000 values, the sum of all prefix entries is 24999583336.

```text
prefix,100000,4,0.002316856,24999583336
```

The full terminal record, including the commands, is in [output.txt](output.txt).

## Performance results

[Timing and speedup data](timings.csv) · [Runtime graphs](timings.html)

Open the HTML file in a browser after cloning or downloading the repository. The CSV reports the median of three runs for each size and worker count, with speedup relative to one worker.

## What makes this difficult

A local scan alone restarts the total at every block boundary. The barrier ensures that each block total is available before offsets are applied.
