# Architecture

## Overview

Zue is a distributed, replicated log storage system. The architecture combines high-throughput sequential writes with tunable read performance and strong consistency through quorum-based replication.

## Core Design Principles

*   **Sequential Writes**: All writes append to the active log segment, achieving O(1) write complexity and maximizing disk throughput
*   **Memory-Mapped I/O**: Uses mmap syscalls for log and index files to reduce system call overhead
*   **Sparse Indexing**: Configurable index density balances memory usage against read latency
*   **Data Integrity**: CRC32 checksums on all records and index entries detect corruption
*   **Distributed Replication**: Raft-style replication with quorum commits ensures consistency and availability

## Storage Components

### Record
The atomic unit of data storage. Each record has optional key and required value fields.

**On-Disk Format:**
- CRC32 (4 bytes)
- Timestamp (8 bytes)
- Key length (4 bytes)
- Key (variable)
- Value length (4 bytes)
- Value (variable)

CRC32 covers timestamp, key, and value.

### Index
Maps logical offsets to physical file positions using a sparse index.

**Index Entry (12 bytes):**
- `relative_offset` (4 bytes) - offset relative to segment base
- `pos` (4 bytes) - byte position in log file
- `crc32` (4 bytes) - entry checksum

Binary search finds nearest index entry; linear scan from there finds target record.

### Segment
Manages paired `.log` and `.index` files using memory-mapped I/O.

**Operations:**
- `append()` - writes record to mmap'd log, creates index entry every `bytes_per_index` bytes
- `read()` - binary search index, linear scan log to find record
- `open()` - rebuilds index by scanning log if index is corrupted or missing

### Log
Top-level API managing an ordered collection of segments.

**Responsibilities:**
- Route reads/writes to correct segment based on offset
- Create new segment when active segment fills
- Track global offset counter

## Replication Architecture

### Leader
Manages replication to followers with parallel, non-blocking I/O.

**Features:**
- Quorum-based commits (Raft-style)
- ISR (In-Sync Replica) tracking based on lag threshold
- Heartbeat management for follower health
- Automatic log repair when offset mismatches detected
- Inline catch-up for small lags, async repair for large gaps

**Replication Flow:**
1. Client writes to leader
2. Leader replicates to followers in parallel
3. Leader waits for quorum acknowledgment
4. Leader commits and responds to client

### Follower
Receives replicated entries from leader and maintains local log copy.

**Operations:**
- Validate incoming entry offsets match expected offset
- Return offset mismatch error if gap detected (triggers repair)
- Update commit index from leader heartbeats

### Cluster Configuration
Defines cluster topology and replication parameters:
- Node roles (leader/follower)
- Quorum size
- Timeout and heartbeat intervals
- Max lag threshold for ISR
- Repair batch size

## Server Architecture

### Event Loop
Poll-based event loop handles:
- New client connections
- Client read/write events
- Periodic timer events (heartbeats, repairs)

Supports multiple concurrent client connections with non-blocking I/O.

### Request Handling
- Leader: Accepts client writes, replicates to followers, commits on quorum
- Follower: Accepts only reads, rejects writes (returns `not_leader` error)

## Key Tradeoffs

*   **Sparse Index vs Read Latency**: Larger `bytes_per_index` reduces memory but increases read time
*   **Quorum Size**: Larger quorum increases durability but reduces write availability
*   **ISR Threshold**: Tighter lag tolerance reduces ISR set size but triggers more repairs
*   **Mmap vs Buffered I/O**: Mmap reduces syscalls but requires careful memory management

## File Layout

```
<data_dir>/
├── 00000000000000000000.log    # First segment log
├── 00000000000000000000.index  # First segment index
├── 00000000000000001000.log    # Second segment log
└── 00000000000000001000.index  # Second segment index
```

Segment files named by base offset (20-digit zero-padded).