# Count primes

## Question

Count primes from 1 to N in OpenMP and graph performance across sizes and thread counts.

## Solution

Threads test candidates concurrently. An OpenMP sum reduction counts the candidates that pass.

## Build and run

Run from this question's directory in Ubuntu or WSL.

```bash
gcc -std=c11 -O3 -Wall -Wextra -fopenmp solution.c -lm -o solution
export OMP_WAIT_POLICY=PASSIVE
./solution count-primes 100000 4
```

## Recorded output

The final field is the count of primes from 1 through the input limit.

[Terminal output](output.txt) · [Timing and speedup data](timings.csv) · [Runtime graphs](timings.html) (open locally in a browser)

Timings are the median of three runs for each tested input and worker count. CPU workers are threads.
