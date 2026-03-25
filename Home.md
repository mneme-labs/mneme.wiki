<html><head></head><body><h1>MnemeCache Wiki</h1>
<blockquote>
<p><strong>MnemeCache</strong> is a distributed, in-memory cache built in Rust. It speaks the Redis protocol over mutual TLS, persists data through a WAL + snapshot pipeline managed by dedicated Keeper nodes, and scales from a single-process solo deployment to a multi-node Raft cluster with read replicas.</p>
</blockquote>
<hr>
<h2>Navigation</h2>

Page | Description
-- | --
Architecture | Node types, data flow, replication, and consensus
Getting Started | Quickstart — solo node in 60 seconds
Configuration | All TOML settings, environment variables, and defaults
Node Types | Solo · Core · Keeper · Read Replica — what each does
Docker & Docker Compose | Build, run, and compose all node types
Docker Hub | Published images, tags, and pull commands
Kubernetes | Deploying to K8s with manifests and Kustomize
TLS & Security | Auto-generated certs, mTLS cluster trust, secret management
Monitoring | Prometheus metrics, Grafana dashboards, health checks
CLI Reference | mneme-cli command reference
Development | Building from source, running tests, contributing
Workspace Layout | Cargo workspace crates and what each does
Changelog | Release notes


<hr>
<h2>Project Status</h2>
<p>MnemeCache is under active development. The wire protocol, config format, and replication internals are <strong>not yet stable</strong>. Pin to a specific image tag in production.</p></body></html># MnemeCache Wiki

> **MnemeCache** is a distributed, in-memory cache built in Rust. It speaks the Redis protocol over mutual TLS, persists data through a WAL + snapshot pipeline managed by dedicated Keeper nodes, and scales from a single-process solo deployment to a multi-node Raft cluster with read replicas.

---

## Navigation

| Page | Description |
|------|-------------|
| [[Architecture](https://claude.ai/chat/Architecture)](Architecture) | Node types, data flow, replication, and consensus |
| [[Getting Started](https://claude.ai/chat/Getting-Started)](Getting-Started) | Quickstart — solo node in 60 seconds |
| [[Configuration](https://claude.ai/chat/Configuration)](Configuration) | All TOML settings, environment variables, and defaults |
| [[Node Types](https://claude.ai/chat/Node-Types)](Node-Types) | Solo · Core · Keeper · Read Replica — what each does |
| [[Docker & Docker Compose](https://claude.ai/chat/Docker)](Docker) | Build, run, and compose all node types |
| [[Docker Hub](https://claude.ai/chat/Docker-Hub)](Docker-Hub) | Published images, tags, and pull commands |
| [[Kubernetes](https://claude.ai/chat/Kubernetes)](Kubernetes) | Deploying to K8s with manifests and Kustomize |
| [[TLS & Security](https://claude.ai/chat/TLS-and-Security)](TLS-and-Security) | Auto-generated certs, mTLS cluster trust, secret management |
| [[Monitoring](https://claude.ai/chat/Monitoring)](Monitoring) | Prometheus metrics, Grafana dashboards, health checks |
| [[CLI Reference](https://claude.ai/chat/CLI-Reference)](CLI-Reference) | `mneme-cli` command reference |
| [[Development](https://claude.ai/chat/Development)](Development) | Building from source, running tests, contributing |
| [[Workspace Layout](https://claude.ai/chat/Workspace-Layout)](Workspace-Layout) | Cargo workspace crates and what each does |
| [[Changelog](https://claude.ai/chat/Changelog)](Changelog) | Release notes |

---

## Quick Links

```bash
# Solo node — 60 second start
docker run -d -p 6379:6379 -p 9090:9090 \
  -e MNEME_ADMIN_PASSWORD=secret \
  mnemecache:latest

# Connect
mneme-cli --insecure -u admin -p secret ping
# → PONG

# Cluster (Core + 2 Keepers)
docker compose --profile cluster up -d

# Full stack (Core + 3 Keepers + 2 Replicas + Prometheus + Grafana)
docker compose --profile full up -d
```

---

## Ports at a Glance

| Port | Protocol | Purpose |
|------|----------|---------|
| `6379` | TLS | Client connections (Redis protocol) |
| `6380–6381` | TLS | Read replica client ports |
| `7379` | mTLS | Internal replication — Keepers and Raft peers connect here |
| `9090` | HTTP | Prometheus `/metrics` endpoint |
| `3000` | HTTP | Grafana dashboard (when monitoring profile active) |

---

## Project Status

MnemeCache is under active development. The wire protocol, config format, and replication internals are **not yet stable**. Pin to a specific image tag in production.