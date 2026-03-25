<html><head></head><body><h1>Kubernetes</h1>
<h2>Overview</h2>
<p>MnemeCache ships Kubernetes manifests in the <code>k8s/</code> directory. You can deploy individual node types separately or use <code>full-cluster.yaml</code> for a complete deployment.</p>
<blockquote>
<p>⚠️ <strong>Note:</strong> <code>k8s/full-cluster.yaml</code> is a concatenation of all other manifests. Do not edit it directly — edit the individual files and regenerate.</p>
</blockquote>
<hr>
<h2>Manifests</h2>

File | Contents
-- | --
k8s/namespace.yaml | mneme namespace
k8s/secrets.yaml | Cluster secret and join token (change before applying!)
k8s/core.yaml | Core StatefulSet + Service + PVC
k8s/keeper.yaml | Keeper StatefulSet + Service + PVC
k8s/replica.yaml | Replica Deployment + Service
k8s/monitoring.yaml | Prometheus ServiceMonitor + PodMonitor
k8s/full-cluster.yaml | All of the above combined


<p>To expose Core externally, change the <code>mneme-core</code> service type to <code>LoadBalancer</code>:</p>
<pre><code class="language-yaml">spec:
  type: LoadBalancer
  ports:
    - port: 6379
      targetPort: 6379
</code></pre>
<hr>
<h2>Resource Requests and Limits</h2>
<p>Recommended starting values (tune based on your dataset size):</p>
<pre><code class="language-yaml">resources:
  requests:
    memory: "768Mi"   # pool_bytes + ~256Mi overhead
    cpu: "500m"
  limits:
    memory: "1Gi"
    cpu: "2"
</code></pre>
<blockquote>
<p><strong>Memory:</strong> Set <code>limits.memory</code> to at least <code>pool_bytes + 256Mi</code>. If the container OOM-kills, reduce <code>pool_bytes</code> or increase the limit.</p>
</blockquote>
<hr>
<h2>Persistent Volume Claims</h2>
<p>Each Core and Keeper node gets its own PVC for WAL and snapshot storage.</p>
<p>Default storage class is <code>standard</code>. Override for your cluster:</p>
<pre><code class="language-yaml">spec:
  storageClassName: fast-ssd   # e.g., gp3 on AWS, pd-ssd on GCP
  resources:
    requests:
      storage: 50Gi
</code></pre>
<p>Size the PVC based on expected write throughput × retention period. A rough estimate: <code>(writes/sec × avg_value_size × snapshot_interval_seconds) × 3</code> for comfortable headroom.</p>
<hr>
<h2>Certificate Management with cert-manager</h2>
<p>For production, use cert-manager to issue mTLS certificates instead of Core's auto-generation.</p>
<pre><code class="language-yaml"># Issuer
apiVersion: cert-manager.io/v1
kind: Issuer
metadata:
  name: mneme-ca-issuer
  namespace: mneme
spec:
  ca:
    secretName: mneme-ca-secret

---
# Core certificate
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: mneme-core-cert
  namespace: mneme
spec:
  secretName: mneme-core-tls
  duration: 2160h   # 90 days
  renewBefore: 360h # 15 days
  subject:
    organizations: [YourOrg]
  commonName: mneme-core
  dnsNames:
    - mneme-core
    - mneme-core.mneme.svc.cluster.local
  issuerRef:
    name: mneme-ca-issuer
    kind: Issuer
</code></pre>
<p>Mount the cert-manager-issued secret in the Core pod and set <code>auto_generate = false</code> in the config.</p>
<hr>
<h2>Scaling</h2>
<h3>Scale Read Replicas</h3>
<p>Replicas are a Deployment and scale horizontally:</p>
<pre><code class="language-bash">kubectl -n mneme scale deployment/mneme-replica --replicas=3
</code></pre>
<h3>Scale Keepers</h3>
<p>Keepers are a StatefulSet. Add a Keeper by scaling the StatefulSet and providing the appropriate config for the new <code>KEEPER_NODE_ID</code>:</p>
<pre><code class="language-bash">kubectl -n mneme scale statefulset/mneme-keeper --replicas=3
</code></pre>
<h3>HA Core (Raft)</h3>
<p>To run 3 Core nodes in Raft mode, update <code>core.yaml</code> to set <code>replicas: 3</code> and configure the <code>[raft].peers</code> list in each Core's config. This requires manual config management or an operator.</p>
<hr>
<h2>Teardown</h2>
<pre><code class="language-bash"># Remove all resources but preserve PVCs (data)
kubectl delete -f k8s/full-cluster.yaml

# Remove everything including data
kubectl delete namespace mneme
</code></pre></body></html>