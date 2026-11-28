# CUDA

Source assignment · `pc-questions-3.pdf`

[Repository home](../README.md) · [Colab notebook](https://colab.research.google.com/drive/1E8-SkF2fSDvxDRSHx2v03XSKwbAWmDw1)

All four questions ran on a Colab Tesla T4 with CUDA 13.0. All 84 launch configurations passed CPU-reference checks.

| Question | Verified configurations | Recorded data |
| --- | ---: | --- |
| [Q1 · Vector–matrix multiplication](01-vector-matrix/README.md) | 18 | [CSV](01-vector-matrix/timings.csv) |
| [Q2 · Matrix multiplication](02-matrix-matrix/README.md) | 24 | [CSV](02-matrix-matrix/timings.csv) |
| [Q3 · Floyd–Warshall shortest paths](03-shortest-path/README.md) | 24 | [CSV](03-shortest-path/timings.csv) |
| [Q4 · Mandelbrot set](04-mandelbrot/README.md) | 18 | [CSV](04-mandelbrot/timings.csv) |

## Reproduce the run

From this directory on a CUDA machine:

```bash
nvidia-smi
nvcc --version
nvcc -std=c++17 -O3 --fmad=false -arch=sm_75 cuda_lab.cu -o cuda_lab
./cuda_lab > my-timings.csv
```

[Source](cuda_lab.cu) · [Original T4 timing CSV](timings.csv) · [Runtime record and artifact checksums](runtime.txt) · [Timing plots](timings.png)

The benchmark runs one warmup and records medians of three iterations. CUDA events measure the GPU kernel or sequence of kernels. Wall time also includes transfers between host and device and excludes allocation and CPU verification. In Mandelbrot the coordinates come from the pixel index, so only the finished image is transferred. The program writes `mandelbrot.pgm` to the run directory.
