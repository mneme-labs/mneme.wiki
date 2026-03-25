# Getting Started

## Prerequisites

- **Docker** 24+ (for container-based setup)
- **Rust** 1.75+ (for building from source)
- **Linux** x86_64 or arm64 (macOS supported for development builds)

---

## Option A — Docker (recommended)

### 1. Pull and run a solo node

```bash
docker run -d \
  --name mneme \
  -p 6379:6379 \
  -p 9090:9090 \
  -e MNEME_ADMIN_PASSWORD=mysecret \
  mnemecache:latest
```

The container starts in **solo mode** by default. Data is persisted to an anonymous Docker volume.

### 2. Verify it's running

```bash
# Health check (Prometheus metrics endpoint — no auth required)
curl -sf http://localhost:9090/metrics | head -5

# Connect with the CLI
docker run --rm --network host mnemecache:latest \
  mneme-cli --insecure -u admin -p mysecret ping
# → PONG
```

### 3. Try some commands

```bash
# Alias for convenience
alias mcli='docker run --rm --network host mnemecache:latest mneme-cli --insecure -u admin -p mysecret'

mcli set hello "world"
# → OK

mcli get hello
# → world

mcli set counter 0
mcli incr counter
mcli incr counter
mcli get counter
# → 2

mcli del hello counter
# → 2

mcli ping
# → PONG
```

### 4. Persist data to a named volume

```bash
docker run -d \
  --name mneme \
  -p 6379:6379 \
  -p 9090:9090 \
  -e MNEME_ADMIN_PASSWORD=mysecret \
  -v mneme-data:/var/lib/mneme \
  mnemecache:latest
```

Data now survives `docker stop` / `docker start`.

---

## Option B — Docker Compose

### Solo node

```bash
# Clone the repository
git clone https://github.com/your-org/mnemecache.git
cd mnemecache

# Start solo node
docker compose --profile solo up -d

# Tail logs
docker compose --profile solo logs -f
```

### Cluster (Core + 2 Keepers)

```bash
docker compose --profile cluster up -d

# Watch all services come up
docker compose --profile cluster ps
```

### Full stack (Core + 3 Keepers + 2 Replicas + Prometheus + Grafana)

```bash
docker compose --profile full up -d

# Grafana → http://localhost:3000  (admin / admin)
# Prometheus → http://localhost:9094
```

### Tear down

```bash
# Stop and remove containers (keeps volumes)
docker compose down

# Stop and remove everything including volumes
docker compose down -v
```

---

## Option C — Build from Source

### 1. Install Rust

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
source "$HOME/.cargo/env"
```

### 2. Install system dependencies

**Debian / Ubuntu:**
```bash
sudo apt-get install -y \
  clang libclang-dev pkg-config cmake \
  linux-libc-dev ca-certificates
```

**Fedora / RHEL:**
```bash
sudo dnf install -y \
  clang clang-devel pkgconf cmake \
  kernel-headers ca-certificates
```

**macOS (development only):**
```bash
brew install llvm pkg-config cmake
export LIBCLANG_PATH="$(brew --prefix llvm)/lib"
```

### 3. Build the workspace

```bash
git clone https://github.com/your-org/mnemecache.git
cd mnemecache

# Build all workspace members except bench
cargo build --release --workspace --exclude mneme-bench

# Binaries are in target/release/
ls target/release/mneme-{core,keeper,cli}
```

### 4. Run the setup script (Linux only)

The setup script installs binaries to `/usr/local/bin`, creates a `mneme` system user, generates a default config in `/etc/mneme/`, and registers systemd services.

```bash
sudo ./scripts/setup.sh
```

Follow the interactive prompts to choose a topology (solo, cluster, or replica).

### 5. Start the server manually

```bash
# Solo mode
RUST_LOG=info mneme-core --config /etc/mneme/solo.toml
```

---

## Connecting with a Redis Client

MnemeCache speaks the Redis Serialization Protocol (RESP). Any Redis client library works.

**Important:** MnemeCache requires TLS. Use `--tls` / `--insecure` flags or configure a CA cert.

### redis-cli

```bash
# Using --insecure (skip CA verification — development only)
redis-cli -h 127.0.0.1 -p 6379 --tls --insecure \
  --user admin --pass mysecret ping

# Using a CA cert
redis-cli -h 127.0.0.1 -p 6379 --tls \
  --cacert /path/to/ca.crt \
  --user admin --pass mysecret ping
```

### Python (redis-py)

```python
import redis
import ssl

r = redis.Redis(
    host="127.0.0.1",
    port=6379,
    username="admin",
    password="mysecret",
    ssl=True,
    ssl_cert_reqs=ssl.CERT_NONE,  # dev only; use ssl_ca_certs in production
)
r.ping()  # True
r.set("hello", "world")
r.get("hello")  # b'world'
```

### Node.js (ioredis)

```javascript
const Redis = require("ioredis");

const client = new Redis({
  host: "127.0.0.1",
  port: 6379,
  username: "admin",
  password: "mysecret",
  tls: { rejectUnauthorized: false }, // dev only
});

await client.ping(); // 'PONG'
await client.set("hello", "world");
await client.get("hello"); // 'world'
```

---