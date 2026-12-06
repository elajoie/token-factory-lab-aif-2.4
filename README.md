# Editing the SUSE AI Factory experience docs

This bundle contains editable Markdown pages and the images used by the current live guide.

1. Unzip the folder on your computer.
2. Open the folder in a Markdown editor, such as Visual Studio Code.
3. Start with overview.md. In VS Code, use Open Preview to see formatted Markdown.
4. Edit the numbered pages for the lab steps. Keep filenames and relative image paths intact.
5. _sidebar.md contains the chapter navigation. _coverpage.md contains the portal landing-page text.
6. Return the edited files or ZIP when you want the changes reviewed and published.

No Git checkout, Ansible, or LaunchPad API access is needed to edit these files.

The files are a snapshot of the live experience on December 6, 2026, including its current title and bring-your-own-token guidance. Live service links and node details refer to that deployment; they will need refreshing for a different instance. Instructions that obtain credentials are examples for participants; the bundle does not include runtime credentials or provisioning configuration.

The pages are editing sources, not a standalone copy of the LaunchPad web portal. Opening a Markdown preview does not execute the lab commands. Publishing edits is a separate step; editing this ZIP does not modify the live instance.


## Catalog listing

This lab runs on the LaunchPad environment **SUSE AI Factory: SUSE Linux Enterprise Server 16.0 – 2x L40S (PCIe)** with SUSE AI Factory operator **2.4.x**, the current GA release.

| Use | Text |
| --- | --- |
| Lab title | Build a Governed Token Factory through “SUSE AI Factory with NVIDIA” |
| Catalog card (≈50 words) | Package NVIDIA Dynamo disaggregated serving and a LiteLLM gateway as versioned SUSE AI Factory blueprints. Deploy them with one click on two L40S GPUs, issue metered virtual keys to teams, enforce budgets and rate limits, and watch KV-cache reuse cut prompt-processing work. |
| Track / series | SUSE AI Factory with NVIDIA – Lab 1 of N |

**Lab files** (repository `elajoie/Launchpad-Labs`):

| Path | Purpose |
| --- | --- |
| `charts/dynamo-token-factory-graph/` | Helm chart: the `DynamoGraphDeployment` and the `model-cache` PVC, topology set by `mode: disagg \| agg` |
| `clusterrepo.yaml` | Rancher ClusterRepo that serves the chart from Git |
| `blueprints/dynamo-platform-1.7.0.yaml` | Blueprint 1: NVIDIA Dynamo operator and CRDs |
| `blueprints/dynamo-token-factory-2gpu-1.0.0.yaml` | Blueprint 2: serving graph (1 prefill + 1 decode) and LiteLLM |
| `blueprints/dynamo-token-factory-2gpu-1.1.0.yaml` | Optional step in chapter 4: two aggregated workers with KV-aware routing |
