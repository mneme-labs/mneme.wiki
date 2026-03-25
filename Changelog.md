# Changelog

All notable changes to MnemeCache are documented here.

---

## Unreleased

### Fixed
- `Dockerfile`: `linux-headers-generic` replaced with `linux-libc-dev` (Ubuntu package was used on Debian base image — caused build failure)
- `Dockerfile`: Removed duplicate `COPY docker/` that was clobbering `/etc/mneme/` configs
- `Dockerfile`: Added `netcat-openbsd` to runtime image (used by entrypoint scripts for port-wait; was missing)
- `Dockerfile`: Removed broken `tester` stage from default build path (integration tests were never running during `docker build .`)
- `entrypoint-*.sh`: Removed `[[ ]]` bash conditionals — replaced with POSIX `[ ]` for compatibility
- `setup-linux.sh`: Fixed `local` keyword used outside function bodies (causes `bash: local: can only be used in a function`)
- `setup-linux.sh`: Fixed `do_uninstall` function defined inside `if` block — was undefined when `TOPOLOGY` env var was pre-set
- `docker-compose.yml`: Normalized `KEEPER_POOL_BYTES` default to `512mb` (was `2gb` in compose but `512mb` in TOML config — env var was set but ignored by entrypoint)
- `docker/configs/keeper-*.toml`: `node_id` values (`hypnos-1`, `hypnos-2`, `hypnos-3`) do not match container hostnames or `KEEPER_NODE_ID` env var values (`keeper-1`, `keeper-2`, `keeper-3`) — causes `keeper-list` to show mismatched names

### Added
- `Dockerfile`: Four named build targets for node-type specific images: `runtime-solo`, `runtime-core`, `runtime-keeper`, `runtime-replica`
- `push-dockerhub.sh`: Manual script to build and push all node-type images to Docker Hub with multi-arch support
- `.github/workflows/docker-publish.yml`: GitHub Actions workflow to automatically publish all node-type images to Docker Hub on push to main and version tags
- `docker-compose.yml`: Added `ha` profile (3-Core Raft cluster + 2 Keepers)
- `docker-compose.yml`: Added `replica-2` service to `full` profile
- `docker-compose.yml`: Added `monitoring` profile (Prometheus + Grafana standalone)

### Known Issues
- All Keepers share Core's `node.key` — each should have a unique key pair. Tracked for fix.
- Default `cluster_secret` and `join_token` are baked into Docker images — entrypoints do not reject startup with default secrets.
- `build.rs` at workspace root does nothing — platform cfg flags require `build.rs` in each crate directory.
- `prost` declared in workspace dependencies but unused by any crate.
- `serde_json` in `mneme-core/Cargo.toml` not declared in workspace dependencies.

---

## v1.0.0 — Initial Release

### Added
- Solo mode: Core + embedded Keeper in single process
- Core node: TLS client listener, LRU in-memory store, WAL, Keeper streaming
- Keeper node: WAL drain, segment storage, snapshot compaction
- Read Replica: eventual consistency subscriber mode
- HA mode (beta): 3-node Raft consensus
- `mneme-cli`: Interactive REPL and scriptable CLI
- `mneme-client`: Async Rust client library
- Docker support: multi-stage build with cargo-chef for layer caching
- Docker Compose profiles: solo, cluster, replica, full, monitoring
- Kubernetes manifests: namespace, secrets, Core/Keeper/Replica StatefulSets
- Prometheus metrics on all nodes
- Grafana dashboard
- Linux setup script with systemd service generation
- Auto-generated TLS certificates with shared CA across cluster nodes