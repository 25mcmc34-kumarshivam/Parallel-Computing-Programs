# Question 2 · Parallel search

**Assignment** · MPI and sockets, `pc-questions.pdf`, question 2

[Repository home](../../README.md) · [Assignment index](../README.md)

## Question

Implement parallel MPI searching, test 100, 200, 1000, and 5000 records, and graph timings across worker configurations.

## Solution

The root distributes contiguous blocks with MPI_Scatterv. Ranks count local matches and send their counts and first matching indices into reductions.

Source code · [solution.c](solution.c)

## Build and run

Run these commands from this question's directory in Ubuntu or WSL.

```bash
mpicc -std=c11 -O3 -Wall -Wextra solution.c -lm -o solution
mpirun --oversubscribe -np 4 ./solution search 5000 7
```

## Recorded output

Key 7 appears 10 times in 5000 records. The first match is at zero-based index 176.

```text
key=7 matches=10 first=176
search,5000,4,0.004996936,10
```

The full terminal record, including the commands, is in [output.txt](output.txt).

## Performance results

[Timing and speedup data](timings.csv) · [Runtime graphs](timings.html)

Open the HTML file in a browser after cloning or downloading the repository. The CSV reports the median of three runs for each size and worker count, with speedup relative to one worker.

These runs use 1, 2, and 4 MPI processes on one PC. Physical cluster measurements remain pending.

## What makes this difficult

Local indices need the block displacement before they can be compared. A rank with no match contributes a sentinel so it cannot mask a valid match.
