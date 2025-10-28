
# Zue Storage Engine

Zue is a log-structured storage engine written in Zig, designed for high write throughput and configurable read latency. 

## Project Goals

*   **High Write Throughput**: Achieve O(1) write performance by using a sequential, append-only log structure.
*   **Data Integrity**: Prevent data loss and corruption through multi-layered CRC32 checksums.
*   **Tunable Read Performance**: Allow users to balance read latency and memory usage via a configurable sparse index.
*   **Operational Simplicity**: The segmented log design simplifies data retention and cleanup.

## Core Concepts

*   **Log-Structured Design**: All data is written sequentially to a log file, which is optimal for most storage hardware.
*   **Segmented Log**: The log is partitioned into segments, each with its own log and index file. This allows for efficient, file-level cleanup.
*   **Sparse Indexing**: Instead of indexing every record, an index entry is created at configurable intervals. This minimizes the index's memory and disk footprint.

For a detailed technical breakdown, see the [Log System Architecture](wiki/Log-System-Architecture.md).

## Getting Started

### Prerequisites

*   Zig 0.15.1 or later
*   Python 3.7+ (for benchmarking plots)

### Building and Testing

To build the project and run all unit tests:

```bash
zig build test --summary all
```

## Benchmarking

A convenience script is provided to run the benchmarks and generate plots:

```bash
./run_benchmarks_and_plot.sh
```

This script runs the `zig build bench` command, installs Python dependencies, and executes the `plot_benchmarks.py` script. Benchmark data is stored in `/tmp/zue_bench_results/`, and plots are in `benchmark_plots/`.

To clean up the benchmark artifacts:

```bash
./clean_bench.sh
```
