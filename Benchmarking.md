
# Benchmarking Guide

This document provides instructions for running the Zue benchmark suite and interpreting the results.

## Running Benchmarks

The `run_benchmarks_and_plot.sh` script is the recommended way to run the benchmarks and generate plots.

```bash
./run_benchmarks_and_plot.sh
```

This script automates the following steps:
1.  Compiles and runs the benchmark suite (`zig build bench`).
2.  Installs Python dependencies from `requirements.txt` into a `venv`.
3.  Runs `plot_benchmarks.py` to generate plots from the results.

Benchmark data is output as CSV files to `/tmp/zue_bench_results/`.
Plots are saved to the `benchmark_plots/` directory.

## Benchmark Descriptions

The suite includes several benchmarks designed to measure different aspects of the system's performance:

*   **Append Throughput**: Measures raw write performance for various record sizes. This helps determine the optimal batch size for a given workload.

*   **Random and Sequential Read Latency**: Measures the time taken to read records, either randomly or sequentially. This highlights the performance difference between predictable and unpredictable access patterns.

*   **Index Efficiency**: This is a critical benchmark for tuning. It measures read latency while varying the `bytes_per_index` configuration parameter. The results help you make an informed trade-off between read speed and index memory usage for your specific record size.

*   **Index Creation Overhead**: This benchmark isolates and measures the latency of `append` operations that trigger the creation of a new index entry versus those that do not. This shows the performance cost of the indexing process.

## Cleaning Up

To remove all benchmark data and plots, run the cleanup script:

```bash
./clean_bench.sh
```
