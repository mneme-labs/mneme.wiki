<html><head></head><body><h1>Docker Hub</h1>
<p>MnemeCache publishes pre-built multi-architecture images (<code>linux/amd64</code> + <code>linux/arm64</code>) to Docker Hub for every node type.</p>
<h2>Image Tags</h2>

Tag | Node Type | Description
-- | -- | --
:latest | Solo | Most recent release, solo mode (default)
:<version> | Solo | Specific release, e.g. v1.2.0
:solo | Solo | Explicit solo tag
:solo-<version> | Solo | Versioned solo, e.g. :solo-v1.2.0
:core | Core | Latest core node
:core-<version> | Core | Versioned core node
:keeper | Keeper | Latest keeper node
:keeper-<version> | Keeper | Versioned keeper node
:replica | Read Replica | Latest read replica
:replica-<version> | Read Replica | Versioned read replica


<p>All four images contain the same binaries (<code>mneme-core</code>, <code>mneme-keeper</code>, <code>mneme-cli</code>) and differ only in their <code>ENTRYPOINT</code> and default <code>MNEME_CONFIG</code> environment variable.</p></body></html>