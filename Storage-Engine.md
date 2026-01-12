# Storage Engine

## Design Principles

1. **Append-only** - All writes are sequential appends (O(1))
2. **Segmented** - Log split into fixed-size segments for retention/cleanup
3. **Sparse indexing** - Index entries at byte intervals, not per-record
4. **Memory-mapped** - mmap for reads and writes

## Record Format

```
┌──────────┬───────────┬──────────┬─────────┬───────────┬─────────┐
│  CRC32   │ Timestamp │ Key Len  │   Key   │ Value Len │  Value  │
│  4 bytes │  8 bytes  │  4 bytes │   var   │  4 bytes  │   var   │
└──────────┴───────────┴──────────┴─────────┴───────────┴─────────┘
```

- **CRC32**: Computed over timestamp + key_len + key + value_len + value
- **Key Len**: `-1` for null key, otherwise key byte length
- **Limits**: Key ≤1KB, Value ≤64KB (configurable)

## Index Format

```
┌─────────────────┬──────────────────┐
│ Relative Offset │ File Position    │
│    4 bytes      │    4 bytes       │
└─────────────────┴──────────────────┘
```

Index entry created:
- At segment start (offset 0)
- Every N bytes (default 4096)

## Segment

Each segment contains:
- `.log` file: Serialized records
- `.index` file: Sparse index

### MmapSegment Implementation

```zig
pub const MmapSegment = struct {
    base_offset: u64,           // First offset in this segment
    next_relative_offset: u32,  // Next record position
    log_writer: MmapLogWriter,  // Memory-mapped log
    index: MmapIndex,           // Memory-mapped index
    bytes_since_last_index: u64,
    // ...
};
```

### Operations

**Append:**
1. Check if index entry needed (bytes since last ≥ threshold)
2. If yes, add index entry with current position
3. Serialize record to mmap region
4. Increment `next_relative_offset`

**Read:**
1. Calculate relative offset from absolute
2. Lookup in sparse index → nearest (offset, position)
3. Linear scan from position to target offset
4. Deserialize and return record

**Open (Recovery):**
1. Open log file via mmap
2. Delete old index, create fresh
3. Scan log from start, rebuilding index entries
4. Index rebuilt = log is source of truth

## Log (Multi-Segment)

```zig
pub const Log = struct {
    segments: std.ArrayList(Segment),
    active_segment_index: usize,
    next_offset: u64,
    // ...
};
```

### Segment Rotation

When active segment is full:
1. Create new segment with `base_offset = next_offset`
2. Append to segments list
3. Update `active_segment_index`

### Segment Lookup

Binary search on `base_offset`:
```zig
fn findSegmentForOffset(self: *Log, offset: u64) ?*Segment
```

## Configuration

```zig
pub const OnDiskLogConfig = struct {
    log_file_max_size_bytes: u64 = 1GB,
    key_max_size_bytes: u64 = 1KB,
    value_max_size_bytes: u64 = 64KB,
};

pub const OnDiskIndexConfig = struct {
    bytes_per_index: u64 = 4096,
    max_index_entries: u32 = 262144,
};
```
