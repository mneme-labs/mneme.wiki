<html><head></head><body><h1>Configuration</h1>
<p>MnemeCache is configured via TOML files. The config file path is passed with <code>--config &lt;path&gt;</code> or via the <code>MNEME_CONFIG</code> environment variable.</p>
<hr>
<h2>Config File Locations</h2>

Deployment | Config file
-- | --
Docker solo | /etc/mneme/solo.toml
Docker core | /etc/mneme/core.toml
Docker keeper-1 | /etc/mneme/keeper-1.toml
Docker keeper-2 | /etc/mneme/keeper-2.toml
Docker keeper-3 | /etc/mneme/keeper-3.toml
Docker replica | /etc/mneme/replica.toml
Linux native (setup script) | /etc/mneme/<topology>.toml


<hr>
<h2>Logging</h2>
<p>Set <code>RUST_LOG</code> (via <code>MNEME_LOG_LEVEL</code> in Docker) to control verbosity:</p>
<pre><code class="language-bash"># Production
MNEME_LOG_LEVEL=info

# Debug replication issues
MNEME_LOG_LEVEL=debug

# Trace everything (very verbose — for development only)
MNEME_LOG_LEVEL=trace

# Per-module log levels
RUST_LOG=mneme_core=debug,mneme_keeper=info,tokio=warn
</code></pre>
<hr>
<h2>Security: Changing Default Secrets</h2>
<p>Before deploying to production, change all default secrets:</p>
<pre><code class="language-toml">[replication]
cluster_secret = "&lt;generate with: openssl rand -hex 32&gt;"
join_token     = "&lt;generate with: openssl rand -hex 32&gt;"
</code></pre>
<p>Or set via Docker environment:</p>
<pre><code class="language-bash">docker run ... \
  -e MNEME_CLUSTER_SECRET="$(openssl rand -hex 32)" \
  -e MNEME_JOIN_TOKEN="$(openssl rand -hex 32)" \
  mnemecache:core
</code></pre>
<blockquote>
<p>The entrypoint scripts currently do not refuse to start with default secrets. This will be fixed in a future release. Until then, validate in your deployment pipeline.</p>
</blockquote></body></html>