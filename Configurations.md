
# Configuration

Zue's log system can be configured to suit different workloads and performance requirements. The main configuration is done through the `LogConfig` and `SegmentConfig` structs.

## `LogConfig`

The `LogConfig` struct is the top-level configuration for the log. It contains the following fields:

*   `segment_config`: A `SegmentConfig` struct that defines the configuration for individual segments.
*   `initial_offset`: The initial offset of the log.

## `SegmentConfig`

The `SegmentConfig` struct defines the configuration for individual segments. It contains the following fields:

*   `log_config`: An `OnDiskLogConfig` struct that defines the configuration for the log file.
*   `index_config`: An `OnDiskIndexConfig` struct that defines the configuration for the index file.

### `OnDiskLogConfig`

*   `log_file_max_size_bytes`: The maximum size of the log file in bytes.
*   `key_max_size_bytes`: The maximum size of a record key in bytes.
*   `key_min_size_bytes`: The minimum size of a record key in bytes.
*   `value_max_size_bytes`: The maximum size of a record value in bytes.
*   `value_min_size_bytes`: The minimum size of a record value in bytes.

### `OnDiskIndexConfig`

*   `index_file_max_size_bytes`: The maximum size of the index file in bytes.
*   `bytes_per_index`: The number of bytes of log data between each index entry. This controls the granularity of the sparse index.

## Default Configuration

Zue provides a default configuration that is suitable for general use cases. The default values are:

*   `log_file_max_size_bytes`: 1 GB
*   `index_file_max_size_bytes`: 10 MB
*   `bytes_per_index`: 4 KB

## Example Configuration

Here is an example of how to create a custom configuration:

```zig
const log_config = LogConfig{
    .segment_config = SegmentConfig{
        .log_config = OnDiskLog.OnDiskLogConfig{
            .log_file_max_size_bytes = 512 * 1024 * 1024, // 512 MB
        },
        .index_config = LogIndex.OnDiskIndexConfig{
            .index_file_max_size_bytes = 5 * 1024 * 1024, // 5 MB
            .bytes_per_index = 8 * 1024, // 8 KB
        },
    },
    .initial_offset = 1000,
};
```
