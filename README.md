# cuda-async-pipelining-sobel-filtering
CUDA C++ implementations of asynchronous multi-stream vector addition with pinned memory and 2D Sobel edge detection using shared memory halo tiling.
# CUDA Asynchronous Pipelining & 2D Shared Memory Halo Tiling

This repository contains CUDA C++ implementations demonstrating two core GPU optimization techniques: **asynchronous stream pipelining** with page-locked (pinned) memory, and **2D shared memory tiling with halo regions** for stencil-based image filtering.

---

## Repository Structure

```text
.
├── task1.cu           # Asynchronous 4-stream vector addition benchmark
├── task2.cu           # 2D Sobel edge detector using 18x18 shared memory tiles
├── pdc1.ipynb         # Google Colab notebook for compiling, running, and visualizing outputs
└── README.md
