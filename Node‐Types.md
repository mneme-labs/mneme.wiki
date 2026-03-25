<html><head></head><body><h1>Node Types</h1>
<p>MnemeCache has four node roles. Each is a different entrypoint and config on the same set of binaries.</p>
<hr>
<h2>Solo</h2>
<p><strong>Binary:</strong> <code>mneme-core</code><br>
<strong>Config:</strong> <code>solo.toml</code><br>
<strong>Docker image tag:</strong> <code>:latest</code>, <code>:solo</code><br>
<strong>Compose profile:</strong> <code>solo</code></p>
<p>Solo is the <strong>all-in-one</strong> mode. Core and Keeper run in the same process. The WAL is written locally. There are no network connections between components.</p>
<p><strong>When to use:</strong></p>
<ul>
<li>Development and local testing</li>
<li>CI environments</li>
<li>Production workloads with &lt; ~50 GB dataset where a brief restart replay is acceptable</li>
<li>Anywhere simplicity matters more than HA</li>
</ul>
<p><strong>What it does NOT support:</strong></p>
<ul>
<li>Automatic failover (no Raft)</li>
<li>Horizontal read scaling (no replicas)</li>
<li>Separate persistence scaling</li>
</ul>
<p><strong>Ports exposed:</strong></p>

Port | Purpose
-- | --
6379 | Client connections (TLS)
9090 | Prometheus metrics

</body></html>