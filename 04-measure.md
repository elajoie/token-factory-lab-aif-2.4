# 4. Measure and compare

Token factories serve many requests with the same long prefix: a system prompt, a RAG document, a chat history. When the prefix is already in the prefill worker's KV cache, it is not recomputed, so time to first token (TTFT) drops.

## Run the same load twice

Save this script as `~/lab1/``ttft.py`. It sends 64 streaming requests, 16 at a time, with a system prompt of about 1,200 tokens, and reports TTFT. In `unique` mode each prompt starts with a random session id, which defeats the cache. In `shared` mode every prompt starts identically.

```python
import json, os, sys, time, uuid, statistics, urllib.request
from concurrent.futures import ThreadPoolExecutor

URL = os.environ["BASE"] + "/v1/chat/completions"
KEY = os.environ["KEY_A"]
SHARED = "You are the ACME support assistant. " + "Policy clause. " * 600
mode = sys.argv[1]  # unique | shared

def one(i):
    system = SHARED if mode == "shared" else f"Session {uuid.uuid4()}. " + SHARED
    body = json.dumps({"model": "qwen3-8b", "max_tokens": 64, "stream": True,
        "messages": [{"role": "system", "content": system},
                     {"role": "user", "content": f"/no_think Question {i}: summarize clause {i}."}]}).encode()
    req = urllib.request.Request(URL, body, {"Authorization": f"Bearer {KEY}",
                                             "Content-Type": "application/json"})
    t0 = time.time()
    with urllib.request.urlopen(req) as r:
        for line in r:
            if line.startswith(b"data:") and b'"content"' in line:
                return time.time() - t0
    return time.time() - t0

t0 = time.time()
with ThreadPoolExecutor(16) as ex:
    ttft = sorted(ex.map(one, range(64)))
print(f"{mode:7s} wall {time.time() - t0:5.1f} s   TTFT p50 {statistics.median(ttft) * 1000:6.0f} ms   p90 {ttft[57] * 1000:6.0f} ms")
```

```bash
export KEY_A BASE
python3 ~/lab1/ttft.py unique
python3 ~/lab1/ttft.py shared
```

The `shared` run should show a clearly lower TTFT and wall time. Exact numbers depend on the image and load, so record yours.

## Look behind the numbers

```bash
# vLLM reports its prefix-cache hit rate in the worker log (wording varies by version)
kubectl -n token-factory logs <prefill-pod-name> --tail=200 | grep -i 'prefix cache'

# Frontend metrics: request counts, TTFT and inter-token latency
curl -s localhost:8000/metrics | grep -E '^dynamo_frontend' | head -30

# GPU utilisation: the prefill GPU works hard on unique prompts, much less on shared ones
kubectl get --raw /api/v1/namespaces/nvidia-gpu-operator/services/nvidia-dcgm-exporter:9400/proxy/metrics \
  | grep DCGM_FI_DEV_GPU_UTIL
```

**What to notice:** with one prefill worker, every request goes to the same place, so the KV router has nothing to choose. The gain you measured comes from cache reuse inside that worker. Routing matters once several workers hold different caches, which the optional step below shows.

**Checkpoint:** you have TTFT numbers for both runs, and the prefill log shows a higher prefix-cache hit rate after the `shared` run.

## Optional: publish version 1.1.0 with KV-aware routing

Version 1.1.0 changes the serving topology on the same two GPUs: two **aggregated** workers, each doing prefill and decode, with the KV router choosing between them. The chart already supports both topologies, so the new blueprint version only changes values:

```yaml
    - chartName: dynamo-token-factory-graph
      chartRepo: launchpad-labs
      chartVersion: 1.0.1
      values:
        mode: agg                 # was: disagg
        aggReplicas: 2            # GPU 0 + GPU 1
```

In `agg` mode the workers run without `--disaggregation-mode` and without NIXL, and each publishes KV events to the router. The `worker` type follows upstream `examples/backends/vllm/deploy/agg_router.yaml`; check that file for your Dynamo version before publishing.

1. Register the new version:

   ```bash
   kubectl apply -f ~/lab1/blueprints/dynamo-token-factory-2gpu-1.1.0.yaml
   ```
2. On **SUSE AI Factory › Workloads**, upgrade the token factory workload to **1.1.0**. The Dynamo operator removes the prefill and decode pods and starts two workers. Weights load from `model-cache`, so nothing downloads again.
3. Watch the change:

   ```bash
   kubectl -n token-factory get pods -w | grep -E 'worker|prefill|decode'
   ```
4. Rerun both tests from *Run the same load twice*, then check routing decisions in the frontend log:

   ```bash
   kubectl -n token-factory logs <frontend-pod-name> --tail=100 | grep -i -E 'route|overlap|kv'
   ```

In the `shared` run, the router sends requests to the worker that already holds the prefix. Compare TTFT and wall time with the disaggregated version, and note which topology suits short chat prompts on PCIe L40S.

**Checkpoint:** two `worker` pods on two GPUs, the workload on version 1.1.0, and the virtual keys from [Govern API access](03-govern.md) still working. LiteLLM's teams and keys live in its database, so a blueprint upgrade does not touch them.

Finish with [Operate and clean up](05-operate.md).
