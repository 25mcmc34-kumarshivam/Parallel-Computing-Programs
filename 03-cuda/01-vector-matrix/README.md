# Question 1 · Vector–matrix multiplication

**Assignment** · CUDA, `pc-questions-3.pdf`, question 1

[Repository home](../../README.md) · [CUDA index](../README.md)

## Question

Implement a CUDA vector–matrix product with separate host and device memory. Measure varying input sizes, grid sizes, and block sizes.

## Solution

The input vector and matrix are allocated on the host and copied to separate device buffers. The kernel computes one output column per thread and uses a grid-stride loop. The output is copied back and compared element by element with direct CPU dot products.

[CUDA source](../cuda_lab.cu) · This question runs in `q1()` inside the shared program.

## Build and run

Run from the repository's `03-cuda` directory on a CUDA-capable machine. These commands reproduce the full benchmark and filter this question's results.

```bash
nvcc -std=c++17 -O3 --fmad=false -arch=sm_75 cuda_lab.cu -o cuda_lab
./cuda_lab > my-timings.csv
awk -F, 'NR == 1 || $1 == "vector-matrix"' my-timings.csv
```

In Colab, select a T4 GPU runtime and run the benchmark cell. For another GPU, adjust the target architecture to match the device.

## Recorded output

All **18 configurations** passed CPU-reference verification on a Tesla T4.

```csv
task,rows,inner,columns,grid_x,grid_y,block_x,block_y,kernel_ms,with_transfers_ms,verification
vector-matrix,4096,0,4096,32,1,256,1,0.324992,14.327963,OK
```

| Input dimensions | Verified configurations | Lowest median kernel time (ms) |
| --- | ---: | ---: |
| 100×100 | 6 | 0.010240 |
| 1000×1000 | 6 | 0.055968 |
| 4096×4096 | 6 | 0.294304 |

[This question's measured CSV](timings.csv) · [Runtime evidence](../runtime.txt) · [Benchmark plots](../timings.png)

## What makes this difficult

Threads working on adjacent columns read adjacent matrix entries in each row. The two grid sizes for each block size test extra blocks beyond those needed to cover the columns. Wall time includes copying the input matrix.
