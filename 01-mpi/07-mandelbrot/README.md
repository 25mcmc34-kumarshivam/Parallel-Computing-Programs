# Mandelbrot set

## Question

Implement static and dynamic MPI task allocation for the Mandelbrot set and present graphical results. The recorded matrix of cases includes the listed sizes 10, 50, and 100, interpreted as pixels per side.

## Solution

Static mode assigns contiguous pixels to ranks. Dynamic mode sends another chunk whenever a worker finishes. Both modes write the same PGM when given an output path. The size is the number of pixels per side.

## Build and run

Run from this question's directory in Ubuntu or WSL.

```bash
mpicc -std=c11 -O3 -Wall -Wextra solution.c -lm -o solution
mpirun --oversubscribe -np 4 ./solution mandelbrot-static 350 mandelbrot-static.pgm
mpirun --oversubscribe -np 4 ./solution mandelbrot-dynamic 350 mandelbrot-dynamic.pgm
```

## Recorded output

The final field is the sum of pixel iteration counts. Both allocation variants produce the same image.

[Terminal output](output.txt) · [Timing and speedup data](timings.csv) · [Runtime graphs](timings.html) (open locally in a browser)

Timings are the median of three runs for each tested input and worker count. MPI workers are processes on one PC.

[mandelbrot-static.pgm](mandelbrot-static.pgm) · [mandelbrot-dynamic.pgm](mandelbrot-dynamic.pgm) · [mandelbrot.png](mandelbrot.png)
