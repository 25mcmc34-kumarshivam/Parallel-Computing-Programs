# Question 9 · Julia set

**Assignment** · Pthreads and OpenMP, `pc-questions-2.pdf`, question 9

[Repository home](../../README.md) · [Assignment index](../README.md)

## Question

Generate a Julia set image with OpenMP and graph performance for different image dimensions and thread counts.

## Solution

Each pixel follows the Julia recurrence independently. Dynamic scheduling spreads rows across the OpenMP team. Give the program a filename to save the image as a grayscale PGM.

Source code · [solution.c](solution.c)

## Build and run

Run these commands from this question's directory in Ubuntu or WSL.

```bash
gcc -std=c11 -O3 -Wall -Wextra -fopenmp solution.c -lm -o solution
export OMP_WAIT_POLICY=PASSIVE
./solution julia 300 4 julia.pgm
```

## Recorded output

The 300×300 example writes julia.pgm and prints a pixel iteration sum of 2185011. The PNG is a browser preview of the same output.

```text
julia,300,4,0.008448426,2185011
```

The full terminal record, including the commands, is in [output.txt](output.txt).

Files used or produced by the example

- [julia.pgm](julia.pgm)
- [julia.png](julia.png)

## Performance results

[Timing and speedup data](timings.csv) · [Runtime graphs](timings.html)

Open the HTML file in a browser after cloning or downloading the repository. The CSV reports the median of three runs for each size and worker count, with speedup relative to one worker.

## What makes this difficult

Rows have different escape times. Dynamic scheduling helps balance that work, and each thread writes only the pixels in its assigned rows.
