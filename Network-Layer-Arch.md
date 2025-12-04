# Network Layer

## Protocol

**Wire Format:** `[length:u32][type:u8][payload]` (little-endian)
- `length` = size of type + payload (excludes 4-byte length prefix)
- MAX_MESSAGE_SIZE = 10MB

### Client-Server Messages

```
append_request  = 0x01  // Client appends record
append_response = 0x02  // Server returns offset
read_request    = 0x03  // Client reads by offset
read_response   = 0x04  // Server returns record
error_response  = 0xFF  // Server reports error
```

### Replication Messages

```
replicate_request  = 0x10  // Leader -> Follower (batch of entries)
replicate_response = 0x11  // Follower -> Leader (ack/nack)
heartbeat_request  = 0x20  // Leader -> Follower (health check)
heartbeat_response = 0x21  // Follower -> Leader (status)
```

### Error Codes

```
unknown             = 0x00
invalid_offset      = 0x01
record_not_found    = 0x02
io_error            = 0x03
serialization_error = 0x04
invalid_message     = 0x05
log_full            = 0x06
not_leader          = 0x10  // Write to follower rejected
quorum_failed       = 0x11  // Insufficient acks
replication_timeout = 0x12  // Follower timeout
offset_mismatch     = 0x13  // Gap detected
insufficient_isr    = 0x14  // Too few in-sync replicas
```

## Server Architecture

### Event Loop
Poll-based event loop with 100ms timeout handles:
- Listener socket for new connections
- Multiple client sockets for concurrent reads/writes
- Timer events every 2 seconds (heartbeat, repair)

Non-blocking I/O supports multiple concurrent clients.

### Client
- Manual connect/disconnect
- 64KB buffer for messages
- Not thread-safe

## I/O Pattern

**Manual syscalls** are used (Zig 0.15.1 buffered I/O has issues on macOS).

### Send
```
1. Serialize message to fixed buffer
2. Write complete buffer via std.posix.write()
```

### Receive
```
1. Read 4-byte length prefix (loop handles partial reads)
2. Read message body of specified length (loop handles partial reads)
3. Deserialize from buffer
```

TCP can deliver partial reads - always loop until full message received.

## Replication Protocol

### Write Path (Leader)
1. Client sends `append_request` to leader
2. Leader assigns offset, appends to local log
3. Leader sends `replicate_request` to all followers (parallel)
4. Followers append entry, respond with `replicate_response`
5. Leader waits for quorum acks (majority)
6. Leader commits, sends `append_response` to client

### Heartbeat
- Leader sends `heartbeat_request` every 2 seconds
- Includes `leader_commit` (followers advance commit index)
- Followers respond with current offset
- Leader detects lag and triggers repair if needed

### Log Repair
When follower offset mismatch detected:
1. Leader sends batch of missing entries via `replicate_request`
2. Follower validates and appends entries
3. Process repeats until follower catches up
4. Batch size configurable (`repair_batch_size`)

### Inline Catch-up
For small lags (≤ `inline_catchup_threshold` entries):
- Leader streams entries inline during write
- Prevents head-of-line blocking
- Falls back to async repair for larger gaps

## Concurrency Model

**Event Loop:** Poll-based with multiple client support
- Server handles multiple concurrent clients
- Non-blocking I/O for all sockets
- Timer-driven periodic tasks (heartbeat, repair)

**Client Usage:**
```
var client = try Client.connect(host, port, allocator);
defer client.disconnect();

const offset = try client.append(record);
const retrieved = try client.read(offset);
```

Multiple clients can connect simultaneously.

## Memory Management

Records are heap-allocated and must be freed:
```
const record = try client.read(offset);
defer {
    if (record.key) |k| allocator.free(k);
    allocator.free(record.value);
}
```

## Testing

**Integration Tests:**
- Spawn real server process
- Test over TCP connections
- Unique temp dirs and random ports per test
- Tests cover multi-client scenarios, large records, error cases

**Replication Tests:**
- Multi-node cluster setup
- Quorum commit verification
- Follower failure scenarios
- Log repair validation

## Limits

| Limit | Value |
|-------|-------|
| MAX_MESSAGE_SIZE | 10 MB |
| Client buffer | 64 KB |
| Server buffer | 64 KB |
| Follower timeout | 5 seconds |
| Heartbeat interval | 2 seconds (configurable) |

64KB buffers support ~63KB payloads after protocol overhead.

## Error Handling

**Client Errors:**
- `NotConnected` - socket not initialized
- `ServerError` - server sent error_response
- `UnexpectedResponse` - wrong message type
- `ConnectionClosed` - peer closed connection

**Protocol Errors:**
- `InvalidMessageType` - unknown type byte
- `MessageTooLarge` - exceeds MAX_MESSAGE_SIZE
- `UnexpectedEndOfStream` - socket closed mid-message
- `SerializationError` / `DeserializationError`

**Replication Errors:**
- `not_leader` - write attempted on follower
- `quorum_failed` - insufficient acks from followers
- `offset_mismatch` - gap in log detected
- `insufficient_isr` - too few in-sync replicas

## API Overview

**Client:**
- `connect()` / `disconnect()`
- `append()` - returns offset
- `read()` - returns record

**Server:**
- `init()` - standalone mode
- `initWithCluster()` - clustered mode
- `start()` - event loop (blocks)
- `stop()` - cleanup

**Record:**
- `key: ?[]const u8` - optional, heap-allocated
- `value: []const u8` - required, heap-allocated
