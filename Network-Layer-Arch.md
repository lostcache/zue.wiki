# Zue Network Layer

## Protocol

**Wire format:** `[length:u32][type:u8][payload]` (little-endian)
- Length = size of type+payload (NOT including the 4-byte length prefix)
- MAX_MESSAGE_SIZE = 10MB

**Message types:**
```zig
append_request  = 0x01  // Record -> u64 offset
append_response = 0x02
read_request    = 0x03  // u64 offset -> Record
read_response   = 0x04
error_response  = 0xFF
```

**Error codes:**
```zig
unknown            = 0x00
invalid_offset     = 0x01
record_not_found   = 0x02
io_error           = 0x03
serialization_error= 0x04
invalid_message    = 0x05
log_full           = 0x06
```

## Architecture

### Server (`server.zig`)
- **Single-threaded, blocking**
- Accepts one connection → handles in `while(true)` loop → waits for client disconnect → accepts next
- **ONE client at a time only**
- Buffer size: 64KB (65536 bytes)

### Client (`client.zig`)
- Connects on-demand, manual disconnect
- Buffer size: 64KB (65536 bytes)
- Not thread-safe

### Protocol (`protocol.zig`)
**Serialization:**
- `serializeMessage(writer, msg, alloc)` - writes `[length][type][payload]`
- `deserializeMessage(reader, alloc)` - reads `[length][type][payload]`
- `deserializeMessageBody(reader, alloc)` - reads `[type][payload]` (no length prefix)

## Network I/O Pattern

**Why manual syscalls?** Zig 0.15.1 buffered network I/O broken on macOS.

### Send Pattern
```zig
var buf: [65536]u8 = undefined;
var stream = std.io.fixedBufferStream(&buf);
try protocol.serializeMessage(stream.writer(), msg, alloc);
_ = try std.posix.write(socket_handle, stream.getWritten());
```

### Receive Pattern
```zig
var buf: [65536]u8 = undefined;
const body = try readCompleteMessage(socket_handle, &buf); // Returns [type][payload]
var stream = std.io.fixedBufferStream(body);
const msg = try protocol.deserializeMessageBody(stream.reader(), alloc);
```

### readCompleteMessage Implementation
```zig
fn readCompleteMessage(socket_handle, buffer: []u8) ![]u8 {
    // Read 4-byte length prefix (loop handles partial reads)
    var len_bytes: [4]u8 = undefined;
    var read: usize = 0;
    while (read < 4) {
        const n = try std.posix.read(socket_handle, len_bytes[read..]);
        if (n == 0) return error.EndOfStream;
        read += n;
    }

    const msg_len = std.mem.readInt(u32, &len_bytes, .little);
    if (msg_len > buffer.len) return error.MessageTooLarge;

    // Read message body (loop handles partial reads)
    read = 0;
    while (read < msg_len) {
        const n = try std.posix.read(socket_handle, buffer[read..msg_len]);
        if (n == 0) return error.UnexpectedEndOfStream;
        read += n;
    }

    return buffer[0..msg_len]; // Body WITHOUT length prefix
}
```

**Critical:** TCP reads can be partial. Always loop until complete message received.

## Single-Threaded Server Pattern

**Correct usage:**
```zig
// Client 1
var c1 = try Client.connect(...);
try c1.append(...);
c1.disconnect(); // MUST disconnect

// Client 2 - can only connect AFTER c1 disconnected
var c2 = try Client.connect(...);
try c2.append(...);
c2.disconnect();
```

**Wrong usage (will deadlock):**
```zig
var c1 = try Client.connect(...);
var c2 = try Client.connect(...); // BLOCKS FOREVER - server still handling c1
```

## Integration Tests

**Test infrastructure:**
- `ServerProcess` wrapper manages server lifecycle
- Each test gets unique temp dir + random port
- Server stdout/stderr configurable (`.Ignore` default, `.Pipe` for debugging)
- Proper cleanup via `defer`

**Test categories:**
1. Single connection tests - one client, multiple ops
2. Sequential client tests - multiple clients, one at a time
3. Buffer boundary tests - 50KB, 60KB records
4. Error handling tests - invalid offsets, etc.

**Buffer boundary tests added:**
- 10KB record (original test)
- 50KB record (comfortable headroom)
- 60KB record (near 64KB limit with protocol overhead)

## Memory Management

**Deserialized records are heap-allocated:**
```zig
const record = try client.read(offset);
defer {
    if (record.key) |k| allocator.free(k);
    allocator.free(record.value);
}
```

Always `defer` cleanup in loops/scopes.

## Limits

| Limit | Value |
|-------|-------|
| MAX_MESSAGE_SIZE | 10 MB |
| Client buffer | 64 KB |
| Server buffer | 64 KB |
| Max clients | 1 (single-threaded) |
| Read timeout | None (blocks) |
| Write timeout | None (blocks) |

**Why 64KB buffers?** Protocol overhead (length, type, key length, value length) ~20 bytes. 64KB buffer supports ~63KB payload comfortably.

## Error Handling

**Client errors:**
```zig
NotConnected        // Socket not initialized
ServerError         // Server sent error_response
UnexpectedResponse  // Wrong message type received
ConnectionClosed    // Peer closed connection
```

**Protocol errors:**
```zig
InvalidMessageType    // Unknown type byte
InvalidMessageLength  // Length < 1
MessageTooLarge       // Exceeds MAX_MESSAGE_SIZE
UnexpectedEndOfStream // Socket closed mid-message
SerializationError    // Failed to serialize
DeserializationError  // Failed to deserialize
```

## Debugging

**Enable server output in tests:**
```zig
const config = TestConfig{
    .capture_server_output = true,
};
var server = try ServerProcess.init(allocator, config);
```

**Common issues:**
- Client hangs → Check if another client already connected (single-threaded!)
- MessageTooLarge → Record + overhead exceeds 64KB buffer
- ConnectionResetByPeer → Server crashed or forcefully closed
- EndOfStream → Client disconnected cleanly

## API

**Client:**
```zig
Client.connect(host: []const u8, port: u16, alloc) !Client
client.disconnect()
client.append(record: Record) !u64
client.read(offset: u64) !Record
```

**Server:**
```zig
Server.init(config: ServerConfig, log: *Log, alloc) Server
server.start() !void  // Blocks forever, handles connections
server.stop()
```

**Record:**
```zig
Record {
    key: ?[]const u8,    // Optional, caller must free
    value: []const u8,   // Required, caller must free
}
```

## Performance

**Bottlenecks:**
- Single-threaded = one request at a time
- No connection pooling = new connection per test
- 64KB buffer = hard limit on message size
- Heap allocation for every record

**Not optimized for:**
- High concurrency (use multi-threaded server)
- Large payloads >60KB (increase buffers or add streaming)
- High throughput (add batching, pipelining)

## Future Work

- Multi-threaded server (thread pool)
- Connection pooling
- Async I/O (io_uring, epoll)
- Larger buffers or dynamic allocation
- Compression for large values
- Request pipelining
- TLS support
