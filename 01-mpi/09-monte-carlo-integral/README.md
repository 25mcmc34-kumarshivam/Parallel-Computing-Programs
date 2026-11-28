# Question 9 · Monte Carlo integration

**Assignment** · MPI and sockets, `pc-questions.pdf`, question 9

[Repository home](../../README.md) · [Assignment index](../README.md)

## Question

Integrate a function numerically using MPI with static and dynamic task assignment, then compare performance.

## Solution

The program estimates the integral as the interval length times the mean of uniform samples. Each sample is determined by its index, so static ranges and dynamic chunks use the same points. The CLI provides square, sin, and exp. Extend the function mapping and argument check in the source to add another integrand.

Source code · [solution.c](solution.c)

## Build and run

Run these commands from this question's directory in Ubuntu or WSL.

```bash
mpicc -std=c11 -O3 -Wall -Wextra solution.c -lm -o solution
mpirun --oversubscribe -np 4 ./solution integral-static 100000 sin 0 3.141592653589793
mpirun --oversubscribe -np 4 ./solution integral-dynamic 100000 sin 0 3.141592653589793
```

## Recorded output

For sin(x) on [0, π] with 100000 samples, both modes give approximately 1.996814. The exact integral is 2.

```text
integral-static,100000,4,0.001905127,1.9968142570398859
integral-dynamic,100000,4,0.001979205,1.9968142570398892
```

The full terminal record, including the commands, is in [output.txt](output.txt).

## Performance results

[Timing and speedup data](timings.csv) · [Runtime graphs](timings.html)

Open the HTML file in a browser after cloning or downloading the repository. The CSV reports the median of three runs for each size and worker count, with speedup relative to one worker.

These runs use 1, 2, and 4 MPI processes on one PC. Physical cluster measurements remain pending.

## What makes this difficult

The estimate has sampling error. Reduction order also produces small floating-point differences between the two schedules.
