# Question 2 · Vector–matrix multiplication

**Assignment** · Pthreads and OpenMP, `pc-questions-2.pdf`, question 2

[Repository home](../../README.md) · [Assignment index](../README.md)

## Question

Implement vector–matrix multiplication with OpenMP for and sections, then graph timings for different sizes and thread counts.

## Solution

The product is a row vector times a matrix. Each output column can be computed independently. The for version distributes iterations across the OpenMP team. The sections version creates two explicit groups of columns.

Source code · [solution.c](solution.c)

## Build and run

Run these commands from this question's directory in Ubuntu or WSL.

```bash
gcc -std=c11 -O3 -Wall -Wextra -fopenmp solution.c -lm -o solution
export OMP_WAIT_POLICY=PASSIVE
./solution vecmat-for 512 4
./solution vecmat-sections 512 4
```

## Recorded output

Both directives give an output-vector sum of 6282348 for the 512×512 example.

```text
vecmat-for,512,4,0.003325751,6282348
vecmat-sections,512,4,0.003290788,6282348
```

The full terminal record, including the commands, is in [output.txt](output.txt).

## Performance results

[Timing and speedup data](timings.csv) · [Runtime graphs](timings.html)

Open the HTML file in a browser after cloning or downloading the repository. The CSV reports the median of three runs for each size and worker count, with speedup relative to one worker.

## What makes this difficult

The sections version has two parallel sections. A four-thread team can still have at most two threads working on those sections.
