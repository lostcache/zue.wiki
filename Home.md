
# Zue: A High-Performance Log-Structured Storage Engine

Zue is a high-performance, log-structured storage engine written in Zig. It is inspired by Apache Kafka and designed for scenarios requiring high-throughput writes and efficient reads.

## Key Features

*   **Log-Structured Design**: All writes are sequential appends, providing O(1) write performance.
*   **Segmented Log**: The log is divided into segments, allowing for efficient storage and cleanup.
*   **Sparse Indexing**: A sparse index is maintained for each segment, enabling fast lookups without storing an index entry for every record.
*   **Data Integrity**: Multi-layered CRC32 checksums at the record, index, and segment levels ensure data integrity.
*   **Configurable**: Segment size, index granularity, and other parameters are configurable to suit different workloads.
*   **Benchmarking Suite**: Includes a comprehensive benchmarking suite to measure performance and a Python script to visualize the results.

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

### Running the Benchmarks

To run the performance benchmarks, use the following command:

```bash
zig build bench
```

The benchmark results will be saved in the `/tmp/zue_bench_results/` directory.

### Plotting the Benchmark Results

To plot the benchmark results, first install the required Python dependencies:

```bash
pip3 install -r requirements.txt
```

Then, run the plotting script:

```bash
python3 plot_benchmarks.py
```

The plots will be saved in the `benchmark_plots/` directory.
