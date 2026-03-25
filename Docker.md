<html><head></head><body><h1>Docker &amp; Docker Compose</h1>
<h2>Building the Image</h2>
<p>MnemeCache uses a <strong>multi-stage Dockerfile</strong> with <code>cargo-chef</code> for dependency caching. The first build takes several minutes as it compiles the full Rust workspace; subsequent rebuilds are fast thanks to layer caching.</p>
<h3>Build stages</h3>

Stage | Base | Purpose
-- | -- | --
chef | rust:latest | Installs cargo-chef and build dependencies
planner | chef | Runs cargo chef prepare to compute a dependency recipe
builder | chef | Cooks dependencies, then builds all workspace binaries
runtime | debian:trixie-slim | Minimal production image with all binaries
runtime-solo | runtime | Solo-mode entrypoint override
runtime-core | runtime | Core-mode entrypoint override
runtime-keeper | runtime | Keeper-mode entrypoint override
runtime-replica | runtime | Replica-mode entrypoint override


<blockquote>
<p>⚠️ <strong>Never mount <code>certs</code> as read-write on more than one Core at a time.</strong> In HA mode each Core uses its own cert volume (<code>ha-certs</code>).</p>
</blockquote>
<hr>
<h2>Container Security</h2>
<ul>
<li>All containers run as the <code>mneme</code> non-root user (uid/gid defined at build time)</li>
<li>The <code>mneme</code> user's home directory is <code>/var/lib/mneme</code></li>
<li>No capabilities are added; the container runs with the Docker default capability set</li>
<li>Config files are owned by <code>mneme:mneme</code> with mode <code>755</code></li>
<li>Data directories are mode <code>750</code></li>
</ul></body></html>