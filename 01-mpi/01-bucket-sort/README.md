# Bucket sorting

## Question

Implement MPI bucket sort with a simple broadcast and an all-to-all exchange. Test 100, 200, 1000, and 5000 records and graph timings across worker configurations.

## Solution

The simple version broadcasts the records and filters them into rank-specific ranges. The all-to-all version exchanges bucket sizes and values. Each rank sorts its own bucket before the result is gathered.

## Build and run

Run from this question's directory in Ubuntu or WSL.

```bash
mpicc -std=c11 -O3 -Wall -Wextra solution.c -lm -o solution
mpirun --oversubscribe -np 4 ./solution bucket-simple 5000
mpirun --oversubscribe -np 4 ./solution bucket-alltoall 5000
```

## Recorded output

The final field is the position-weighted checksum of the sorted records. The two variants should agree.

[Terminal output](output.txt) · [Timing and speedup data](timings.csv) · [Runtime graphs](timings.html) (open locally in a browser)

Timings are the median of three runs for each tested input and worker count. MPI workers are processes on one PC.
