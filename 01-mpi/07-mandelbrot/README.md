# Question 7 · Mandelbrot set

**Assignment** · MPI and sockets, `pc-questions.pdf`, question 7

[Repository home](../../README.md) · [Assignment index](../README.md)

## Question

Implement static and dynamic MPI task allocation for the Mandelbrot set and present graphical results. The recorded matrix of cases includes the listed sizes 10, 50, and 100, interpreted as pixels per side.

## Solution

Each pixel is evaluated by iterating the complex recurrence until it escapes or reaches the iteration limit. Static mode divides pixels into fixed ranges. Dynamic mode sends a new chunk to a worker when it finishes the previous one.

Source code · [solution.c](solution.c)

## Build and run

Run these commands from this question's directory in Ubuntu or WSL.

```bash
mpicc -std=c11 -O3 -Wall -Wextra solution.c -lm -o solution
mpirun --oversubscribe -np 4 ./solution mandelbrot-static 350 mandelbrot-static.pgm
mpirun --oversubscribe -np 4 ./solution mandelbrot-dynamic 350 mandelbrot-dynamic.pgm
```

## Recorded output

Both 350×350 runs have a pixel iteration sum of 6415632. The PGM files contain the images written by the program, and the PNG is the browser preview.

```text
mandelbrot-static,350,4,0.090919343,6415632
mandelbrot-dynamic,350,4,0.222279409,6415632
```

The full terminal record, including the commands, is in [output.txt](output.txt).

Files used or produced by the example

- [mandelbrot-dynamic.pgm](mandelbrot-dynamic.pgm)
- [mandelbrot-static.pgm](mandelbrot-static.pgm)
- [mandelbrot.png](mandelbrot.png)

## Performance results

[Timing and speedup data](timings.csv) · [Runtime graphs](timings.html)

Open the HTML file in a browser after cloning or downloading the repository. The CSV reports the median of three runs for each size and worker count, with speedup relative to one worker.

These runs use 1, 2, and 4 MPI processes on one PC. Physical cluster measurements remain pending.

## What makes this difficult

Some pixels require many more iterations than others. Dynamic scheduling can balance that work, but exchanging chunks adds messages. The recorded test confirmed that both PGM files have identical pixels.
