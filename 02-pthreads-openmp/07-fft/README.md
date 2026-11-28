# Question 7 · Fast Fourier transform

**Assignment** · Pthreads and OpenMP, `pc-questions-2.pdf`, question 7

[Repository home](../../README.md) · [Assignment index](../README.md)

## Question

Parallelize an FFT with OpenMP and graph timings for multiple sizes and thread counts.

## Solution

The radix-2 FFT rearranges samples in bit-reversed order, then applies independent butterflies within each stage. OpenMP distributes those butterflies.

Source code · [solution.c](solution.c)

## Build and run

Run these commands from this question's directory in Ubuntu or WSL.

```bash
gcc -std=c11 -O3 -Wall -Wextra -fopenmp solution.c -lm -o solution
export OMP_WAIT_POLICY=PASSIVE
./solution fft 8192 4
```

## Recorded output

For 8192 samples, the printed energy divided by the transform size is approximately 720591. By Parseval's identity this equals the input energy.

```text
fft,8192,4,0.004781369,720590.99999999336
```

The full terminal record, including the commands, is in [output.txt](output.txt).

## Performance results

[Timing and speedup data](timings.csv) · [Runtime graphs](timings.html)

Open the HTML file in a browser after cloning or downloading the repository. The CSV reports the median of three runs for each size and worker count, with speedup relative to one worker.

## What makes this difficult

Butterflies within one stage can run concurrently. The next stage must wait for all current butterflies. The radix-2 implementation requires a power-of-two input size.
