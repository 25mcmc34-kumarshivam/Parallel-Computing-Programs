# Question 1 · Vector–matrix multiplication

**Assignment** · CUDA, `pc-questions-3.pdf`, question 1

[Repository home](../../README.md) · [Assignment index](../README.md)

## Question

Implement a CUDA vector–matrix product with separate host and device memory. Measure varying input sizes, grid sizes, and block sizes.

## Status

Pending implementation and GPU testing.

## Approach to try

Assign output columns to CUDA threads, copy inputs from host to device, and copy the output vector back for a CPU-reference comparison.

## What makes this difficult

Benchmarking needs a CUDA-capable NVIDIA GPU. Vary the block size and grid size and record the launch dimensions and elapsed time for each input. This PC has Intel UHD Graphics. A CUDA-capable NVIDIA machine is needed to run the GPU code and record results.

## Run commands and output

There is no CUDA source, run command, or recorded output for this question yet.
