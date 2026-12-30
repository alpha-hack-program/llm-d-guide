# Phase 4 — Monitoring Stack

> Part of the [llm-d-guide Co-pilot Runbook](../../AGENTS.md). See the
> [Phase Map](../../AGENTS.md#phase-map) for the full sequence.

**Goal:** Extend the basic monitoring stack with llm-d Perses dashboards surfaced directly in the OpenShift console.

OpenShift's built-in User Workload Monitoring (Prometheus + Thanos) already scrapes vLLM and KServe metrics once UWM is enabled. This phase layers the **Cluster Observability Operator (COO)** on top, which adds Perses dashboard support to the OCP console's **Observe → Dashboards** view — no separate Grafana instance required.

> **RHOAI 3.5 changes in this phase:**
>
> - **COO version pin removed.** RHOAI 3.4.1 required pinning COO to v1.4.0 because the Perses image did not support newer CLI flags. The Perses image shipped with RHOAI 3.5 is compatible with current COO versions, so the pin is no longer needed.
> - **Observability dashboards auto-installed.** When llm-d is deployed, the operator now auto-creates dashboard ConfigMap objects. Step 5 (manual dashboard deployment) is only needed for custom dashboards or if the auto-created ones need to be overridden.
> - **EPP metrics prefix changed.** The Endpoint Picker metrics prefix changed from `inference_extension_` to `llm_d_epp_`. Any custom Prometheus queries or alerting rules referencing the old prefix must be updated (e.g., `inference_extension_request_duration_seconds` is now `llm_d_epp_request_duration_seconds`).

> **RHOAI 3.6 GA changes in this phase (confirmed live, OCP 4.22, COO 1.5.8):**
>
> - **COO 1.5 admission policy blocks RHOAI** — the DSC goes `Not Ready` until you grant RBAC. See
>   [the workaround section](#coo-15-admission-policy-blocks-rhoai-writes-rhoai-36-ga--coo-158) after Step 2.
> - **DCGM monitoring is now owned by the GPU operator** — Step 4 is replaced (no standalone ServiceMonitor).
> - **DCGM exporter 4.9 renamed its metrics** (see Step 4).
> - The `Monitoring` CR may report `COOVersionCompatible=False VersionUnavailable` even with COO 1.5.8 — informational.

### Step 1 — Enable User Workload Monitoring (MANDATORY)

> **Check first — do not blindly overwrite.** If `cluster-monitoring-config` already exists, merge
> `enableUserWorkload: true` into it instead of applying the ConfigMap below
> (`oc get cm cluster-monitoring-config -n openshift-monitoring -o yaml`). On a fresh cluster it does not
> exist. UWM pods were Running in ~1 min live (the ~5 min below is conservative).

```bash
cat <<EOF | oc apply -f -
apiVersion: v1
kind: ConfigMap
metadata:
  name: cluster-monitoring-config
  namespace: openshift-monitoring
data:
  config.yaml: |
    enableUserWorkload: true
EOF

# Wait for prometheus-user-workload pods (~5 min)
oc get pods -n openshift-user-workload-monitoring -w
```

### Step 2 — Install Cluster Observability Operator

**Note:** In RHOAI 3.4.1 the operator was pinned to COO v1.4.0 because the Perses image did not support newer CLI flags. This pin is removed for RHOAI 3.5 — the updated Perses image supports current COO versions. Install the latest available version from the channel.

**OCP 4.20 and 4.21 (OLMv0):**

> **Note:** On OCP 4.21, use OLMv0 — the web console does not display OLMv1-installed operators.
> The `cluster-extension.yaml` is provided for forward compatibility when the console supports OLMv1.

```bash
oc apply -k gitops/operators/cluster-observability-operator

# Check whether the InstallPlan needs manual approval before assuming it does —
# confirmed live (RHOAI 3.5, COO v1.5.3): the InstallPlan was already
# Approval=Automatic/Approved=true, so no patch was needed. Only patch if a
# pending, unapproved InstallPlan actually exists:
oc get installplan -n openshift-cluster-observability-operator
IP=$(oc get installplan -n openshift-cluster-observability-operator \
  -o jsonpath='{.items[?(@.spec.approved==false)].metadata.name}')
if [[ -n "$IP" ]]; then
  echo "Pending InstallPlan found: $IP — stop and confirm with the user before approving (see AGENTS.md Constraints)."
  # oc patch installplan "$IP" -n openshift-cluster-observability-operator \
  #   --type=merge -p '{"spec":{"approved":true}}'
fi

# Wait for COO CSV (poll by name — label may not be applied immediately)
echo "Waiting for COO CSV..."
for i in $(seq 1 60); do
  CSV=$(oc get csv -n openshift-cluster-observability-operator -o name 2>/dev/null | grep cluster-observability || true)
  if [[ -n "$CSV" ]]; then
    echo "Found: $CSV"
    oc wait --for=jsonpath='{.status.phase}'=Succeeded $CSV -n openshift-cluster-observability-operator --timeout=300s
    break
  fi
  sleep 5
done

# Verify COO is installed
oc get csv -n openshift-cluster-observability-operator | grep cluster-observability
# Expected: cluster-observability-operator.v<version>   Succeeded
```

#### COO 1.5 admission policy blocks RHOAI writes (RHOAI 3.6 GA + COO 1.5.8)

**Symptom:** after COO is installed, `oc get dsc default-dsc` goes `Not Ready` (`KserveReady=False
DeployFailed` / `Not Ready (dashboard)`), the `Monitoring` CR reports `ProvisioningSucceeded=False`, and
pods `data-science-collector-collector` and `tempo-data-science-tempomonolithic` are missing from
`redhat-ods-monitoring`. Controller logs/events show denials like
`ValidatingAdmissionPolicy 'authorize-cr-writes.observability.openshift.io' … denied request: COO requires
create permission on perses.authorization.observability.openshift.io`.

**Cause:** COO ships a `ValidatingAdmissionPolicy` (binding action `Deny`) covering `perses`,
`persesdatasources`, `persesdashboards`, `monitoringstacks`, `servicemonitors`, `prometheuses`,
`alertmanagers`, `thanosrulers`, `observabilityinstallers`. It runs an SAR-style check against API group
**`authorization.observability.openshift.io`** (resource = target resource, verb = create/update/delete;
extra subresources `crossnamespace`, `bearertokenfile`). cluster-admin passes; RHOAI's controllers do not.
Not mentioned in Red Hat's 3.6 install/observability/troubleshooting docs or the `odh-gitops` chart as of
this run — worth reporting upstream.

**Fix (needs user approval — it is an RBAC change, namespaced to `redhat-ods-monitoring`):**

```bash
oc apply -f gitops/instance/coo-rhoai-rbac/rbac.yaml    # 2 Roles + 8 RoleBindings, reuses COO's own ClusterRoles
# The controllers sit in exponential backoff and DSC status stays stale — restart them (delete the pods):
for d in kserve-module-controller-manager odh-observability dashboard-operator; do
  oc delete pod -n redhat-ods-applications -l app.kubernetes.io/name=$d
done
```

| ServiceAccount (`redhat-ods-applications`) | Needs |
|---|---|
| `kserve-module-controller-manager` | `persesdashboard-editor-role` |
| `dashboard-operator` | `persesdashboard-editor-role` |
| `odh-observability` | `coo-monitoringstack-cross-namespace-editor`, `coo-servicemonitor-editor`, `persesdatasource-editor-role`, `persesdashboard-editor-role`, plus two custom Roles: `servicemonitors/bearertokenfile` (create, update) and `perses` (create, update, delete) — COO ships no ClusterRole for those two |

Expect to repeat the restart of each controller after its grant. **If the OpenTelemetry collector is rejected**
with `mTLS is enabled with useCertManager but cert-manager is not available`, the OTel operator started
before it saw cert-manager: **delete its pods** (`oc rollout restart` on OLM-managed Deployments is reverted).
**Verify** with a raw `SubjectAccessReview` (`resourceAttributes.group=authorization.observability.openshift.io`)
— `oc auth can-i … .authorization.observability.openshift.io` wrongly says "no" (not in discovery). Target
state: `oc get monitoring default-monitoring` `Ready=True`, DSC `Ready`, and `redhat-ods-monitoring` pods
`alertmanager-…`, `data-science-collector-collector-*`, `prometheus-…`, `tempo-data-science-tempomonolithic-*`,
`thanos-querier-…` (+ `data-science-perses-0`, `korrel8r`). Also: `kubeadmin` is not a supported installer
identity for 3.6 — use a named cluster-admin user.

### Step 3 — Enable Perses dashboards in the OpenShift console

The COO requires two `UIPlugin` CRs to surface Perses dashboards in the console:

```bash
# Dashboards UIPlugin — registers the console-dashboards-plugin
cat <<EOF | oc apply -f -
apiVersion: observability.openshift.io/v1alpha1
kind: UIPlugin
metadata:
  name: dashboards
spec:
  type: Dashboards
EOF

# Monitoring UIPlugin — replaces the built-in monitoring-plugin with the
# COO-enhanced version that renders Perses dashboards
cat <<EOF | oc apply -f -
apiVersion: observability.openshift.io/v1alpha1
kind: UIPlugin
metadata:
  name: monitoring
spec:
  type: Monitoring
  monitoring:
    perses:
      enabled: true
EOF

# Verify both UIPlugins are Available
oc get uiplugin
# Expected: dashboards and monitoring, both Reconciled + Available

# The console pods will restart automatically (~30s)
```

### Step 4 — Verify DCGM exporter monitoring

**RHOAI 3.6 / GPU Operator 26.7:** the NVIDIA GPU Operator creates and owns the `nvidia-dcgm-exporter`
ServiceMonitor itself when the ClusterPolicy asks for it. `gitops/instance/nvidia/clusterpolicy.yaml` now sets
`spec.dcgmExporter.serviceMonitor.enabled: true`, and the repo's standalone
`dcgm-exporter-servicemonitor.yaml` was **removed** (the operator deleted it within minutes anyway, leaving
the exporter running but unmonitored — Prometheus had zero `DCGM_FI_*` series).

```bash
oc get servicemonitor nvidia-dcgm-exporter -n nvidia-gpu-operator   # ownerRef = ClusterPolicy

# On a cluster set up with the old chart, enable it in place (no exporter restart):
oc patch clusterpolicy gpu-cluster-policy --type=merge \
  -p '{"spec":{"dcgmExporter":{"serviceMonitor":{"enabled":true}}}}'
```

Targets turn `up` in ~2 min (one per GPU node). **Metric names changed in DCGM exporter 4.9.0** (values are
now ratios, not percent): `DCGM_FI_DEV_GPU_UTIL`→`DCGM_FI_DEV_GPU_UTIL_RATIO`,
`…_GPU_TEMP`→`…_GPU_TEMP_CELSIUS`, `…_POWER_USAGE`→`…_BOARD_POWER_WATTS`, `…_FB_USED`→`…_FB_USED_BYTES`
(also `*_UTIL_RATIO` for memory/encoder/decoder). Update any custom panels/alerts; the 7 auto-created RHOAI
PersesDashboards do not use DCGM. The `nvidia-dcgm-exporter` pods restarting ~4× at startup
(`Failed to connect to remote hostengine at nvidia-dcgm:5555`) is a benign race that settles in ~5 min.

### Step 5 — Deploy Perses dashboard

> **RHOAI 3.5:** Observability dashboards are now auto-installed when llm-d is deployed — the
> operator creates dashboard ConfigMap objects automatically. This manual step is only needed
> if you want to deploy a custom dashboard or override the auto-created ones.

```bash
# Check whether dashboards were auto-created before applying manually:
oc get persesdashboard -n openshift-cluster-observability-operator

# If no dashboards exist, apply the bundled one:
oc apply -f gitops/instance/llm-d-observability/perses-dashboard-intelligent-inference.yaml
```

> **Note:** The dashboard must be in the `openshift-cluster-observability-operator` namespace
> with label `app.kubernetes.io/part-of: monitoring` — the Monitoring UIPlugin only discovers
> dashboards matching these criteria.

**Access:** OpenShift Console → **Observe** → **Dashboards (Perses)** → **"llm-d Intelligent Inference"**

For complete setup and troubleshooting:  
[gitops/instance/llm-d-observability/LLM-D-MONITORING-INTEGRATION.md](../../gitops/instance/llm-d-observability/LLM-D-MONITORING-INTEGRATION.md)

### Step 6 — Verify RHOAI dashboard monitoring drawer

The RHOAI dashboard has an integrated monitoring view gated by the `observabilityDashboard` flag. This flag is automatically set to `true` by the RHOAI instance Helm template applied in Phase 3 Step 5. Verify it's enabled:

```bash
# Verify observabilityDashboard is enabled (set by RHOAI instance template in Phase 3)
oc get odhdashboardconfig odh-dashboard-config -n redhat-ods-applications \
  -o jsonpath='{.spec.dashboardConfig.observabilityDashboard}'
# Expected: true
```

This surfaces a monitoring drawer inside the RHOAI dashboard (distinct from the OCP console's Observe → Dashboards view configured in Steps 3–4). The drawer becomes functional after the full monitoring stack (Tempo, OpenTelemetry, COO) is deployed.

**End of Phase 4:** Stop here and report monitoring stack status to the user. Verify COO is installed (CSV `Succeeded` on OCP 4.20, ClusterExtension `Installed` on OCP 4.21+). Wait for confirmation before proceeding to [Phase 5](05-llmd-quickstart.md).
