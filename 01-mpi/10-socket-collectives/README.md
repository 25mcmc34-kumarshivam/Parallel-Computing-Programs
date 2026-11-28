# MPI-style socket collectives

## Question

Mimic Broadcast, Scatter, Gather, Scatterv, Gatherv, and Alltoall with sockets.

## Solution

A loopback TCP server coordinates one client per simulated rank. It forwards a common value, routes chunks, concatenates inputs, or transposes the per-rank lists according to the collective.

## Build and run

Run from this question's directory in Ubuntu or WSL.

```bash
python3 solution.py all 4
```

## Recorded output

The listed entries are ordered by rank. In Gather and Gatherv, only rank 0 receives the combined result.

[Terminal output](output.txt)
