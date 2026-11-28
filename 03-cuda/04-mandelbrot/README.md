# Question 4 · Mandelbrot set

**Assignment** · CUDA, `pc-questions-3.pdf`, question 4

[Repository home](../../README.md) · [CUDA index](../README.md)

## Question

Implement the Mandelbrot set in CUDA with separate host and device memory. Measure varying problem, grid, and block sizes.

## Solution

Threads map a one-dimensional pixel index to image coordinates and compute escape iteration counts with a grid-stride loop. The samples are generated from pixel coordinates on the GPU. The complete image is copied back and checked pixel by pixel against the CPU.

[CUDA source](../cuda_lab.cu) · This question runs in `q4()` inside the shared program.

## Build and run

Run from the repository's `03-cuda` directory on a CUDA-capable machine. These commands reproduce the full benchmark and filter this question's results.

```bash
nvcc -std=c++17 -O3 --fmad=false -arch=sm_75 cuda_lab.cu -o cuda_lab
./cuda_lab > my-timings.csv
awk -F, 'NR == 1 || $1 == "mandelbrot"' my-timings.csv
```

In Colab, select a T4 GPU runtime and run the benchmark cell. For another GPU, adjust the target architecture to match the device.

## Recorded output

All **18 configurations** passed CPU-reference verification on a Tesla T4.

```csv
task,rows,inner,columns,grid_x,grid_y,block_x,block_y,kernel_ms,with_transfers_ms,verification
mandelbrot,1024,0,1024,2048,1,256,1,6.008704,6.309657,OK
```

| Input dimensions | Verified configurations | Lowest median kernel time (ms) |
| --- | ---: | ---: |
| 256×256 | 6 | 0.529280 |
| 512×512 | 6 | 1.652032 |
| 1024×1024 | 6 | 5.720320 |

[This question's measured CSV](timings.csv) · [Runtime evidence](../runtime.txt) · [Benchmark plots](../timings.png)

[PGM output](mandelbrot.pgm) · [PNG preview](mandelbrot.png)

![1024×1024 Mandelbrot image](mandelbrot.png)

## What makes this difficult

Pixels escape after different numbers of iterations. Threads may take different paths within the same warp. Floating-point contraction is disabled so the CPU and GPU pixel checks use matching arithmetic.
