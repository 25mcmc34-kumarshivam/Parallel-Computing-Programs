# Question 10 · Count primes

**Assignment** · Pthreads and OpenMP, `pc-questions-2.pdf`, question 10

[Repository home](../../README.md) · [Assignment index](../README.md)

## Question

Count primes from 1 to N in OpenMP and graph performance across sizes and thread counts.

## Solution

Threads test distinct candidates for primality. Each prime contributes one to an OpenMP reduction.

Source code · [solution.c](solution.c)

## Build and run

Run these commands from this question's directory in Ubuntu or WSL.

```bash
gcc -std=c11 -O3 -Wall -Wextra -fopenmp solution.c -lm -o solution
export OMP_WAIT_POLICY=PASSIVE
./solution count-primes 100000 4
```

## Recorded output

There are 9592 primes from 1 through 100000.

```text
count-primes,100000,4,0.005316537,9592
```

The full terminal record, including the commands, is in [output.txt](output.txt).

## Performance results

[Timing and speedup data](timings.csv) · [Runtime graphs](timings.html)

Open the HTML file in a browser after cloning or downloading the repository. The CSV reports the median of three runs for each size and worker count, with speedup relative to one worker.

## What makes this difficult

Larger primes can take more trial divisions than numbers with a small factor. Dynamic scheduling helps balance these uneven checks.
