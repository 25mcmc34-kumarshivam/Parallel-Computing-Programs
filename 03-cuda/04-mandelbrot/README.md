# Question 4 · Mandelbrot set

**Assignment** · CUDA, `pc-questions-3.pdf`, question 4

[Repository home](../../README.md) · [Assignment index](../README.md)

## Question

Implement the Mandelbrot set in CUDA with separate host and device memory. Measure varying problem, grid, and block sizes.

## Status

Pending implementation and GPU testing.

## Approach to try

Map pixels to a two-dimensional CUDA launch and copy the completed image from device memory to host memory.

## What makes this difficult

Pixels have different escape iteration counts. Record the image sizes, launch dimensions, timings, and the generated image on a CUDA-capable NVIDIA GPU. This PC has Intel UHD Graphics. A CUDA-capable NVIDIA machine is needed to run the GPU code and record results.

## Run commands and output

There is no CUDA source, run command, or recorded output for this question yet.
