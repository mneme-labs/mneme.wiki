<html><head></head><body><h1>Development</h1>
<h2>Prerequisites</h2>
<ul>
<li><strong>Rust</strong> 1.75+ (<code>rustup update stable</code>)</li>
<li><strong>clang</strong> and <strong>libclang-dev</strong> (for bindgen / perf-event crate)</li>
<li><strong>pkg-config</strong>, <strong>cmake</strong></li>
<li><strong>Linux kernel headers</strong> (<code>linux-libc-dev</code> on Debian, <code>kernel-headers</code> on Fedora)</li>
<li>Docker (optional, for integration tests)</li>
</ul>
<hr>
<h2>Building from Source</h2>
<pre><code class="language-bash">git clone https://github.com/your-org/mnemecache.git
cd mnemecache

# Build all workspace members except bench (recommended for development)
cargo build --workspace --exclude mneme-bench

# Release build
cargo build --release --workspace --exclude mneme-bench

# Build a specific crate
cargo build -p mneme-core
cargo build -p mneme-cli
</code></pre>
<h3>Build flags</h3>
<p>MnemeCache's <code>build.rs</code> emits platform cfg flags used in conditional compilation:</p>

cfg flag | Set when
-- | --
mneme_linux | Target OS is Linux
mneme_unix | Target OS is Unix (Linux, macOS)
mneme_x86_64 | Target arch is x86_64


<blockquote>
<p><strong>Note:</strong> <code>build.rs</code> must be in each crate's directory, not the workspace root. If you add a new crate that uses platform-specific code, copy <code>build.rs</code> from <code>mneme-core/</code>.</p>
</blockquote>
<hr>
<h2>Running Tests</h2>
<h3>Unit tests</h3>
<pre><code class="language-bash"># All unit tests
cargo test --workspace --exclude mneme-bench

# Specific crate
cargo test -p mneme-core

# Specific test
cargo test -p mneme-core -- test_lru_eviction
</code></pre>
<h3>Integration tests</h3>
<p>Integration tests start a real server on loopback and require Linux (they use <code>SO_REUSEPORT</code>):</p>
<pre><code class="language-bash"># Run solo integration tests
cargo test -p mneme-core --test integration_solo

# Run data-type integration tests
cargo test -p mneme-core --test integration_data_types

# Run all integration tests
cargo test -p mneme-core --tests
</code></pre>
<h3>Docker-based integration tests</h3>
<pre><code class="language-bash"># Start the cluster
docker compose --profile cluster up -d

# Run smoke tests
docker compose --profile cluster --profile cluster-test run --rm smoke-test

# Run full integration tests
docker compose --profile cluster --profile cluster-test run --rm integration-test

# Tear down
docker compose --profile cluster down
</code></pre>
<hr>
<h2>Workspace Layout</h2>
<p>See <a href="https://claude.ai/chat/Workspace-Layout">Workspace Layout</a> for details on each crate.</p>
<pre><code>mnemecache/
├── Cargo.toml          # Workspace manifest
├── Cargo.lock
├── build.rs            # ⚠️ DEAD CODE — does not run (workspace root has no [package])
│                       #   Platform cfg flags must be in each crate's build.rs
├── mneme-common/       # Shared types, protocol, errors
├── mneme-core/         # Core server binary
│   └── build.rs        # Emits mneme_linux, mneme_unix, mneme_x86_64 cfg flags
├── mneme-keeper/       # Keeper binary
│   └── build.rs        # Same cfg flags as core
├── mneme-bench/        # Benchmarks (requires perf-event — Linux only)
├── mneme-cli/          # CLI client binary
├── mneme-client/       # Rust client library (for embedding in other Rust apps)
├── docker/             # Docker entrypoints, configs, test scripts
├── config/             # Reference configs for Linux native setup
├── k8s/                # Kubernetes manifests
└── scripts/            # Linux setup scripts
</code></pre>
<hr>
<h2>Code Style</h2>
<pre><code class="language-bash"># Format all code
cargo fmt --all

# Lint
cargo clippy --all-targets --all-features -- -D warnings

# Both (run before committing)
cargo fmt --all &amp;&amp; cargo clippy --all-targets --all-features -- -D warnings
</code></pre>
<hr>
<h2>Making Changes to Configs</h2>
<ul>
<li><strong><code>docker/configs/</code></strong> — configs baked into the Docker image. Used by all Docker/Compose deployments.</li>
<li><strong><code>config/</code></strong> — reference templates used by the Linux <code>setup-linux.sh</code> script. Not used by Docker.</li>
</ul>
<p>When adding a new config option:</p>
<ol>
<li>Add it to the appropriate <code>docker/configs/*.toml</code> files</li>
<li>Add it to the matching <code>config/*.toml</code> reference template</li>
<li>Document it in <a href="https://claude.ai/chat/Configuration">Configuration</a></li>
</ol>
<hr>
<h2>Adding a New Crate</h2>
<pre><code class="language-bash">cargo new --lib my-crate

# Add to workspace Cargo.toml
# [workspace]
# members = [..., "my-crate"]

# Add workspace dependencies
# [dependencies]
# mneme-common = { path = "../mneme-common" }
</code></pre>
<p>If the crate needs platform-specific code:</p>
<pre><code class="language-bash">cp mneme-core/build.rs my-crate/build.rs
</code></pre>
<hr>
<h2>Known Development Gotchas</h2>
<h3><code>mneme-bench</code> requires <code>perf_event_open</code></h3>
<p>The <code>mneme-bench</code> crate uses the <code>perf-event</code> crate which calls <code>perf_event_open(2)</code>. This syscall may be blocked by:</p>
<ul>
<li>Docker's default seccomp profile (use <code>--security-opt seccomp=unconfined</code> for bench containers)</li>
<li><code>kernel.perf_event_paranoid</code> set to 3 (set to 1: <code>sysctl -w kernel.perf_event_paranoid=1</code>)</li>
<li>Non-Linux OSes (use <code>--exclude mneme-bench</code> on macOS)</li>
</ul>
<h3><code>build.rs</code> at workspace root does nothing</h3>
<p>There is a <code>build.rs</code> in the repository root. In Cargo, <code>build.rs</code> is only executed for crates with a <code>[package]</code> section in their <code>Cargo.toml</code>. The workspace root has no <code>[package]</code>, so this file is never run. Platform cfg flags (<code>mneme_linux</code>, etc.) are only set by the <code>build.rs</code> files inside each crate.</p>
<h3><code>linux-headers-generic</code> vs <code>linux-libc-dev</code></h3>
<p>The Docker builder uses <code>linux-libc-dev</code> (Debian package). If you see <code>linux-headers-generic is not available</code> during a Docker build, you are mixing Ubuntu package names into a Debian base image. Use <code>linux-libc-dev</code>.</p>
<hr>
<h2>Submitting a PR</h2>
<ol>
<li>Fork the repository and create a branch: <code>git checkout -b feat/my-feature</code></li>
<li>Make changes, add tests where applicable</li>
<li>Run <code>cargo fmt --all &amp;&amp; cargo clippy --all-targets -- -D warnings</code></li>
<li>Run <code>cargo test --workspace --exclude mneme-bench</code></li>
<li>Push and open a pull request against <code>main</code></li>
<li>CI will run tests, clippy, and build the Docker image (without pushing)</li>
</ol>
<p>For significant changes, open an issue first to discuss the design.</p></body></html># Development

## Prerequisites

- **Rust** 1.75+ (`rustup update stable`)
- **clang** and **libclang-dev** (for bindgen / perf-event crate)
- **pkg-config**, **cmake**
- **Linux kernel headers** (`linux-libc-dev` on Debian, `kernel-headers` on Fedora)
- Docker (optional, for integration tests)

---

## Building from Source

```bash
git clone https://github.com/your-org/mnemecache.git
cd mnemecache

# Build all workspace members except bench (recommended for development)
cargo build --workspace --exclude mneme-bench

# Release build
cargo build --release --workspace --exclude mneme-bench

# Build a specific crate
cargo build -p mneme-core
cargo build -p mneme-cli
```

### Build flags

MnemeCache's `build.rs` emits platform cfg flags used in conditional compilation:

| cfg flag | Set when |
|----------|---------|
| `mneme_linux` | Target OS is Linux |
| `mneme_unix` | Target OS is Unix (Linux, macOS) |
| `mneme_x86_64` | Target arch is x86_64 |

> **Note:** `build.rs` must be in each crate's directory, not the workspace root. If you add a new crate that uses platform-specific code, copy `build.rs` from `mneme-core/`.

---

## Running Tests

### Unit tests

```bash
# All unit tests
cargo test --workspace --exclude mneme-bench

# Specific crate
cargo test -p mneme-core

# Specific test
cargo test -p mneme-core -- test_lru_eviction
```

### Integration tests

Integration tests start a real server on loopback and require Linux (they use `SO_REUSEPORT`):

```bash
# Run solo integration tests
cargo test -p mneme-core --test integration_solo

# Run data-type integration tests
cargo test -p mneme-core --test integration_data_types

# Run all integration tests
cargo test -p mneme-core --tests
```

### Docker-based integration tests

```bash
# Start the cluster
docker compose --profile cluster up -d

# Run smoke tests
docker compose --profile cluster --profile cluster-test run --rm smoke-test

# Run full integration tests
docker compose --profile cluster --profile cluster-test run --rm integration-test

# Tear down
docker compose --profile cluster down
```

---

## [Workspace Layout](https://claude.ai/chat/Workspace-Layout)

See [Workspace Layout](Workspace-Layout) for details on each crate.

```
mnemecache/
├── Cargo.toml          # Workspace manifest
├── Cargo.lock
├── build.rs            # ⚠️ DEAD CODE — does not run (workspace root has no [package])
│                       #   Platform cfg flags must be in each crate's build.rs
├── mneme-common/       # Shared types, protocol, errors
├── mneme-core/         # Core server binary
│   └── build.rs        # Emits mneme_linux, mneme_unix, mneme_x86_64 cfg flags
├── mneme-keeper/       # Keeper binary
│   └── build.rs        # Same cfg flags as core
├── mneme-bench/        # Benchmarks (requires perf-event — Linux only)
├── mneme-cli/          # CLI client binary
├── mneme-client/       # Rust client library (for embedding in other Rust apps)
├── docker/             # Docker entrypoints, configs, test scripts
├── config/             # Reference configs for Linux native setup
├── k8s/                # Kubernetes manifests
└── scripts/            # Linux setup scripts
```

---

## Code Style

```bash
# Format all code
cargo fmt --all

# Lint
cargo clippy --all-targets --all-features -- -D warnings

# Both (run before committing)
cargo fmt --all && cargo clippy --all-targets --all-features -- -D warnings
```

---

## Making Changes to Configs

- **`docker/configs/`** — configs baked into the Docker image. Used by all Docker/Compose deployments.
- **`config/`** — reference templates used by the Linux `setup-linux.sh` script. Not used by Docker.

When adding a new config option:
1. Add it to the appropriate `docker/configs/*.toml` files
2. Add it to the matching `config/*.toml` reference template
3. Document it in [[Configuration](https://claude.ai/chat/Configuration)](Configuration)

---

## Adding a New Crate

```bash
cargo new --lib my-crate

# Add to workspace Cargo.toml
# [workspace]
# members = [..., "my-crate"]

# Add workspace dependencies
# [dependencies]
# mneme-common = { path = "../mneme-common" }
```

If the crate needs platform-specific code:
```bash
cp mneme-core/build.rs my-crate/build.rs
```

---

## Known Development Gotchas

### `mneme-bench` requires `perf_event_open`
The `mneme-bench` crate uses the `perf-event` crate which calls `perf_event_open(2)`. This syscall may be blocked by:
- Docker's default seccomp profile (use `--security-opt seccomp=unconfined` for bench containers)
- `kernel.perf_event_paranoid` set to 3 (set to 1: `sysctl -w kernel.perf_event_paranoid=1`)
- Non-Linux OSes (use `--exclude mneme-bench` on macOS)

### `build.rs` at workspace root does nothing
There is a `build.rs` in the repository root. In Cargo, `build.rs` is only executed for crates with a `[package]` section in their `Cargo.toml`. The workspace root has no `[package]`, so this file is never run. Platform cfg flags (`mneme_linux`, etc.) are only set by the `build.rs` files inside each crate.

### `linux-headers-generic` vs `linux-libc-dev`
The Docker builder uses `linux-libc-dev` (Debian package). If you see `linux-headers-generic is not available` during a Docker build, you are mixing Ubuntu package names into a Debian base image. Use `linux-libc-dev`.

---

## Submitting a PR

1. Fork the repository and create a branch: `git checkout -b feat/my-feature`
2. Make changes, add tests where applicable
3. Run `cargo fmt --all && cargo clippy --all-targets -- -D warnings`
4. Run `cargo test --workspace --exclude mneme-bench`
5. Push and open a pull request against `main`
6. CI will run tests, clippy, and build the Docker image (without pushing)

For significant changes, open an issue first to discuss the design.