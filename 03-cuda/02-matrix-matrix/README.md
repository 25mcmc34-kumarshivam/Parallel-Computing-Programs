# Question 2 · Matrix multiplication

**Assignment** · CUDA, `pc-questions-3.pdf`, question 2

[Repository home](../../README.md) · [CUDA index](../README.md)

## Question

Implement CUDA matrix multiplication with separate host and device memory. Measure the listed 100×100, 200×100, 1000×2000, and 5000×4000 input sizes and vary grid and block sizes.

## Solution

Each CUDA block computes an output tile. Threads load slices of both operands into shared memory, synchronize, and accumulate their output elements across the inner dimension. Out-of-range loads are zero-padded. The CPU computes direct dot products for the repeating rows and columns of the test inputs and checks every result element.

[CUDA source](../cuda_lab.cu) · This question runs in `q2()` inside the shared program.

## Build and run

Run from the repository's `03-cuda` directory on a CUDA-capable machine. These commands reproduce the full benchmark and filter this question's results.

```bash
nvcc -std=c++17 -O3 --fmad=false -arch=sm_75 cuda_lab.cu -o cuda_lab
./cuda_lab > my-timings.csv
awk -F, 'NR == 1 || $1 == "matrix-matrix"' my-timings.csv
```

In Colab, select a T4 GPU runtime and run the benchmark cell. For another GPU, adjust the target architecture to match the device.

## Recorded output

All **24 configurations** passed CPU-reference verification on a Tesla T4.

```csv
task,rows,inner,columns,grid_x,grid_y,block_x,block_y,kernel_ms,with_transfers_ms,verification
matrix-matrix,5000,4000,5000,79,157,32,32,222.894211,283.133545,OK
```

| Input dimensions | Verified configurations | Lowest median kernel time (ms) |
| --- | ---: | ---: |
| 100×100×100 | 6 | 0.015392 |
| 200×100×200 | 6 | 0.035616 |
| 1000×2000×1000 | 6 | 4.912320 |
| 5000×4000×5000 | 6 | 222.316925 |

[This question's measured CSV](timings.csv) · [Runtime evidence](../runtime.txt) · [Benchmark plots](../timings.png)

## What makes this difficult

The PDF gives the dimensions of the left operand. The runs interpret them as M×K and use K×M on the right, including 5000×4000 multiplied by 4000×5000. A smaller horizontal grid uses grid-stride tile assignment. The benchmark tests 8×8, 16×16, and 32×32 blocks.
