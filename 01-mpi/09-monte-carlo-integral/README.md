# Monte Carlo integration

## Question

Integrate a function numerically using MPI with static and dynamic task assignment, then compare performance.

## Solution

Uniform samples are determined by sample index, so all decompositions use the same samples. The sample mean times the interval length gives the integral estimate. The CLI provides square, sin, and exp. Add another function to sample() and the argument check to integrate it.

## Build and run

Run from this question's directory in Ubuntu or WSL.

```bash
mpicc -std=c11 -O3 -Wall -Wextra solution.c -lm -o solution
mpirun --oversubscribe -np 4 ./solution integral-static 100000 sin 0 3.141592653589793
mpirun --oversubscribe -np 4 ./solution integral-dynamic 100000 sin 0 3.141592653589793
```

## Recorded output

The final field estimates the integral. The sample commands approximate the integral of sin(x) from 0 to π, whose exact value is 2.

[Terminal output](output.txt) · [Timing and speedup data](timings.csv) · [Runtime graphs](timings.html) (open locally in a browser)

Timings are the median of three runs for each tested input and worker count. MPI workers are processes on one PC.
