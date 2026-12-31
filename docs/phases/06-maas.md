# Phase 6 — MaaS

> Part of the [llm-d-guide Co-pilot Runbook](../../AGENTS.md). See the
> [Phase Map](../../AGENTS.md#phase-map) for the full sequence.
> See also: [MaaS Troubleshooting](../reference/maas-troubleshooting.md) |
> [ExternalModel Guide](../reference/external-models.md)

**Goal:** Deploy the MaaS gateway, configure Authorino TLS, bootstrap the subscription stack, and verify end-to-end API key creation and model access.

> **RHOAI 3.6 GA — what changed in this phase (validated live: OCP 4.22, bare metal, RHCL 1.5.3):**
>
> - **Do Step 4 (Authorino TLS) BEFORE Step 1 (gateway).** The chart annotates the gateway
>   `authorino-tls-bootstrap: "true"` at creation, so with TLS already active the EnvoyFilter
>   `maas-default-gateway-authn-ssl` appears within seconds — **no race and no `odh-model-controller` restart**.
>   The Red Hat 3.6 doc uses the same order.
> - **The Step 4c CA path in this guide did not exist** on 3.6 — use
>   `/var/run/secrets/kubernetes.io/serviceaccount/service-ca.crt` (see Step 4c). A missing CA file is silently
>   ignored and TLS verification breaks later.
> - **No load balancer? add `--set internalListener.enabled=true` to the gateway chart** (Step 1), or the
>   Playground fails.
> - **API keys:** `expiresInDays` is **silently ignored on GA** (key got the 90-day default); use
>   `"expiresIn":"24h"`. The `subscription` field is **required**, and the caller must belong to the
>   subscription's group. Max is `MaasTenantConfig.spec.apiKeys.maxExpirationDays` (default 90).
> - **Quick enforcement matrix confirmed:** valid key 200 · no key 401 · invalid key 403 · (429 on quota not exercised).
>   The EA bugs "empty body on non-streaming path-based POST" and the TelemetryPolicy OOM loop did **not** reproduce
>   on GA / RHCL 1.5.3.
> - **Model placement:** put models in their own project (we used `maas-back`) — add it to the gateway's
>   `modelNamespaces` (Step 1). Disk limits from [Phase 5](05-llmd-quickstart.md) apply to every model you add.
> - `scripts/maas-ready.sh` mentioned in early-access notes does **not** exist on this branch.

**Pre-flight checks the assistant must run before starting:**
```bash
# Kuadrant CR must be Ready: True — if not, AuthPolicies will all be Accepted: False
# and the smoke test will fail with AUTH_FAILURE / "Missing or empty username header"
oc get kuadrant kuadrant -n kuadrant-system
# On RHCL 1.5 (GatewayClass created in Phase 3) this is already Ready. If Ready: False, restart the Kuadrant operator before proceeding:
#   oc delete pod -n openshift-operators -l app=kuadrant,control-plane=controller-manager
#   oc wait kuadrant kuadrant -n kuadrant-system --for=condition=Ready --timeout=5m
oc get pods -n kuadrant-system

# LLMInferenceService(s) Ready
oc get llminferenceservice -A
```

> **Note:** Do not check for `maas-api` in pre-flight — it does not exist until Step 3
> (`modelsAsService=true` is enabled). The namespace `redhat-ai-gateway-infra` may also not
> exist yet.

**Steps (follow README §9.2):**

### Step 1 — MaaS Gateway

Apply the gateway chart with your cluster domain and model namespaces:
```bash
CLUSTER_DOMAIN=$(oc get ingresses.config.openshift.io cluster -o jsonpath='{.spec.domain}')
helm template gitops/instance/maas/gateway --name-template maas-gateway \
  --set clusterDomain="${CLUSTER_DOMAIN}" \
  --set useOpenShiftRoute=true \
  --set tls.secretName=ingress-certs \
  --set "gateway.modelNamespaces={maas-back,models-as-a-service,redhat-ods-applications}" | oc apply -f -
oc get gateway maas-default-gateway -n openshift-ingress
```

> **No load balancer (bare metal / no MetalLB)? Add `--set internalListener.enabled=true`** to the
> command above. Confirmed live (RHOAI 3.6, OCP 4.22): without it the **Gen AI Studio Playground
> fails** (`gen-ai-ui`: `upstream unreachable … connection reset by peer`; OGX playground pod:
> `Provider SDK error … 502`) even though every external `curl` works. Cause: with no external
> address the Gateway publishes its own Service hostname
> (`<gateway>-<class>.openshift-ingress.svc.cluster.local`), KServe puts that into
> `LLMInferenceService.status.url`/`status.addresses[name=gateway-internal]`, and the dashboard
> backend calls it — but the chart's only listener is bound to `maas.<domain>`, so Envoy has no
> listener for that SNI and resets the handshake. The option adds a second listener `internal`
> (hostname = the Service FQDN) with a **service-ca** certificate in its own secret
> (`<gateway>-internal-tls`, requested through the Service annotation in the override ConfigMap —
> never reuse `ingress-certs` for this, service-ca would overwrite it). No restart needed; verify:
> ```bash
> oc get gateway maas-default-gateway -n openshift-ingress \
>   -o jsonpath='{range .status.listeners[*]}{.name} attached={.attachedRoutes} {end}{"\n"}'   # https + internal
> oc exec -n <model-namespace> deploy/lsd-genai-playground -- curl -sk -o /dev/null -w '%{http_code}\n' \
>   https://maas-default-gateway-openshift-default.openshift-ingress.svc.cluster.local/<model-namespace>/<model>/v1/models
> # expect 401 (reaches the gateway; no key) — a TLS reset / curl exit 35 means the listener is missing
> ```
> Not needed when the Gateway gets a real external address (LB) whose name matches the listener
> hostname, or when you leave the listener hostname unset (the upstream setup page's advice).
> **Phase 7 tenant gateways need it too** — confirmed live: the `team-alpha` Playground failed the same way
> and was fixed by re-running the tenant's gateway chart command (Phase 7 Step 1) with
> `--set internalListener.enabled=true` (secret `team-alpha-gateway-internal-tls`, internal call 401→200 with key).
> Not verified for the Phase 5 llm-d `openshift-ai-inference` gateway.

> **TLS secret — human gate:** The default `ingress-certs` is the wildcard cert from Phase 1
> (cert-manager / Let's Encrypt / local-ca). **On a managed cluster (OSD/ROSA)**, use the existing
> public certificate instead — confirmed live, this is the recommended path:
> `--set tls.secretName="$(oc get ingresscontroller/default -n openshift-ingress-operator -o jsonpath='{.spec.defaultCertificate.name}')"`
> (see [01-tls-cert-automation/README.md Step 0](01-tls-cert-automation/README.md#step-0--managed-clusters-use-the-existing-public-certificate)).
> For any other install where `ingress-certs` does not exist, **stop and ask the user** which TLS
> secret to use. **Do not point `tls.secretName` at a name with no pre-existing secret as a way to
> "reuse" another cert** (e.g. a bare `router-certs-default` guess) — confirmed live, the chart's
> Service annotation will make `service-ca-operator` generate a brand-new, internal-only,
> Service-scoped self-signed cert at that name instead, silently not what was intended. Only use a
> secret name you've confirmed actually exists and contains the certificate you want
> (`oc get secret <name> -n openshift-ingress -o jsonpath='{.data.tls\.crt}' | base64 -d | openssl x509 -noout -subject -issuer`).

> **Chart change (tenant isolation fix):** `models-as-a-service` and `redhat-ods-applications` used to be hardcoded into every gateway's `allowedRoutes`, regardless of tenant — a real isolation gap once Phase 7 adds more tenant gateways (any default-tenant `HTTPRoute` could attach to another tenant's gateway). The chart now only hardcodes this gateway's own namespace and the shared `redhat-ai-gateway-infra` (needed by every tenant's own `maas-api-route`). For the **default** tenant's gateway only, `models-as-a-service`/`redhat-ods-applications` must now be listed explicitly in `modelNamespaces` as shown above — a Phase 7 tenant's gateway must **not** include them (see [Phase 7](07-maas-multi-tenant.md)).

### Step 2 — MaaS Database

Deploy PostgreSQL and create the `maas-db-config` secret **before** enabling `modelsAsService`. The `maas-api` pod will not start without this secret. `helm template` skips `lookup`, so the password must be supplied explicitly:
```bash
# The namespace does not exist yet this early (it's normally created when
# modelsAsService=true reconciles in Step 3, which hasn't happened yet) —
# confirmed live: `oc apply -n redhat-ai-gateway-infra` fails with
# "namespaces \"redhat-ai-gateway-infra\" not found" without this:
oc create namespace redhat-ai-gateway-infra

DB_PASSWORD=$(openssl rand -base64 18 | tr -d '+/=' | head -c 24)
echo "Save this DB password: ${DB_PASSWORD}"
helm template gitops/instance/maas/database --name-template maas-database \
  --namespace redhat-ai-gateway-infra \
  --set db.password="${DB_PASSWORD}" | oc apply -n redhat-ai-gateway-infra -f -
oc wait --for=condition=ready pod -l app=maas-db \
  -n redhat-ai-gateway-infra --timeout=120s
oc get secret maas-db-config -n redhat-ai-gateway-infra
```

### Step 3 — Enable MaaS in the DataScienceCluster

Re-apply the RHOAI instance chart with `modelsAsService=true` **after** the gateway (Step 1) and database (Step 2) are ready. This creates the `maas-controller` and `maas-api` pods:
```bash
helm template rhoai ./gitops/instance/rhoai --set modelsAsService=true | oc apply -f -

# The maas-api pod takes time to appear after DSC reconciliation — poll for it:
echo "Waiting for maas-api pod to appear..."
for i in $(seq 1 60); do
  POD=$(oc get pods -n redhat-ai-gateway-infra -l app.kubernetes.io/name=maas-api --no-headers 2>/dev/null | head -1)
  if [[ -n "$POD" ]]; then
    echo "Found maas-api pod"
    oc wait --for=condition=ready pod -l app.kubernetes.io/name=maas-api \
      -n redhat-ai-gateway-infra --timeout=120s
    break
  fi
  sleep 5
done
```

### Step 4 — Authorino TLS

Must be configured in order (4a → 4b → 4c → **verify** → 4d → **verify**).

> **If you ran Step 4 before Step 1 (3.6 order), 4d is already done by the chart — only verify the EnvoyFilter.**
>
> **Race condition warning (only when annotating after the fact):** The `odh-model-controller` has a `gateway-auth-bootstrap` controller
> that does a **one-shot check** when it sees the gateway annotation (step 4d). If Authorino TLS
> is not fully active at that moment, the controller logs "Authorino has TLS disabled, skipping
> EnvoyFilter creation" and **never retries**. Steps 4a–4c must be fully complete and verified
> before annotating the gateway in 4d.

```bash
# 4a. Annotate Authorino service for serving cert
oc annotate service authorino-authorino-authorization \
  -n kuadrant-system \
  service.beta.openshift.io/serving-cert-secret-name=authorino-server-cert \
  --overwrite

# 4b. Enable TLS on the Authorino CR
oc patch authorino authorino -n kuadrant-system --type=merge --patch '{
  "spec": {
    "listener": {
      "tls": {
        "enabled": true,
        "certSecretRef": {"name": "authorino-server-cert"}
      }
    }
  }
}'

# 4c. Configure Authorino to validate certs using the cluster CA bundle.
# RHOAI 3.6: /etc/ssl/certs/openshift-service-ca/service-ca-bundle.crt (the 3.5 guide's path) does NOT exist in the
# Authorino pod; the service-account-projected service CA does. A missing CA file is ignored silently.
oc -n kuadrant-system set env deployment/authorino \
  SSL_CERT_FILE=/var/run/secrets/kubernetes.io/serviceaccount/service-ca.crt \
  REQUESTS_CA_BUNDLE=/var/run/secrets/kubernetes.io/serviceaccount/service-ca.crt
oc rollout status deployment/authorino -n kuadrant-system --timeout=90s
# Prove the file exists (the deployment rolls twice — the operator reconciles after the CR patch — the env persists):
oc exec -n kuadrant-system deploy/authorino -- ls -l /var/run/secrets/kubernetes.io/serviceaccount/service-ca.crt
```

**Verification gate — do NOT proceed to 4d until all three pass:**
```bash
# TLS cert secret exists (generated by service-ca operator from step 4a)
oc get secret authorino-server-cert -n kuadrant-system \
  -o jsonpath='{.type}' | grep -q tls && echo "PASS: cert secret exists" || echo "FAIL: cert secret missing"

# Authorino CR has TLS enabled (step 4b)
TLS_ENABLED=$(oc get authorino authorino -n kuadrant-system -o jsonpath='{.spec.listener.tls.enabled}')
[[ "$TLS_ENABLED" == "true" ]] && echo "PASS: TLS enabled in CR" || echo "FAIL: TLS not enabled (got: $TLS_ENABLED)"

# Authorino pod is Running with new env vars (step 4c rollout complete)
oc get pods -n kuadrant-system -l authorino-resource=authorino -o jsonpath='{.items[0].status.phase}' | \
  grep -q Running && echo "PASS: Authorino pod running" || echo "FAIL: Authorino pod not running"
```

> If any check says FAIL, do not proceed — the EnvoyFilter will silently not be created.

```bash
# 4d. Annotate the gateway to trigger odh-model-controller to create the TLS EnvoyFilter
oc annotate gateway maas-default-gateway -n openshift-ingress \
  security.opendatahub.io/authorino-tls-bootstrap="true" \
  --overwrite

# Wait for EnvoyFilter — if it doesn't appear within 30s, restart odh-model-controller.
# The controller does a one-shot check and may have reconciled before TLS was fully active.
echo "Waiting for EnvoyFilter..."
FOUND=false
for i in $(seq 1 6); do
  if oc get envoyfilter maas-default-gateway-authn-ssl -n openshift-ingress &>/dev/null; then
    FOUND=true
    echo "EnvoyFilter created"
    break
  fi
  sleep 5
done

if [[ "$FOUND" != "true" ]]; then
  echo "EnvoyFilter not found — restarting odh-model-controller to re-trigger reconciliation..."
  oc rollout restart deployment/odh-model-controller -n redhat-ods-applications
  oc rollout status deployment/odh-model-controller -n redhat-ods-applications --timeout=120s
  # Poll again after restart
  for i in $(seq 1 12); do
    if oc get envoyfilter maas-default-gateway-authn-ssl -n openshift-ingress &>/dev/null; then
      echo "EnvoyFilter created after restart"
      break
    fi
    sleep 5
  done
fi

oc get envoyfilter maas-default-gateway-authn-ssl -n openshift-ingress
```

**Verify Authorino TLS is fully configured:**
```bash
oc get service authorino-authorino-authorization -n kuadrant-system \
  -o jsonpath='{.metadata.annotations.service\.beta\.openshift\.io/serving-cert-secret-name}'
# Expected: authorino-server-cert

oc get secret authorino-server-cert -n kuadrant-system
# Expected: kubernetes.io/tls with 2 data entries

oc get authorino authorino -n kuadrant-system -o jsonpath='{.spec.listener.tls.enabled}'
# Expected: true

oc get envoyfilter maas-default-gateway-authn-ssl -n openshift-ingress
# Expected: present (created by odh-model-controller after annotation)
```

### Step 5 — Verify the default tenant auto-bootstrap

> **RHOAI 3.5 architecture note:** The `Tenant` CRD is a deprecated compatibility shim only —
> it has **no effect** on this RHOAI version. The instant `modelsAsService=true` reconciles
> (Step 3), `maas-controller` auto-creates, with no manual action: a cluster-wide `Config`
> singleton (`default`) → a default `AITenant` named `models-as-a-service` bound to
> `maas-default-gateway` → the `models-as-a-service` namespace → a `MaasTenantConfig` named
> `default-tenant` inside it → the `maas-api` deployment. Applying a `Tenant` CR here does
> nothing but create a `deprecated-by: MaasTenantConfig` marker object — **do not create one.**

Just wait for the auto-bootstrapped chain to go `Ready`, then verify:
```bash
oc wait aitenant models-as-a-service -n ai-tenants --for=condition=Ready --timeout=120s
oc get maastenantconfig default-tenant -n models-as-a-service
oc wait --for=condition=available deployment/maas-api \
  -n redhat-ai-gateway-infra --timeout=120s
```

> RHOAI wires `DB_CONNECTION_URL` from the `maas-db-config` secret automatically when it creates the `maas-api` deployment. No manual patching is needed. If `modelsAsService` was already `Managed` before the secret existed (wrong order), run `oc rollout restart deployment/maas-api -n redhat-ai-gateway-infra` — do not patch the deployment, as RHOAI's reconciliation loop will overwrite any manual env var changes.

**Customizing tenant settings (optional):** For non-default values (e.g. a shorter API key
lifetime), patch the auto-created `MaasTenantConfig` directly — do not create a `Tenant` CR:
```bash
oc patch maastenantconfig default-tenant -n models-as-a-service --type=merge \
  -p '{"spec":{"apiKeys":{"maxExpirationDays":30}}}'
```

### Step 6 — Deploy or publish a model for MaaS

**Ask the user:** publish the existing Phase 5 model to MaaS, or deploy a new model?

**Option A — Publish the existing model (e.g. qwen3-8b):**

Re-apply the inference chart with `maas.enabled=true`. This creates the `MaaSModelRef` automatically:
```bash
PROJECT="maas-back"
helm template qwen3-8b gitops/instance/llm-d/inference \
  -n ${PROJECT} \
  -f gitops/instance/llm-d/inference/values.yaml \
  -f qwen3-8b-fp8-dynamic-oci.tmp.yaml \
  --set maas.enabled=true \
  --include-crds | oc apply -f -

# Verify MaaSModelRef was created
oc get maasmodelref -n ${PROJECT}
# Expected: qwen3-8b   (the MaaSModelRef is named after serviceName, no "-maas" suffix)
```

> **Note:** The per-model values file (`-f ...tmp.yaml`) must always be included when re-applying — `oc apply` replaces the full resource, so any values not passed are reset to chart defaults.

**Option A2 — Validated 3.6 values files (weights from Hugging Face on a PVC; models in project `maas-back`):**

```bash
oc new-project maas-back   # and make sure it is in the gateway's modelNamespaces (Step 1)
# Qwen3-8B (FP8-dynamic, 9.4 GB) — replicas 1, optional nodeSelector to a node with free disk:
helm template qwen3-8b gitops/instance/llm-d/inference -n maas-back \
  -f gitops/instance/llm-d/inference/values.yaml \
  -f gitops/instance/llm-d/inference/qwen3-8b-hf-pvc-values.yaml --set maas.enabled=true | oc apply -f -
# Qwen3.8-27B-INT4 (19.5 GB) on ONE 46 GB L40S — about 17 min to Ready; needs a GPU of its own:
helm template qwen3-8-27b-int4 gitops/instance/llm-d/inference -n maas-back \
  -f gitops/instance/llm-d/inference/values.yaml \
  -f gitops/instance/llm-d/inference/qwen3-8-27b-int4-values.yaml --set maas.enabled=true | oc apply -f -
```
Model screening done live (Hugging Face API, metadata only) for 46 GB L40S GPUs: INT4 19.5 GB ✅, FP8 30.9 GB ⚠️ (little KV
cache), MXFP4/NVFP4 ❌ (no FP4 on Ada), `Qwen4-35B-A3B-*` 41–101 GB ❌ (and likely newer vLLM than 0.24 needed),
ModelCar `modelcar-redhatai-qwen3-8-27b-nvfp4` 24.7 GB ❌ (node disk). Both services' last `model.name` segment equals
`serviceName` — required for the Playground (see gotchas). With **one GPU per node and 3 nodes** you can run at most 3
GPU models; scale one to free a GPU with `oc patch llminferenceservice <m> -n maas-back --type=merge -p '{"spec":{"replicas":0}}'`.

**Option B — Deploy a new model (e.g. Nemotron Nano 9B):**

Deploy a second model directly with MaaS enabled. A pre-built values file is available at `gitops/instance/llm-d/inference/nemotron-nano-9b-values.yaml` (already has `maas.enabled: true`):
```bash
PROJECT="maas-back"
helm template nemotron-nano-9b gitops/instance/llm-d/inference \
  -n ${PROJECT} \
  -f gitops/instance/llm-d/inference/values.yaml \
  -f gitops/instance/llm-d/inference/nemotron-nano-9b-values.yaml \
  --include-crds | oc apply -f -

# Wait for the model to be ready
oc get llminferenceservice -n ${PROJECT} -w
# Expected: nemotron-nano-9b   https://...   True

# Verify MaaSModelRef was created
oc get maasmodelref -n ${PROJECT}
# Expected: nemotron-nano-9b   (named after serviceName)
```

> You can do both — publish the existing model AND deploy a new one. Each model gets its own `MaaSModelRef`.

---

**After the model is deployed/published, create the subscription and auth policy:**

Replace `<MODEL_MAAS_NAME>` and `<MODEL_NAMESPACE>` below with the actual MaaSModelRef name and namespace from `oc get maasmodelref -n <namespace>`:

```bash
# Create MaaSSubscription (token rate limits per model, per group)
cat <<'EOF' | oc apply -f -
apiVersion: maas.opendatahub.io/v1alpha1
kind: MaaSSubscription
metadata:
  name: default-subscription
  namespace: models-as-a-service
spec:
  owner:
    groups:
    - kind: Group
      name: system:authenticated    # Each entry requires kind: Group + name
  modelRefs:
  - name: <MODEL_MAAS_NAME>         # MaaSModelRef name from oc get maasmodelref (e.g. qwen3-8b — same as serviceName)
    namespace: <MODEL_NAMESPACE>     # e.g. maas-back
    tokenRateLimits:                # REQUIRED field, per-model
    - window: 24h                   # Window: s, m, h (NOT d - use 24h instead)
      limit: 1000                   # Token count limit for this window
EOF

# Create MaaSAuthPolicy (grants groups access to models)
cat <<'EOF' | oc apply -f -
apiVersion: maas.opendatahub.io/v1alpha1
kind: MaaSAuthPolicy
metadata:
  name: default-auth-policy
  namespace: models-as-a-service
spec:
  subjects:
    groups:
    - name: system:authenticated    # MUST match subscription owner groups
  modelRefs:
  - name: <MODEL_MAAS_NAME>         # MUST match subscription modelRefs
    namespace: <MODEL_NAMESPACE>
EOF
```

> **Adding a model later:** `modelRefs` is replaced wholesale by a merge patch — read the list, append, patch
> (or re-apply the whole object). A new model's entry can show `Failed` for a minute or two if the subscription
> names it before the model is `Ready`; it settles. Subscriptions/auth policies can **only reference models whose
> HTTPRoute is attached to the gateway of the tenant that owns them**, so a default-tenant subscription cannot
> include a team-alpha model (`HTTPRoute … does not reference tenant Gateway …` → `Failed`).
>
> **Multiple models:** To register both models, list all modelRefs in a single MaaSSubscription and MaaSAuthPolicy — each with its own `tokenRateLimits` entry.

**Critical schema notes:**
- `MaaSSubscription`, `MaaSAuthPolicy`, `AITenant`, `MaasTenantConfig`, and `MaaSModelRef` use `apiVersion: maas.opendatahub.io/v1alpha1` (the legacy `Tenant` kind is also registered but is a no-op compatibility shim — do not use it)
- `ExternalModel` and `ExternalProvider` use `apiVersion: inference.opendatahub.io/v1alpha1` (moved from `maas.opendatahub.io` in 3.5 — see [ExternalModel Guide](../reference/external-models.md))
- `owner.groups` is a **list of objects** with `kind: Group` + `name`, NOT a list of strings
- `tokenRateLimits` is **required on each modelRef**, with `window` and `limit` fields
- `window` units: `s`, `m`, `h` only — `d` is not supported, use `24h`
- `subjects.groups` in MaaSAuthPolicy must match `owner.groups` in MaaSSubscription

See README §9.2 Step 7 for multi-tier examples with different limits per group.

### Step 7 — Enable dashboard flags

These MaaS-related flags must be `true`:
```bash
# Do NOT include "maasAuthPolicies" — confirmed live (RHOAI 3.5.0): the API
# server rejects the patch with "DEPRECATED: spec.dashboardConfig.maasAuthPolicies
# must be removed or left unchanged" (same deprecation noted in Phase 3's
# known gotchas — it applies here too, since this is the same CR).
oc patch odhdashboardconfig odh-dashboard-config -n redhat-ods-applications --type=merge \
  -p '{"spec":{"dashboardConfig":{"genAiStudio":true,"modelAsService":true,"vLLMDeploymentOnMaaS":true}}}'
oc rollout restart deployment/rhods-dashboard -n redhat-ods-applications
```

### Step 8 — Smoke test

Create an API key and call the model using both routing methods:
```bash
TOKEN=$(oc whoami -t)
MAAS_GW="maas.${CLUSTER_DOMAIN}"

# 1. Create an API key (expected: HTTP 201 with sk-oai-* key)
curl -sk -X POST "https://${MAAS_GW}/v1/api-keys" \
  -H "Authorization: Bearer ${TOKEN}" \
  -H "Content-Type: application/json" \
  -d '{"name":"test-key","subscription":"default-subscription","expiresIn":"24h"}'
# GA: "subscription" is required; "expiresInDays" is silently ignored (90-day default) — use "expiresIn": "24h".

# Save the key from the response
API_KEY="<paste sk-oai-... key here>"

# 2. Path-based routing (primary method — always works)
#    URL pattern: /<namespace>/<model>/v1/chat/completions
curl -sk "https://${MAAS_GW}/<namespace>/<model>/v1/chat/completions" \
  -H "Authorization: Bearer ${API_KEY}" \
  -H "Content-Type: application/json" \
  -d '{"model":"<model>","messages":[{"role":"user","content":"Hello"}],"max_tokens":50}'

# 3. Body-based routing (RHOAI 3.5 — OpenAI-compatible).
#    3.6: "model" must be the id from GET /maas-api/v1/models, e.g. "publishers/<namespace>/models/<org>/<name>";
#    the raw served name (e.g. "alibaba/qwen3-8b") returns an empty 404.
#    URL: /v1/chat/completions (no path prefix)
#    The gateway parses the "model" field from the JSON body, injects an
#    X-Gateway-Model-Name header, and the HTTPRoute matches on that header.
curl -sk "https://${MAAS_GW}/v1/chat/completions" \
  -H "Authorization: Bearer ${API_KEY}" \
  -H "Content-Type: application/json" \
  -d '{"model":"<model>","messages":[{"role":"user","content":"Hello"}],"max_tokens":50}'
```

**Finding the external URL with `oc`** (confirmed live on RHOAI 3.6, bare metal, no load balancer):
the dashboard's "External" endpoint, `LLMInferenceService.status.url` and the Gateway's `status.addresses` show the
in-cluster Service name (`maas-default-gateway-openshift-default.openshift-ingress.svc.cluster.local`) whenever the Gateway has
no external address (no LB / MetalLB). It is cosmetic — the Route is the real entry point. Get the usable URLs with:
```bash
# External URLs per routing form (path-based and publishers/ body-based) — the entries named "internal"
oc get llminferenceservice <model> -n <model-namespace> \
  -o jsonpath='{.status.addresses[?(@.name=="internal")].url}{"\n"}'
# Gateway host from the Route, or the MaaSModelRef endpoint
oc get route maas-default-gateway -n openshift-ingress -o jsonpath='https://{.spec.host}{"\n"}'
oc get maasmodelref <model> -n <model-namespace> -o jsonpath='{.status.endpoint}{"\n"}'
```
Append `/v1/chat/completions` for a chat call. For body-based routing, `"model"` must be the id returned by
`/maas-api/v1/models` (`publishers/<namespace>/models/<name>`); the raw served name returns an empty 404.

**Human gate:** API key creation returns HTTP 201 with a `sk-oai-*` key. Both model calls return HTTP 200. If body-based routing (step 3) returns 404, the gateway's body-parsing feature may not be active — path-based routing (step 2) is the primary and most reliable method.

---

## Known gotchas

- **Each `AITenant` requires its own dedicated `Gateway` — one-to-one, enforced by an admission webhook.** `vaitenant.kb.io` rejects any `AITenant` whose `spec.gateway.name` points at a `Gateway` already claimed by another `AITenant`:
  `gateway openshift-ingress/maas-default-gateway is already in use by AITenant ai-tenants/models-as-a-service; each AITenant requires a dedicated Gateway for isolation`.
  This means `maas-default-gateway` is permanently claimed by the default tenant — any additional tenant (see [Phase 7](07-maas-multi-tenant.md)) needs its own freshly deployed `Gateway` before its `AITenant` can be created.
- **Dashboard "External" endpoint shows an in-cluster URL (no LB):** cosmetic — see "Finding the external URL with `oc`" in Step 8. The Playground itself needs the internal listener (Step 1).
- **Playground lists a model that has `replicas: 0`, then fails:** `/maas-api/v1/models` reports `ready: true` based on the `MaaSModelRef`, not on running pods; calls return `503 no healthy upstream`. Scale the model back up.
- **Tenant (Phase 7) models are always "direct" in the Playground, never "MaaS":** Gen AI Studio's MaaS discovery is locked to the default tenant (`maas-ui` logs `tenant=models-as-a-service gateway=maas-default-gateway`). Demo MaaS models in the default tenant; tenant models are for API/CLI use with the tenant's key.
- **`API-key` mint with a Failed subscription:** `403 subscription_not_ready` via the default `maas-api`, `400 invalid_subscription` via a tenant's `maas-api`.
- **Playground: `LLMInferenceService with name '<x>' not found` / OGX `final_code=404` (model id ≠ service name):** Gen AI Studio finds a model's `LLMInferenceService` **by name = the last path segment of the served model id** (`org/name` → `name`). Keep `model.name`'s last segment identical to `serviceName` (e.g. `serviceName: granite-3-3-2b` + `model.name: ibm-granite/granite-3-3-2b`; the real weights stay in `storage.uri`, e.g. `hf://ibm-granite/granite-3.3-2b-instruct`). Dots can't be used in `serviceName`, so HF names like `granite-3.3-2b-instruct` never match as-is. Qwen3-8B works only because `alibaba/qwen3-8b` → `qwen3-8b` equals its service name. Confirmed live; the request never reaches the gateway, so MaaS vs direct is irrelevant.
- **Playground error in a model project, `upstream unreachable … connection reset by peer` (bare metal / no LB):** the MaaS gateway has no listener for its own Service hostname — re-apply the gateway chart with `--set internalListener.enabled=true` (see Step 1). Not a vLLM, llm-d/EPP or `LLMInferenceService` problem, and there is no flag on the LLMInferenceService to change the URL (it is derived from the Gateway's `status.addresses`).
- **`AUTH_FAILURE` on `POST /v1/api-keys` — `"Missing or empty username header"`:** When Kuadrant AuthPolicies are `Accepted: False`, Envoy bypasses Authorino entirely — requests reach maas-api with no auth headers injected, so `X-MaaS-Username` is always missing. The fix is ALWAYS the Kuadrant operator restart — do NOT debug TLS, kubernetesTokenReview audiences, or patch the AuthPolicy directly:
  ```bash
  # Confirm AuthPolicies are Accepted: False:
  oc get authpolicy -A -o custom-columns="NS:.metadata.namespace,NAME:.metadata.name,ACCEPTED:.status.conditions[?(@.type==\"Accepted\")].status"
  # Restart the Kuadrant operator and wait:
  oc delete pod -n openshift-operators -l app=kuadrant,control-plane=controller-manager
  oc wait kuadrant kuadrant -n kuadrant-system --for=condition=Ready --timeout=5m
  # Retry the smoke test.
  ```
  > **Do NOT patch `maas-api-auth-policy` or `maas-auth-*` AuthPolicies** — they are managed by the maas-controller and any manual patches are overwritten on next reconciliation. The `kubernetesTokenReview.audiences` and TLS config in those policies are correct; only Kuadrant needs a restart to enforce them.
- `POST /v1/api-keys` returns `500` (exception, not auth failure): Authorino TLS not configured, or the `maas-default-gateway-authn-ssl` EnvoyFilter is missing. The EnvoyFilter is created by `odh-model-controller` (not maas-controller) — restart it to force re-reconciliation: `oc rollout restart deployment/odh-model-controller -n redhat-ods-applications`. See the fallback in Step 4 above.
- **500 errors on API keys / authorization policies pages** — gateway OCP Route has wrong hostname. Check: `oc get route maas-default-gateway -n openshift-ingress -o jsonpath='{.spec.host}'` must be `maas.<cluster-domain>`. If it shows `maas-default-gateway-openshift-ingress.<cluster-domain>`, re-apply the gateway chart (the chart had a bug where `useOpenShiftRoute=true` used the wrong hostname format). Symptom in `maas-ui` sidecar logs: `statusCode=503 ... invalid character '<'`.
- Gen AI studio → API keys or Settings → Authorization policies tabs missing in the dashboard: check the MaaS `OdhDashboardConfig` flags (`genAiStudio`, `modelAsService`, `vLLMDeploymentOnMaaS`) — `vLLMDeploymentOnMaaS` is the most commonly missing one. Do not add `maasAuthPolicies`; it's deprecated and the API server rejects the patch if present.
- `LLMInferenceService` `HTTPRoutesReady: False` — `NotAllowedByListeners`: model namespace not in `gateway.modelNamespaces`. Re-apply the gateway chart with the correct namespace set.
- `MaaSAuthPolicy` status loop in controller logs (`"failed to update MaaSAuthPolicy status"`) — harmless controller/CRD version mismatch. Auth and rate limiting work correctly despite this.
- **EA2 → stable migration (3.4/3.5):** If `maas-controller` or `maas-api` Deployment shows an immutable selector error in the DSC, delete both Deployments and force a DSC reconcile. When upgrading from 3.4 to 3.5, note that the MaaS infrastructure namespace changed from `redhat-ods-applications` to `redhat-ai-gateway-infra` -- stale Deployments in the old namespace should be cleaned up manually.
- **3.4 → 3.5 upgrade — MaaS API returns 404:** If the MaaS gateway was deployed from the 3.4 chart, it does not include `redhat-ai-gateway-infra` in the `allowedRoutes` namespace list. The `maas-api-route` HTTPRoute (now in `redhat-ai-gateway-infra`) will be `NotAllowedByListeners`. Fix: re-apply the gateway chart — the 3.5 chart includes the new namespace. Verify with `oc get httproute maas-api-route -n redhat-ai-gateway-infra -o jsonpath='{.status.parents[0].conditions[?(@.type=="Accepted")].status}'` — must return `True`.
- **MaaS API paths (3.5):** Both `/v1/api-keys` and `/maas-api/v1/api-keys` work — the HTTPRoute defines individual rules for `/v1/*` paths plus a catch-all `/maas-api` prefix.

For more MaaS troubleshooting, see: [MaaS Troubleshooting Reference](../reference/maas-troubleshooting.md)

**End of Phase 6:** Stop here and report the MaaS smoke test results to the user. Show the API key creation response (must be HTTP 201 with a `sk-oai-*` key) and the model call response (must be HTTP 200). Installation is complete.
