# Parallel Computing Programs

Solutions and recorded runs for three parallel computing lab assignments. The question numbers below follow the PDFs. Each completed question links to its source, exact run commands, and the output from a real run.

| Assignment | Progress |
| --- | --- |
| [MPI and sockets](01-mpi/README.md) | 10 programs tested locally. Physical multi-node measurements are pending. |
| [Pthreads and OpenMP](02-pthreads-openmp/README.md) | All 10 programs tested locally. |
| [CUDA](03-cuda/README.md) | All 4 programs tested on a Colab Tesla T4. |

## Run evidence

[All 24 questions and their run records](RUNS.md) · [CUDA runtime record](03-cuda/runtime.txt)

## Find a question

### [MPI and sockets](01-mpi/README.md)

Assignment file · `pc-questions.pdf`

1. [Bucket sorting](01-mpi/01-bucket-sort/README.md)
2. [Parallel search](01-mpi/02-search/README.md)
3. [Vector–matrix multiplication](01-mpi/03-vector-matrix/README.md)
4. [Matrix multiplication](01-mpi/04-matrix-matrix/README.md)
5. [Shortest paths](01-mpi/05-shortest-path/README.md)
6. [3-SAT with cyclic allocation](01-mpi/06-3-sat/README.md)
7. [Mandelbrot set](01-mpi/07-mandelbrot/README.md)
8. [Shift an image right](01-mpi/08-image-shift/README.md)
9. [Monte Carlo integration](01-mpi/09-monte-carlo-integral/README.md)
10. [MPI-style socket collectives](01-mpi/10-socket-collectives/README.md)

### [Pthreads and OpenMP](02-pthreads-openmp/README.md)

Assignment file · `pc-questions-2.pdf`

1. [Shared sum with Pthreads](02-pthreads-openmp/01-pthread-sum/README.md)
2. [Vector–matrix multiplication](02-pthreads-openmp/02-vector-matrix/README.md)
3. [Generate primes](02-pthreads-openmp/03-generate-primes/README.md)
4. [Prefix sum](02-pthreads-openmp/04-prefix-sum/README.md)
5. [Calculate π](02-pthreads-openmp/05-calculate-pi/README.md)
6. [Dijkstra shortest paths](02-pthreads-openmp/06-dijkstra/README.md)
7. [Fast Fourier transform](02-pthreads-openmp/07-fft/README.md)
8. [Jacobi iteration](02-pthreads-openmp/08-jacobi/README.md)
9. [Julia set](02-pthreads-openmp/09-julia/README.md)
10. [Count primes](02-pthreads-openmp/10-count-primes/README.md)

### [CUDA](03-cuda/README.md)

Assignment file · `pc-questions-3.pdf`

1. [Vector–matrix multiplication](03-cuda/01-vector-matrix/README.md)
2. [Matrix multiplication](03-cuda/02-matrix-matrix/README.md)
3. [Shortest paths](03-cuda/03-shortest-path/README.md)
4. [Mandelbrot set](03-cuda/04-mandelbrot/README.md)

## Run a program on Windows

Open the repository folder in PowerShell and start Ubuntu.

```powershell
wsl -d Ubuntu
```

If the development packages are missing, install them in Ubuntu.

```bash
sudo apt update
sudo apt install gcc libc6-dev openmpi-bin libopenmpi-dev python3
```

From the repository root, open the relevant question directory. For example, to build and run the first Pthreads question and save a new terminal log:

```bash
cd 02-pthreads-openmp/01-pthread-sum
gcc -std=c11 -O3 -Wall -Wextra -D_POSIX_C_SOURCE=200809L -pthread solution.c -o solution
./solution 100000 4 2>&1 | tee my-run.txt
```

## Where the results are saved

- `output.txt` in each completed question contains the commands and terminal output from the example run. Most C programs print the task, input size, worker count, elapsed seconds, and the result or checksum.
- `timings.csv` contains the median of three runs for each tested size and worker count. `timings.html` shows the same timings as graphs. Open it in a local browser.
- Image and prime-list outputs are linked on their question pages. Programs write these files to the current directory when run with the documented output filename.

## Setup and measurement notes

The Windows compiler on the test PC was missing the Pthreads development library, so the programs were built and run in Ubuntu under WSL. The PC has a Core i3-1005G1 with two physical cores and four logical threads. The MPI figures measure 1, 2, and 4 ranks on that one machine. CUDA ran separately on a Colab Tesla T4. All 84 launch configurations passed CPU-reference checks.
