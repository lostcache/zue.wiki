# Operations

## Building

```bash
# All targets
zig build

# Specific targets
zig build server    # Server binary
zig build client    # CLI client
zig build bench     # Benchmark binary

# Release build
zig build -Doptimize=ReleaseFast
```

Output: `zig-out/bin/`

## Running

### Standalone Server
```bash
zig build server -- <port> <data_dir>

# Example
zig build server -- 9001 /var/lib/zue
```

### Cluster Mode
```bash
zig build server -- <port> <data_dir> <config_file> <node_id>

# Example
zig build server -- 9001 /var/lib/zue cluster.conf 1
```

### CLI Client
```bash
# Append with key
zig build client -- append <host> <port> <key> <value>

# Append without key
zig build client -- append <host> <port> - <value>

# Read
zig build client -- read <host> <port> <offset>
```

## Cluster Configuration

`cluster.conf`:
```
# Nodes: id address port role
node 1 192.168.1.10 9001 leader
node 2 192.168.1.11 9002 follower
node 3 192.168.1.12 9003 follower

# Replication
quorum 2              # Min replicas for commit
timeout 5000          # Replication timeout ms
max_lag 1000          # Max entries before out-of-sync
heartbeat 2000        # Heartbeat interval ms
```

## Multi-VM Deployment

### deploy_cluster.sh

```bash
# Configure VMs at top of script
VM1_IP="..."
VM2_IP="..."
VM3_IP="..."

# Deploy
./deploy_cluster.sh deploy

# Status
./deploy_cluster.sh status

# Logs
./deploy_cluster.sh logs 1    # Leader
./deploy_cluster.sh logs 2    # Follower 1

# Control
./deploy_cluster.sh stop
./deploy_cluster.sh start
./deploy_cluster.sh restart

# Cleanup
./deploy_cluster.sh purge
```

Creates systemd services on each VM:
- `/etc/systemd/system/zue-node{1,2,3}.service`
- Logs: `/var/log/zue/node{1,2,3}.log`
- Data: `/var/lib/zue/`

## Testing

```bash
# Unit tests
zig build test --summary all

# Integration tests (spawns server subprocess)
zig build test-integration --summary all

# Replication tests (spawns 3-node cluster)
zig build test-replication --summary all
```
