# Question 3 · Generate primes

**Assignment** · Pthreads and OpenMP, `pc-questions-2.pdf`, question 3

[Repository home](../../README.md) · [Assignment index](../README.md)

## Question

Generate prime numbers with OpenMP and graph performance for multiple input sizes and thread counts.

## Solution

Threads test different candidates by trial division and mark their results in distinct array entries. An ordered pass writes the marked numbers when an output filename is supplied.

Source code · [solution.c](solution.c)

## Build and run

Run these commands from this question's directory in Ubuntu or WSL.

```bash
gcc -std=c11 -O3 -Wall -Wextra -fopenmp solution.c -lm -o solution
export OMP_WAIT_POLICY=PASSIVE
./solution generate-primes 30 4 primes.txt
cat primes.txt
```

## Recorded output

The example writes ten primes through 30 to primes.txt. Their sum, printed on the CSV line, is 129.

```text
generate-primes,30,4,0.006165684,129
2
3
5
7
11
13
17
19
23
29
```

The full terminal record, including the commands, is in [output.txt](output.txt).

Files used or produced by the example

- [primes.txt](primes.txt)

## Performance results

[Timing and speedup data](timings.csv) · [Runtime graphs](timings.html)

Open the HTML file in a browser after cloning or downloading the repository. The CSV reports the median of three runs for each size and worker count, with speedup relative to one worker.

## What makes this difficult

Writing as candidates finish would lose numerical order. The output pass walks the marked candidates in order after the parallel loop completes.
