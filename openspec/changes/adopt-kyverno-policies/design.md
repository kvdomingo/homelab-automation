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
- Kyverno 1.20 (chart 3.10.0) no longer runs the legacy `kyverno.io`
  `ClusterPolicy` and `ClusterCleanupPolicy`; its CLI refuses them. Policies
  use the CEL types in `policies.kyverno.io/v1`: `GeneratingPolicy`,
  `MutatingPolicy`, `DeletingPolicy`.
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

A Kyverno `GeneratingPolicy` matches `Namespace` CREATE and UPDATE and calls
`generator.Apply` to create `default-deny-cross-namespace` in each one. With
`evaluation.synchronize.enabled`, Kyverno restores the policy if it is changed
or deleted. With `evaluation.generateExisting.enabled`, it also covers
namespaces that already exist. Excluded namespaces are listed in
`matchConstraints.excludeResourceRules[].resourceNames`.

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
  (`backgroundController.rbac.coreClusterRole.extraResources`). Nothing to add:
  the history-limit mutation runs at admission only.
- Cleanup controller: `cleanupController.rbac.clusterRole.extraResources` is
  empty by default. Add `get`, `list`, `watch` and `delete` on `pods`.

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

A `DeletingPolicy` named `delete-failed-pods` runs on `0 * * * *` and deletes
pods matching the CEL condition `object.status.phase in ['Failed', 'Unknown']`.
Eviction sets phase `Failed`, so no `reason` check is needed. Running hourly
leaves time to read logs from a failed pod.

Alternative: the `cleanup.kyverno.io/ttl` label. It needs every pod to carry
the label, so it does not work cluster-wide.

### History limits are defaulted only when unset

The defaulted value is indistinguishable from an explicit one by value alone:
the webhook sees `3` or `10` either way. `metadata.managedFields` does not help
for update-style writes: a server-side dry run of `kubectl create deploy`
(field unset) and of client-side apply both show `f:revisionHistoryLimit`
owned, because defaulting runs before field ownership is recorded. Only the
applied config records what Git set:

- Client-side apply (ArgoCD's default) writes the
  `kubectl.kubernetes.io/last-applied-configuration` annotation, which holds the
  Git manifest.
- Server-side apply records `operation: Apply` managedFields entries, which own
  only the fields in the applied manifest (verified by server-side dry run).

`MutatingPolicy` `default-history-limits` matches CronJobs, Deployments,
StatefulSets, DaemonSets and Rollouts on CREATE and UPDATE. A JSONPatch sets the
field to the `historyLimits` value when:

- the object has applied config (the annotation or an `Apply` entry), and
- neither the annotation nor an `Apply` entry contains the field.

Rollouts have no API default, so a Rollout without the field always gets it.

Workloads with no applied config (installed by the Helm CLI or written by an
operator, 22 today in `argocd`, `infisical2`, `kube-system`, `longhorn-system`,
`traefik`, `monitoring` and `plane`) are left alone. Their explicit values
cannot be told apart from defaults, and an operator would fight the mutation on
every reconcile.

`failurePolicy: Ignore`: missing a default is harmless; blocking a deploy is
not.

No `mutateExisting`. In 1.20, a mutate-existing policy whose trigger and target
are the same kind mutates all objects of that kind on every trigger, and the
CEL `object` is then the trigger, not the target. Existing resources get the
default on their next write (ArgoCD sync, Renovate bump, restart) instead.

Changing `revisionHistoryLimit` does not touch the pod template, so it does not
roll pods. The Deployment controller trims extra ReplicaSets on its next sync.

ArgoCD: fields absent from Git are not compared, so a Kyverno-set default does
not show as a diff. Fields set in Git are never mutated.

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
- Workloads with no applied config keep the API default (10) → They are infra
  installed outside ArgoCD; set their limits in their own Helm values if needed.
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
prunes the policies, and Kyverno deletes the resources it generated, because
`orphanDownstreamOnPolicyDelete` defaults to false (unverified on this cluster;
if they remain, delete the `default-deny-cross-namespace` NetworkPolicies).
