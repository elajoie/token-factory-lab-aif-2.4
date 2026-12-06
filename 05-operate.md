# 5. Operate and clean up

## Diagnose the failing layer

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| `kubectl apply` of a blueprint fails with `unknown field "spec.components[n].dependsOn"` or `kustomize` | Blueprint written for operator 2.5.0, cluster runs 2.4.x | Use the blueprints from this lab's repository, which use only 2.4.x fields |
| Graph bundle errors with `no matches for kind "DynamoGraphDeployment"` | Token factory installed before the Dynamo Platform was Active | Wait for `kubectl get crd dynamographdeployments.nvidia.com`, then redeploy the token factory workload |
| Graph component cannot fetch `dynamo-token-factory-graph` | ClusterRepo not indexed, or the repository is private | `kubectl get clusterrepo launchpad-labs -o yaml`: check `status`. Make the repository public or add Git credentials |
| Platform component cannot fetch its chart | NGC credentials missing, or a different ClusterRepo name | Check *SUSE AI Factory › Settings* and `kubectl get clusterrepos \| grep dynamo`. Use the name shown in `chartRepo` |
| Worker pods `Pending` | A GPU is held by another workload, or the PVC is unbound | `kubectl describe pod`. Both GPUs must be free; check the `nfs-client` StorageClass |
| Workers `CrashLoopBackOff` with CUDA out-of-memory | Context too long for the remaining KV-cache memory | Set `maxModelLen: 16384` in a new blueprint version |
| Model download fails | Bad `HF_TOKEN`, or no egress to huggingface.co | Fix the secret and delete the pod |
| Requests hang after prefill | NIXL KV transfer failing over PCIe | Check that both worker logs show NIXL initialised, and that the runtime image tag matches the platform version (1.7.0) |
| LiteLLM returns `Connection refused` or 5xx for `qwen3-8b` | Dynamo workers still loading, or the frontend Service has a different name | Wait for the workers; then `kubectl -n token-factory get svc` and fix `api_base` in the LiteLLM UI or a new blueprint version |
| LiteLLM pod fails at start | `litellm-credentials` missing, or Postgres PVC `Pending` | Recreate the Secret (see [Deploy the factory](02-deploy.md)); check the StorageClass |

## Remove your lab resources

LaunchPad resets the server at the end of your reservation. To clean up earlier:

1. **SUSE AI Factory › Workloads**: delete the token factory workload, then the Dynamo Platform workload. This removes their Fleet bundles.
2. Remove what remains:

   ```bash
   kubectl delete namespace token-factory      # secrets, PVCs, cached weights
   kubectl delete namespace dynamo-system      # only if nothing else uses Dynamo
   kubectl delete blueprint dynamo-token-factory-2gpu-1-0-0 dynamo-token-factory-2gpu-1-1-0 dynamo-platform-1-7-0
   kubectl delete clusterrepo launchpad-labs
   ```

## Next labs in the series

- **Lab 2: Feed a RAG blueprint from the factory.** Deploy *NVIDIA RAG (minimal)* and point its LLM endpoint at `http://litellm.token-factory:4000/v1` with its own virtual key.
- **Lab 3: Publish from a Git blueprint catalog.** Move these blueprints into a `BlueprintCatalog` repository synced by Fleet.
- **Lab 4: Observe and secure.** Add SUSE Observability for DCGM and Dynamo metrics, and SUSE Security network policies around the Dynamo frontend.

## References

- [SUSE AI Factory documentation](https://documentation.suse.com/suse-ai-factory/latest/index.html)
- [SUSE AI Factory – Managing blueprints](https://documentation.suse.com/suse-ai-factory/latest/html/AI-Factory-NVIDIA-usage/ai-factory-managing-blueprints.html)
- [SUSE `aif` repository](https://github.com/SUSE/aif)
- [NVIDIA Dynamo documentation](https://docs.nvidia.com/dynamo/latest/)
- [Dynamo GitHub – vLLM deploy examples](https://github.com/ai-dynamo/dynamo/tree/main/examples/backends/vllm/deploy)
- [NVIDIA Dynamo Enterprise collection (NGC)](https://catalog.ngc.nvidia.com/orgs/nvidia/ai-dynamo/collections/dynamo-enterprise)
