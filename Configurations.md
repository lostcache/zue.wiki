# Configuration Guide

This document explains how to configure the Zue log system. The primary configuration is done via the `LogConfig` and `SegmentConfig` structs in `src/log/log.zig`.

## `LogConfig`

This is the top-level configuration struct.

*   `segment_config: SegmentConfig`: Defines the configuration for all segments created by this log.
*   `initial_offset: u64`: Sets the starting offset for the very first segment. Defaults to `0`.

## `SegmentConfig`

This struct configures the properties of individual segments.

### `log_config: OnDiskLogConfig`

*   `log_file_max_size_bytes: u64`: The maximum size of a segment's `.log` file. When this size is reached, the segment is rolled over. 
    *   **Implications**: A larger size results in fewer, larger segment files, which can reduce file management overhead. A smaller size allows for more granular data retention and faster cleanup, but may result in a larger number of open file handles.

*   `key_max_size_bytes: u64`, `value_max_size_bytes: u64`: These set hard limits on the size of record keys and values. Writes exceeding these limits will fail.

### `index_config: OnDiskIndexConfig`

*   `index_file_max_size_bytes: u64`: The maximum size of a segment's `.index` file. This, along with the 12-byte size of each index entry, determines the maximum number of index entries per segment.

*   `bytes_per_index: u64`: This is the most critical parameter for tuning read performance versus memory/disk usage.
    *   **Description**: It controls the density of the sparse index. An index entry is created approximately every `bytes_per_index` bytes written to the log.
    *   **Implications**:
        *   A **smaller value** (e.g., `4096`) creates a more dense index. This increases the size of the `.index` file and memory usage, but reduces read latency because the system needs to scan less data to find a record.
        *   A **larger value** (e.g., `16384`) creates a more sparse index. This reduces the size of the `.index` file and memory usage, but increases read latency because the system may need to scan more data on average.

## Example Configuration

This example configures the log for a high-throughput scenario with small records, where read latency is less critical than minimizing index size.

```zig
const log_config = LogConfig{
    .segment_config = SegmentConfig{
        .log_config = OnDiskLog.OnDiskLogConfig{
            .log_file_max_size_bytes = 1024 * 1024 * 1024, // 1 GB segments
        },
        .index_config = LogIndex.OnDiskIndexConfig{
            .index_file_max_size_bytes = 5 * 1024 * 1024, // 5 MB index
            .bytes_per_index = 16384, // 16 KB between index entries
        },
    },
};
```