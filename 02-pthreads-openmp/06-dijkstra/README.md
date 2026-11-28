# Question 6 · Dijkstra shortest paths

**Assignment** · Pthreads and OpenMP, `pc-questions-2.pdf`, question 6

[Repository home](../../README.md) · [Assignment index](../README.md)

## Question

Parallelize Dijkstra's minimum-distance algorithm with OpenMP and graph its performance.

## Solution

Threads find their local closest unvisited vertices, combine those candidates to select one vertex, and update different distances in parallel. The example uses a generated graph with positive edge weights.

Source code · [solution.c](solution.c)

## Build and run

Run these commands from this question's directory in Ubuntu or WSL.

```bash
gcc -std=c11 -O3 -Wall -Wextra -fopenmp solution.c -lm -o solution
export OMP_WAIT_POLICY=PASSIVE
./solution dijkstra 500 4
```

## Recorded output

For 500 vertices, the sum of the minimum distances from vertex 0 is 5568.

```text
dijkstra,500,4,0.222040793,5568
```

The full terminal record, including the commands, is in [output.txt](output.txt).

## Performance results

[Timing and speedup data](timings.csv) · [Runtime graphs](timings.html)

Open the HTML file in a browser after cloning or downloading the repository. The CSV reports the median of three runs for each size and worker count, with speedup relative to one worker.

## What makes this difficult

Each round depends on the vertex chosen in the previous round. The barriers and minimum-selection steps cost more than the work they save for the recorded input sizes.
