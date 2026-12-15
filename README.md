## [AfterGPU](https://github.com/genomics-dot/aftergpu) · Why is GPU memory in use at 0%?

On an NVIDIA GB10, one process held **44,378 MiB** while utilization read **0%**. The driver reported `N/A` for total framebuffer memory.

[Check your own snapshot](https://genomics-dot.github.io/aftergpu/) or try a built-in example. Paste `nvidia-smi -q -x` output to compare process sizes with device usage. The page runs locally and can copy a summary without names, PIDs or GPU IDs.

Sharing a Linux workstation? [Run a command when a GPU is quiet](https://github.com/genomics-dot/aftergpu#try-it) or [see how four jobs took turns on a GB10](https://github.com/genomics-dot/aftergpu/blob/main/benchmarks/GB10.md).

## Other tools

### Why No Run?
Find out why a GitHub Actions workflow missed a pull request. See which changed file a filter excluded, or which event was missing. [Run the diagnostic and replay two real pull requests](https://github.com/genomics-dot/why-no-run)

### Photo Packet
Turn photos into one captioned PDF that fits an upload limit. Make a move-in report, repair request or receipt packet in your browser. [Try Photo Packet](https://genomics-dot.github.io/photo-packet/) · [Source and examples](https://github.com/genomics-dot/photo-packet)

### BuildGrowth
See which directories grew during a build, including a build that exits with an error. The single-file Python CLI runs on Linux and macOS. [BuildGrowth and the ripgrep comparison](https://github.com/genomics-dot/buildgrowth)
