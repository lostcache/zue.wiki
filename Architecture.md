# Log System Architecture

## 1. Overview

This document specifies the architecture of the Zue log storage system. The system is designed for high-throughput, sequential writes and efficient offset-based reads. It achieves this through a combination of a segmented, append-only log and a sparse in-memory index.

## 2. Core Design and Trade-offs

The design is based on the following technical decisions and trade-offs:

*   **Write Performance**: To achieve maximum write throughput, all writes are sequential appends to the active log segment. This avoids random I/O and leverages the performance characteristics of modern storage devices. The write complexity is O(1).

*   **Read Performance**: To facilitate fast reads without the overhead of indexing every record, a sparse index is used. The index maps a subset of record offsets to their physical position in the log file. 

*   **Data Integrity**: To protect against data corruption, checksums are used at multiple levels. Every record and every index entry has its own CRC32 checksum. This allows for the immediate detection of bit rot or other forms of data corruption during read operations.

*   **Trade-off: Sparse Indexing vs. Read Latency**: The sparse index significantly reduces the memory and disk footprint of the index. The trade-off is that a read operation may require scanning a small portion of the log segment (up to `bytes_per_index` bytes) after consulting the index. This is considered an acceptable trade-off for most use cases.

*   **Trade-off: CRC Calculation vs. Write Latency**: Calculating a CRC32 checksum for every write introduces a small amount of computational overhead. This is deemed a necessary trade-off for the significant benefit of guaranteed data integrity.

## 3. Component Breakdown

The system is composed of four main components:

### 3.1. Record (`record.zig`)

The `Record` is the on-disk representation of a single message. 

**On-Disk Format:**

| Field        | Data Type    | Size (bytes) |
| :----------- | :----------- | :----------- |
| CRC32        | `u32`        | 4            |
| Timestamp    | `i64`        | 8            |
| Key Length   | `i32`        | 4            |
| Key          | `[]const u8` | variable     |
| Value Length | `i32`        | 4            |
| Value        | `[]const u8` | variable     |

*   The `OnDiskLog.serialize` and `OnDiskLog.deserialize` functions handle the conversion between the in-memory `Record` struct and this on-disk format.
*   The CRC32 is calculated over the timestamp, key, and value fields.

### 3.2. Index (`log_index.zig`)

The `Index` maps a record's logical offset to its physical position in the log file.

**On-Disk Format (12 bytes per entry):**

| Field           | Data Type | Size (bytes) |
| :-------------- | :-------- | :----------- |
| relative_offset | `u32`     | 4            |
| pos             | `u32`     | 4            |
| crc32           | `u32`     | 4            |

*   `relative_offset`: The record's offset relative to the segment's base offset.
*   `pos`: The byte offset of the start of the record in the `.log` file.
*   The `OnDiskIndex.lookup` function performs a binary search on the `.index` file to find the entry with the largest `relative_offset` that is less than or equal to the target offset.

### 3.3. Segment (`segment.zig`)

A `Segment` manages a pair of files: a `.log` file for records and a `.index` file for the sparse index. 

*   **Responsibilities**:
    *   **`append(record)`**: Writes the serialized record to the `.log` file. If `bytes_since_last_index` exceeds the configured `bytes_per_index`, it also appends a new entry to the `.index` file.
    *   **`read(offset)`**: Uses `OnDiskIndex.lookup` to find the nearest index entry, seeks to that position in the `.log` file, and scans forward to find the desired record.
    *   Owns the file handles for the `.log` and `.index` files.

### 3.4. Log (`log.zig`)

The `Log` is the top-level public API. It manages a collection of `Segment`s.

*   **Responsibilities**:
    *   Maintains an `ArrayList(Segment)` sorted by base offset.
    *   Routes `append` and `read` requests to the appropriate segment.
    *   Handles segment rotation: when the active segment becomes full (either the log or index file reaches its capacity), a new segment is created with a base offset equal to the next logical offset.

## 4. Future Work

The current architecture is designed to support the following future enhancements:

*   **Log Compaction**: A background process will be added to create new segments containing only the latest value for each key, reclaiming space from old records.
*   **Replication**: The segment files can be easily replicated to follower nodes. A leader-follower replication scheme will be implemented for high availability.
*   **Memory-Mapped I/O**: For performance-critical applications, the `.index` files can be memory-mapped to reduce read latency.