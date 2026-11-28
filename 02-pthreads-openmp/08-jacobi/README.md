# Question 8 · Jacobi iteration

**Assignment** · Pthreads and OpenMP, `pc-questions-2.pdf`, question 8

[Repository home](../../README.md) · [Assignment index](../README.md)

## Question

Use OpenMP to solve A x = b with Jacobi iteration and graph performance.

## Solution

The program applies Jacobi iteration to a diagonally dominant tridiagonal system. Each iteration reads one vector and writes a second vector, then swaps the buffers.

Source code · [solution.c](solution.c)

## Build and run

Run these commands from this question's directory in Ubuntu or WSL.

```bash
gcc -std=c11 -O3 -Wall -Wextra -fopenmp solution.c -lm -o solution
export OMP_WAIT_POLICY=PASSIVE
./solution jacobi 10000 4
```

## Recorded output

The exact solution has 10000 entries equal to one. The recorded sum, 9999.9999999925531, is close to 10000.

```text
jacobi,10000,4,0.009118571,9999.9999999925531
```

The full terminal record, including the commands, is in [output.txt](output.txt).

## Performance results

[Timing and speedup data](timings.csv) · [Runtime graphs](timings.html)

Open the HTML file in a browser after cloning or downloading the repository. The CSV reports the median of three runs for each size and worker count, with speedup relative to one worker.

## What makes this difficult

Updating the old vector in place would let different rows read a mixture of old and new values. Using separate buffers avoids that dependency.
