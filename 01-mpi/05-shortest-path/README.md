# Question 5 · Shortest paths

**Assignment** · MPI and sockets, `pc-questions.pdf`, question 5

[Repository home](../../README.md) · [Assignment index](../README.md)

## Question

Implement parallel shortest paths with MPI for graphs of 10, 50, and 100 vertices and graph performance.

## Solution

Floyd–Warshall assigns rows of the distance matrix to ranks. On iteration k, the owner of row k broadcasts it. Each rank then checks whether a route through k shortens any distance in its rows.

Source code · [solution.c](solution.c)

## Build and run

Run these commands from this question's directory in Ubuntu or WSL.

```bash
mpicc -std=c11 -O3 -Wall -Wextra solution.c -lm -o solution
mpirun --oversubscribe -np 4 ./solution floyd 100
```

## Recorded output

For 100 vertices, the sum of the shortest-path distances over all ordered pairs is 106690.

```text
floyd,100,4,0.001822378,106690
```

The full terminal record, including the commands, is in [output.txt](output.txt).

## Performance results

[Timing and speedup data](timings.csv) · [Runtime graphs](timings.html)

Open the HTML file in a browser after cloning or downloading the repository. The CSV reports the median of three runs for each size and worker count, with speedup relative to one worker.

These runs use 1, 2, and 4 MPI processes on one PC. Physical cluster measurements remain pending.

## What makes this difficult

Every iteration needs the correct pivot row before local updates begin. Small graphs involve very little work per broadcast, which limits the speedup on this PC.
