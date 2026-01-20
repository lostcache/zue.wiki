# Architecture

## Overview

Zue uses a leader-follower architecture with quorum-based replication.

### Cluster Topology

```
                     ┌───────────────┐
                     │    Clients    │
                     └───────┬───────┘
                             │ (Write / Read)
                             ▼
                  ┌──────────────────────┐
                  │      Leader Node     │
                  │  (Handles Writes)    │
                  └──────────┬───────────┘
          (Replicate)        │        (Replicate)
       ┌─────────────────────┼─────────────────────┐
       ▼                     ▼                     ▼
┌──────────────┐      ┌──────────────┐      ┌──────────────┐
│ Follower Node│      │ Follower Node│      │ Follower Node│
│   (Replica)  │      │   (Replica)  │      │   (Replica)  │
└──────────────┘      └──────────────┘      └──────────────┘
```

### Node Internal Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                       Zue Server Node                       │
│                                                             │
│  ┌──────────────────────┐       ┌──────────────────────┐    │
│  │   Network Layer      │<----->│      Event Loop      │    │
│  │ (src/network/*.zig)  │       │ (src/event_loop.zig) │    │
│  │  - Protocol Parsing  │       │  - epoll / kqueue    │    │
│  │  - Connection Mgmt   │       └──────────────────────┘    │
│  └──────────┬───────────┘                                   │
│             │                                               │
│             ▼                                               │
│  ┌──────────────────────┐                                   │
│  │  Replication Logic   │                                   │
│  │ (src/replication/*)  │                                   │
│  │                      │                                   │
│  │ [Leader Role]        │ OR    [Follower Role]             │
│  │ - follower_tracker   │       - Validates continuity      │
│  │ - quorum consensus   │       - Syncs to disk             │
│  └──────────┬───────────┘                                   │
│             │                                               │
│             ▼                                               │
│  ┌───────────────────────────────────────────────────────┐  │
│  │                   Storage Engine                      │  │
│  │                   (src/log/*.zig)                     │  │
│  │                                                       │  │
│  │   ┌─────────────┐   ┌─────────────┐   ┌─────────────┐ │  │
│  │   │     Log     │──►│   Segment   │──►│   Segment   │ │  │
│  │   │  (Manager)  │   │  (Active)   │   │  (Sealed)   │ │  │
│  │   └─────────────┘   └──────┬──────┘   └──────┬──────┘ │  │
│  └────────────────────────────┼─────────────────┼────────┘  │
└───────────────────────────────┼─────────────────┼───────────┘
                                ▼                 ▼
                        ┌──────────────┐   ┌──────────────┐
   Disk Files           │ .log (Data)  │   │ .log (Data)  │
   (mmap)               │ .index (Idx) │   │ .index (Idx) │
                        └──────────────┘   └──────────────┘
```

## Components

### Server (`server.zig`)
- Event-driven TCP server using epoll/kqueue
- Routes client requests (append/read) and replication messages
- In cluster mode: initializes Leader or Follower based on config

### Log (`log/log.zig`)
- Manages multiple segments
- Handles segment rotation when full
- Binary search for segment lookup

### Segment (`log/mmap_segment.zig`)
- Memory-mapped `.log` file for data
- Memory-mapped `.index` file for sparse index
- Rebuilds index from log on open (log is source of truth)

### Leader (`replication/leader.zig`)
- Appends locally, then replicates to followers in parallel
- Tracks `match_index` and `next_index` per follower (Raft-style)
- Calculates `commit_index` based on quorum
- Background repair via `tickRepair()`

### Follower (`replication/follower.zig`)
- Receives replication requests from leader
- Validates offset continuity (detects gaps)
- Applies entries and syncs to disk

## Data Flow

### Write Path
1. Client sends `AppendRequest` to leader
2. Leader appends to local log
3. Leader sends `ReplicateRequest` to all followers (parallel)
4. Followers append and respond with `follower_offset`
5. Leader calculates `commit_index` from quorum of `match_index` values
6. Leader responds to client with offset

### Read Path
1. Client sends `ReadRequest` with offset
2. Server looks up segment via binary search
3. Segment uses sparse index to find nearest position
4. Linear scan from index entry to target offset
5. Deserialize and return record

## File Layout

```
/data_dir/
├── 00000000000000000000.log    # Segment 0 data
├── 00000000000000000000.index  # Segment 0 index
├── 00000000000000001000.log    # Segment 1 data (base_offset=1000)
├── 00000000000000001000.index  # Segment 1 index
└── ...
```