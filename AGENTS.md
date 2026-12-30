# AGENTS.md — llm-d-guide Co-pilot Runbook

This file gives assistants (Claude Code, OpenCode, Cursor, and compatible tools) persistent
context for installing **Red Hat OpenShift AI 3.5** with **llm-d** on
**OpenShift Container Platform 4.20+** (llm-d requires 4.20+; confirmed live through 4.22 on
OpenShift Dedicated/GCP — the OLMv0 operator-install approach holds unchanged). Covers both
**self-managed** (IPI/UPI) and **managed** (OpenShift Dedicated / ROSA) clusters, on **AWS**,
**GCP**, or **bare metal / other** — see the cloud-specific guides linked from Phases 1 and 2.
> **Branch `3.6-ga` — RHOAI 3.6 GA:** the phases below were re-validated on **RHOAI 3.6.0 / OCP 4.22 (bare metal, UPI, compact
> 3-node cluster, 1× L40S per node)**. Every deviation from the 3.5 text is recorded per phase in the phase guides
> (look for "RHOAI 3.6 GA" notes) and as a running log in
> [`docs/reference/3.6-ga-findings.md`](docs/reference/3.6-ga-findings.md). Highlights: RHCL **1.5.3+** with the
> `GatewayClass` created *before* RHCL; COO 1.5 admission-policy RBAC workaround; GPU Operator-owned DCGM
> ServiceMonitor; node-disk pressure planning (18 GB vLLM image); Authorino TLS *before* the MaaS gateway;
> `internalListener.enabled` for gateways without a LoadBalancer; API keys need `subscription` + `expiresIn`;
> no separate MCP Gateway operator on RHCL 1.5.
The canonical, step-by-step manual is [`README.md`](README.md);
use this runbook for phased execution, wait conditions, and human gates. Work through one phase
per session. Always tell the assistant which phase you are on and paste any relevant error output
before asking for help.

Each phase has a **full guide** in [`docs/phases/`](docs/phases/) — the assistant should load the
relevant file when you say which phase you are on. Reference material (validation commands, MaaS
troubleshooting) is in [`docs/reference/`](docs/reference/).

**Assistant behavior:**
- **Show the phase summary first.** Before starting any phase, read `docs/phases/summaries/phase-0N.txt` and paste its contents verbatim as a text message to the user. Do not paraphrase, summarize, or regenerate it — copy the file content exactly as-is into your response text so the user can see it. Then load the full guide from `docs/phases/`.
- **Explain before executing.** Before each major step (operator installs, chart applies, config changes), briefly explain what it does and why. Wait for the user to confirm before running it.
- **Never skip optional steps without asking.** If a step is marked optional, ask the user whether to include or skip it.
- **Ask questions directly.** The user is an experienced operator — don't enumerate options with descriptions or explanations. Just ask plainly (e.g., "What cloud provider — `aws` or `none`?"), don't present numbered lists explaining what each choice means.
- **Optional tools go at the end.** ArgoCD (OpenShift GitOps) is the only optional add-on. Don't ask about it during any phase — offer it once after Phase 6 completes: "Do you want to install any additional tools, like ArgoCD?"

---

**Repo layout:** [docs/reference/repo-layout.md](docs/reference/repo-layout.md) — load only if you need to locate a specific chart or directory.

**Operator dependencies:** [docs/reference/operator-matrix.md](docs/reference/operator-matrix.md) — load at Phase 3 if you need to verify what is required. Key rule: **do NOT install Kueue** unless explicitly required (see Constraints below).

---

## Environment Variables

### Auto-derived — run these commands, never ask the user

| Variable | Command | Used in |
|---|---|---|
| `OCP_MINOR` | `oc version -o json \| jq -r '.openshiftVersion' \| cut -d. -f2` | All phases |
| `CLUSTER_DOMAIN` | `oc get dns.config/cluster -o jsonpath='{.spec.baseDomain}'` | Phase 1 |
| `AWS_REGION` | `oc get infrastructure cluster -o jsonpath='{.status.platformStatus.aws.region}'` | Phase 1, 2 |
| `INFRA_ID` | `oc get infrastructure cluster -o jsonpath='{.status.infrastructureName}'` | Phase 2 |
| `AMI_ID` | `oc get machineset -n openshift-machine-api -o jsonpath='{.items[0].spec.template.spec.providerSpec.value.ami.id}'` | Phase 2 |

> **Note on `OCP_MINOR`:** Determines the operator install method. Both OCP 4.20 and 4.21 use **OLMv0** (`Subscription` + `InstallPlan`) for all operators in this guide. Although OCP 4.21 introduces OLMv1 (`ClusterExtension`), the OCP web console does not display OLMv1-installed operators in the Installed Operators page — making them invisible to cluster administrators. Helm charts accept `--set olmVersion=v1` and each operator directory ships a `cluster-extension.yaml` for forward compatibility when the console fully supports OLMv1. Additionally, several operators have OLMv1-specific blockers: NFD, NVIDIA, and LeaderWorkerSet (bundles don't support AllNamespaces mode); Tempo and OpenTelemetry (RHOAI 3.5 detects them via CSV only); Connectivity Link / RHCL (bundle declares `olm.package.required` dependencies unsupported by OLMv1).

> **Note on `AMI_ID`:** Every OCP cluster on AWS already has worker MachineSets whose `providerSpec` contains the exact RHCOS AMI the cluster was installed with — correct image, region, and architecture. Never attempt to discover this via `aws ec2 describe-images`.

### User-provided — must ask the user

| Variable | Description | Example | Used in |
|---|---|---|---|
| `CLOUD` | What cloud is your infrastructure running on? `aws`, `gcp`, or `none` (bare metal / other). Controls infrastructure features (CredentialsRequest, MachineSets/machinepools). **Must be confirmed before Phase 1 — do not default.** | `aws`, `gcp`, or `none` | Phase 1, 2 |
| `MANAGED_CLUSTER` | Is this a managed OpenShift Dedicated / ROSA cluster, or self-managed (IPI/UPI)? Check via `ocm describe cluster <id> \| grep -E 'Product\|HCP'`, or ask. Managed clusters already ship a publicly-trusted default certificate and block several admin-looking actions (trust bundle injection, raw `MachineSet` edits) via SRE admission webhooks — see Phase 1/2 cloud-specific guides. **Must be confirmed before Phase 1.** | `osd`, `rosa`, or `self-managed` | Phase 1, 2 |
| `TLS_ISSUER` | TLS certificate issuer: `letsencrypt` (Route53 DNS-01 on AWS, or Google Cloud DNS-01 on GCP — both require public DNS and, in practice, a self-managed/Mint-mode CCO cluster) or `local-ca` (local CA chain via cert-manager, works on any platform). **On managed clusters (OSD/ROSA), check for an existing public certificate first (`ingresscontroller/default .spec.defaultCertificate.name`) — this is often already solved with no `TLS_ISSUER` needed at all.** **Must be confirmed before Phase 1.** | `letsencrypt` | Phase 1 |
| `AWS_INSTANCE_TYPE` | GPU instance type (AWS) | `g5.2xlarge` | Phase 2 |
| `AWS_INSTANCES_PER_AZ` | GPU nodes per availability zone (AWS) | `1` | Phase 2 |
| `GCP_GPU_INSTANCE_TYPE` | GPU instance type (GCP) | `g2-standard-4` | Phase 2 |
| `RHOAI_OLM_PROFILE` | RHOAI **operator** install preset: `stable` (default) = `stable-3.x`; `ea` = `alpha` channel (the `beta` channel is legacy — do not use). Verify current CSV via `packagemanifest` before use. Passed to `helm template ./gitops/operators/rhoai --set olmProfile=...` | `stable` | Phase 3 |
| `HF_TOKEN` | HuggingFace token for gated models | `hf_...` | Phase 5 |
| `GATEWAY_NAME` | Name for the llm-d gateway | `openshift-ai-inference` | Phase 5, 6 |
| `PROJECT` | Namespace for llm-d workloads | `llm-d-demo` | Phase 5, 6 |

> **Critical — confirm `CLOUD`, `MANAGED_CLUSTER`, and `TLS_ISSUER` before Phase 1:**
> 1. Ask: "Is your infrastructure running on AWS, GCP, or neither?" → set `CLOUD=aws`, `CLOUD=gcp`, or `CLOUD=none`. This controls CredentialsRequest creation and MachineSet/machinepool provisioning — the wrong value causes silent mis-configuration.
> 2. Check (or ask) whether the cluster is managed (OpenShift Dedicated / ROSA) or self-managed — `ocm describe cluster <id>` if `ocm` is available, otherwise ask directly. This changes the Phase 1 and Phase 2 approach significantly (see [docs/phases/01-tls-cert-automation/gcp.md](docs/phases/01-tls-cert-automation/gcp.md) for the full writeup, confirmed live against an OpenShift Dedicated GCP cluster).
> 3. **On a managed cluster, check for an existing public certificate first:** `oc get ingresscontroller/default -n openshift-ingress-operator -o jsonpath='{.spec.defaultCertificate.name}'`. If set, this is usually a Red Hat-provisioned, publicly-trusted certificate already — Phase 1 may need no TLS_ISSUER decision at all. See [docs/phases/01-tls-cert-automation/README.md Step 0](docs/phases/01-tls-cert-automation/README.md#step-0--managed-clusters-use-the-existing-public-certificate).
> 4. Otherwise ask: "Do you want Let's Encrypt or a local CA for TLS?" → set `TLS_ISSUER=letsencrypt` or `TLS_ISSUER=local-ca`. A local CA works on any platform — useful for labs, demos, or clusters without public DNS access. Let's Encrypt requires `CLOUD=aws` or `CLOUD=gcp` (with extra caveats on GCP — see the cloud-specific guide) and, on managed clusters, additional out-of-band Workload Identity/`ccoctl` bootstrapping not covered by this guide.
> 5. **Note:** on managed clusters (OSD/ROSA), the local-ca "inject into cluster trust bundle" step is blocked by SRE admission webhooks even for admin-equivalent users — confirmed live. Don't attempt it; use the existing public certificate (step 3) instead.
>
> **Do not default or assume any of these — ask the user (or check the live cluster) explicitly.**

---

## Phase Map

| Phase | Name | Guide | Approx. time | Human gate |
|---|---|---|---|---|
| 0 | Cluster validation | [docs/phases/00-validation.md](docs/phases/00-validation.md) | 5 min | Confirm env vars + StorageClass |
| 1 | TLS Certificate Automation | [docs/phases/01-tls-cert-automation/README.md](docs/phases/01-tls-cert-automation/README.md) (+ [aws.md](docs/phases/01-tls-cert-automation/aws.md) / [gcp.md](docs/phases/01-tls-cert-automation/gcp.md) / [baremetal.md](docs/phases/01-tls-cert-automation/baremetal.md)) | 15–20 min (often ~5 min on managed clusters — TLS automation skipped, but the bare cert-manager operator install is still required) | Verify certs `READY=True` (or confirm existing managed-cluster cert), and cert-manager operator CSV `Succeeded` |
| 2 | GPU nodes + NFD + NVIDIA GPU Operator | [docs/phases/02-gpu-nodes/README.md](docs/phases/02-gpu-nodes/README.md) (+ [aws.md](docs/phases/02-gpu-nodes/aws.md) / [gcp.md](docs/phases/02-gpu-nodes/gcp.md) / [baremetal.md](docs/phases/02-gpu-nodes/baremetal.md)) | 20–40 min | Confirm GPU nodes are schedulable |
| 3 | Core operators + RHOAI | [docs/phases/03-operators-rhoai.md](docs/phases/03-operators-rhoai.md) | 20–30 min | Approve InstallPlans; CSVs `Succeeded` |
| 4 | Monitoring stack | [docs/phases/04-monitoring.md](docs/phases/04-monitoring.md) | 10 min | Optional sign-off |
| 5 | llm-d Quick Start | [docs/phases/05-llmd-quickstart.md](docs/phases/05-llmd-quickstart.md) | 15–20 min | Review curl test output |
| 6 | MaaS | [docs/phases/06-maas.md](docs/phases/06-maas.md) | 10–15 min | Verify `LLMInferenceService` `Ready: True` via MaaS route |
| 7 | MaaS Multi-Tenant | [docs/phases/07-maas-multi-tenant.md](docs/phases/07-maas-multi-tenant.md) | 15–20 min | Each tenant's API key only works against its own gateway/models |
| 8 | MCP Gateway | [docs/phases/08-mcp-gateway.md](docs/phases/08-mcp-gateway.md) | 15–20 min (+5 min/tenant) | Authenticated `tools/list` returns 200; no-token request returns 401 |

---

## Phase Summaries

### Phase 0 — Cluster Validation
Confirm the cluster is ready: OCP 4.20–4.21 (llm-d requires 4.20+), cluster admin access, default StorageClass, no ODH or Service Mesh 2.x. Derive `OCP_MINOR` to verify the cluster version. Both OCP 4.20 and 4.21 use OLMv0 for all operators — the OCP 4.21 web console does not display OLMv1-installed operators. Each operator directory ships both `operator.yaml` (OLMv0) and `cluster-extension.yaml` (OLMv1) for forward compatibility.
**Critical:** Derive auto-derived variables from the cluster (see table above). Ask the user whether their infrastructure is running on AWS. Then ask whether they want Let's Encrypt or a local CA for TLS (see `TLS_ISSUER` in the Environment Variables table). If on AWS, also ask for `AWS_INSTANCE_TYPE`.
**Full guide:** [docs/phases/00-validation.md](docs/phases/00-validation.md)

### Phase 1 — TLS Certificate Automation
Install cert-manager operator and automate TLS certificate lifecycle — **or skip the TLS-automation part on a managed cluster (but still install the bare cert-manager operator — see below).**
**Critical:**
- **First, on any cluster, check for an existing public certificate:** `oc get ingresscontroller/default -n openshift-ingress-operator -o jsonpath='{.spec.defaultCertificate.name}'`. Confirmed live on OpenShift Dedicated (GCP): this is already a Let's Encrypt-issued, publicly-trusted wildcard cert for `*.apps.<domain>`/`api.<domain>` — no `Issuer`/`Certificate`/local-ca needed at all for TLS. Use this secret name directly as `tls.secretName` in every Gateway chart (Phases 5, 6, 8) and skip the rest of the TLS-automation flow.
- **Still install the bare cert-manager operator on every cluster, including managed ones that skip the rest of this phase** — `--set cloud=${CLOUD} --set issueCerts=false` (`cloud` stays truthful to the actual platform; `issueCerts=false` is the flag that suppresses `CredentialsRequest`/CCO involvement, `Issuer`, and `Certificate`). This is unrelated to ingress TLS: confirmed live (RHOAI 3.5, OSD/GCP), `LeaderWorkerSetOperator` (Phase 3 Step 2) hard-requires the cert-manager operator's CRDs/controller for its own webhook certs, regardless of `TLS_ISSUER` or managed/self-managed status. Skipping it blocks `LeaderWorkerSetOperator` (`Degraded: True (MissingDependency)`) and the DSC's `KserveLLMInferenceServiceWideEPDependencies` condition, keeping the DataScienceCluster from reaching overall `Ready`.
- If no existing public cert (self-managed/IPI clusters, or the user wants automated issuance for other reasons): confirm `CLOUD` (`aws`/`gcp`/`none`) and `TLS_ISSUER` before applying. Use OLMv0 on both OCP 4.20 and 4.21+. First `helm template | oc apply` will fail on the `CertManager` CR — wait for the operator CSV to reach `Succeeded`, then re-run.
- For `TLS_ISSUER=letsencrypt`: AWS uses Route53 DNS-01 (requires `./scripts/validate-cluster-domain.sh`, mandatory, then **stop to confirm the extracted domain with the user**); GCP uses Google Cloud DNS DNS-01 (documented, not live-validated this session — see [gcp.md](docs/phases/01-tls-cert-automation/gcp.md)), and generally only works smoothly with a self-managed/Mint-mode CCO cluster.
- For `TLS_ISSUER=local-ca` (works on any platform): the `Certificate` CRs apply fine everywhere, but the mandatory trust-bundle injection step (`user-ca-bundle` ConfigMap + `proxy/cluster` patch) is **blocked by SRE admission webhooks on managed OSD/ROSA clusters, confirmed live** — `Prevented from accessing Red Hat managed resources`, regardless of RBAC. On managed clusters, use the existing public certificate instead (see above); local-ca's trust-bundle step is only reliably usable on self-managed clusters.
- The human gate requires all certificates to show `READY=True` in the verify command output — `Issuing` means the cert is not done yet; wait until `Ready`. (Or, on a managed cluster using the existing public cert: no certificates to wait on at all.)
**Full guide:** [docs/phases/01-tls-cert-automation/README.md](docs/phases/01-tls-cert-automation/README.md) ([aws.md](docs/phases/01-tls-cert-automation/aws.md) | [gcp.md](docs/phases/01-tls-cert-automation/gcp.md) | [baremetal.md](docs/phases/01-tls-cert-automation/baremetal.md))

### Phase 2 — GPU Nodes + NFD + NVIDIA GPU Operator
Add GPU worker nodes and install hardware detection and driver stack.
**Critical:** Ask the user how many AZs (3 for production, 1 for testing). GPU node provisioning is cloud-specific: AWS uses raw `MachineSet`s (self-managed IPI chart in this repo); GCP uses `ocm create machinepool` on managed OSD/ROSA clusters (the supported customer path there — confirmed live via `ocm` CLI) or a raw `GCPMachineProviderSpec` `MachineSet` on self-managed IPI; bare metal labels/taints already-joined physical nodes. NFD and NVIDIA GPU Operator install identically on every platform and were confirmed live to install and reach `Succeeded` even with **zero GPU nodes present** — the `ClusterPolicy` CR also reports `ready` trivially in that case (its DaemonSets just have zero desired replicas). ClusterPolicy webhook may reject the CR if NFD labels aren't present yet — apply NFD first. **NFD and NVIDIA bundles do not support AllNamespaces install mode** — the `install.sh` scripts always use OLMv0 regardless of OCP version. Wait for CSV `Succeeded` on both 4.20 and 4.21+.
**Full guide:** [docs/phases/02-gpu-nodes/README.md](docs/phases/02-gpu-nodes/README.md) ([aws.md](docs/phases/02-gpu-nodes/aws.md) | [gcp.md](docs/phases/02-gpu-nodes/gcp.md) | [baremetal.md](docs/phases/02-gpu-nodes/baremetal.md))

### Phase 3 — Core Operators + RHOAI
Install Connectivity Link (RHCL 1.3.5+), LeaderWorkerSet, **monitoring operators (Tempo, OpenTelemetry)**, RHOAI, and TrustyAI, then configure the DataScienceCluster.
**Critical:** 
- **Operator install order matters:** Connectivity Link → LeaderWorkerSet → **Tempo + OpenTelemetry (BEFORE RHOAI)** → RHOAI Operator → RHOAI Instance → **TrustyAI (set Managed in DSC)**. The monitoring operators must be installed BEFORE RHOAI because the DSCInitialization requires them for monitoring stack initialization. TrustyAI must be enabled after the DSC is created — the `gen-ai-ui` (RHOAI 3.5.1+) requires the NemoGuardrails CRD to exist or the Gen AI Studio playground returns 500.
- **LeaderWorkerSet requires the cert-manager operator to already be installed** (see Phase 1 — install it with `issueCerts=false` even on managed clusters, `cloud` stays truthful to the actual platform). Without it, `LeaderWorkerSetOperator cluster` shows `Degraded: True (MissingDependency)` and the DSC's `KserveLLMInferenceServiceWideEPDependencies` condition stays `False`. If discovered late: install cert-manager, then restart the LWS operator pod to force it to re-check (it doesn't watch for the dependency appearing).
- **All operators use OLMv0** on both OCP 4.20 and 4.21 — the OCP 4.21 web console does not display OLMv1 ClusterExtension operators. Use `oc apply -k` for plain-YAML operators, `helm template ... | oc apply -f -` (without `--set olmVersion=v1`) for Helm charts. Wait for `CSV Succeeded` for all operators. OLMv1 paths (`cluster-extension.yaml`, `--set olmVersion=v1`) are provided for forward compatibility. Note: even when OLMv1 console support arrives, several operators have additional blockers — Connectivity Link / RHCL (`olm.package.required` deps), LeaderWorkerSet/NFD/NVIDIA (OwnNamespace only), Tempo/OpenTelemetry (RHOAI CSV detection).
- Enable Kuadrant observability (`spec.observability.enable: true`) when creating the Kuadrant CR — required for the monitoring stack in Phase 4.
- Do NOT install Kueue unless explicitly required. 
- `modelsAsService` must be `false` during this phase. 
- Apply connectivity-link first — Authorino must be running before RHOAI.
- **RHOAI 3.6 / RHCL 1.5.3+:** create `GatewayClass openshift-default` (`controllerName: openshift.io/gateway-controller/v1`) **before** the RHCL subscription (Istio `EnvoyFilter` CRDs only appear once a GatewayClass exists; otherwise the operator crash-loops). With it, Kuadrant is `Ready` immediately — the "Ready: False until Phase 5" note below applies to RHCL ≤1.4 only. Use RHOAI channel `stable-3.6`; set `trainingoperator: Removed`; skip deleting `default-dsci` (already `redhat-ods-monitoring`).
- The DSC spec in RHOAI 3.5 (v2 API) replaces `llamastackoperator` with `ogx`, adds `trainer`, `mcplifecycleoperator`, and `aigateway` components. MaaS moved from `kserve.modelsAsService` to `aigateway.modelsAsAService` (the old field is deprecated but respected through 3.6).
**Kuadrant `Ready: False` after creating the CR** — this is **expected** at this phase. The operator requires a `GatewayClass` to report `Ready: True`, but the GatewayClass is created in Phase 5. Verify Authorino and Limitador pods are running in `kuadrant-system` — that confirms the operator is functional. Kuadrant becomes `Ready` in Phase 5 after the gateway is deployed and the operator pod is restarted. Do not search the marketplace or install any gateway operator.
**Full guide:** [docs/phases/03-operators-rhoai.md](docs/phases/03-operators-rhoai.md)

### Phase 4 — Monitoring Stack
Install COO for llm-d metrics dashboards. Enable User Workload Monitoring.
**Critical:**
- After installing COO, create **two UIPlugin CRs** (`Dashboards` and `Monitoring` with `perses.enabled: true`) — without these the Perses tab does not appear in the console.
- PersesDashboard CRs must be in the `openshift-cluster-observability-operator` namespace with label `app.kubernetes.io/part-of: monitoring` — the Monitoring UIPlugin only discovers dashboards matching these criteria.
- **RHOAI 3.5 change:** Observability dashboards are now installed by default when llm-d is deployed (dashboard ConfigMap objects are auto-created). Custom Perses dashboards remain useful for advanced/custom views.
- **RHOAI 3.5 change:** The EPP metrics prefix changed from `inference_extension_` to `llm_d_epp_`. Update any custom Prometheus dashboards, alerts, or Grafana panels that reference the old prefix.
- Use `vllm.extraArgs` in per-model values files, **not** `env` with `VLLM_ADDITIONAL_ARGS` — the chart auto-generates that env var from `vllm.extraArgs`; setting both causes a duplicate-env rejection. **Never put JSON in an arg** (the env var is expanded unquoted): use `--limit-mm-per-prompt.image=0` style.
- **RHOAI 3.6 / COO 1.5.x:** COO's `authorize-cr-writes` admission policy denies RHOAI's `kserve-module-controller-manager`, `odh-observability` and `dashboard-operator` → DSC `Not Ready`. Fix = scoped RBAC in `redhat-ods-monitoring` (`gitops/instance/coo-rhoai-rbac/rbac.yaml`) + restart the three controllers. **Always ask the user before applying** (RBAC change). DCGM: ClusterPolicy `dcgmExporter.serviceMonitor.enabled: true`; metric names now `DCGM_FI_DEV_*_RATIO/_CELSIUS/_WATTS/_BYTES`.
**Full guide:** [docs/phases/04-monitoring.md](docs/phases/04-monitoring.md)

### Phase 5 — llm-d Quick Start
Deploy the gateway, a namespace, and an LLMInferenceService, then test the endpoint.
**Critical:**
- Set `maas.enabled: false` when deploying in Phase 5.
- Use `vllm.extraArgs` (not `env` with `VLLM_ADDITIONAL_ARGS`) in per-model values — the chart auto-generates that env var and duplicates cause admission errors.
- The default hardware profile is `gpu-profile` (auto-selected when `gpuCount > 0`). Set it explicitly in the per-model values file for clarity.
- **RHOAI 3.5 breaking change:** The API group for `InferenceObjective` and `EndpointPickerConfig` changed from `inference.networking.x-k8s.io` to `llm-d.ai`. The `saturationDetector` field moved to `flowControl.saturationDetector` with a plugin-reference pattern.
- **RHOAI 3.5 change:** The default EPP scheduler adds two new scorers: `kv-cache-utilization-scorer` and `no-hit-lru-scorer` alongside `queue-scorer` and `prefix-cache-scorer`.
- **RHOAI 3.5 change:** vLLM access-log flag `--disable-uvicorn-access-log` is deprecated; use `--disable-access-log-for-endpoints=/health,/metrics,/ping` instead. The old flag still works on vLLM 0.18.0.
- Verify intelligent routing and monitoring integration after deployment.
- **RHOAI 3.6 / small node disks:** check free disk first (≥50 GB per model node; kubelet evicts under ~15%). The vLLM GPU image is 18 GB; prefer `storage.type: hf` + `pvc`, `replicas: 1`, `nodeSelector`. After evictions: `oc delete pods -A --field-selector=status.phase=Failed`; recreate a latched AIHub `Catalog` CR if the DSC shows `Not Ready (aihub)`. Never pull the image onto a control-plane node with <~40 GB free without telling the user.
- **Bare metal without a LoadBalancer:** use gateway Option B (Route). `status.url` shows the in-cluster name — cosmetic. Auth is per model (`enableAuth:false` → anonymous, by design). CPU models: omit `gpuCount`, use `hardwareProfile default-profile`.
**Full guide:** [docs/phases/05-llmd-quickstart.md](docs/phases/05-llmd-quickstart.md)

### Phase 6 — MaaS
Deploy the MaaS gateway, configure Authorino TLS, bootstrap the subscription stack, and verify API key creation.
**Critical:** Order matters: gateway → database → enable `modelsAsService=true` (sets `aigateway.modelsAsAService: Managed` in DSC v2) → Authorino TLS. Without Authorino TLS, the API key endpoint returns 500.
**RHOAI 3.5 change:** The default MaaS infrastructure namespace is now `redhat-ai-gateway-infra` (was `redhat-ods-applications` in 3.4). The `maas-db-config` secret and `maas-api` deployment live in this namespace.
**RHOAI 3.5 architecture:** The `Tenant` CRD is a deprecated no-op compatibility shim — it has no effect. The real objects are `Config` (cluster singleton) → `AITenant` → `MaasTenantConfig`, which **auto-bootstrap** the moment `modelsAsService=true` reconciles (no manual namespace creation or CR apply needed). Verify with `oc wait aitenant models-as-a-service -n ai-tenants --for=condition=Ready` and `oc get maastenantconfig default-tenant -n models-as-a-service`. For custom settings, patch the `MaasTenantConfig` directly — never create a `Tenant` CR.
**RHOAI 3.5 change:** MaaS supports body-based model routing (`/v1/chat/completions` with model name in the JSON body). The gateway parses the body and injects an `X-Gateway-Model-Name` header for HTTPRoute matching. If body-based routing returns 404, use path-based routing (`/<namespace>/<model>/v1/chat/completions`) which is the primary and most reliable method.
**RHOAI 3.6:** do Authorino TLS (CA path `/var/run/secrets/kubernetes.io/serviceaccount/service-ca.crt`) *before* creating the gateway — then there is no race. On clusters without a LoadBalancer add `--set internalListener.enabled=true` to the gateway chart (otherwise the Playground fails with `connection reset by peer`). API keys: `subscription` required, `expiresIn: "24h"` (`expiresInDays` ignored). Gen AI Studio finds a model by `model.name`'s last segment == `serviceName`. Tenant (Phase 7) models never show as MaaS in the Playground.
**Authorino TLS race condition (only if TLS is configured after the gateway):** The `odh-model-controller`'s `gateway-auth-bootstrap` controller does a one-shot check when it sees the gateway annotation — if Authorino TLS is not fully active at that moment, it skips EnvoyFilter creation and never retries. Steps 4a–4c must be verified before applying 4d. If the EnvoyFilter is missing after 4d, restart `odh-model-controller`.
**Full guide:** [docs/phases/06-maas.md](docs/phases/06-maas.md)

### Phase 7 — MaaS Multi-Tenant
Add one or more additional, fully isolated MaaS tenants (e.g. "team-alpha", "team-beta"), each with its own dedicated `Gateway`, tenant namespace, `maas-api` instance, and RBAC — on top of the default tenant from Phase 6.
**Critical:**
- **One `Gateway` per `AITenant`, strictly enforced.** The `vaitenant.kb.io` admission webhook rejects any `AITenant` whose `spec.gateway.name` is already claimed by another `AITenant`. `maas-default-gateway` is permanently owned by the default tenant from Phase 6 — every new tenant needs its own freshly deployed `Gateway` first, via the same chart as Phase 6 (`gitops/instance/maas/gateway`), with a distinct `gateway.name`/`subdomain`.
- **Chart fix required if deploying more than one gateway with telemetry enabled in the same namespace:** `templates/telemetrypolicy.yaml` names the `TelemetryPolicy` after `{{ .Values.gateway.name }}-telemetry` (previously hardcoded to a single name) — confirm this fix is present before deploying a second gateway with `telemetry.enabled=true`.
- **Creating an `AITenant` auto-provisions everything else** — no manual namespace creation, no manual `Tenant`/`MaasTenantConfig` apply: a tenant namespace named `ai-tenant-<name>`, a `MaasTenantConfig` named `default-tenant` inside it, a `maas-api-<name>` Deployment in the shared `redhat-ai-gateway-infra` namespace, and a `Role` named `aitenant-<name>-tenant-admin` in the tenant namespace. (The *default* tenant from Phase 6 is a special case whose tenant namespace is `models-as-a-service`, not `ai-tenant-models-as-a-service` — don't generalize from it.)
- **`spec.rbac.admins` on `AITenant` is deprecated and ignored by the controller.** Create standard `RoleBinding`s against the auto-created `aitenant-<name>-tenant-admin` Role yourself.
- Deploy each tenant's models into its own tenant namespace, with the per-model inference chart's `maas.gateway.name`/`maas.gateway.namespace` set to that tenant's dedicated gateway — this is what drives the generated `HTTPRoute`'s `parentRefs` to the correct gateway.
- `MaaSSubscription`/`MaaSAuthPolicy` for a tenant live inside that tenant's own namespace, scoped by its tenant-admin RBAC.
**Full guide:** [docs/phases/07-maas-multi-tenant.md](docs/phases/07-maas-multi-tenant.md)

### Phase 8 — MCP Gateway
**Optional, standalone from RHOAI/llm-d/MaaS.** Deploy a shared RHCL (Kuadrant) MCP Gateway — one `Gateway` object, multiple isolated tenants — for projects that need gateway-routed, OIDC-authenticated access to MCP tool servers. Chart: `gitops/instance/mcp-gateway`. Operator: `gitops/operators/mcp-gateway-operator`.
**Critical:**
- **On RHCL 1.5.x (RHOAI 3.6) skip the separate operator** — `rhcl-operator` already runs the MCP Gateway controller and CRDs (v1 only; chart value `extension.apiVersion`). **On RHCL ≤1.4: requires a second, separate OLM package beyond `rhcl-operator` (Phase 3).** `mcp-gateway` (MCP Gateway Operator, Tech Preview, channel `preview`, its own `0.7.x` versioning) provides the `MCPGatewayExtension`/`MCPServerRegistration` CRDs this chart's templates use — a cluster with only RHCL installed has neither CRD, and fails with `no matches for kind "MCPGatewayExtension"`, easy to misread as an RHCL version problem.
- **One `Gateway` is shared by every tenant.** The default tenant (`gateway.publicHost`/`oidc.issuer`/`auth.*`, plain scalars) always exists, matching the original single-tenant chart's object names exactly (`mcp-gateway-authn`, `mcp-gateway-ext`, etc.) — deliberate, for stability and parity with upstream's own documented `values.yaml`. Every tenant beyond it is additive via `extraTenants[]`, each requiring `name`/`publicHost`/`extensionNamespace` (Helm `required`) — `oidcIssuer` is optional — and getting its own `Gateway` listener/`Route`/`MCPGatewayExtension` always, plus a second listener (`<tenant>-mcps`) and `AuthPolicy` pair if `oidcIssuer` is set — independently named, trusting only that tenant's own issuer. Adding an `extraTenants` entry and re-applying never edits the default tenant's objects or another extra tenant's.
- **The MCP Gateway Operator allows only one `MCPGatewayExtension` per NAMESPACE, not per Gateway** — confirmed live via the actual controller error (`conflict: namespace <ns> already has MCPGatewayExtension <name> (only one per namespace allowed)`); the install guide is internally inconsistent about this (one section says "per Gateway object," a later section's own working example contradicts it). `extensionNamespace` therefore has no default — defaulting to `mcp-gateway-system` would guarantee a collision with the default tenant's own extension — and must be unique across every tenant. A matching `ReferenceGrant` is created automatically (`templates/referencegrant.yaml`) for every tenant's `extensionNamespace`, since it differs from `gateway.namespace`.
- **OIDC enforcement is driven entirely by whether an issuer is set — there is no separate `auth.enabled` boolean**, for the default tenant or for `extraTenants[]`. Empty `oidc.issuer`/`oidcIssuer` means no gateway-level auth for that tenant; setting it enables OIDC. Ask the user explicitly before setting an issuer for the default tenant, since OIDC is opt-in there, never assumed.
- **`oidc.issuer`/`oidcIssuer` only makes *authentication* provider-agnostic by itself.** *Authorization* defaults to Keycloak's own JWT claim shape (`resource_access.<servername>.roles`), not a generic OIDC claim — confirmed this is also how Kuadrant's own upstream MCP Gateway docs do it, with no documented IdP-agnostic alternative — but it's overridable per tenant via `auth.toolAccessPredicate`/`promptAccessPredicate` (default tenant) and `extraTenants[].auth.toolAccessPredicate`/`promptAccessPredicate` (per extra tenant), raw CEL strings evaluated by Authorino as-is. A non-Keycloak issuer authenticates fine and then silently authorizes nothing (403 on every tool call) *unless* those predicates are overridden to match that provider's actual claim shape — no template edits needed, just values.
- **`--set` is safe for the default tenant's scalar fields, never for `extraTenants[]`.** Confirmed live: `--set extraTenants[0].x=y` replaces the whole list item, silently dropping even `name` — objects render as `mcp-gateway-authn-` with `sectionName: -mcp`, with no error. Always use `-f <file>.yaml` for `extraTenants`, and list every extra tenant you want kept — the list from `-f` replaces the previous release's list wholesale, it is not merged by name.
- **The `<gateway-name>-istio` ExternalName alias is required on OpenShift** (any `className` other than `istio`) — without it, tool discovery succeeds but every tool *invocation* fails with a DNS lookup error, since the Tech Preview operator's broker dials itself back through a Service name OpenShift's own Gateway API controller never creates.
- A tenant's actual MCP servers (`HTTPRoute`s/`MCPServerRegistration`s for specific tools) are **not** created by this chart — owned by whichever project registers servers against that tenant's `<tenant>-mcps` sectionName.
**Full guide:** [docs/phases/08-mcp-gateway.md](docs/phases/08-mcp-gateway.md)

---

## Reference

- [Repo Layout](docs/reference/repo-layout.md) — chart and directory map (load only when locating a path)
- [Operator Matrix](docs/reference/operator-matrix.md) — what is required vs optional per workload type (load at Phase 3)
- [OLMv1 Migration](docs/reference/olmv1-migration.md) — ClusterExtension CRD, RBAC, catalog mapping, wait conditions (load when `OCP_MINOR >= 21`)
- [Validation Commands](docs/reference/validation.md) — `oc get` checks for operators, CRDs, gateways, MaaS
- [MaaS Troubleshooting](docs/reference/maas-troubleshooting.md) — Key facts, gotchas, token rate limiting, dashboard flags
- [ExternalModel Guide](docs/reference/external-models.md) — Two-resource pattern (ExternalProvider + ExternalModel), `inference.opendatahub.io/v1alpha1` API, credential injection, migration from 3.4
- [RHOAI 3.6 GA install findings](docs/reference/3.6-ga-findings.md) — per-phase log of what differed from the 3.5 guide on a bare-metal compact cluster
- [Migration 3.4 → 3.5](docs/reference/migration-3.4-to-3.5.md) — Breaking changes, MaaS namespace move, ExternalModel API migration, vLLM flag deprecation, upgrade checklist

---

## How to Start a Session

At the beginning of each session, say which tool you use and your phase, for example:

> *"I'm on Phase \<N\> (agent). My env vars: CLOUD=aws AWS_INSTANCE_TYPE=g5.2xlarge [etc.]. Let's continue."*
>
> Note: `AWS_REGION`, `AMI_ID`, `INFRA_ID`, and `CLUSTER_DOMAIN` are derived from the cluster — the assistant should run the lookup commands rather than asking for them.

If something went wrong, paste the failing command and its output and say which phase you were on. The assistant should diagnose without restarting from scratch.

**Upgrading this guide:** [docs/reference/guide-upgrade-workflow.md](docs/reference/guide-upgrade-workflow.md) — branch strategy, step-by-step workflow, and what to update when a new RHOAI version is released.

---

## Constraints and Rules for the assistant

- **Never skip a wait condition** between phases. Timing errors are the most common failure mode.
- **Always check `check-operators.sh`** before starting Phase 5.
- **Always stop and ask** before patching an InstallPlan or applying anything that modifies cluster-wide RBAC.
- **Never install** Service Mesh 2.x, OpenShift Serverless, or Open Data Hub — these conflict with RHOAI 3.x. Service Mesh 3.x is only in scope if the user explicitly deploys **Llama Stack Operator** (not part of the default llm-d path).
- **Do NOT install Kueue** unless explicitly required for GPUaaS or distributed workloads — it causes namespace label conflicts with hardware profiles.
- **Prefer `oc apply -k`** over raw `oc apply -f` for kustomize paths — it respects the overlay ordering. The RHOAI **operator** install is an exception: use `helm template rhoai-operator ./gitops/operators/rhoai | oc apply -f -` (see README §2.5).
- **Never use `aws ec2 describe-images` to look up `AMI_ID`** — the correct RHCOS AMI is already embedded in the cluster's existing MachineSets; read it with `oc get machineset -n openshift-machine-api -o jsonpath='{.items[0].spec.template.spec.providerSpec.value.ami.id}'`.
- **Never ask the user for auto-derived variables** (`OCP_MINOR`, `AWS_REGION`, `AMI_ID`, `INFRA_ID`, `CLUSTER_DOMAIN`) — always derive them from the cluster using the commands in the Environment Variables table.
- **Use OLMv0 for all operators on OCP 4.20 and 4.21.** The OCP 4.21 web console does not display OLMv1-installed operators, making them invisible to administrators. Apply `operator.yaml` / `oc apply -k` for plain-YAML operators, and omit `--set olmVersion=v1` for Helm charts. Wait for `CSV Succeeded` for all operators. OLMv1 install paths (`cluster-extension.yaml`, `--set olmVersion=v1`) are shipped in every operator directory for forward compatibility when the OCP console fully supports OLMv1. Never mix OLMv0 and OLMv1 for the same operator.
- **Always run `./scripts/validate-cluster-domain.sh`** (do not just read it) before applying the cert-manager-route53 chart, and stop to confirm the extracted domain with the user before proceeding.
- **Never re-implement script logic inline** — if a named script exists for a task (e.g. `preflight-validation.sh`, `validate-cluster-domain.sh`), run it. Do not substitute your own commands.
- If a command produces unexpected output, **stop and report** rather than continuing.
