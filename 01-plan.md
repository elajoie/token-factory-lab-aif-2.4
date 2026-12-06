# 1. Plan and verify

The goal is an inference service with a single governed entry point. Teams send OpenAI-compatible requests to LiteLLM. Dynamo handles inference behind that gateway, and SUSE AI Factory manages the components as versioned blueprints.

## Understand the serving path

![Token factory architecture: LiteLLM gateway, Dynamo frontend, separate L40S prefill and decode workers, and shared model storage](assets/token-factory-architecture.png)

A request enters LiteLLM with a team's key and goes to the Dynamo frontend. It is prefilled on GPU 0, and its KV cache moves over PCIe to GPU 1, which streams the tokens back. The operator in `dynamo-system` comes from its own blueprint, installed first.

The factory uses both GPUs, one for prefill and one for decode. Everything else runs on CPU.

| Component | Replicas | GPUs | Role |
| --- | --- | --- | --- |
| Dynamo Frontend + KV router | 1 | 0 | OpenAI-compatible API, tokenization, routing |
| vLLM prefill worker (Qwen3-8B, BF16) | 1 | 1 (GPU 0) | Processes prompts, publishes KV events, sends KV cache over NIXL |
| vLLM decode worker (Qwen3-8B, BF16) | 1 | 1 (GPU 1) | Receives KV cache, generates tokens |
| LiteLLM + Postgres | 1 + 1 | 0 | Keys, teams, budgets, limits, spend log |
| **Total** |  | **2** |  |

**Why disaggregate on two GPUs?** A long prompt on a shared GPU stalls token streaming for every other user while it is processed. With prefill on its own GPU, decode keeps streaming. The cost is a KV-cache copy over PCIe for each request.

## What you will build

A **token factory** is an inference service run like a utility. GPUs turn into tokens, and teams consume them through one governed API where every token is metered, budgeted and rate limited.

- **NVIDIA Dynamo** splits inference into *prefill* (prompt processing, compute-bound) and *decode* (token generation, memory-bandwidth-bound) on separate GPUs, and moves the KV cache between them with **NIXL**.
- **LiteLLM** is the front door: virtual keys, teams, budgets, TPM/RPM limits and a cost per token.
- **SUSE AI Factory** deploys it all as immutable, versioned blueprints through Fleet.

## Two-GPU sizing

- **1 prefill + 1 decode.** Each worker gets one 48 GB L40S, which holds Qwen3-8B with about 25 GB left for KV cache.
- **KV transfer runs over PCIe.** L40S has no NVLink, so NIXL uses the PCIe path.
- **One prefill worker means the router has no choice to make.** Chapter 4 measures prefix-cache reuse; its optional step switches to two aggregated workers so KV-aware routing can pick between them.

## Check the platform

Your LaunchPad server already runs SLES 16, a single-node RKE2 cluster, Rancher Prime, the NVIDIA GPU Operator and the SUSE AI Factory add-on. Confirm each before you start.

Open a terminal on the server (LaunchPad *System Console*), then run:

```bash
# 1. GPUs on the host: expect 2 x NVIDIA L40S, about 46 GB each
nvidia-smi --query-gpu=index,name,memory.total --format=csv

# 2. One Ready node and 2 allocatable GPUs
kubectl get nodes
kubectl get nodes -o json | jq '.items[].status.allocatable["nvidia.com/gpu"]'

# 3. GPU Operator healthy
kubectl -n nvidia-gpu-operator get pods

# 4. Storage class for the model cache and Postgres
kubectl get storageclass            # expect nfs-client

# 5. SUSE AI Factory operator version: this lab targets 2.4.x
helm list -A | grep -i aif
kubectl get crd blueprints.ai-factory.suse.com

# 6. Disk space for about 16 GB of weights, plus images
df -h /var/lib/rancher
```

## Give SUSE AI Factory your registry credentials

The AI Factory operator pulls charts and images from three registries. Give it a credential for each by upgrading its Helm release with a small values file.

| Key in `aif.yaml` | Registry | Username | Password |
| --- | --- | --- | --- |
| `applicationCollection` | SUSE Application Collection, `oci://dp.apps.rancher.io/charts` | Your Application Collection user (email) | An Application Collection access token |
| `nvidia` | NVIDIA NGC, e.g. `https://helm.ngc.nvidia.com/nvidia` | The literal string `$oauthtoken` | Your NGC API key (`nvapi-…`) |
| `suseRegistry` | SUSE Registry, `oci://registry.suse.com/ai/charts` | The literal string `regcode` | Your SUSE registration code |

Create `aif.yaml` with your own values. The quoted `'EOF'` stops the shell from expanding `$oauthtoken`:

```bash
cat > ~/aif.yaml <<'EOF'
credentials:
  # credential for oci://dp.apps.rancher.io/charts
  applicationCollection:
    username: "<application-collection-user>"
    password: "<application-collection-access-token>"
  # credential to pull NGC artifacts, e.g. https://helm.ngc.nvidia.com/nvidia
  nvidia:
    username: "$oauthtoken"
    password: "<ngc-api-key>"
  # credential for oci://registry.suse.com/ai/charts
  suseRegistry:
    username: "regcode"
    password: "<suse-registration-code>"
EOF
chmod 600 ~/aif.yaml
```

Apply it to the operator:

```bash
helm upgrade aif-operator oci://ghcr.io/suse/chart/aif-operator:2.4.0 \
  --namespace aif-operator --create-namespace \
  --reuse-values -f ~/aif.yaml

kubectl -n aif-operator rollout status deploy -l app.kubernetes.io/name=aif-operator
rm ~/aif.yaml        # the values are now stored in the cluster
```

- `--reuse-values` keeps the settings the LaunchPad image was installed with; `-f` only adds the credentials.
- Do this before *Authorize the operator for Git-backed repositories* in [Deploy the factory](02-deploy.md). A later `helm upgrade` of the operator can reset **Rancher API Access** (token, URL, Skip TLS verification) to the chart defaults; if you run one, repeat that step.
- Helm keeps these values in its release history, so treat the cluster as holding your credentials and use personal or lab-scoped keys.

To confirm, open the Rancher UI from the LaunchPad *Desktop* link and check **SUSE AI Factory › Settings**:

- [ ] **NGC credentials** are set. The Dynamo chart and images come from NGC.
- [ ] **Application Collection credentials** are set. The LiteLLM image comes from `registry.suse.com`.

You also need a **Hugging Face token** (huggingface.co › Settings › Access Tokens). Qwen3-8B is not gated, but a token avoids anonymous rate limits.

On LaunchPad, Rancher and the workload share one cluster, so every `kubectl` command in this lab uses the default context.

**Checkpoint:** two L40S GPUs, allocatable `nvidia.com/gpu` of `2`, a `nfs-client` StorageClass, and an AI Factory chart version of 2.4.x.

## Design notes for operator 2.4.x

In operator 2.4.x a blueprint component has seven fields: `chartName`, `chartRepo`, `chartVersion`, `releaseName`, `targetNamespace`, `values` and `vendor`. Two consequences shape this lab:

- **No `dependsOn`.** Components deploy in parallel. The Dynamo operator therefore gets its own blueprint, installed first, so its CRDs exist before the serving graph is applied.
- **No inline manifests.** Every component must be a Helm chart. The `DynamoGraphDeployment` and its PVC are packaged as a small chart in Git, and Rancher serves it as a ClusterRepo.

Operator 2.5.0 adds `dependsOn`, inline Kustomize overlays and a built-in `aif-overlay` chart, which fold this back into a single blueprint.

## Two blueprints, three charts

A blueprint is a list of Helm charts. The AI Factory operator turns each one into a Fleet bundle. In operator 2.4.x all components of a blueprint deploy at the same time, so anything that needs CRDs from another chart goes in a later blueprint.

| Blueprint | Install order | Component (chart) | Chart source | Delivers |
| --- | --- | --- | --- | --- |
| NVIDIA Dynamo Platform 1.7.0 | 1st | `dynamo-platform-enterprise` | NGC ClusterRepo `nvidia-ai-dynamo` | Dynamo operator and its CRDs, in `dynamo-system` |
| Dynamo Token Factory (2 GPU) 1.0.0 | 2nd | `dynamo-token-factory-graph` | Your Git ClusterRepo `launchpad-labs` | `DynamoGraphDeployment` + `model-cache` PVC, in `token-factory` |
| Dynamo Token Factory (2 GPU) 1.0.0 | 2nd | `litellm` | SUSE ClusterRepo `suse-ai-registry` | Gateway + Postgres, in `token-factory` |

The platform is cluster infrastructure: install it once, and every later Dynamo workload reuses it. The token factory blueprint carries only what the factory itself needs.

**Checkpoint:** platform checks pass, both GPUs are available, and the operator has your registry credentials. Continue to [Deploy the factory](02-deploy.md).
