# Shortest paths

## Question

Implement parallel shortest paths with MPI for graphs of 10, 50, and 100 vertices and graph performance.

## Solution

Floyd–Warshall distributes rows of the distance matrix. In each round the owner broadcasts the pivot row and all ranks update their rows.

## Build and run

Run from this question's directory in Ubuntu or WSL.

```bash
mpicc -std=c11 -O3 -Wall -Wextra solution.c -lm -o solution
mpirun --oversubscribe -np 4 ./solution floyd 100
```

## Recorded output

The final field is the sum of the shortest-path distances over all ordered pairs.

[Terminal output](output.txt) · [Timing and speedup data](timings.csv) · [Runtime graphs](timings.html) (open locally in a browser)

Timings are the median of three runs for each tested input and worker count. MPI workers are processes on one PC.
