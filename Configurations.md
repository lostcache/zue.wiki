# Configuration

## Log Configuration

### LogConfig
Top-level log configuration.

**Fields:**
- `segment_config: SegmentConfig` - segment properties
- `initial_offset: u64` - starting offset (default: 0)

### SegmentConfig
Controls segment behavior and file sizes.

**Log File:**
- `log_file_max_size_bytes` - max `.log` file size before rotation
  - Larger: fewer files, less overhead
  - Smaller: more granular retention

**Index File:**
- `index_file_max_size_bytes` - max `.index` file size
- `bytes_per_index` - distance between index entries (critical tuning parameter)
  - Smaller (e.g., 4KB): faster reads, more memory
  - Larger (e.g., 16KB): less memory, slower reads

**Size Limits:**
- `key_max_size_bytes` - max key size
- `value_max_size_bytes` - max value size

### Example: High-Throughput Config
```zig
const config = LogConfig{
    .segment_config = SegmentConfig{
        .log_config = .{
            .log_file_max_size_bytes = 1024 * 1024 * 1024, // 1 GB
        },
        .index_config = .{
            .index_file_max_size_bytes = 5 * 1024 * 1024, // 5 MB
            .bytes_per_index = 16384, // 16 KB (sparse)
        },
    },
};
```

## Cluster Configuration

### File Format
Text-based, whitespace-tolerant. Comments start with `#`.

```
# Node definitions
node <id> <address> <port> <role>

# Replication settings
quorum <size>
timeout <ms>
max_lag <entries>
heartbeat <ms>
```

### Node Configuration
**Format:** `node <id> <address> <port> <role>`

- `id` - unique node identifier
- `address` - IP address
- `port` - TCP port
- `role` - `leader` or `follower`

**Rules:**
- Exactly one leader required
- All node IDs must be unique
- At least one node required

### Replication Configuration

**quorum <size>**
- Number of nodes that must ack writes
- Must be > node_count / 2 (majority)
- Cannot exceed total node count

**timeout <ms>**
- Follower response timeout
- Used for detecting failed followers

**max_lag <entries>**
- Max offset lag before follower marked out-of-sync
- Smaller = tighter ISR, more repairs

**heartbeat <ms>**
- Interval between leader heartbeats
- Typically 2000ms

**Additional (optional):**
- `repair_batch_size` - entries per repair batch (default: 100)
- `inline_catchup_threshold` - max entries for inline streaming (default: 10)

### Example: 3-Node Cluster
```
# Cluster configuration
node 1 127.0.0.1 9001 leader
node 2 127.0.0.1 9002 follower
node 3 127.0.0.1 9003 follower

quorum 2
timeout 5000
max_lag 100
heartbeat 2000
```

This creates:
- 1 leader, 2 followers
- Quorum of 2 (majority)
- 5-second timeout
- ISR threshold: 100 entries lag
- 2-second heartbeat interval

## Validation

Cluster config is validated on parse:
- At least one node
- Exactly one leader
- Valid quorum size (majority)
- Unique node IDs

Invalid configs are rejected with descriptive errors.