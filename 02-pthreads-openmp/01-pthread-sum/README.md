# Shared sum with Pthreads

## Question

Create N threads that take numbers from a list using a shared index, compute partial sums, and add them to a shared result.

## Solution

A mutex protects the next index and each thread's final addition. Each thread accumulates its own partial sum before updating the shared total.

## Build and run

Run from this question's directory in Ubuntu or WSL.

```bash
gcc -std=c11 -O3 -Wall -Wextra -D_POSIX_C_SOURCE=200809L -pthread solution.c -o solution
./solution 100000 4
```

## Recorded output

The final field is the total of the generated input list.

[Terminal output](output.txt) · [Timing and speedup data](timings.csv) · [Runtime graphs](timings.html) (open locally in a browser)

Timings are the median of three runs for each tested input and worker count. CPU workers are threads.
