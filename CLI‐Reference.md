<html><head></head><body><h1>CLI Reference</h1>
<p><code>mneme-cli</code> is the command-line client for MnemeCache. It speaks the same Redis protocol as any Redis client library.</p>
<h2>Installation</h2>
<pre><code class="language-bash"># From a running container
docker exec -it mneme mneme-cli --help

# Or copy the binary from the image
docker run --rm mnemecache:latest cat /usr/local/bin/mneme-cli &gt; /usr/local/bin/mneme-cli
chmod +x /usr/local/bin/mneme-cli

# From source
cargo build --release -p mneme-cli
sudo cp target/release/mneme-cli /usr/local/bin/
</code></pre>
<hr>
<h2>Connection Flags</h2>

Flag | Default | Description
-- | -- | --
-h, --host | 127.0.0.1 | Server hostname or IP
-p, --port | 6379 | Server port
-u, --username | — | Username (required)
-P, --password | — | Password (required)
--insecure | false | Skip TLS certificate verification
--cacert <path> | — | Path to CA certificate for TLS verification
--tls | true | TLS is always on; this flag is accepted for Redis CLI compatibility


<h3>Examples</h3>
<pre><code class="language-bash"># Development (skip cert verification)
mneme-cli --insecure -u admin -p secret ping

# Production (verify against CA)
mneme-cli --cacert /etc/mneme/ca.crt -u admin -p secret ping

# Connect to read replica
mneme-cli --insecure --port 6380 -u admin -p secret ping

# Connect to a remote server
mneme-cli -h 10.0.0.5 --insecure -u admin -p secret ping
</code></pre>
<hr>
<h2>Data Commands</h2>
<h3>String operations</h3>
<pre><code class="language-bash"># SET a key
mneme-cli --insecure -u admin -p secret set mykey "hello world"
# → OK

# GET a key
mneme-cli --insecure -u admin -p secret get mykey
# → hello world

# SET with expiry (seconds)
mneme-cli --insecure -u admin -p secret set session:abc "data" ex 3600

# SET with expiry (milliseconds)
mneme-cli --insecure -u admin -p secret set session:abc "data" px 3600000

# SET only if key does not exist
mneme-cli --insecure -u admin -p secret set lock:resource "1" nx

# SET only if key exists
mneme-cli --insecure -u admin -p secret set mykey "updated" xx

# GET and delete atomically
mneme-cli --insecure -u admin -p secret getdel mykey

# GET and set new expiry
mneme-cli --insecure -u admin -p secret getex mykey ex 60
</code></pre>
<h3>Counters</h3>
<pre><code class="language-bash">mneme-cli --insecure -u admin -p secret set counter 10
mneme-cli --insecure -u admin -p secret incr counter       # → 11
mneme-cli --insecure -u admin -p secret incrby counter 5   # → 16
mneme-cli --insecure -u admin -p secret decr counter       # → 15
mneme-cli --insecure -u admin -p secret decrby counter 3   # → 12
</code></pre>
<h3>Key management</h3>
<pre><code class="language-bash"># Delete one or more keys
mneme-cli --insecure -u admin -p secret del key1 key2 key3

# Check if keys exist (returns count of existing keys)
mneme-cli --insecure -u admin -p secret exists key1 key2

# Set expiry on an existing key
mneme-cli --insecure -u admin -p secret expire mykey 60
mneme-cli --insecure -u admin -p secret pexpire mykey 60000

# Get remaining TTL
mneme-cli --insecure -u admin -p secret ttl mykey    # seconds
mneme-cli --insecure -u admin -p secret pttl mykey   # milliseconds

# Remove expiry
mneme-cli --insecure -u admin -p secret persist mykey

# Get key type
mneme-cli --insecure -u admin -p secret type mykey

# Rename a key
mneme-cli --insecure -u admin -p secret rename oldkey newkey

# Rename only if newkey doesn't exist
mneme-cli --insecure -u admin -p secret renamenx oldkey newkey
</code></pre>
<h3>Bulk operations</h3>
<pre><code class="language-bash"># Set multiple keys atomically
mneme-cli --insecure -u admin -p secret mset k1 v1 k2 v2 k3 v3

# Get multiple keys
mneme-cli --insecure -u admin -p secret mget k1 k2 k3

# Set multiple keys only if none exist
mneme-cli --insecure -u admin -p secret msetnx k1 v1 k2 v2
</code></pre>
<h3>Scan / pattern matching</h3>
<pre><code class="language-bash"># Scan keys with pattern (cursor-based — does not block)
mneme-cli --insecure -u admin -p secret scan 0 match "session:*" count 100

# Keys command (blocks — avoid on large datasets)
mneme-cli --insecure -u admin -p secret keys "session:*"
</code></pre>
<hr>
<h2>Server Commands</h2>
<pre><code class="language-bash"># Ping
mneme-cli --insecure -u admin -p secret ping
# → PONG

# Ping with message
mneme-cli --insecure -u admin -p secret ping "hello"
# → hello

# Number of keys in the store
mneme-cli --insecure -u admin -p secret dbsize

# Server info (memory, connections, replication status, etc.)
mneme-cli --insecure -u admin -p secret info

# Flush all keys (DANGEROUS — removes everything)
mneme-cli --insecure -u admin -p secret flushall

# Flush async (non-blocking)
mneme-cli --insecure -u admin -p secret flushall async

# Force a snapshot/checkpoint
mneme-cli --insecure -u admin -p secret bgsave

# Get server time
mneme-cli --insecure -u admin -p secret time
</code></pre>
<hr>
<h2>Replication / Cluster Commands (admin only)</h2>
<pre><code class="language-bash"># Replication info
mneme-cli --insecure -u admin -p secret info replication

# List connected Keepers
mneme-cli --insecure -u admin -p secret keeper-list

# List connected Replicas
mneme-cli --insecure -u admin -p secret replica-list

# WAL status
mneme-cli --insecure -u admin -p secret wal-status
</code></pre>
<hr>
<h2>Interactive Mode</h2>
<p>Run <code>mneme-cli</code> without a command to open an interactive REPL:</p>
<pre><code class="language-bash">mneme-cli --insecure -u admin -p secret
127.0.0.1:6379&gt; ping
PONG
127.0.0.1:6379&gt; set hello world
OK
127.0.0.1:6379&gt; get hello
"world"
127.0.0.1:6379&gt; quit
</code></pre>
<hr>
<h2>Scripting</h2>
<p><code>mneme-cli</code> exits with code <code>0</code> on success and non-zero on error. Use <code>--no-auth-warning</code> in scripts to suppress password warnings:</p>
<pre><code class="language-bash">#!/bin/bash
set -e

MCLI="mneme-cli --insecure -u admin -p ${MNEME_ADMIN_PASSWORD}"

# Check connectivity
$MCLI ping &gt; /dev/null || { echo "MnemeCache not reachable"; exit 1; }

# Read a value
VALUE=$($MCLI get mykey)
echo "Value: $VALUE"

# Set a value
$MCLI set deploy:version "v1.2.0"
</code></pre></body></html>