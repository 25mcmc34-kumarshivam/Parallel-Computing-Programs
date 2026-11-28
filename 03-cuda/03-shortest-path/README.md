# Question 3 · Shortest paths

**Assignment** · CUDA, `pc-questions-3.pdf`, question 3

[Repository home](../../README.md) · [Assignment index](../README.md)

## Question

Implement a CUDA shortest-path algorithm such as Dijkstra or Floyd–Warshall. Use separate host and device memory, and measure varying input, grid, and block sizes.

## Status

Pending implementation and GPU testing.

## Approach to try

Use a phased parallel shortest-path algorithm such as Floyd–Warshall, with each phase using the same pivot. Compare the resulting distances against a sequential implementation.

## What makes this difficult

The pivot phases depend on one another. Measure valid grid and block configurations on a CUDA-capable NVIDIA GPU. This PC has Intel UHD Graphics. A CUDA-capable NVIDIA machine is needed to run the GPU code and record results.

## Run commands and output

There is no CUDA source, run command, or recorded output for this question yet.
