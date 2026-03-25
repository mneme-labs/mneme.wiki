<html><head></head><body><h1>TLS &amp; Security</h1>
<h2>Overview</h2>
<p>MnemeCache uses TLS everywhere:</p>
<ul>
<li><strong>Client → Core/Replica:</strong> TLS (server-side certificate, client authenticates via password)</li>
<li><strong>Core ↔ Keeper:</strong> mutual TLS (mTLS) — both sides present certificates</li>
<li><strong>Core ↔ Replica:</strong> mutual TLS (mTLS)</li>
<li><strong>Core ↔ Core (Raft):</strong> mutual TLS (mTLS)</li>
<li><strong>Metrics endpoint (<code>:9090</code>):</strong> Plain HTTP, no TLS — restrict access via firewall/network policy</li>
</ul>
<hr>
<h2>Auto-Generated Certificates (Development / Docker)</h2>
<p>On first boot, a Core node with <code>auto_generate = true</code> will:</p>
<ol>
<li>Generate a <strong>self-signed CA</strong> (<code>ca.crt</code> + <code>ca.key</code>)</li>
<li>Generate a <strong>node certificate</strong> signed by the CA (<code>node.crt</code> + <code>node.key</code>)</li>
<li>Write both to <code>data_dir</code> (default <code>/var/lib/mneme/</code>)</li>
<li>In Docker: publish <code>ca.crt</code>, <code>node.crt</code>, and <code>node.key</code> to the shared <code>/certs</code> volume</li>
</ol>
<p>Keeper and Replica containers wait for <code>/certs/ca.crt</code> to appear before starting, then copy it to their own <code>data_dir</code>. This means <strong>all nodes in a single-Core deployment share one CA root</strong>.</p>
<blockquote>
<p>⚠️ <strong>Limitation:</strong> All Keepers and Replicas currently use the same node cert/key as Core. Each node should have its own key pair signed by the shared CA. This is a known issue tracked for a future release.</p>
</blockquote>
<hr>
<h2>Production Certificate Management</h2>
<p>For production deployments, provide your own certificates instead of using auto-generation.</p>
<h3>Using a custom CA</h3>
<ol>
<li>Generate a CA (or use your internal PKI):</li>
</ol>
<pre><code class="language-bash"># Generate CA key and cert
openssl genrsa -out ca.key 4096
openssl req -new -x509 -key ca.key -out ca.crt -days 3650 \
  -subj "/CN=MnemeCache CA/O=YourOrg"
</code></pre>
<ol start="2">
<li>Generate a cert for each node:</li>
</ol>
<pre><code class="language-bash"># Core node
openssl genrsa -out core.key 2048
openssl req -new -key core.key -out core.csr \
  -subj "/CN=mneme-core/O=YourOrg"
openssl x509 -req -in core.csr -CA ca.crt -CAkey ca.key \
  -CAcreateserial -out core.crt -days 365 \
  -extfile &lt;(echo "subjectAltName=DNS:mneme-core,IP:10.0.0.1")

# Repeat for each keeper and replica with appropriate CN and SAN
</code></pre>
<ol start="3">
<li>Mount the certs into your containers:</li>
</ol>
<pre><code class="language-bash">docker run -d \
  -v /path/to/certs/ca.crt:/var/lib/mneme/ca.crt:ro \
  -v /path/to/certs/core.crt:/var/lib/mneme/node.crt:ro \
  -v /path/to/certs/core.key:/var/lib/mneme/node.key:ro \
  mnemecache:core
</code></pre>
<ol start="4">
<li>Disable auto-generation in the config:</li>
</ol>
<pre><code class="language-toml">[tls]
auto_generate = false
ca_cert   = "/var/lib/mneme/ca.crt"
node_cert = "/var/lib/mneme/node.crt"
node_key  = "/var/lib/mneme/node.key"
</code></pre>
<h3>Using cert-manager (Kubernetes)</h3>
<p>If deploying to Kubernetes, use cert-manager to issue and rotate certificates automatically. See <a href="https://claude.ai/chat/Kubernetes">Kubernetes</a> for details.</p>
<hr>
<h2>Client Authentication</h2>
<p>MnemeCache uses <strong>username + password</strong> authentication for client connections. Credentials are stored in <code>users.db</code> (SQLite) at <code>data_dir/users.db</code>.</p>
<h3>Creating users</h3>
<p>The <code>mneme-core adduser</code> subcommand creates users at startup (before the server starts listening):</p>
<pre><code class="language-bash">mneme-core --config /etc/mneme/core.toml adduser \
  --username alice \
  --password supersecret \
  --role readwrite

mneme-core --config /etc/mneme/core.toml adduser \
  --username readonly-service \
  --password password123 \
  --role readonly
</code></pre>
<h3>Roles</h3>

Role | Permissions
-- | --
admin | All commands including user management and config reload
readwrite | GET, SET, DEL, INCR, and all data commands
readonly | GET and read-only data commands only

</body></html># TLS & Security

## Overview

MnemeCache uses TLS everywhere:

- **Client → Core/Replica:** TLS (server-side certificate, client authenticates via password)
- **Core ↔ Keeper:** mutual TLS (mTLS) — both sides present certificates
- **Core ↔ Replica:** mutual TLS (mTLS)
- **Core ↔ Core (Raft):** mutual TLS (mTLS)
- **Metrics endpoint (`:9090`):** Plain HTTP, no TLS — restrict access via firewall/network policy

---

## Auto-Generated Certificates (Development / Docker)

On first boot, a Core node with `auto_generate = true` will:

1. Generate a **self-signed CA** (`ca.crt` + `ca.key`)
2. Generate a **node certificate** signed by the CA (`node.crt` + `node.key`)
3. Write both to `data_dir` (default `/var/lib/mneme/`)
4. In Docker: publish `ca.crt`, `node.crt`, and `node.key` to the shared `/certs` volume

Keeper and Replica containers wait for `/certs/ca.crt` to appear before starting, then copy it to their own `data_dir`. This means **all nodes in a single-Core deployment share one CA root**.

> ⚠️ **Limitation:** All Keepers and Replicas currently use the same node cert/key as Core. Each node should have its own key pair signed by the shared CA. This is a known issue tracked for a future release.

---

## Production Certificate Management

For production deployments, provide your own certificates instead of using auto-generation.

### Using a custom CA

1. Generate a CA (or use your internal PKI):

```bash
# Generate CA key and cert
openssl genrsa -out ca.key 4096
openssl req -new -x509 -key ca.key -out ca.crt -days 3650 \
  -subj "/CN=MnemeCache CA/O=YourOrg"
```

2. Generate a cert for each node:

```bash
# Core node
openssl genrsa -out core.key 2048
openssl req -new -key core.key -out core.csr \
  -subj "/CN=mneme-core/O=YourOrg"
openssl x509 -req -in core.csr -CA ca.crt -CAkey ca.key \
  -CAcreateserial -out core.crt -days 365 \
  -extfile <(echo "subjectAltName=DNS:mneme-core,IP:10.0.0.1")

# Repeat for each keeper and replica with appropriate CN and SAN
```

3. Mount the certs into your containers:

```bash
docker run -d \
  -v /path/to/certs/ca.crt:/var/lib/mneme/ca.crt:ro \
  -v /path/to/certs/core.crt:/var/lib/mneme/node.crt:ro \
  -v /path/to/certs/core.key:/var/lib/mneme/node.key:ro \
  mnemecache:core
```

4. Disable auto-generation in the config:

```toml
[tls]
auto_generate = false
ca_cert   = "/var/lib/mneme/ca.crt"
node_cert = "/var/lib/mneme/node.crt"
node_key  = "/var/lib/mneme/node.key"
```

### Using cert-manager ([Kubernetes](https://claude.ai/chat/Kubernetes))

If deploying to Kubernetes, use cert-manager to issue and rotate certificates automatically. See [Kubernetes](Kubernetes) for details.

---

## Client Authentication

MnemeCache uses **username + password** authentication for client connections. Credentials are stored in `users.db` (SQLite) at `data_dir/users.db`.

### Creating users

The `mneme-core adduser` subcommand creates users at startup (before the server starts listening):

```bash
mneme-core --config /etc/mneme/core.toml adduser \
  --username alice \
  --password supersecret \
  --role readwrite

mneme-core --config /etc/mneme/core.toml adduser \
  --username readonly-service \
  --password password123 \
  --role readonly
```

### Roles

| Role | Permissions |
|------|-------------|
| `admin` | All commands including user management and config reload |
| `readwrite` | GET, SET, DEL, INCR, and all data commands |
| `readonly` | GET and read-only data commands only |

### Docker entrypoint bootstrap

The entrypoint scripts automatically create an `admin` user on startup using `MNEME_ADMIN_PASSWORD`:

```bash
mneme-core --config "$CONFIG" adduser \
  --username admin \
  --password "$MNEME_ADMIN_PASSWORD" \
  --role admin
```

This is idempotent — if the user already exists the command is a no-op.

---

## Cluster Authentication

Internal cluster traffic (Core ↔ Keeper, Core ↔ Replica) uses two shared secrets in addition to mTLS:

```toml
[replication]
cluster_secret = "..."  # Shared secret for cluster membership
join_token     = "..."  # Token required to register as a Keeper or Replica
```

**Generate strong values for production:**
```bash
openssl rand -hex 32
```

These values must match across all nodes in the cluster.

---

## Protecting the Metrics Endpoint

The Prometheus `/metrics` endpoint on port `9090` is plain HTTP with no authentication. It exposes memory usage, hit/miss rates, and connection counts — potentially sensitive information.

Restrict access via one of:
- Docker network — put metrics on an internal Docker network not exposed to the host
- Firewall rule — allow `9090` only from your Prometheus scraper's IP
- Reverse proxy — put Nginx or Caddy in front with basic auth
- Kubernetes NetworkPolicy — restrict pod-to-pod traffic to the metrics port

---

## Known Security Issues

| Issue | Severity | Status |
|-------|----------|--------|
| All Keepers share Core's private key (`node.key`) | Medium | Tracked for fix |
| Default `cluster_secret` / `join_token` in Docker images | High | **Change before production deployment** |
| Metrics endpoint has no authentication | Low | By design; restrict via network policy |
| No certificate rotation support | Medium | Planned |
| `users.db` is SQLite with no encryption at rest | Low | Data is in RAM; disk is WAL only |