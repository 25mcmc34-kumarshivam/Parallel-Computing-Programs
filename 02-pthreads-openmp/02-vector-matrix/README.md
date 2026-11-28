# Vector–matrix multiplication

## Question

Implement vector–matrix multiplication with OpenMP for and sections, then graph timings for different sizes and thread counts.

## Solution

Each output column is independent. The for variant distributes columns across the team. The sections variant splits them into two explicit ranges.

## Build and run

Run from this question's directory in Ubuntu or WSL.

```bash
gcc -std=c11 -O3 -Wall -Wextra -fopenmp solution.c -lm -o solution
export OMP_WAIT_POLICY=PASSIVE
./solution vecmat-for 512 4
./solution vecmat-sections 512 4
```

## Recorded output

The final field is the sum of the output vector. Both directives should give the same result.

[Terminal output](output.txt) · [Timing and speedup data](timings.csv) · [Runtime graphs](timings.html) (open locally in a browser)

Timings are the median of three runs for each tested input and worker count. CPU workers are threads.
