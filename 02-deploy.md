# 2. Deploy the factory

Use the [Launchpad-Labs repository](https://github.com/elajoie/Launchpad-Labs) for the graph chart and the Operator 2.4.x blueprint definitions. The blueprints already select the `nfs-client` StorageClass.

## Create the namespace and Secrets

Blueprints never hold secrets, so create them in the target namespace first.

```bash
kubectl create namespace token-factory

# Hugging Face token, read by the vLLM workers
kubectl -n token-factory create secret generic hf-token-secret \
  --from-literal=HF_TOKEN="hf_xxxxxxxxxxxxxxxxxxxxxxxx"

# LiteLLM admin and encryption keys
kubectl -n token-factory create secret generic litellm-credentials \
  --from-literal=PROXY_MASTER_KEY="sk-$(openssl rand -hex 24)" \
  --from-literal=LITELLM_SALT_KEY="sk-$(openssl rand -hex 24)" \
  --from-literal=UI_USERNAME=admin \
  --from-literal=UI_PASSWORD='<choose-a-strong-password>'

kubectl -n token-factory get secrets
```

`LITELLM_SALT_KEY` encrypts credentials that LiteLLM stores in its database. Never change it after the first start.

**Checkpoint:** both `hf-token-secret` and `litellm-credentials` are listed.

## Serve the graph chart from Git

Rancher can index Helm charts straight from a Git repository. Registered as a ClusterRepo, that repository becomes a `chartRepo` any blueprint can use, with no chart registry to run.

### Get the lab repository

Use the published lab repository, or fork it if you want to change the chart.

```bash
git clone https://github.com/elajoie/Launchpad-Labs.git ~/lab1
cd ~/lab1 && ls -R charts blueprints
```

If you fork it, push the fork and use its URL in the next step. Rancher must be able to read the repository anonymously, or you must add a Git credential secret to the ClusterRepo.

Rancher re-reads a Git repository on a timer, not when you push. After you change the chart in your fork, force a refresh before installing. Otherwise the install fails with `no chart version found for dynamo-token-factory-graph-<version>`:

```bash
kubectl patch clusterrepo launchpad-labs --type merge \
  -p "{\"spec\":{\"forceUpdate\":\"$(date -u +%Y-%m-%dT%H:%M:%SZ)\"}}"
kubectl get clusterrepo launchpad-labs -o jsonpath='{.status.commit}{"\n"}'   # should match your latest commit
```

### Register the ClusterRepo

`clusterrepo.yaml` in the repository:

```yaml
apiVersion: catalog.cattle.io/v1
kind: ClusterRepo
metadata:
  name: launchpad-labs
spec:
  gitRepo: https://github.com/elajoie/Launchpad-Labs
  gitBranch: main
```

```bash
# Edit gitRepo first if you use a fork
kubectl apply -f ~/lab1/clusterrepo.yaml
kubectl get clusterrepo launchpad-labs
```

The ClusterRepo name must match `chartRepo` in the token factory blueprint: both are `launchpad-labs`. If they differ, the install waits with *Repository "…" is not available yet*.

### Authorize the operator for Git-backed repositories

A Git-backed ClusterRepo has no HTTP or OCI URL, so the AI Factory operator downloads the chart through Rancher's catalog API. Operator 2.4.x needs a Rancher API token for that. Without it, the install stops with *Component "dynamo-token-factory-graph" uses git-backed repo "launchpad-labs", which requires a Rancher API token*.

1. In Rancher, open **SUSE AI Factory › Settings** and expand **Rancher API Access**.
2. Click **Authorize**. The operator creates a Rancher API token as your user and stores it in a Secret in its namespace. The page then shows **Authorized. Token expires …** and the button becomes **Re-authorize**.
3. Click **Advanced** and set the fields exactly as follows:

   | Field | Value |
   | --- | --- |
   | API Token Secret: Secret Name | `aif-rancher-token` (filled in by Authorize) |
   | API Token Secret: Secret Key | `token` |
   | Rancher API URL | `https://rancher.cattle-system.svc`, typed in full including `https://` |
   | CA Bundle Secret: Secret Name | `None` |
   | Skip TLS verification (development only) | Ticked |
4. Click **Test**. Expect **Authenticated — rancher.cattle-system.svc** in green.
5. Click **Apply**.

Skip TLS verification is needed on this LaunchPad sandbox only. Before the token expires, click **Re-authorize**.

When you are done, the section looks like this:

![SUSE AI Factory Settings, Rancher API Access: Authorized, Rancher API URL https://rancher.cattle-system.svc, CA Bundle Secret None, Skip TLS verification ticked, Test shows Authenticated](assets/rancher-api-access.png)

If the button fails, set the token by hand. Create an API key in Rancher under **Account & API Keys** (format `token-xxxxx:yyyyy`), then:

```bash
AIF_NS=$(kubectl get settings.ai-factory.suse.com -A -o jsonpath='{.items[0].metadata.namespace}')
kubectl -n $AIF_NS create secret generic rancher-api-token \
  --from-literal=token='token-xxxxx:yyyyy'
kubectl -n $AIF_NS patch settings.ai-factory.suse.com settings --type merge \
  -p '{"spec":{"rancherCatalog":{"tokenSecretRef":{"name":"rancher-api-token","key":"token"}}}}'
```

The operator picks up the change without a restart.

### Check the repository and the chart

Check that Rancher has indexed the repository with `kubectl get clusterrepo launchpad-labs -o yaml` and look for errors under `status`. Charts from Git-backed repositories do not appear under Apps › Charts; only a blueprint can deploy them.

Optionally, check that the chart renders in both modes (needs `helm` on the server or your laptop):

```bash
helm template t ~/lab1/charts/dynamo-token-factory-graph | head -40
helm template t ~/lab1/charts/dynamo-token-factory-graph --set mode=agg | grep -A3 'name: worker'
```

**Checkpoint:** the ClusterRepo shows no error, and **Rancher API Access shows Authorized**.

## Review the chart and the blueprints

### The graph chart

`charts/dynamo-token-factory-graph` holds two templates. `model-cache-pvc.yaml` creates a 100 Gi PVC on `nfs-client`, annotated `helm.sh/resource-policy: keep` so downloaded weights survive upgrades and uninstalls. `dynamo-graph.yaml` renders the `DynamoGraphDeployment`, with the topology chosen by one value.

```yaml
# values.yaml (defaults)
graphName: token-factory        # Service token-factory-frontend
model: Qwen/Qwen3-8B
maxModelLen: 32768
image: nvcr.io/nvidia/ai-dynamo/vllm-runtime:1.7.0   # match the platform chart version
mode: disagg                    # disagg | agg
prefillReplicas: 1
decodeReplicas: 1
aggReplicas: 2
hfTokenSecret: hf-token-secret
ucxTls: "^ib"                   # UCX transports for NIXL; ^ib = no InfiniBand/RDMA
modelCache: { size: 100Gi, storageClass: nfs-client }
```

`ucxTls: "^ib"` sets `UCX_TLS` in the workers. Without it, UCX tries the server's InfiniBand/RDMA adapter for the KV transfer and fails with `ibv_reg_mr … Please set max locked memory (ulimit -l) to 'unlimited'`. Both GPUs are in one server, so NIXL uses CUDA IPC and copy instead. Use chart version 1.0.1 or later.

With `mode: disagg` the chart renders three components:

| Component | `type` | Key settings |
| --- | --- | --- |
| `Frontend` | `frontend` | `DYN_ROUTER_MODE=kv`: KV-cache-aware routing instead of round-robin |
| `prefill` | `prefill` | `--disaggregation-mode prefill`, NIXL `kv_producer`, `--kv-events-config` publishes cache events to the router, 1 GPU |
| `decode` | `decode` | `--disaggregation-mode decode`, NIXL `kv_consumer`, 1 GPU |

With `mode: agg` it renders the frontend plus one `worker` component with `aggReplicas` replicas, each doing prefill and decode. Both worker types mount `model-cache` at `/model-cache` (`HF_HOME`) and read `HF_TOKEN` from `hf-token-secret`. `ReadWriteOnce` works because every pod runs on the same node.

### Blueprint 1: NVIDIA Dynamo Platform

```yaml
apiVersion: ai-factory.suse.com/v1alpha1
kind: Blueprint
metadata:
  name: dynamo-platform-1-7-0
  labels:
    ai-factory.suse.com/blueprint-name: dynamo-platform
    ai-factory.suse.com/blueprint-version: 1.7.0
spec:
  displayName: NVIDIA Dynamo Platform
  source: Custom
  version: 1.7.0
  components:
    - chartName: dynamo-platform-enterprise
      chartRepo: nvidia-ai-dynamo          # check: kubectl get clusterrepos | grep dynamo
      chartVersion: 1.7.0
      targetNamespace: dynamo-system
      releaseName: dynamo-platform
      vendor: nvidia                       # injects the NGC pull secret
      values:
        global:
          etcd:          { install: false }
          nats:          { install: false }
          grove:         { install: false, enabled: false }
          kai-scheduler: { install: false, enabled: false }
```

- The CRDs are built into the operator image and applied automatically, so no separate CRD chart is needed.
- On one node, Dynamo 1.x uses TCP and ZMQ for its request and event planes, so etcd and NATS are off. Grove and KAI Scheduler are for multi-node.
- The two labels group every version of a blueprint under one entry in the UI. A version is immutable: to change anything, you publish a new one.

### Blueprint 2: Dynamo Token Factory (2 GPU)

```yaml
metadata:
  name: dynamo-token-factory-2gpu-1-0-0
  labels:
    ai-factory.suse.com/blueprint-name: dynamo-token-factory-2gpu
    ai-factory.suse.com/blueprint-version: 1.0.0
spec:
  displayName: Dynamo Token Factory (2 GPU)
  source: Custom
  version: 1.0.0
  components:
    - chartName: dynamo-token-factory-graph
      chartRepo: launchpad-labs      # the Git ClusterRepo registered above
      chartVersion: 1.0.1
      targetNamespace: token-factory
      releaseName: token-factory-graph
      values:
        mode: disagg                       # GPU 0 prefill, GPU 1 decode
        prefillReplicas: 1
        decodeReplicas: 1
        ucxTls: "^ib"                      # single node: skip InfiniBand/RDMA for NIXL
    - chartName: litellm
      chartRepo: suse-ai-registry
      chartVersion: 1.81.13
      targetNamespace: token-factory
      values:
        # ... image, Postgres, secrets ...
        proxy_config:
          model_list:
            - model_name: qwen3-8b                    # the name clients call
              litellm_params:
                model: openai/Qwen/Qwen3-8B           # Dynamo serves the HF model id
                api_base: http://token-factory-frontend:8000/v1
                api_key: dynamo-has-no-auth           # Dynamo stays internal
                input_cost_per_token: 0.0000001       # $0.10 per 1M input tokens
                output_cost_per_token: 0.0000004      # $0.40 per 1M output tokens
```

- **One front door.** Clients only talk to LiteLLM on port 4000. The Dynamo frontend stays `ClusterIP`.
- **Internal pricing.** The per-token costs turn spend into money, so budgets and chargeback work. In production, set them from GPU-hours ÷ tokens per hour.
- **Start order.** LiteLLM may come up before the Dynamo workers. It returns errors for `qwen3-8b` until the frontend serves, then works without a restart.
- **Postgres password.** Before you register the blueprint, replace `ChangeMe-litellm-db-password` in the `postgresql.auth` values.

## Install the platform, then the workload

`Blueprint` is a cluster-scoped resource on the Rancher cluster. On LaunchPad that is the same cluster as the workload.

### Register both blueprints

```bash
cd ~/lab1
# Set the LiteLLM Postgres password first (see Blueprint 2 above)
kubectl apply -f blueprints/dynamo-platform-1.7.0.yaml
kubectl apply -f blueprints/dynamo-token-factory-2gpu-1.0.0.yaml
kubectl get blueprints.ai-factory.suse.com | grep -E 'dynamo'
```

**SUSE AI Factory › Blueprints** now lists **NVIDIA Dynamo Platform 1.7.0** (one component) and **Dynamo Token Factory (2 GPU) 1.0.0** (two components), both with source **Custom**.

### Install the Dynamo platform first

1. Open **SUSE AI Factory › Blueprints › NVIDIA Dynamo Platform** and click **Install**.
2. **Target cluster:** the LaunchPad cluster. **Namespace:** `dynamo-system`.
3. Keep the default configuration and click **Install**.
4. Wait until the operator runs and the CRDs exist:

   ```bash
   kubectl -n dynamo-system get pods
   kubectl get crd dynamographdeployments.nvidia.com
   ```

Do not continue until the workload shows **Active** and the CRD exists. Installing the token factory earlier makes its graph bundle fail with `no matches for kind "DynamoGraphDeployment"`.

### Install the token factory

1. Open **SUSE AI Factory › Blueprints › Dynamo Token Factory (2 GPU)** and click **Install**.
2. **Target cluster:** the LaunchPad cluster. **Namespace:** `token-factory`.
3. Keep the default configuration. Changed values would be saved and the workload marked *Customized*.
4. Click **Install**.

The operator creates an `AIWorkload` and two Fleet bundles, which deploy in parallel. Watch them:

```bash
kubectl -n token-factory get dynamographdeployment
kubectl -n token-factory get pods -w
```

The first start takes several minutes while about 16 GB of weights download into `model-cache`. Follow it in the prefill log:

```bash
kubectl -n token-factory get pods | grep prefill
kubectl -n token-factory logs -f <prefill-pod-name> --tail=20
```

Expected pods once ready (names vary slightly between Dynamo versions):

```
token-factory-frontend-xxxxx    1/1   Running
token-factory-prefill-xxxxx     1/1   Running
token-factory-decode-xxxxx      1/1   Running
litellm-xxxxx                   1/1   Running
litellm-postgresql-0            1/1   Running
```

**Checkpoint:** both workloads show **Active** on **SUSE AI Factory › Workloads**, and `nvidia-smi` shows a vLLM process on each GPU using about 40 GB.

## Verify the serving path

### Call Dynamo directly

```bash
kubectl -n token-factory port-forward svc/token-factory-frontend 8000:8000 &

curl -s localhost:8000/v1/models | jq
curl -s localhost:8000/v1/chat/completions -H 'Content-Type: application/json' -d '{
  "model": "Qwen/Qwen3-8B",
  "messages": [{"role":"user","content":"/no_think In one sentence, what is disaggregated serving?"}],
  "max_tokens": 100
}' | jq '.choices[0].message.content, .usage'
```

`/no_think` turns off Qwen3's reasoning trace, so answers are shorter.

### Publish the gateway on your LaunchPad hostname and call it

Clients reach the factory only through LiteLLM; the Dynamo frontend stays internal. You use the gateway in two ways:

| From | Address | Used for |
| --- | --- | --- |
| The server's terminal | `http://<litellm ClusterIP>:4000`, saved as `$BASE` | Every API call in this lab |
| Your browser | `https://<id>-in-k8s-litellm.apps.launchpad.nvidia.com` | The LiteLLM Admin UI, behind LaunchPad sign-in |

#### From the server's terminal

The server can reach Kubernetes Service addresses directly, so the API calls need no port-forward and no keys cross the internet.

```bash
export BASE=http://$(kubectl -n token-factory get svc litellm -o jsonpath='{.spec.clusterIP}'):4000
curl -s ${BASE}/health/liveliness; echo      # expect "I'm alive!"

export MASTER_KEY=$(kubectl -n token-factory get secret litellm-credentials \
  -o jsonpath='{.data.PROXY_MASTER_KEY}' | base64 -d)

curl -s ${BASE}/v1/chat/completions \
  -H "Authorization: Bearer $MASTER_KEY" -H 'Content-Type: application/json' -d '{
  "model": "qwen3-8b",
  "messages": [{"role":"user","content":"/no_think Say hello from the token factory."}]
}' | jq '.choices[0].message.content, .usage'
```

[Govern API access](03-govern.md) and [Measure and compare](04-measure.md) use `$BASE`. If you open a new terminal, export `BASE` and `MASTER_KEY` again.

#### From your browser

**Use the hostname from your own LaunchPad instance.** Open your instance page in LaunchPad and copy its app hostname for LiteLLM. It looks like `<id>-in-k8s-litellm.apps.launchpad.nvidia.com`, and every instance has a different one. Publish the `litellm` Service on it with a Traefik Ingress:

```bash
export HOST=<id>-in-k8s-litellm.apps.launchpad.nvidia.com   # <id> from your LaunchPad instance page
kubectl get ingressclass                     # expect: traefik

kubectl apply -f - <<EOF
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: litellm
  namespace: token-factory
spec:
  ingressClassName: traefik
  rules:
  - host: ${HOST}
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: litellm
            port:
              number: 4000
EOF

kubectl -n token-factory get ingress litellm
```

Open `https://<your-host>/ui` in your browser. LaunchPad asks you to sign in, then shows the LiteLLM login; use `UI_USERNAME` and `UI_PASSWORD`.

- LaunchPad's edge proxy terminates HTTPS and forwards plain HTTP to Traefik. Traefik forwards to the `litellm` Service on port 4000 inside the cluster, so port 4000 never has to be reachable from outside.
- A `curl` to the hostname without a LaunchPad session returns a `302 Found` page that redirects to `auth.apps.launchpad.nvidia.com`. That is expected: the hostname is for signed-in browsers. Use `$BASE` from the terminal.
- A Traefik `404 page not found` after signing in means the Ingress `host` does not match. Check that you copied your own instance's hostname.

**Checkpoint:** both calls return a completion and a `usage` block with prompt, completion and total tokens.

**Checkpoint:** both API calls return a completion and token usage. Continue to [Govern API access](03-govern.md).
