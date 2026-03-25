# Workspace Layout

MnemeCache is a Cargo workspace. All crates share a single `Cargo.lock` and a common `[workspace.dependencies]` table for version pinning.

---

## Crates

### `mneme-common`

**Type:** Library  
**Purpose:** Shared types, protocol definitions, error types, and utilities used by all other crates.

Key contents:
- `protocol/` — RESP3 serialization and deserialization
- `types/` — `Value`, `KeyRef`, `Expiry`, `CommandResult`
- `error/` — `MnemeError` enum
- `auth/` — `User`, `Role`, `AuthToken` types
- `config/` — Config structs (deserialized from TOML)

### `mneme-core`

**Type:** Binary + library  
**Binary:** `mneme-core`  
**Purpose:** The primary server binary. Handles client connections, executes commands against the in-memory store, manages the WAL, and (in cluster mode) coordinates with Keepers and Replicas.

Key contents:
- `server/` — TCP listener, TLS acceptor, connection handler
- `store/` — In-memory hash map with LRU eviction
- `wal/` — Write-Ahead Log buffer and segment writer
- `replication/` — Keeper/Replica registration, WAL streaming
- `raft/` — Raft consensus (leader election, log replication)
- `snapshot/` — Snapshot creation and loading
- `commands/` — Command dispatch (GET, SET, DEL, INCR, …)
- `auth/` — User management, password hashing, session tokens
- `metrics/` — Prometheus metric registration and export
- `build.rs` — Emits `mneme_linux`, `mneme_unix`, `mneme_x86_64` cfg flags

### `mneme-keeper`

**Type:** Binary  
**Binary:** `mneme-keeper`  
**Purpose:** The persistence daemon. Connects to Core, drains the WAL stream, writes segments to disk, and performs snapshot compaction.

Key contents:
- `client/` — mTLS connection to Core's replication port
- `storage/` — WAL segment writer (append-only files)
- `compaction/` — Snapshot compaction scheduler
- `recovery/` — Offset tracking and recovery protocol
- `metrics/` — Keeper-specific Prometheus metrics
- `build.rs` — Same platform cfg flags as `mneme-core`

### `mneme-cli`

**Type:** Binary  
**Binary:** `mneme-cli`  
**Purpose:** Interactive and scripting CLI client. Connects via TLS to a Core or Replica, parses command-line arguments into RESP3, sends them, and prints responses.

Key contents:
- `repl/` — Interactive REPL with readline support
- `commands/` — Argument parsing for all supported commands
- `output/` — Response formatting (table, raw, JSON)

### `mneme-client`

**Type:** Library  
**Purpose:** Async Rust client library for embedding MnemeCache access in other Rust applications. Wraps the TLS connection and provides a typed API.

Key contents:
- `connection/` — Async TLS connection pool
- `pipeline/` — Request pipelining
- `commands/` — Typed command methods (`get`, `set`, `del`, …)
- `error/` — Client error types

Usage:
```toml
[dependencies]
mneme-client = { path = "../mneme-client" }
# or from crates.io once published:
# mneme-client = "0.1"
```

```rust
use mneme_client::Client;

let client = Client::connect("127.0.0.1:6379")
    .insecure()
    .auth("admin", "secret")
    .await?;

client.set("hello", "world").await?;
let value: String = client.get("hello").await?.unwrap();
```

### `mneme-bench`

**Type:** Binary  
**Purpose:** Performance benchmarks using `criterion` and `perf-event` for hardware performance counters.

> ⚠️ Requires Linux and `perf_event_open(2)`. Excluded from the default Docker build. Run with:
```bash
cargo bench -p mneme-bench
```

Key contents:
- `benches/` — Criterion benchmarks for GET/SET throughput, LRU eviction, WAL write latency

---

## Workspace Dependencies

Shared version pins in root `Cargo.toml`:

```toml
[workspace.dependencies]
tokio     = { version = "1", features = ["full"] }
serde     = { version = "1", features = ["derive"] }
tracing   = "0.1"
rustls    = "0.23"
tokio-rustls = "0.26"
bytes     = "1"
thiserror = "1"
anyhow    = "1"
```

> **Note:** `prost = { version = "0.12" }` is declared in workspace dependencies but currently unused. It can be removed.

> **Note:** `serde_json = "1"` in `mneme-core/Cargo.toml` is not declared at the workspace level. Should be added to `[workspace.dependencies]` for version consistency.

---

## Dependency Graph (simplified)

```
mneme-cli      ──► mneme-common
mneme-client   ──► mneme-common
mneme-bench    ──► mneme-common, mneme-client
mneme-keeper   ──► mneme-common
mneme-core     ──► mneme-common
```

No crate depends on another crate's binary. `mneme-core` and `mneme-keeper` are independent processes that communicate over the network.