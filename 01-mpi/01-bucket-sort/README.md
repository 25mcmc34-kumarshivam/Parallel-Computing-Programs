# Question 1 · Bucket sorting

**Assignment** · MPI and sockets, `pc-questions.pdf`, question 1

[Repository home](../../README.md) · [Assignment index](../README.md)

## Question

Implement MPI bucket sort with a simple broadcast and an all-to-all exchange. Test 100, 200, 1000, and 5000 records and graph timings across worker configurations.

## Solution

Each rank owns a range of keys. The broadcast version sends every rank the input and lets it keep its own keys. In the all-to-all version, each rank packs its local keys by destination and exchanges them with MPI_Alltoallv. The root gathers the sorted buckets in key-range order.

Source code · [solution.c](solution.c)

## Build and run

Run these commands from this question's directory in Ubuntu or WSL.

```bash
mpicc -std=c11 -O3 -Wall -Wextra solution.c -lm -o solution
mpirun --oversubscribe -np 4 ./solution bucket-simple 5000
mpirun --oversubscribe -np 4 ./solution bucket-alltoall 5000
```

## Recorded output

Both variants produce the same position-weighted checksum, 8264216599, for 5000 records.

```text
bucket-simple,5000,4,0.001819565,8264216599
bucket-alltoall,5000,4,0.026594000,8264216599
```

The full terminal record, including the commands, is in [output.txt](output.txt).

## Performance results

[Timing and speedup data](timings.csv) · [Runtime graphs](timings.html)

Open the HTML file in a browser after cloning or downloading the repository. The CSV reports the median of three runs for each size and worker count, with speedup relative to one worker.

These runs use 1, 2, and 4 MPI processes on one PC. Physical cluster measurements remain pending.

## What makes this difficult

Empty buckets and uneven bucket sizes require different counts and offsets for each rank. Small inputs can spend more time exchanging records than sorting them.
