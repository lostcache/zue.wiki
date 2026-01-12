# Replication

## Model

Zue uses Raft-inspired leader-follower replication:

- **Single leader** accepts all writes
- **Followers** replicate from leader
- **Quorum** required for commit
- **ISR (In-Sync Replicas)** tracked per follower

## Leader State

```zig
pub const Leader = struct {
    followers: []FollowerConnection,
    quorum_size: u32,
    commit_index: ?u64,
    repair_batch_size: u32,
    inline_catchup_threshold: u32,
};

pub const FollowerConnection = struct {
    match_index: ?u64,  // Highest confirmed replicated offset
    next_index: u64,    // Next offset to send
    in_sync: bool,      // Within acceptable lag
    state: FollowerState,
};
```

## Write Flow

```
Client                Leader              Follower1           Follower2
  │                     │                     │                   │
  │─AppendRequest──────▶│                     │                   │
  │                     │──append locally────▶│                   │
  │                     │                     │                   │
  │                     │═══ReplicateRequest══╪═══════════════════╪═══▶
  │                     │                     │                   │   (parallel)
  │                     │◀══ReplicateResponse═╪═══════════════════╪═══
  │                     │                     │                   │
  │                     │──calculate commit───│                   │
  │                     │                     │                   │
  │◀─AppendResponse─────│                     │                   │
```

## Commit Calculation

```zig
fn calculateCommitIndex(self: *const Leader) ?u64 {
    // Collect match_index from leader + in-sync followers
    // Sort descending
    // commit_index = match_indices[quorum_size - 1]
}
```

Only entries replicated to a quorum advance `commit_index`.

## Follower Handling

### ReplicateRequest Processing
```zig
pub fn handleReplicateRequest(req: ReplicateRequest) !ReplicateResponse {
    for (req.entries) |entry| {
        if (entry.offset != self.log.next_offset) {
            // Gap detected - return offset_mismatch
            return .{ .success = false, .error_code = .offset_mismatch };
        }
        self.log.append(entry.record);
    }
    self.log.syncAsync();
    return .{ .success = true, .follower_offset = last_offset };
}
```

### Heartbeat
- Leader sends periodic heartbeats with `leader_commit` and `leader_offset`
- Follower responds with `follower_offset`
- Leader updates ISR status based on lag

## Repair Process

### Inline Recovery (Small Lag)
When `lag ≤ inline_catchup_threshold` (default 10):
- Read missing entries from log
- Include in next `ReplicateRequest`
- Wait for response before returning to client

### Background Repair (Large Lag)
When `lag > inline_catchup_threshold`:
- Handled by `tickRepair()` called from event loop timer
- Sends batches of `repair_batch_size` entries
- Non-blocking state machine:

```
replicating ──send_batch──▶ repairing_stream_sent
     ▲                              │
     └──────response_received───────┘
```

## Configuration

```
quorum 2          # Minimum replicas for commit
timeout 5000      # Replication timeout (ms)
max_lag 1000      # Max entries before out-of-sync
heartbeat 2000    # Heartbeat interval (ms)
```

## Failure Handling

### Follower Disconnect
- Connection closed, `in_sync = false`
- Leader continues with remaining quorum
- Reconnect attempted on next heartbeat

### Quorum Lost
- Write returns `QuorumNotReached` error
- Entry remains in leader log (Raft principle: no rollback)
- `commit_index` does not advance

### Offset Mismatch
- Follower returns `offset_mismatch` with current offset
- Leader sets `next_index = follower_offset + 1`
- Next replication starts from correct position
