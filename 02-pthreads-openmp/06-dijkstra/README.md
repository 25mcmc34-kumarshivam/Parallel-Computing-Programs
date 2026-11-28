# Dijkstra shortest paths

## Question

Parallelize Dijkstra's minimum-distance algorithm with OpenMP and graph its performance.

## Solution

At each iteration threads find local minima, then cooperate to select the next vertex and relax independent distances.

## Build and run

Run from this question's directory in Ubuntu or WSL.

```bash
gcc -std=c11 -O3 -Wall -Wextra -fopenmp solution.c -lm -o solution
export OMP_WAIT_POLICY=PASSIVE
./solution dijkstra 500 4
```

## Recorded output

The final field is the sum of the minimum distances from vertex 0.

[Terminal output](output.txt) · [Timing and speedup data](timings.csv) · [Runtime graphs](timings.html) (open locally in a browser)

Timings are the median of three runs for each tested input and worker count. CPU workers are threads.
