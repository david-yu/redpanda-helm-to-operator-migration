# Redpanda Helm-to-Operator Migration Test

End-to-end test of migrating a Redpanda 26.1.x cluster from the Helm chart to the Redpanda Operator, with verification of the manual bootstrap-user password resync workflow added to the migration docs in [redpanda-data/docs#1674](https://github.com/redpanda-data/docs/pull/1674).

## Scope

- Target chart version: `redpanda-26.1.2` (app `v26.1.1`).
- Target operator version: `operator-26.1.2` (app `v26.1.2`).
- Kubernetes runtime: local [kind](https://kind.sigs.k8s.io/) cluster, 1 control-plane + 3 workers.
- Auth mode: SASL enabled, SCRAM-SHA-512, single superuser `admin` sourced from the chart's `auth.sasl.bootstrapUser` mechanism.
- Deployment baseline follows the steps in the official [local guide](https://docs.redpanda.com/current/deploy/redpanda/kubernetes/local-guide/) plus the SASL snippet from the [authentication guide](https://docs.redpanda.com/current/manage/kubernetes/security/authentication/k-authentication/).

## Prerequisites

```bash
kind version      # tested with v0.31.0
kubectl version --client
helm version --short
rpk version       # tested with v26.1.1
```

## Repo layout

| File | Purpose |
| --- | --- |
| `kind-config.yaml` | kind cluster topology (1 control-plane, 3 workers). |
| `helm-values.yaml` | Redpanda Helm chart values with SASL enabled and `bootstrapUser` configured. |
| `redpanda-cluster.yaml` | `Redpanda` custom resource that the Operator uses to adopt the Helm-managed cluster. |

## Step-by-step migration

### 1. Create the kind cluster

```bash
kind create cluster --config kind-config.yaml
```

### 2. Install cert-manager

The Redpanda chart depends on cert-manager for internal TLS.

```bash
helm repo add jetstack https://charts.jetstack.io
helm repo update jetstack
helm install cert-manager jetstack/cert-manager \
  --namespace cert-manager \
  --create-namespace \
  --set crds.enabled=true \
  --wait --timeout 3m
```

### 3. Pre-create the `redpanda-superusers` Secret

SASL-enabled charts mount a Secret whose name is passed via `auth.sasl.secretRef`. Even with `auth.sasl.users: []`, the chart expects the Secret to exist at pod-start time; kubelet `FailedMount` errors appear otherwise. An empty `superusers.txt` is sufficient because all auth in this test is driven by `auth.sasl.bootstrapUser`.

```bash
kubectl create namespace redpanda
kubectl --namespace redpanda create secret generic redpanda-superusers \
  --from-literal=superusers.txt=""
```

### 4. Install Redpanda via Helm

```bash
helm repo add redpanda https://charts.redpanda.com
helm repo update redpanda
helm install redpanda redpanda/redpanda \
  --version 26.1.2 \
  --namespace redpanda \
  --values helm-values.yaml \
  --wait --timeout 8m
```

Wait for all three broker pods to report `2/2 Running`:

```bash
kubectl --namespace redpanda get pods -l app.kubernetes.io/component=redpanda-statefulset
```

Capture the Helm-generated bootstrap password for later (this becomes the original password, referenced as `P1` in the analysis):

```bash
kubectl --namespace redpanda get secret redpanda-bootstrap-user \
  -o jsonpath='{.data.password}' | base64 -d
```

Verify `rpk` authenticates from inside a broker pod:

```bash
kubectl --namespace redpanda exec redpanda-0 -c redpanda -- rpk cluster info
```

### 5. Install the Redpanda Operator

```bash
helm install redpanda-controller redpanda/operator \
  --namespace redpanda-operator \
  --create-namespace \
  --version 26.1.2 \
  --set crds.enabled=true \
  --wait --timeout 5m
kubectl --namespace redpanda-operator rollout status deployment/redpanda-controller-operator
```

### 6. Adopt the Helm-managed cluster with a `Redpanda` CR

```bash
kubectl apply -f redpanda-cluster.yaml --namespace redpanda
```

Wait for reconciliation. Ownership transfer triggers a rolling restart; each pod ends up on a new `controller-revision` that the operator templated:

```bash
kubectl --namespace redpanda get redpanda redpanda -o jsonpath='{range .status.conditions[*]}{.type}{": "}{.status}{"\n"}{end}'
```

All conditions should read `True`:

```
Ready: True
Healthy: True
LicenseValid: True
ResourcesSynced: True
ConfigurationApplied: True
Quiesced: True
Stable: True
```

Confirm ownership and that every pod is on the operator's new revision:

```bash
kubectl --namespace redpanda get sts redpanda -o jsonpath='{.metadata.ownerReferences[0].kind}{"/"}{.metadata.ownerReferences[0].name}{"\n"}'
# Redpanda/redpanda

kubectl --namespace redpanda get pods -l app.kubernetes.io/component=redpanda-statefulset \
  -o 'custom-columns=NAME:.metadata.name,REV:.metadata.labels.controller-revision-hash'
```

> Note: the StatefulSet's `.status.currentRevision` field may still show the old revision even after every pod has been rolled. `updateRevision` and the per-pod `controller-revision-hash` label are the reliable checks.

At this point the migration is complete. Pods still hold the original `P1` password in env, and Redpanda's SCRAM database still holds `P1` — they are aligned.

## Bootstrap-user password resync verification

This section tests the manual recovery workflow added to the docs in [redpanda-data/docs#1674](https://github.com/redpanda-data/docs/pull/1674).

### Why this exists

The operator owns the `redpanda-bootstrap-user` Secret after adoption. If that Secret is regenerated (for example, deleted to clean up a Helm-era artifact), the operator writes a **new random password** `P2` into the Secret. However, Redpanda's internal SCRAM database still holds `P1`. Pods restarted after the regeneration expose `P2` in their env vars — and `rpk` inside those pods fails SASL auth. [redpanda-data/redpanda-operator#1465](https://github.com/redpanda-data/redpanda-operator/pull/1465) would have auto-resynced this password from the configwatcher sidecar; **the PR was closed and not merged**, so the resync must be done by hand.

### 7. Trigger the drift

```bash
# Record P1 (still in SCRAM at this point)
kubectl --namespace redpanda get secret redpanda-bootstrap-user \
  -o jsonpath='{.data.password}' | base64 -d > .orig-password.txt

# Delete the Secret; operator regenerates it with a new random P2
kubectl --namespace redpanda delete secret redpanda-bootstrap-user
sleep 15
kubectl --namespace redpanda get secret redpanda-bootstrap-user \
  -o jsonpath='{.data.password}' | base64 -d
# → P2, different from P1
```

### 8. Restart a pod so its env picks up P2, then confirm rpk failure

```bash
kubectl --namespace redpanda delete pod redpanda-0
kubectl --namespace redpanda wait --for=condition=Ready pod/redpanda-0 --timeout=3m

kubectl --namespace redpanda exec redpanda-0 -c redpanda -- printenv RPK_PASS
# → P2 (from the regenerated Secret)

kubectl --namespace redpanda exec redpanda-0 -c redpanda -- rpk cluster info
# → unable to request metadata: SASL_AUTHENTICATION_FAILED:
#   SASL Authentication failed.: SASL authentication failed: security: Invalid credentials
```

### 9. Apply the manual fix from the docs PR

The workflow uses the original `P1` password to authenticate against the admin API, then updates the superuser's SCRAM password to the `P2` value that the pod env already holds.

```bash
OLD_PASS=$(cat .orig-password.txt)

kubectl --namespace redpanda exec redpanda-0 -c redpanda -- bash -c "
  export RPK_NEW_PASS=\"\$RPK_PASS\"
  export RPK_PASS=\"$OLD_PASS\"
  rpk acl user update \$RPK_USER --mechanism \$RPK_SASL_MECHANISM --new-password \$RPK_NEW_PASS
  export RPK_PASS=\$RPK_NEW_PASS
  rpk cluster info
"
```

Expected:

```
Updated user "admin" successfully.

CLUSTER
=======
redpanda.<cluster-uuid>

BROKERS
=======
ID    HOST                                             PORT
0     redpanda-0.redpanda.redpanda.svc.cluster.local.  9093
1     redpanda-1.redpanda.redpanda.svc.cluster.local.  9093
2*    redpanda-2.redpanda.redpanda.svc.cluster.local.  9093
```

## End-to-end test results

Observed values from the actual run:

| Label | Value |
| --- | --- |
| Chart version | `redpanda-26.1.2` (app `v26.1.1`) |
| Operator version | `operator-26.1.2` |
| `P1` (Helm-era password) | `UIJwOsPw0tZtBKlyJKSwvEo5h3yvVyOM` |
| `P2` (first operator regeneration) | `Fhj06RhDnAbulflNMDsQVI5xIXVbeijk` |
| Adoption Ready status | `True` — `Cluster ready to service requests` |
| Pods rolled to operator revision | `redpanda-0`, `redpanda-1`, `redpanda-2` all on `redpanda-6697486689` |
| Pre-fix `rpk` on restarted pod | `SASL_AUTHENTICATION_FAILED: Invalid credentials` |
| `rpk acl user update` exit code | `0` — `Updated user "admin" successfully.` |
| Post-fix `rpk cluster info` on restarted pod | success (3 brokers listed) |

### Pass / fail

- **Migration (Helm → Operator adoption):** PASS. The operator took ownership of the `redpanda` StatefulSet, completed a rolling restart, and every `Redpanda` CR condition reconciled to `True`.
- **Drift reproduction:** PASS. Deleting the bootstrap Secret regenerated it with a new password; the restarted pod's env held `P2` while the SCRAM database held `P1`; `rpk` failed with the exact `SASL_AUTHENTICATION_FAILED` message documented in the docs PR.
- **Manual resync (docs PR workflow):** PASS on the pod where the fix was executed. `rpk acl user update` using the old `P1` password set the SCRAM password to `P2`, after which `rpk cluster info` succeeded.

## Analysis

### The docs PR workflow is correct but incomplete for multi-broker clusters

The fix works for the pod you run it from, but doesn't address every pod in the cluster in all conditions. Three pod states are possible after the resync:

| Pod env `RPK_PASS` | SCRAM DB password | `rpk` result |
| --- | --- | --- |
| `P2` | `P2` | Success |
| `P1` | `P2` | SASL fail (pod env stale) |
| `P1` | `P1` | Success (pre-fix state) |

After running the fix, the SCRAM database holds `P2`, but pods whose env still holds `P1` will now fail — a new drift, inverted from the original.

### Kubelet caches immutable Secrets per node

The operator-managed `redpanda-bootstrap-user` Secret is created with `immutable: true`. When an immutable Secret is deleted and recreated with the same name, **kubelet on a node that had previously mounted the older version can keep serving the cached value to new pods on that node**. This was reproduced in this run:

- Secret current value at probe time: `TiHeduEZ4x7t34KR7FbYYrfm69vK3KbA` (third regeneration, `P3`).
- A brand-new busybox pod on `redpanda-worker` using `valueFrom.secretKeyRef` resolved `RPK_PASS` to `Fhj06RhDnAbulflNMDsQVI5xIXVbeijk` (the previous value, `P2`), not `P3`.
- After two full rounds of `kubectl delete secret` / `kubectl delete pod --force`, `redpanda-1` on `redpanda-worker3` still exposed `P1` in its env, while `redpanda-0` and `redpanda-2` (different nodes) exposed `P2`.

The practical consequence is that after the operator regenerates the Secret, **a single cluster can end up with pods whose envs hold different passwords**. The docs PR's fix, applied once from any broker pod, aligns the SCRAM database with one of those values — not necessarily with what every pod sees.

### Recommendations for the docs PR

Adding a short note to the procedure would close this gap:

1. Before running the fix, verify that all broker pods see the same `RPK_PASS`:
   ```bash
   for pod in $(kubectl -n <ns> get pods -l app.kubernetes.io/component=redpanda-statefulset -o name); do
     echo "$pod: $(kubectl -n <ns> exec $pod -c redpanda -- printenv RPK_PASS)"
   done
   ```
2. If any pod reports a different value, force-delete it and wait for re-creation. If the env still disagrees, kubelet on that node has a stale immutable-Secret cache; either restart the node's kubelet or drain the node so pods move elsewhere.
3. Only after all pods show the same `RPK_PASS`, run the `rpk acl user update` workflow.

A stronger long-term fix would be to drop `immutable: true` from the bootstrap Secret template, or to reopen the operator work in [redpanda-operator#1465](https://github.com/redpanda-data/redpanda-operator/pull/1465) so the sidecar's `syncInternalUser` handles the resync automatically — both the SCRAM update and the implicit "all nodes eventually converge through kubelet refresh" problem go away if the operator does the work on reconcile.

## Cleanup

```bash
kind delete cluster --name redpanda
```
