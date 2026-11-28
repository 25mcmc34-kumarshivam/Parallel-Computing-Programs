# Fast Fourier transform

## Question

Parallelize an FFT with OpenMP and graph timings for multiple sizes and thread counts.

## Solution

The radix-2 FFT reorders inputs by bit reversal and runs independent butterflies in parallel at each stage. The size must be a power of two.

## Build and run

Run from this question's directory in Ubuntu or WSL.

```bash
gcc -std=c11 -O3 -Wall -Wextra -fopenmp solution.c -lm -o solution
export OMP_WAIT_POLICY=PASSIVE
./solution fft 8192 4
```

## Recorded output

The final field is the transform energy divided by the FFT size, which equals the input energy by Parseval's identity.

[Terminal output](output.txt) · [Timing and speedup data](timings.csv) · [Runtime graphs](timings.html) (open locally in a browser)

Timings are the median of three runs for each tested input and worker count. CPU workers are threads.
