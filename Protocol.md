# Protocol

## Wire Format

All messages use length-prefixed binary encoding:

```
┌────────────────┬─────────────┬─────────────────┐
│  Length (u32)  │  Type (u8)  │     Payload     │
│   4 bytes LE   │   1 byte    │   variable      │
└────────────────┴─────────────┴─────────────────┘
```

- Length includes type byte + payload (not itself)
- All integers are little-endian
- Max message size: 10MB

## Message Types

| Type | Value | Direction |
|------|-------|-----------|
| AppendRequest | 0x01 | Client → Server |
| AppendResponse | 0x02 | Server → Client |
| ReadRequest | 0x03 | Client → Server |
| ReadResponse | 0x04 | Server → Client |
| ErrorResponse | 0xFF | Server → Client |
| ReplicateRequest | 0x10 | Leader → Follower |
| ReplicateResponse | 0x11 | Follower → Leader |
| HeartbeatRequest | 0x20 | Leader → Follower |
| HeartbeatResponse | 0x21 | Follower → Leader |

## Client Messages

### AppendRequest
```
┌────────────┬─────────────┬────────────────┬───────────────┐
│ Key Len    │    Key      │  Value Len     │    Value      │
│  i32 LE    │   bytes     │   i32 LE       │    bytes      │
└────────────┴─────────────┴────────────────┴───────────────┘
```
Key Len = -1 for null key.

### AppendResponse
```
┌─────────────────┐
│  Offset (u64)   │
│    8 bytes LE   │
└─────────────────┘
```

### ReadRequest
```
┌─────────────────┐
│  Offset (u64)   │
│    8 bytes LE   │
└─────────────────┘
```

### ReadResponse
```
┌────────────┬─────────────┬────────────────┬───────────────┐
│ Key Len    │    Key      │  Value Len     │    Value      │
│  i32 LE    │   bytes     │   i32 LE       │    bytes      │
└────────────┴─────────────┴────────────────┴───────────────┘
```

### ErrorResponse
```
┌─────────────┬─────────────┬─────────────────┐
│ Error Code  │  Msg Len    │    Message      │
│   1 byte    │  i32 LE     │    bytes        │
└─────────────┴─────────────┴─────────────────┘
```

## Error Codes

| Code | Value | Description |
|------|-------|-------------|
| unknown | 0x00 | Unknown error |
| invalid_offset | 0x01 | Offset not found |
| record_not_found | 0x02 | Record not found |
| io_error | 0x03 | I/O error |
| invalid_message | 0x05 | Malformed message |
| not_leader | 0x10 | Node is follower |
| quorum_failed | 0x11 | Quorum not reached |
| offset_mismatch | 0x13 | Replication gap |

## Replication Messages

### ReplicateRequest
```
┌────────────────┬──────────────┬─────────────────────────────┐
│ Leader Commit  │ Entry Count  │         Entries...          │
│    u64 LE      │   u32 LE     │                             │
└────────────────┴──────────────┴─────────────────────────────┘

Entry:
┌─────────────┬────────────┬─────────┬────────────┬─────────┐
│ Offset u64  │ Key Len i32│   Key   │Val Len i32 │  Value  │
└─────────────┴────────────┴─────────┴────────────┴─────────┘
```

### ReplicateResponse
```
┌───────────┬───────────────┬─────────────────┬─────────────┐
│  Success  │  Has Offset   │ Follower Offset │ Error Code  │
│   1 byte  │    1 byte     │    u64 LE       │   1 byte    │
└───────────┴───────────────┴─────────────────┴─────────────┘
```
Has Offset: 0 = null, 1 = present.

### HeartbeatRequest
```
┌────────────────┬────────────────┐
│ Leader Commit  │ Leader Offset  │
│    u64 LE      │    u64 LE      │
└────────────────┴────────────────┘
```

### HeartbeatResponse
```
┌───────────────┬─────────────────┐
│  Has Offset   │ Follower Offset │
│    1 byte     │    u64 LE       │
└───────────────┴─────────────────┘
```
