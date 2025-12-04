# Benchmarking

## Running Benchmarks

Use the provided script to run benchmarks and generate plots:

```bash
./run_benchmarks_and_plot.sh
```

This script:
1. Compiles and runs `zig build bench`
2. Installs Python dependencies (if needed)
3. Generates plots from CSV results

**Output:**
- CSV data: `/tmp/zue_bench_results/`
- Plots: `benchmark_plots/`

## Benchmark Suite

### Append Throughput
Measures write performance across various record sizes.

**Purpose:** Determine optimal batch sizes and baseline write performance.

### Read Latency
Measures read performance for:
- Sequential reads (predictable access)
- Random reads (unpredictable access)

**Purpose:** Understand access pattern impact on latency.

### Index Efficiency
Varies `bytes_per_index` parameter to measure read latency tradeoff.

**Purpose:** Tune sparse index density for your workload:
- Dense index: faster reads, more memory
- Sparse index: slower reads, less memory

### Index Creation Overhead
Isolates append latency when index entry is created vs. not created.

**Purpose:** Measure indexing cost during writes.

## Cleanup

Remove all benchmark artifacts:

```bash
./clean_bench.sh
```

Deletes CSV data and plot files.

## Interpreting Results

**Write Performance:**
- Higher throughput = better
- Watch for degradation with large records

**Read Performance:**
- Sequential reads should be faster than random
- Larger `bytes_per_index` = slower reads

**Index Tuning:**
- Balance read speed vs. memory based on workload
- For read-heavy: smaller `bytes_per_index`
- For write-heavy: larger `bytes_per_index`