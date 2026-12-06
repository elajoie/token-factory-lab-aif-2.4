# Build a Governed Token Factory through SUSE AI Factory with NVIDIA

Turn two NVIDIA L40S GPUs into an inference service that teams can consume
through a metered API. You will deploy NVIDIA Dynamo with separate prefill and
decode workers, put LiteLLM in front of it, and give each team its own key,
budget, and rate limits. Then measure prefix-cache reuse and, optionally,
compare it with routing across two aggregated workers.

Allow about 90–105 minutes. You should be comfortable with Kubernetes, Helm,
Git, and command-line API requests. LaunchPad has installed the platform;
the lab workloads are yours to deploy, configure, and evaluate.

## At a glance

| Item | Value |
| --- | --- |
| Duration | 90–105 minutes |
| Level | Intermediate (Kubernetes, Helm, `kubectl`, `curl`, Git) |
| Environment | NVIDIA LaunchPad: SLES 16.0, single RKE2 node, 2 × NVIDIA L40S 48 GB (PCIe, no NVLink, no MIG) |
| Platform | SUSE AI Factory operator 2.4.x, Rancher Prime, NVIDIA GPU Operator |
| Software | NVIDIA Dynamo 1.7.0 (`dynamo-platform-enterprise` chart, `vllm-runtime` image), LiteLLM 1.81.13 (SUSE image), Qwen3-8B (BF16, about 16 GB) |
| GPUs used | 2: GPU 0 runs prefill, GPU 1 runs decode |
| You need | A Hugging Face token. A public Git repository only if you want to change the chart |

## Learning objectives

1. Explain the parts of a Dynamo disaggregated serving graph.
2. Ship your own Kubernetes resources in a blueprint, through a small Helm chart served from a Git-backed Rancher ClusterRepo.
3. Order dependent deployments by splitting them into blueprints: the platform first, then the workload.
4. Issue metered, rate-limited virtual keys to teams and read their spend.
5. Observe KV-cache reuse, and publish a new blueprint version to change the serving topology.

## Lab steps

| Step | What you will accomplish |
| --- | --- |
| [1. Plan and verify](01-plan.md) | Check both GPUs, storage, and the platform; understand the serving path. |
| [2. Deploy the factory](02-deploy.md) | Install Dynamo first, then the serving graph and LiteLLM using AI Factory blueprints. |
| [3. Govern API access](03-govern.md) | Create teams and virtual keys, enforce limits, and inspect spend. |
| [4. Measure and compare](04-measure.md) | Measure first-token latency and optionally compare serving topologies. |
| [5. Operate and clean up](05-operate.md) | Diagnose common problems and remove your lab resources. |

Start with the account setup below, then open **Plan and verify**. Bring your
own Hugging Face token and the NVIDIA/SUSE registry entitlements needed for the
applications. The lab uses the existing single-node SLES 16 RKE2 cluster and
the `nfs-client` StorageClass; it does not install a second Kubernetes cluster
or an additional storage platform.

## Open your environment

Your SUSE AI Factory environment is installed. Open
[Rancher Prime](https://16ff63d8-0835-2752-71d4-37076056f8db-in-k8s-rancher.apps.launchpad.nvidia.com/) to manage it,
then connect your own SUSE account to access applications and private images.

## First Rancher login

Open the Rancher link above and sign in as `admin`. For this first login only,
open the System Console and run the following command to display Rancher's
one-time password:

```bash
kubectl -n cattle-system get secret bootstrap-secret -o jsonpath='{.data.bootstrapPassword}' | base64 --decode; echo
```

Rancher then asks you to choose your own admin password. Use the public Rancher
URL shown above when it asks for a server URL. Your Rancher password is separate
from the SUSE Application Collection token used below.

## Bring your own token

LaunchPad installs AI Factory, but does not leave its setup token in your
cluster. To browse SUSE applications and pull private images, connect your own
SUSE Application Collection account. You can use the same token in both places
below. Your account needs access to the applications you choose.

### 1. Get your token

Sign in to [SUSE Application Collection](https://apps.rancher.io/) with your
SUSE account and [create an access token](https://docs.apps.rancher.io/get-started/authentication/).
Keep your username and token handy. This is not your Rancher login password.

### 2. Connect the AI Factory catalog

In Rancher, open **local → Storage → Secrets → Create → Opaque**. Choose
namespace **aif-operator** and name the Secret **customer-application-collection**.
Add **user** = your Application Collection username and **token** = your token.

Then open **SUSE AI Factory → Settings → SUSE Application Collection**. Choose
**customer-application-collection**, select the **user** and **token** keys,
select **Test**, then **Apply**. Open **SUSE AI Factory → Apps → SUSE AI Library**
and select **Refresh** to see the applications your account can access.

### 3. Enable private image pulls

In **local → Storage → Secrets → Create → Registry**, create a Secret named
**application-collection** in namespace **cert-manager**. Enter
**dp.apps.rancher.io** as the registry, plus the same username and token. This
lets cert-manager download its image again after a restart or upgrade.

For any application that pulls private Application Collection images, create
the same Registry Secret in that application's namespace and select it as the
image pull Secret for the workload. A Secret in one namespace does not cover
another namespace.

If you also use SUSE Registry content, get its separate registration code from
[SUSE Customer Center](https://scc.suse.com/) and follow
[SUSE's SUSE Registry setup](https://documentation.suse.com/en-us/suse-ai-factory/latest/html/AI-Factory-deployment/ai-factory-post-deployment.html).
Rancher Prime registration also uses a separate subscription code.

When you rotate your Application Collection token, update both Secrets and any
workload Registry Secrets. Before sharing this environment, remove your Secrets
and revoke the token in Application Collection.

---


<!-- BEGIN SHARED AGENT CLI GUIDE -->

## Build with AI Coding Agents

Codex CLI and Claude Code are preinstalled in this environment. Open a terminal in Code Server or the System Console, choose a project, and use either agent to inspect code, make focused changes, and run the tools available on the system.

![Workflow: open a terminal, choose a project, start an agent, review changes, and run tests](_images/agent-cli-workflow.svg)

### 1. Verify the CLIs

```bash
codex --version
claude --version
```

### 2. Start from a project directory

```bash
cd /path/to/your/project
git status --short

# Start either interactive agent
codex
# or
claude
```

The first launch may ask you to authenticate. Follow the on-screen sign-in flow for your own account. Never paste an API key, password, token, or other secret into an agent prompt.

Start with a read-only orientation prompt:

```text
Inspect this repository. Explain its structure and identify the build and test commands. Do not edit anything yet.
```

When you are ready to make a change, give the agent a bounded goal and an explicit verification request:

```text
Implement <describe the change>. Keep the change focused, run the relevant tests, and summarize every file changed and anything you could not verify.
```

### 3. Review before you finish

```bash
git status --short
git diff --check
git diff
```

Both agents can edit files and run commands on your behalf. Review the proposed commands, inspect the final diff, and confirm the test results before committing or sharing the work.

For additional options, see the [Codex CLI documentation](https://developers.openai.com/codex/cli) and [Claude Code documentation](https://docs.anthropic.com/en/docs/claude-code/getting-started).

<!-- END SHARED AGENT CLI GUIDE -->

## Continue to the lab

Open [Plan and verify](01-plan.md) for the platform checks and architecture.
Keep the System Console and Rancher open as you work through the lab.

## First checks

Open the System Console or SSH to the GPU node and run:

```bash
nvidia-smi
kubectl get nodes
kubectl get pods -A
```

The `nvidia` account has administrator access to this disposable Kubernetes
RKE2 cluster. Treat Kubernetes Secrets as readable by anyone with root access
to this node.

## About this environment

The GPU nodes run SUSE Linux Enterprise Server 16.0, the NVIDIA driver, RKE2,
and NVIDIA GPU Operator. AI Factory adds cert-manager and Rancher Prime. The
first node runs the Kubernetes server; additional nodes join it as agents.

For shared storage, choose the `nfs-client` StorageClass. Check available
classes with `kubectl get storageclass`. Bundled inference blueprints that used
`local-path` are adapted to this shared class; custom blueprints keep their own
storage choice. The NFS server's system disk is not replicated.
