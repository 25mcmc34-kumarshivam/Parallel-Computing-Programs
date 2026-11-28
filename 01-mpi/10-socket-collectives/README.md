# Question 10 · MPI-style socket collectives

**Assignment** · MPI and sockets, `pc-questions.pdf`, question 10

[Repository home](../../README.md) · [Assignment index](../README.md)

## Question

Mimic Broadcast, Scatter, Gather, Scatterv, Gatherv, and Alltoall with sockets.

## Solution

A TCP server on the loopback interface acts as the coordinator. Its clients represent ranks. Broadcast forwards a shared value, Scatter routes one part to each rank, Gather collects rank values at rank 0, the v variants use variable-sized parts, and Alltoall exchanges one item per source and destination pair.

Source code · [solution.py](solution.py)

## Build and run

Run these commands from this question's directory in Ubuntu or WSL.

```bash
python3 solution.py all 4
```

## Recorded output

Output lists are in rank order. Gather and Gatherv return their combined result to rank 0. The other ranks have None for those calls.

```text
broadcast ['message from rank 0', 'message from rank 0', 'message from rank 0', 'message from rank 0']
scatter [[0, 1], [2, 3], [4, 5], [6, 7]]
gather [[0, 1, 4, 9], None, None, None]
scatterv [[0], [1, 2], [3, 4, 5], [6, 7, 8, 9]]
gatherv [[0, 1, 1, 2, 2, 2, 3, 3, 3, 3], None, None, None]
alltoall [[0, 100, 200, 300], [1, 101, 201, 301], [2, 102, 202, 302], [3, 103, 203, 303]]
```

The full terminal record, including the commands, is in [output.txt](output.txt).


## What makes this difficult

TCP delivers a byte stream, so each message needs framing. The program uses newline-delimited JSON and keeps output in rank order.
