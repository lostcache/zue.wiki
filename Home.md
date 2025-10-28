# Zue: A High-Performance Log-Structured Storage Engine

Zue is a high-performance, log-structured storage engine written in Zig. It is inspired by Apache Kafka and designed for scenarios requiring high-throughput writes and efficient reads.

## Key Features

*   **Log-Structured Design**: All writes are sequential appends, providing O(1) write performance.
*   **Segmented Log**: The log is divided into segments, allowing for efficient storage and cleanup.
*   **Sparse Indexing**: A sparse index is maintained for each segment, enabling fast lookups without storing an index entry for every record.
*   **Data Integrity**: Multi-layered CRC32 checksums at the record, index, and segment levels ensure data integrity.
*   **Configurable**: Segment size, index granularity, and other parameters are configurable to suit different workloads.
*   **Benchmarking Suite**: Includes a comprehensive benchmarking suite to measure performance and a Python script to visualize the results.

## Project Structure

The project is organized into the following main components:

*   `src/log/log.zig`: The top-level module that manages the entire log, including segment rotation and offset management.
*   `src/log/segment.zig`: Manages individual log segments, each consisting of a `.log` file for data and a `.index` file for the sparse index.
*   `src/log/log_index.zig`: Implements the sparse index for fast lookups within a segment.
*   `src/log/record.zig`: Defines the record format and handles serialization/deserialization with CRC32 validation.
*   `src/bench.zig`: The benchmarking suite for performance testing.
*   `plot_benchmarks.py`: A Python script for plotting the benchmark results.

## Getting Started

### Prerequisites

*   Zig 0.15.1 or later
*   Python 3.7+
*   Pandas, Matplotlib, Seaborn, and Numpy Python libraries

### Building and Testing

To build the project and run the tests, use the following command:

```bash
zig build test --summary all
```

## Benchmarking

Zue includes a comprehensive benchmarking suite. A convenience script is provided to run the benchmarks and generate the plots in one step:

```bash
./run_benchmarks_and_plot.sh
```

This will save the benchmark data to `/tmp/zue_bench_results/` and the plots to the `benchmark_plots/` directory.

To remove the generated benchmark data and plots, you can use the `clean_bench.sh` script:

```bash
./clean_bench.sh
```