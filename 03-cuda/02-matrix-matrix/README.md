# Question 2 · Matrix multiplication

**Assignment** · CUDA, `pc-questions-3.pdf`, question 2

[Repository home](../../README.md) · [Assignment index](../README.md)

## Question

Implement CUDA matrix multiplication with separate host and device memory. Measure the listed 100×100, 200×100, 1000×2000, and 5000×4000 input sizes and vary grid and block sizes.

## Status

Pending implementation and GPU testing.

## Approach to try

Assign output tiles to thread blocks and compare the copied-back matrix against a CPU reference. Record the actual dimensions of both input matrices.

## What makes this difficult

The 5000×4000 case makes memory use and data transfer relevant. Record kernel timing and end-to-end timing separately. This PC has Intel UHD Graphics. A CUDA-capable NVIDIA machine is needed to run the GPU code and record results.

## Run commands and output

There is no CUDA source, run command, or recorded output for this question yet.
