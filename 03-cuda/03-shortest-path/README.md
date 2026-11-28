# Question 3 · Floyd–Warshall shortest paths

**Assignment** · CUDA, `pc-questions-3.pdf`, question 3

[Repository home](../../README.md) · [CUDA index](../README.md)

## Question

Implement a CUDA shortest-path algorithm such as Dijkstra or Floyd–Warshall. Use separate host and device memory, and measure varying input, grid, and block sizes.

## Solution

Each pivot gets a separate kernel launch. Threads update distance entries independently using the previous distance buffer. The program swaps buffers after each pivot and compares the copied-back distance matrix with sequential Floyd–Warshall.

[CUDA source](../cuda_lab.cu) · This question runs in `q3()` inside the shared program.

## Build and run

Run from the repository's `03-cuda` directory on a CUDA-capable machine. These commands reproduce the full benchmark and filter this question's results.

```bash
nvcc -std=c++17 -O3 --fmad=false -arch=sm_75 cuda_lab.cu -o cuda_lab
./cuda_lab > my-timings.csv
awk -F, 'NR == 1 || $1 == "floyd-warshall"' my-timings.csv
```

In Colab, select a T4 GPU runtime and run the benchmark cell. For another GPU, adjust the target architecture to match the device.

## Recorded output

All **24 configurations** passed CPU-reference verification on a Tesla T4.

```csv
task,rows,inner,columns,grid_x,grid_y,block_x,block_y,kernel_ms,with_transfers_ms,verification
floyd-warshall,256,0,256,512,1,256,1,0.897376,1.078824,OK
```

| Input dimensions | Verified configurations | Lowest median kernel time (ms) |
| --- | ---: | ---: |
| 10×10 | 6 | 0.038912 |
| 50×50 | 6 | 0.176064 |
| 100×100 | 6 | 0.353184 |
| 256×256 | 6 | 0.897376 |

[This question's measured CSV](timings.csv) · [Runtime evidence](../runtime.txt) · [Benchmark plots](../timings.png)

## What makes this difficult

The next pivot depends on the previous phase. Launching the phases in one stream preserves their order. The kernel time covers the whole sequence, including the effects of repeated launches for small graphs.
