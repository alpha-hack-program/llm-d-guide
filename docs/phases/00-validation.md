# Phase 0 — Cluster Validation

> Part of the [llm-d-guide Co-pilot Runbook](../../AGENTS.md). See the
> [Phase Map](../../AGENTS.md#phase-map) for the full sequence.

**Goal:** Confirm the cluster is ready before installing anything.

> **RHOAI 3.6 GA (branch `3.6-ga`):** validated on OCP 4.22 (bare metal, UPI). Channels `stable-3.6` and
> `stable-3.x` both resolve to `rhods-operator.3.6.0`. Run these extra checks first — all were
> install-blockers or time-wasters in the live run:
>
> ```bash
> command -v helm oc jq   # helm is a HARD prerequisite (every chart is applied with helm template | oc apply)
> oc whoami               # must be a cluster-admin USER, not kube:admin — RHOAI 3.6 docs say kubeadmin is not allowed
>                         # (create one with scripts/add-htpasswd-user.sh and give it cluster-admin)
> oc get nodes            # RHOAI 3.6 minimum: 2 workers x 8 CPU/32 GiB (or SNO 32 CPU/128 GiB); compact 3-node clusters work
> ```
>
> **Disk pre-flight (essential on bare metal / VM nodes with ~128 GB root disks):** the kubelet evicts pods
> when `imagefs` free space drops under ~15% (≈19 GB on 128 GB). The vLLM GPU image alone is **18 GB**
> (`rhaii/vllm-cuda-rhel9`), and a ModelCar weights image another ~9.5 GB. Plan for **≥50 GB free per node
> that will host a model**; check it without `oc debug` (which fails on pressured nodes):
> ```bash
> for n in $(oc get nodes -o name | cut -d/ -f2); do
>   echo -n "$n free GB: "; oc get --raw /api/v1/nodes/$n/proxy/stats/summary \
>     | python3 -c "import sys,json;print(round(json.load(sys.stdin)['node']['fs']['availableBytes']/1e9,1))"
> done
> ```
> See [Phase 5 — disk pressure](05-llmd-quickstart.md) for what happens when this is ignored.
>
> `oc` sessions from OAuth expire after 24 h — re-run `oc login` when resuming a phase on a later day
> (`Unauthorized` mid-phase is this, not a cluster fault).

**Run the preflight script first — it covers all required checks:**

```bash
./scripts/preflight-validation.sh
```

If any check fails, use these individual commands to diagnose:

```bash
# OCP version — RHOAI 3.5 supports 4.20–4.21; RHOAI 3.6 GA was validated on 4.22 (llm-d requires 4.20+)
oc version

# OCP minor version — determines OLMv0 (4.20) vs OLMv1 (4.21+) install path
OCP_MINOR=$(oc version -o json | jq -r '.openshiftVersion' | cut -d. -f2)
echo "OCP 4.${OCP_MINOR} detected — operator install method: $([ "${OCP_MINOR}" -ge 21 ] && echo 'OLMv1 (ClusterExtension)' || echo 'OLMv0 (Subscription)')"

# Cluster admin access
oc whoami
oc auth can-i '*' '*' --all-namespaces

# Default StorageClass exists
oc get storageclass | grep '(default)'

# No ODH installed (must be absent)
oc get csv -A | grep -i opendatahub

# No Service Mesh 2.x installed (must be absent). SM 3.x is only for Llama Stack, not llm-d.
oc get csv -A | grep -i servicemeshoperator | grep -v servicemeshoperator3

# Connected clusters: plan outbound access to registry.redhat.io and quay.io (or mirrors)

# DNS base domain
oc get dns.config/cluster -o jsonpath='{.spec.baseDomain}'

# Registry pull access (expect login succeeded)
oc get secret pull-secret -n openshift-config -o jsonpath='{.data.\.dockerconfigjson}' \
  | base64 -d | jq '.auths | keys'
```

**Human gate:** Confirm env vars, region, and that all checks pass before proceeding.

**End of Phase 0:** Stop here and report validation results to the user. Wait for confirmation before proceeding to [Phase 1](01-tls-cert-automation/README.md).
