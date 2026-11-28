# Run evidence

All 24 programs have recorded runs. MPI uses one PC with multiple processes. Physical multi-node MPI measurements are pending.

## MPI and sockets

| Question and instructions | Source | Run evidence |
| --- | --- | --- |
| [Question 1 · Bucket sorting](01-mpi/01-bucket-sort/README.md) | [Source](01-mpi/01-bucket-sort/solution.c) | [Terminal output](01-mpi/01-bucket-sort/output.txt) · [Timing CSV](01-mpi/01-bucket-sort/timings.csv) |
| [Question 2 · Parallel search](01-mpi/02-search/README.md) | [Source](01-mpi/02-search/solution.c) | [Terminal output](01-mpi/02-search/output.txt) · [Timing CSV](01-mpi/02-search/timings.csv) |
| [Question 3 · Vector–matrix multiplication](01-mpi/03-vector-matrix/README.md) | [Source](01-mpi/03-vector-matrix/solution.c) | [Terminal output](01-mpi/03-vector-matrix/output.txt) · [Timing CSV](01-mpi/03-vector-matrix/timings.csv) |
| [Question 4 · Matrix multiplication](01-mpi/04-matrix-matrix/README.md) | [Source](01-mpi/04-matrix-matrix/solution.c) | [Terminal output](01-mpi/04-matrix-matrix/output.txt) · [Timing CSV](01-mpi/04-matrix-matrix/timings.csv) |
| [Question 5 · Shortest paths](01-mpi/05-shortest-path/README.md) | [Source](01-mpi/05-shortest-path/solution.c) | [Terminal output](01-mpi/05-shortest-path/output.txt) · [Timing CSV](01-mpi/05-shortest-path/timings.csv) |
| [Question 6 · 3-SAT with cyclic allocation](01-mpi/06-3-sat/README.md) | [Source](01-mpi/06-3-sat/solution.c) | [Terminal output](01-mpi/06-3-sat/output.txt) · [Timing CSV](01-mpi/06-3-sat/timings.csv) |
| [Question 7 · Mandelbrot set](01-mpi/07-mandelbrot/README.md) | [Source](01-mpi/07-mandelbrot/solution.c) | [Terminal output](01-mpi/07-mandelbrot/output.txt) · [Timing CSV](01-mpi/07-mandelbrot/timings.csv) |
| [Question 8 · Shift an image right](01-mpi/08-image-shift/README.md) | [Source](01-mpi/08-image-shift/solution.c) | [Terminal output](01-mpi/08-image-shift/output.txt) |
| [Question 9 · Monte Carlo integration](01-mpi/09-monte-carlo-integral/README.md) | [Source](01-mpi/09-monte-carlo-integral/solution.c) | [Terminal output](01-mpi/09-monte-carlo-integral/output.txt) · [Timing CSV](01-mpi/09-monte-carlo-integral/timings.csv) |
| [Question 10 · MPI-style socket collectives](01-mpi/10-socket-collectives/README.md) | [Source](01-mpi/10-socket-collectives/solution.py) | [Terminal output](01-mpi/10-socket-collectives/output.txt) |

## Pthreads and OpenMP

| Question and instructions | Source | Run evidence |
| --- | --- | --- |
| [Question 1 · Shared sum with Pthreads](02-pthreads-openmp/01-pthread-sum/README.md) | [Source](02-pthreads-openmp/01-pthread-sum/solution.c) | [Terminal output](02-pthreads-openmp/01-pthread-sum/output.txt) · [Timing CSV](02-pthreads-openmp/01-pthread-sum/timings.csv) |
| [Question 2 · Vector–matrix multiplication](02-pthreads-openmp/02-vector-matrix/README.md) | [Source](02-pthreads-openmp/02-vector-matrix/solution.c) | [Terminal output](02-pthreads-openmp/02-vector-matrix/output.txt) · [Timing CSV](02-pthreads-openmp/02-vector-matrix/timings.csv) |
| [Question 3 · Generate primes](02-pthreads-openmp/03-generate-primes/README.md) | [Source](02-pthreads-openmp/03-generate-primes/solution.c) | [Terminal output](02-pthreads-openmp/03-generate-primes/output.txt) · [Timing CSV](02-pthreads-openmp/03-generate-primes/timings.csv) |
| [Question 4 · Prefix sum](02-pthreads-openmp/04-prefix-sum/README.md) | [Source](02-pthreads-openmp/04-prefix-sum/solution.c) | [Terminal output](02-pthreads-openmp/04-prefix-sum/output.txt) · [Timing CSV](02-pthreads-openmp/04-prefix-sum/timings.csv) |
| [Question 5 · Calculate π](02-pthreads-openmp/05-calculate-pi/README.md) | [Source](02-pthreads-openmp/05-calculate-pi/solution.c) | [Terminal output](02-pthreads-openmp/05-calculate-pi/output.txt) · [Timing CSV](02-pthreads-openmp/05-calculate-pi/timings.csv) |
| [Question 6 · Dijkstra shortest paths](02-pthreads-openmp/06-dijkstra/README.md) | [Source](02-pthreads-openmp/06-dijkstra/solution.c) | [Terminal output](02-pthreads-openmp/06-dijkstra/output.txt) · [Timing CSV](02-pthreads-openmp/06-dijkstra/timings.csv) |
| [Question 7 · Fast Fourier transform](02-pthreads-openmp/07-fft/README.md) | [Source](02-pthreads-openmp/07-fft/solution.c) | [Terminal output](02-pthreads-openmp/07-fft/output.txt) · [Timing CSV](02-pthreads-openmp/07-fft/timings.csv) |
| [Question 8 · Jacobi iteration](02-pthreads-openmp/08-jacobi/README.md) | [Source](02-pthreads-openmp/08-jacobi/solution.c) | [Terminal output](02-pthreads-openmp/08-jacobi/output.txt) · [Timing CSV](02-pthreads-openmp/08-jacobi/timings.csv) |
| [Question 9 · Julia set](02-pthreads-openmp/09-julia/README.md) | [Source](02-pthreads-openmp/09-julia/solution.c) | [Terminal output](02-pthreads-openmp/09-julia/output.txt) · [Timing CSV](02-pthreads-openmp/09-julia/timings.csv) |
| [Question 10 · Count primes](02-pthreads-openmp/10-count-primes/README.md) | [Source](02-pthreads-openmp/10-count-primes/solution.c) | [Terminal output](02-pthreads-openmp/10-count-primes/output.txt) · [Timing CSV](02-pthreads-openmp/10-count-primes/timings.csv) |

## CUDA on Tesla T4

| Question and instructions | Source | Run evidence |
| --- | --- | --- |
| [Question 1 · Vector–matrix multiplication](03-cuda/01-vector-matrix/README.md) | [Source](03-cuda/cuda_lab.cu) | [Measured CSV](03-cuda/01-vector-matrix/timings.csv) |
| [Question 2 · Matrix multiplication](03-cuda/02-matrix-matrix/README.md) | [Source](03-cuda/cuda_lab.cu) | [Measured CSV](03-cuda/02-matrix-matrix/timings.csv) |
| [Question 3 · Floyd–Warshall shortest paths](03-cuda/03-shortest-path/README.md) | [Source](03-cuda/cuda_lab.cu) | [Measured CSV](03-cuda/03-shortest-path/timings.csv) |
| [Question 4 · Mandelbrot set](03-cuda/04-mandelbrot/README.md) | [Source](03-cuda/cuda_lab.cu) | [Measured CSV](03-cuda/04-mandelbrot/timings.csv) |

[CUDA hardware, compiler, verification counts, and artifact hashes](03-cuda/runtime.txt)
