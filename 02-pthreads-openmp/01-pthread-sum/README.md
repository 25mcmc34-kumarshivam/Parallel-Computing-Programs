# Question 1 · Shared sum with Pthreads

**Assignment** · Pthreads and OpenMP, `pc-questions-2.pdf`, question 1

[Repository home](../../README.md) · [Assignment index](../README.md)

## Question

Create N threads that take numbers from a list using a shared index, compute partial sums, and add them to a shared result.

## Solution

A shared index identifies the next list element. Each worker locks the index to claim an element, adds the value to its own partial sum, then locks once more to add its total to the shared result. The program checks the result against a sequential sum.

Source code · [solution.c](solution.c)

## Build and run

Run these commands from this question's directory in Ubuntu or WSL.

```bash
gcc -std=c11 -O3 -Wall -Wextra -D_POSIX_C_SOURCE=200809L -pthread solution.c -o solution
./solution 100000 4
```

## Recorded output

The input of 100000 values sums to 499996.

```text
pthread-sum,100000,4,0.005035470,499996
```

The full terminal record, including the commands, is in [output.txt](output.txt).

## Performance results

[Timing and speedup data](timings.csv) · [Runtime graphs](timings.html)

Open the HTML file in a browser after cloning or downloading the repository. The CSV reports the median of three runs for each size and worker count, with speedup relative to one worker.

## What makes this difficult

A lock is needed to stop threads from claiming the same element. Locking once per element makes contention visible as the thread count increases.
