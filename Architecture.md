<html><head></head><body><h1>Architecture</h1>
<h2>Overview</h2>
<p>MnemeCache separates concerns across four distinct node roles. Each role can run as its own container/process, or the <strong>Solo</strong> mode collapses all roles into a single process for development and small deployments.</p>
<pre><code>┌─────────────────────────────────────────────────────────────────────┐
│                         CLIENT TIER                                 │
│   Redis-protocol clients (apps, mneme-cli, any Redis SDK)           │
│   Connect via TLS to port 6379                                      │
└───────────────────────┬─────────────────────────────────────────────┘
                        │ TLS :6379
┌───────────────────────▼─────────────────────────────────────────────┐
│                        CORE NODE(S)                                 │
│  • Hot in-memory store (configurable pool_bytes)                    │
│  • Serves all reads and writes                                      │
│  • Streams WAL to Keepers over mTLS :7379                          │
│  • In HA mode: participates in Raft consensus                       │
│  • Exposes Prometheus metrics on :9090                              │
└───────┬──────────────────────────────────────────┬──────────────────┘
        │ mTLS :7379 (WAL stream)                   │ mTLS :7379
┌───────▼──────────────┐              ┌─────────────▼────────────────┐
│     KEEPER NODE 1    │              │       KEEPER NODE 2           │
│  • Drains WAL from Core             │  • Drains WAL from Core       │
│  • Writes segments to cold store    │  • Writes segments to cold    │
│  • Handles snapshot compaction      │    store                      │
│  • Serves WAL replay to Core        │  • Snapshot compaction        │
│    on restart                       │  • WAL replay on restart      │
└──────────────────────┘              └───────────────────────────────┘

                         READ REPLICA TIER
┌─────────────────────────────────────────────────────────────────────┐
│                    READ REPLICA NODE(S)                             │
│  • Subscribes to Core's replication stream (mTLS :7379)            │
│  • Applies changes to local in-memory store                        │
│  • Serves EVENTUAL consistency reads on its own port (6380, 6381…) │
│  • Writes are rejected — use the Core for writes                   │
└─────────────────────────────────────────────────────────────────────┘
</code></pre>
<hr>
<h2>Node Roles</h2>
<h3>Core</h3>
<p>The Core node holds the <strong>hot in-memory dataset</strong>. It:</p>
<ul>
<li>Accepts client connections on port <code>6379</code> (TLS)</li>
<li>Executes all read and write commands</li>
<li>Maintains a Write-Ahead Log (WAL) and streams new entries to registered Keepers</li>
<li>In HA mode, runs the Raft state machine to elect a leader and replicate log entries</li>
<li>Publishes its CA certificate to a shared volume on first start so Keepers and Replicas can trust it</li>
</ul>
<h3>Keeper</h3>
<p>Keeper nodes are the <strong>persistence layer</strong>. They:</p>
<ul>
<li>Connect back to a Core node on port <code>7379</code> (mTLS) and register as WAL consumers</li>
<li>Drain WAL segments and write them to cold storage (<code>/var/lib/mneme/</code>)</li>
<li>Perform periodic snapshot compaction to bound recovery time</li>
<li>On Core restart, the Core fetches its last committed offset from the Keeper and replays missing segments</li>
</ul>
<p>Multiple Keepers provide redundant persistence. A Core node remains writable if at least one Keeper is connected, but data durability is only guaranteed once a WAL entry is acknowledged by a Keeper.</p>
<h3>Read Replica</h3>
<p>Read Replicas are <strong>Core instances in subscriber mode</strong>. They:</p>
<ul>
<li>Subscribe to Core's replication stream on port <code>7379</code></li>
<li>Apply every committed entry to their own in-memory store</li>
<li>Serve <strong>eventual consistency</strong> reads on their own client port (default <code>6380</code>)</li>
<li>Reject all write commands</li>
</ul>
<p>Use read replicas to scale out read throughput or to serve latency-sensitive reads closer to consumers.</p>
<h3>Solo</h3>
<p>Solo mode runs Core + embedded Keeper in a <strong>single process</strong>. There is no network replication; WAL segments are written locally. This is the default Docker image mode and is recommended for:</p>
<ul>
<li>Development and testing</li>
<li>Low-traffic production workloads that don't need HA</li>
<li>Workloads where restart-recovery time is acceptable</li>
</ul>
<hr>
<h2>Data Flow — Write Path</h2>
<pre><code>Client SET key value
        │
        ▼
  Core receives command
        │
        ├─► Applies to hot in-memory store immediately
        │
        ├─► Appends entry to local WAL buffer
        │
        └─► Streams WAL entry to all registered Keepers (async)
                │
                ▼
         Keeper acknowledges segment write to disk
                │
                ▼
         Core marks WAL entry as durable
                │
                ▼
         Client receives OK
</code></pre>
<p>The synchronicity of Keeper acknowledgement is configurable. With <code>durability = "sync"</code> the client waits for at least one Keeper to confirm the write. With <code>durability = "async"</code> (default) the write returns immediately and durability is eventual.</p>
<hr>
<h2>Data Flow — Recovery Path</h2>
<pre><code>Core restarts
      │
      ▼
Core contacts Keeper → "What is my last committed WAL offset?"
      │
      ▼
Keeper replies with last acknowledged offset + latest snapshot
      │
      ▼
Core loads snapshot into memory
      │
      ▼
Core replays WAL segments from snapshot boundary → current offset
      │
      ▼
Core opens for client connections
</code></pre>
<p>Recovery time is bounded by snapshot interval × WAL write rate. Default snapshot interval: every 10,000 entries or every 60 seconds, whichever comes first.</p>
<hr>
<h2>HA Mode — Raft Consensus</h2>
<p>When running with 3 or more Core nodes (the <code>ha</code> compose profile), each Core participates in a Raft cluster:</p>
<ul>
<li><strong>Leader Core</strong> handles all writes and replicates entries to follower Cores</li>
<li><strong>Follower Cores</strong> apply replicated entries and can serve reads</li>
<li>Clients should connect to the leader; the CLI and client library auto-discover the leader via the cluster gossip endpoint</li>
<li>A Raft leader election completes in under 1 second with default timeouts</li>
</ul>
<p>Minimum recommended cluster size for HA: <strong>3 Core nodes</strong> (tolerates 1 failure).</p>
<pre><code>Core-1 (Leader) ──Raft AppendEntries──► Core-2 (Follower)
        │                                       │
        └──────────Raft AppendEntries──► Core-3 (Follower)
</code></pre>
<hr>
<h2>TLS Trust Model</h2>
<p>All external connections use TLS. Internal cluster traffic uses mutual TLS (mTLS).</p>
<p>On first boot, Core auto-generates:</p>
<ul>
<li>A self-signed <strong>CA certificate</strong> (<code>ca.crt</code>)</li>
<li>A <strong>node certificate</strong> signed by the CA (<code>node.crt</code> / <code>node.key</code>)</li>
</ul>
<p>The CA cert is published to a shared Docker volume (<code>/certs/ca.crt</code>). Keeper and Replica containers wait for this file before starting and install it as their trusted root. This means all cluster members share a single CA root generated by the first Core.</p>
<p>See <a href="https://claude.ai/chat/TLS-and-Security">TLS &amp; Security</a> for production certificate management.</p>
<hr>
<h2>Port Reference</h2>

Port | Node | Direction | Protocol | Purpose
-- | -- | -- | -- | --
6379 | Core, Solo | Inbound | TLS | Client connections
6380 | Replica | Inbound | TLS | Replica client connections
7379 | Core | Inbound | mTLS | Keeper WAL stream, Raft peers, Replica replication
9090 | All | Inbound | HTTP | Prometheus metrics

</body></html># Architecture

## Overview

MnemeCache separates concerns across four distinct node roles. Each role can run as its own container/process, or the **Solo** mode collapses all roles into a single process for development and small deployments.

```
┌─────────────────────────────────────────────────────────────────────┐
│                         CLIENT TIER                                 │
│   Redis-protocol clients (apps, mneme-cli, any Redis SDK)           │
│   Connect via TLS to port 6379                                      │
└───────────────────────┬─────────────────────────────────────────────┘
                        │ TLS :6379
┌───────────────────────▼─────────────────────────────────────────────┐
│                        CORE NODE(S)                                 │
│  • Hot in-memory store (configurable pool_bytes)                    │
│  • Serves all reads and writes                                      │
│  • Streams WAL to Keepers over mTLS :7379                          │
│  • In HA mode: participates in Raft consensus                       │
│  • Exposes Prometheus metrics on :9090                              │
└───────┬──────────────────────────────────────────┬──────────────────┘
        │ mTLS :7379 (WAL stream)                   │ mTLS :7379
┌───────▼──────────────┐              ┌─────────────▼────────────────┐
│     KEEPER NODE 1    │              │       KEEPER NODE 2           │
│  • Drains WAL from Core             │  • Drains WAL from Core       │
│  • Writes segments to cold store    │  • Writes segments to cold    │
│  • Handles snapshot compaction      │    store                      │
│  • Serves WAL replay to Core        │  • Snapshot compaction        │
│    on restart                       │  • WAL replay on restart      │
└──────────────────────┘              └───────────────────────────────┘

                         READ REPLICA TIER
┌─────────────────────────────────────────────────────────────────────┐
│                    READ REPLICA NODE(S)                             │
│  • Subscribes to Core's replication stream (mTLS :7379)            │
│  • Applies changes to local in-memory store                        │
│  • Serves EVENTUAL consistency reads on its own port (6380, 6381…) │
│  • Writes are rejected — use the Core for writes                   │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Node Roles

### Core
The Core node holds the **hot in-memory dataset**. It:
- Accepts client connections on port `6379` (TLS)
- Executes all read and write commands
- Maintains a Write-Ahead Log (WAL) and streams new entries to registered Keepers
- In HA mode, runs the Raft state machine to elect a leader and replicate log entries
- Publishes its CA certificate to a shared volume on first start so Keepers and Replicas can trust it

### Keeper
Keeper nodes are the **persistence layer**. They:
- Connect back to a Core node on port `7379` (mTLS) and register as WAL consumers
- Drain WAL segments and write them to cold storage (`/var/lib/mneme/`)
- Perform periodic snapshot compaction to bound recovery time
- On Core restart, the Core fetches its last committed offset from the Keeper and replays missing segments

Multiple Keepers provide redundant persistence. A Core node remains writable if at least one Keeper is connected, but data durability is only guaranteed once a WAL entry is acknowledged by a Keeper.

### Read Replica
Read Replicas are **Core instances in subscriber mode**. They:
- Subscribe to Core's replication stream on port `7379`
- Apply every committed entry to their own in-memory store
- Serve **eventual consistency** reads on their own client port (default `6380`)
- Reject all write commands

Use read replicas to scale out read throughput or to serve latency-sensitive reads closer to consumers.

### Solo
Solo mode runs Core + embedded Keeper in a **single process**. There is no network replication; WAL segments are written locally. This is the default Docker image mode and is recommended for:
- Development and testing
- Low-traffic production workloads that don't need HA
- Workloads where restart-recovery time is acceptable

---

## Data Flow — Write Path

```
Client SET key value
        │
        ▼
  Core receives command
        │
        ├─► Applies to hot in-memory store immediately
        │
        ├─► Appends entry to local WAL buffer
        │
        └─► Streams WAL entry to all registered Keepers (async)
                │
                ▼
         Keeper acknowledges segment write to disk
                │
                ▼
         Core marks WAL entry as durable
                │
                ▼
         Client receives OK
```

The synchronicity of Keeper acknowledgement is configurable. With `durability = "sync"` the client waits for at least one Keeper to confirm the write. With `durability = "async"` (default) the write returns immediately and durability is eventual.

---

## Data Flow — Recovery Path

```
Core restarts
      │
      ▼
Core contacts Keeper → "What is my last committed WAL offset?"
      │
      ▼
Keeper replies with last acknowledged offset + latest snapshot
      │
      ▼
Core loads snapshot into memory
      │
      ▼
Core replays WAL segments from snapshot boundary → current offset
      │
      ▼
Core opens for client connections
```

Recovery time is bounded by snapshot interval × WAL write rate. Default snapshot interval: every 10,000 entries or every 60 seconds, whichever comes first.

---

## HA Mode — Raft Consensus

When running with 3 or more Core nodes (the `ha` compose profile), each Core participates in a Raft cluster:

- **Leader Core** handles all writes and replicates entries to follower Cores
- **Follower Cores** apply replicated entries and can serve reads
- Clients should connect to the leader; the CLI and client library auto-discover the leader via the cluster gossip endpoint
- A Raft leader election completes in under 1 second with default timeouts

Minimum recommended cluster size for HA: **3 Core nodes** (tolerates 1 failure).

```
Core-1 (Leader) ──Raft AppendEntries──► Core-2 (Follower)
        │                                       │
        └──────────Raft AppendEntries──► Core-3 (Follower)
```

---

## TLS Trust Model

All external connections use TLS. Internal cluster traffic uses mutual TLS (mTLS).

On first boot, Core auto-generates:
- A self-signed **CA certificate** (`ca.crt`)
- A **node certificate** signed by the CA (`node.crt` / `node.key`)

The CA cert is published to a shared Docker volume (`/certs/ca.crt`). Keeper and Replica containers wait for this file before starting and install it as their trusted root. This means all cluster members share a single CA root generated by the first Core.

See [[TLS & Security](https://claude.ai/chat/TLS-and-Security)](TLS-and-Security) for production certificate management.

---

## Port Reference

| Port | Node | Direction | Protocol | Purpose |
|------|------|-----------|----------|---------|
| `6379` | Core, Solo | Inbound | TLS | Client connections |
| `6380` | Replica | Inbound | TLS | Replica client connections |
| `7379` | Core | Inbound | mTLS | Keeper WAL stream, Raft peers, Replica replication |
| `9090` | All | Inbound | HTTP | Prometheus metrics |