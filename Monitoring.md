<html><head></head><body><h1>Monitoring</h1>
<h2>Prometheus Metrics</h2>
<p>Every MnemeCache node (Core, Keeper, Solo, Replica) exposes a Prometheus metrics endpoint:</p>
<pre><code>http://&lt;node&gt;:9090/metrics
</code></pre>
<p>This endpoint is plain HTTP (no TLS, no authentication). Restrict access via network policy in production.</p>
<h3>Starting the monitoring stack</h3>
<pre><code class="language-bash"># With the full stack
docker compose --profile full up -d

# Monitoring only (attach to an existing deployment)
docker compose --profile monitoring up -d
</code></pre>
<ul>
<li><strong>Prometheus:</strong> <code>http://localhost:9094</code></li>
<li><strong>Grafana:</strong> <code>http://localhost:3000</code> (admin / admin by default)</li>
</ul>
<hr>
<h2>Key Metrics</h2>
<h3>Memory</h3>

Metric | Description
-- | --
mneme_pool_bytes_used | Current hot pool usage in bytes
mneme_pool_bytes_total | Configured pool size in bytes
mneme_pool_utilization_ratio | used / total (alert at > 0.85)
mneme_evictions_total | Number of LRU evictions since start


<hr>
<h2>Prometheus Configuration</h2>
<p>The compose stack includes a <code>docker/prometheus.yml</code> that scrapes all nodes. Here is a minimal config to add to your own Prometheus:</p>
<pre><code class="language-yaml">scrape_configs:
  - job_name: mnemecache-core
    static_configs:
      - targets: ['mneme-core:9090']
    relabel_configs:
      - source_labels: [__address__]
        target_label: instance

  - job_name: mnemecache-keepers
    static_configs:
      - targets:
          - 'mneme-keeper-1:9090'
          - 'mneme-keeper-2:9090'
          - 'mneme-keeper-3:9090'

  - job_name: mnemecache-replicas
    static_configs:
      - targets:
          - 'mneme-replica:9090'
</code></pre>
<hr>
<h2>Recommended Alerts</h2>
<p>Add these to your Prometheus <code>rules.yml</code>:</p>
<pre><code class="language-yaml">groups:
  - name: mnemecache
    rules:

      # Pool nearly full — start investigating eviction rate
      - alert: MnemeCachePoolHigh
        expr: mneme_pool_utilization_ratio &gt; 0.85
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "MnemeCache pool utilization &gt; 85%"

      # Pool critical — evictions happening at a high rate
      - alert: MnemeCachePoolCritical
        expr: mneme_pool_utilization_ratio &gt; 0.95
        for: 2m
        labels:
          severity: critical
        annotations:
          summary: "MnemeCache pool utilization &gt; 95% — evictions likely"

      # No Keepers connected — data persistence at risk
      - alert: MnemeCacheNoKeepers
        expr: mneme_keepers_connected == 0
        for: 1m
        labels:
          severity: critical
        annotations:
          summary: "No Keepers connected — WAL not being persisted"

      # Hit ratio dropped — possible cache invalidation or cold restart
      - alert: MnemeCacheLowHitRatio
        expr: mneme_hit_ratio &lt; 0.7
        for: 10m
        labels:
          severity: warning
        annotations:
          summary: "Cache hit ratio below 70%"

      # Replica lag too high
      - alert: MnemeCacheReplicaLag
        expr: mneme_replica_lag_seconds &gt; 10
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "Read replica is lagging by more than 10 seconds"

      # Node down
      - alert: MnemeCacheNodeDown
        expr: up{job=~"mnemecache.*"} == 0
        for: 30s
        labels:
          severity: critical
        annotations:
          summary: "MnemeCache node {{ $labels.instance }} is down"
</code></pre>
<hr>
<h2>Grafana</h2>
<p>The compose <code>full</code> profile starts Grafana pre-configured with Prometheus as a data source.</p>
<p><strong>Default credentials:</strong> <code>admin</code> / <code>admin</code> (change with <code>GRAFANA_ADMIN_PASSWORD</code>)</p>
<p><strong>URL:</strong> <code>http://localhost:3000</code></p>
<p>To import the bundled MnemeCache dashboard:</p>
<ol>
<li>Open Grafana → Dashboards → Import</li>
<li>Upload <code>docker/grafana-dashboard.json</code> from the repository</li>
<li>Select the Prometheus data source</li>
</ol>
<p>The dashboard includes panels for:</p>
<ul>
<li>Pool utilization gauge</li>
<li>Hit ratio over time</li>
<li>Commands per second by type</li>
<li>Active connections</li>
<li>WAL lag (Core)</li>
<li>Keeper disk usage</li>
<li>Replica replication lag</li>
</ul>
<hr>
<h2>Health Check Endpoints</h2>
<p>All nodes expose a health check via the metrics endpoint. A <code>200 OK</code> response with a non-empty body means the node is healthy.</p>
<pre><code class="language-bash"># Quick health check
curl -sf http://localhost:9090/metrics &gt; /dev/null &amp;&amp; echo "healthy" || echo "unhealthy"

# Human-readable status
curl -s http://localhost:9090/metrics | grep '^mneme_up'
</code></pre></body></html>