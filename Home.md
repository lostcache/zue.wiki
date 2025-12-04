# Zue

Zue is a distributed, replicated log storage system written in Zig. It provides high write throughput, tunable read performance, and strong consistency through quorum-based replication.

## Key Features

*   **High Write Throughput**: Sequential append-only writes with O(1) complexity
*   **Memory-Mapped I/O**: Uses mmap for optimized disk access
*   **Distributed Replication**: Leader-follower replication with quorum-based commits
*   **Data Integrity**: CRC32 checksums on records and index entries
*   **Tunable Performance**: Configurable sparse indexing to balance read latency and memory usage
*   **Event-Driven Architecture**: Poll-based event loop for handling multiple concurrent connections

## Architecture

*   **Log-Structured Storage**: Sequential writes to segmented log files
*   **Sparse Indexing**: Configurable index density for memory/speed tradeoffs
*   **Segmentation**: Log divided into segments with independent `.log` and `.index` files
*   **Replication**: Raft-style quorum replication with ISR (In-Sync Replica) tracking
*   **Network Protocol**: Binary protocol with length-prefixed messages

See [Architecture](Architecture.md) for technical details.

## Getting Started

### Prerequisites

*   Zig 0.15.1 or later
*   Python 3.7+ (for benchmark visualization)

### Build and Test

```bash
# Run all tests
zig build test --summary all

# Run integration tests
zig build integration-test

# Run replication tests
zig build replication-test
```

### Run Benchmarks

```bash
./run_benchmarks_and_plot.sh
```

Results are written to `/tmp/zue_bench_results/` with plots in `benchmark_plots/`.

Clean up:
```bash
./clean_bench.sh
```

## Configuration

See [Configurations](Configurations.md) for log and cluster configuration options.

## Documentation

*   [Architecture](Architecture.md) - System design and components
*   [Network Layer](Network-Layer-Arch.md) - Protocol and networking details
*   [Configurations](Configurations.md) - Configuration reference
*   [Benchmarking](Benchmarking.md) - Performance testing guide
