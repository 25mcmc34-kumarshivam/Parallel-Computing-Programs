# Parallel Computing Programs

This repository follows the question order of the three lab assignment PDFs. Each completed question has its own source file, build and run commands, and recorded terminal output. Questions that ask for performance evaluation also include timing data and graphs.

| Assignment | Status |
| --- | --- |
| [PDF 1 · MPI and sockets](01-mpi/README.md) | 10 of 10 implemented and tested on one PC. Physical multi-node measurements are pending. |
| [PDF 2 · Pthreads and OpenMP](02-pthreads-openmp/README.md) | 10 of 10 implemented and tested locally. |
| [PDF 3 · CUDA](03-cuda/README.md) | 4 pending. CUDA benchmarks require a CUDA-capable NVIDIA GPU. |

## Run locally

On Windows, open the repository folder in PowerShell and run `wsl -d Ubuntu`. In Ubuntu, change into a question directory and follow its README. For example, to run the Pthreads question from the repository root:

```bash
cd 02-pthreads-openmp/01-pthread-sum
gcc -std=c11 -O3 -Wall -Wextra -D_POSIX_C_SOURCE=200809L -pthread solution.c -o solution
./solution 100000 4
```

Ubuntu needs GCC, the C development headers, Open MPI, and Python 3.

```bash
sudo apt install gcc libc6-dev openmpi-bin libopenmpi-dev python3
```

C programs print a CSV line with the task, input size, worker count, elapsed seconds, and a result checksum or numeric answer. For matrix multiplication the CLI and the timing CSV record all three dimensions. Original benchmark runs used three repetitions and report the median. These results came from a Core i3-1005G1 PC with 2 cores and 4 logical threads in WSL; MPI worker counts of 1, 2, and 4 are local processes.

To record a new run, append `2>&1 | tee my-run.txt` to the run command. To view a timing chart, open the question’s HTML file in a local browser.
