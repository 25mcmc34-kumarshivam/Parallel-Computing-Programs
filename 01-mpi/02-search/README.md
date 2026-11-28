# Parallel search

## Question

Implement parallel MPI searching, test 100, 200, 1000, and 5000 records, and graph timings across worker configurations.

## Solution

Scatter the input in blocks, search locally, and reduce the number of matches and first index. The optional last argument is the search key.

## Build and run

Run from this question's directory in Ubuntu or WSL.

```bash
mpicc -std=c11 -O3 -Wall -Wextra solution.c -lm -o solution
mpirun --oversubscribe -np 4 ./solution search 5000 7
```

## Recorded output

The terminal prints the number of matches and the first zero-based index. The final CSV field is the match count.

[Terminal output](output.txt) · [Timing and speedup data](timings.csv) · [Runtime graphs](timings.html) (open locally in a browser)

Timings are the median of three runs for each tested input and worker count. MPI workers are processes on one PC.
