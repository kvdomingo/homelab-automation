# Design

## Context

- The CNI is k3s's default: flannel for the pod network, with kube-router's
  NetworkPolicy controller enforcing policies. NetworkPolicies already work
  here: chart-shipped ones exist in `agenticos`, `minio`, `firefly`, `litellm`,
  `n8n`, `hd2-app` and `infisical2`.
- Pod CIDR is `10.42.0.0/16`, one `/24` per node.
- Traefik is the only LoadBalancer Service. k3s's ServiceLB forwards to it from
  `svclb-*` pods in `kube-system`, which masquerade the source to their own pod
  IP.
- Admission webhooks and aggregated APIs are served from `cert-manager`,
  `longhorn-system`, `monitoring` (prometheus-operator) and `kube-system`
  (metrics-server). The API server runs on the host network of the control-plane
  nodes.
- Cross-namespace traffic found by scanning live ConfigMaps, Secrets, pod env
  and `terraform/modules/tunnels/main.tf`: only cloudflared (`cloudflare`) →
  `banyuhay-app`/`banyuhay-api` (`banyuhay`). Every other path goes through
  Traefik via `*.lab.kvd.studio`.
- The API server fills in defaults before mutating webhooks run:
  `successfulJobsHistoryLimit: 3` on CronJobs, `revisionHistoryLimit: 10` on
  Deployments, StatefulSets and DaemonSets. Argo Rollouts have no API default
  (live value `null`). Live today: CronJobs at 1, 3 and 5; workloads at 10
  (106), 3 (6), 5 (1) and 0 (1). `firefly` and `renovate` set
  `successfulJobsHistoryLimit: 3` in Git.
- One `Failed`/`Evicted` pod exists (`tandoor`, 14 days old). `Succeeded` pods
  all belong to Jobs, whose history limits already bound them.

## Goals / Non-Goals

**Goals:**

- Default-deny cross-namespace ingress that covers new namespaces with no repo
  change.
- One file that lists every allowed cross-namespace path.
- Dead pods removed and history limits defaulted, cluster-wide, without
  fighting values set in Git.

**Non-Goals:**

- Egress restrictions.
- Port-level or pod-level allow rules. An allow entry opens the whole target
  namespace to the source namespace.
- Locking down traffic inside a namespace.
- Replacing the CNI.
- Cleaning up `Succeeded` pods, Jobs or old ReplicaSets directly. History
  limits own those.

## Decisions

### Kyverno generates the per-namespace policy

A Kyverno `ClusterPolicy` with a `generate` rule matches `Namespace` objects and
creates `default-deny-cross-namespace` in each one. With `synchronize: true`,
Kyverno restores the policy if it is changed or deleted. With
`generate.generateExisting: true`, it also covers namespaces that already exist.
`generateExisting` belongs under the rule; the spec-level field is deprecated in
1.20.

Alternatives:

- OPA Gatekeeper: it can only validate or mutate the object being admitted. It
  cannot create a NetworkPolicy in a new namespace.
- Static Helm chart that lists namespaces: no controller, but a new namespace
  stays open until someone adds it, which fails the default-deny goal.
- Cilium cluster-wide policies: would mean replacing the CNI.

Kyverno runs all four controllers: admission, background, reports and cleanup.
The reports controller writes PolicyReports. RBAC:

- Background controller: the chart's default ClusterRole already grants create,
  update, patch and delete on `networking.k8s.io/networkpolicies`
  (`backgroundController.rbac.coreClusterRole.extraResources`). Add `get`,
  `list`, `watch`, `update` and `patch` on `apps` `deployments`,
  `statefulsets`, `daemonsets`, `batch` `cronjobs` and `argoproj.io`
  `rollouts` in `backgroundController.rbac.clusterRole.extraResources`, for
  mutate-existing.
- Cleanup controller: `cleanupController.rbac.clusterRole.extraResources` is
  empty by default. Add `list`, `watch` and `delete` on `pods`.

### Ingress-only policy with three allow sources

```yaml
podSelector: {}
policyTypes: [Ingress]
ingress:
  - from:
      - podSelector: {}                      # same namespace
      - namespaceSelector:                   # trusted infra
          matchExpressions:
            - key: kubernetes.io/metadata.name
              operator: In
              values: [traefik, monitoring, kube-system]
      - ipBlock:                             # non-pod sources
          cidr: 0.0.0.0/0
          except: [10.42.0.0/16]
```

- An ingress-only policy blocks cross-namespace connections on its own, because
  the receiving side refuses them. Leaving egress alone avoids breaking DNS,
  internet access and LAN access.
- `kube-system` has to be trusted, because ServiceLB pods masquerade
  LoadBalancer traffic to their own pod IPs. Every other workload in
  `kube-system` is cluster infra (CoreDNS, metrics-server, keel,
  nfs-provisioner, CSI drivers).
- The `ipBlock` keeps traffic from nodes and LAN clients working. kube-router
  matches `ipBlock` by IP address, so `0.0.0.0/0` without `except` would also
  match pod IPs and allow everything.

### Exclude infra namespaces instead of punching holes for host traffic

When a host-network process sends to a pod on another node over flannel, its
source address is that node's `flannel.1` address (`10.42.N.0`), which is inside
the pod CIDR. That traffic would hit the `except`. The API server calling
admission webhooks is the case that matters (unverified on this cluster; based
on how flannel VXLAN picks source addresses). Every webhook and aggregated API
lives in an infra namespace. Excluding those namespaces is simpler than listing
each node's `10.42.N.0/31` and keeping that list in sync as nodes join.

Excluded: `kube-system`, `kube-public`, `kube-node-lease`, `kyverno`, `argocd`,
`cert-manager`, `longhorn-system`, `monitoring`, `traefik`. `argocd` is excluded
so that a policy mistake cannot cut off the tool that would deploy the fix.

### Explicit allows are plain NetworkPolicies rendered from `values.yaml`

```yaml
allow:
  banyuhay: [cloudflare]
```

Each key renders one `allow-cross-namespace` NetworkPolicy in that namespace,
with a `namespaceSelector` on `kubernetes.io/metadata.name In <sources>`.
NetworkPolicies are additive, so this policy widens the generated default-deny.
Helm renders the allows, not Kyverno, so `helm template` shows exactly what will
be applied.

### Dead pods are removed by an hourly cleanup policy

A `ClusterCleanupPolicy` (`kyverno.io/v2`) named `delete-failed-pods` runs on
`0 * * * *` and deletes pods whose `{{ target.status.phase }}` is `Failed` or
`Unknown`. Eviction sets phase `Failed`, so no `reason` check is needed. Running
hourly leaves time to read logs from a failed pod.

Alternative: the `cleanup.kyverno.io/ttl` label. It needs every pod to carry
the label, so it does not work cluster-wide.

### History limits are defaulted only when unset

The defaulted value is indistinguishable from an explicit one by value alone:
the webhook sees `3` or `10` either way. `metadata.managedFields` tells them
apart. A field set by a client (ArgoCD, Helm, kubectl) has an owner there. A
field filled in by API defaulting has none. Each mutation has a precondition
that no `managedFields` entry owns the field:

```yaml
preconditions:
  all:
    - key: >-
        {{ request.object.metadata.managedFields[].fieldsV1."f:spec"."f:successfulJobsHistoryLimit" | length(@) }}
      operator: Equals
      value: 0
```

This assumes the API server records the request's `managedFields` before
mutating admission runs (unverified). Task 2.6 tests it. Fallback, if it does
not hold: treat the API default (`3`, `10`) as unset, and add an ArgoCD
`ignoreDifferences` for the two fields in `argocd/values.yaml` so explicit
values in Git do not cause a sync loop.

Policy `default-history-limits`:

- Rules for CronJob (`successfulJobsHistoryLimit`) and for Deployment,
  StatefulSet and DaemonSet (`revisionHistoryLimit`), with the precondition
  above.
- Rule for Argo `Rollout`: no precondition, an add-if-absent anchor
  `+(revisionHistoryLimit): 5`, since the CRD has no default.
- Each rule mutates at admission. Each also has a mutate-existing twin with
  `targets` pointing at the trigger and `mutateExistingOnPolicyUpdate: true`,
  so existing resources get the defaults when the policy is installed.
  `mutateExistingOnPolicyUpdate` goes under the rule; the spec-level field is
  deprecated in 1.20. In the twin, the precondition reads
  `target.metadata.managedFields`.
- `failurePolicy: Ignore`. Missing a default is harmless; blocking a deploy is
  not.
- Values are `5`, from `values.yaml` (`historyLimits`).

Changing `revisionHistoryLimit` does not touch the pod template, so it does not
roll pods. The Deployment controller trims extra ReplicaSets on its next sync.

ArgoCD: fields absent from Git are not compared, so a Kyverno-set default does
not show as a diff. Fields set in Git are never mutated, because of the
precondition.

### Chart layout and ArgoCD wiring

- `core/apps/templates/kyverno.yaml`: vendor chart `kyverno` from
  `https://kyverno.github.io/kyverno/`, pinned to `3.10.0` (app `v1.20.0`), in
  namespace `kyverno`. The `repoURL`/`chart`/`targetRevision` order matches the
  Renovate regex manager for `core/apps/templates`. Uses `ServerSideApply=true`,
  because Kyverno's CRDs are too large for client-side apply's
  last-applied annotation.
- `kyverno-policies/`: in-house chart that holds every Kyverno policy and the
  allow NetworkPolicies. Its values hold the pod CIDR, the trusted list, the
  excluded list, `allow:` and `historyLimits`.
- `core/apps/templates/kyverno-policies.yaml`: an Application for that chart,
  with `SkipDryRunOnMissingResource=true` and an automated-sync `retry` (limit
  5, exponential backoff). Both apps land in one merge, so the policies app's
  first sync can run before the Kyverno CRDs and webhooks exist. The retry
  covers that window.
- Kyverno variables in the policy (`{{request.object.metadata.name}}`) must be
  escaped from Helm: `{{ "{{request.object.metadata.name}}" }}`.

## Risks / Trade-offs

- An undiscovered cross-namespace path breaks when the policy lands → The scan
  covered config and env only, not runtime connections. After rollout, check
  ArgoCD health and the Homepage status widgets, then add `allow:` entries for
  any breakage.
- The Kyverno admission webhook goes down → With the default
  `failurePolicy: Fail`, only Namespace creation and Kyverno resources are
  blocked, because the policy matches only Namespaces. ArgoCD retries
  `CreateNamespace`. Run 3 admission-controller replicas. The history-limit
  policy uses `failurePolicy: Ignore`, so workload deploys are never blocked.
- The cleanup policy deletes a failed pod before anyone reads its logs → Logs
  stay in Loki (`monitoring`), and the pod stays for up to an hour.
- The `managedFields` assumption does not hold → Use the fallback above.
- Tailscale operator proxies (none exist today) would run in `tailscale` and
  proxy into other namespaces → Add an `allow:` entry when one is created.
- Allow entries are namespace-wide, not per port → This is enough for a homelab.
  Use a hand-written NetworkPolicy in the app's chart if a tighter rule is ever
  needed.

## Migration Plan

1. Merge one PR with both apps. ArgoCD syncs Kyverno; the policies app retries
   until Kyverno's CRDs and webhooks are ready, then Kyverno generates policies
   in all covered namespaces and patches history limits.
2. Verify: run a throwaway pod in one app namespace and `curl` a Service in
   another (expect a timeout); `curl` a Service in its own namespace (expect
   success); load a few `*.lab.kvd.studio` apps; confirm Prometheus targets are
   up; confirm `banyuhay` loads through its tunnel hostname; confirm the
   evicted `tandoor` pod is gone within the hour.

Rollback: set `disableKyvernoPolicies: true` in `core/apps/values.yaml`. ArgoCD
prunes the policies, and Kyverno deletes the resources it generated with
`synchronize: true` (unverified for 1.20; if they remain, they can be removed by
the `generate.kyverno.io/policy-name` label).
