# Generate primes

## Question

Generate prime numbers with OpenMP and graph performance for multiple input sizes and thread counts.

## Solution

Each thread independently checks candidates by trial division. Marked candidates are written in increasing order when an output filename is supplied.

## Build and run

Run from this question's directory in Ubuntu or WSL.

```bash
gcc -std=c11 -O3 -Wall -Wextra -fopenmp solution.c -lm -o solution
export OMP_WAIT_POLICY=PASSIVE
./solution generate-primes 30 4 primes.txt
cat primes.txt
```

## Recorded output

The final CSV field is the sum of the generated primes. The terminal also lists the primes through 30.

[Terminal output](output.txt) · [Timing and speedup data](timings.csv) · [Runtime graphs](timings.html) (open locally in a browser)

Timings are the median of three runs for each tested input and worker count. CPU workers are threads.

[primes.txt](primes.txt)
