# Question 5 · Calculate π

**Assignment** · Pthreads and OpenMP, `pc-questions-2.pdf`, question 5

[Repository home](../../README.md) · [Assignment index](../README.md)

## Question

Use OpenMP to estimate π and graph performance for different input sizes and thread counts.

## Solution

The midpoint rule approximates the integral of 4/(1+x²) from 0 to 1. Threads evaluate distinct midpoints and an OpenMP reduction combines their partial sums.

Source code · [solution.c](solution.c)

## Build and run

Run these commands from this question's directory in Ubuntu or WSL.

```bash
gcc -std=c11 -O3 -Wall -Wextra -fopenmp solution.c -lm -o solution
export OMP_WAIT_POLICY=PASSIVE
./solution pi 1000000 4
```

## Recorded output

The million-step run estimates π as 3.1415926535898753.

```text
pi,1000000,4,0.001175992,3.1415926535898753
```

The full terminal record, including the commands, is in [output.txt](output.txt).

## Performance results

[Timing and speedup data](timings.csv) · [Runtime graphs](timings.html)

Open the HTML file in a browser after cloning or downloading the repository. The CSV reports the median of three runs for each size and worker count, with speedup relative to one worker.

## What makes this difficult

Updating a shared sum directly would create a race. A reduction also means the last digits can vary with floating-point summation order.
