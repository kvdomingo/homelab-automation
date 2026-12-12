# Proposal

## Why

Any pod can reach any other pod in the cluster. A compromised app can reach
every other app's databases, Redis and internal APIs. The cluster's CNI already
enforces NetworkPolicies (k3s ships kube-router's policy controller), but no
namespace has a baseline policy. Cross-namespace traffic should be denied unless
the repo explicitly allows it.

The cluster also accumulates clutter that nothing removes: failed and evicted
pods (one evicted `tandoor` pod is 14 days old), and up to 10 old ReplicaSets
per Deployment.

## What Changes

- Add Kyverno, a policy engine, as a core app with its admission, background,
  reports and cleanup controllers.
- Add an in-house `kyverno-policies` chart that holds every Kyverno policy:
  - A `GeneratingPolicy` that generates a `default-deny-cross-namespace`
    NetworkPolicy in every namespace, existing and new, except a small infra
    exclusion list. The policy allows ingress from the same namespace, from
    shared infra namespaces (`traefik`, `monitoring`, `kube-system`) and from
    addresses outside the pod network.
  - One `allow:` list in `values.yaml`: target namespace → source namespaces.
    Each entry renders an additive NetworkPolicy in the target namespace. This
    list is the only place cross-namespace traffic is allowed. Seed entry:
    `cloudflare` → `banyuhay`, because the Cloudflare tunnel's connector
    (cloudflared) reaches banyuhay's services directly.
  - A `DeletingPolicy` that deletes pods in phase `Failed` (including
    evicted pods) or `Unknown` every hour.
  - A `MutatingPolicy` that sets `successfulJobsHistoryLimit: 5` on CronJobs
    and `revisionHistoryLimit: 5` on Deployments, StatefulSets, DaemonSets and
    Argo Rollouts when Git does not set the field. Existing resources get the
    default on their next create or update.
  - All three are Kyverno's CEL policy types (`policies.kyverno.io/v1`).
    Kyverno 1.20 no longer runs the legacy `kyverno.io` ClusterPolicy and
    ClusterCleanupPolicy.
- **BREAKING**: pod-to-pod traffic between app namespaces that is not in the
  `allow:` list stops working. A live scan of ConfigMaps, Secrets, pod env and
  the tunnel config found only the cloudflared → banyuhay path.
- Failed pods are deleted within an hour, so their logs must be read before
  then.

## Capabilities

### New Capabilities

- `network-isolation`: the cluster's baseline for pod-to-pod traffic across
  namespaces: what is denied by default, what is always allowed, and where
  explicit exceptions are declared.
- `workload-hygiene`: cluster-wide cleanup of dead pods and default history
  limits for CronJobs and workload revisions.

### Modified Capabilities

None.

## Impact

- New: `core/apps/templates/kyverno.yaml`,
  `core/apps/templates/kyverno-policies.yaml`, `kyverno-policies/` chart.
- Cluster: new `kyverno` namespace, Kyverno CRDs and webhooks. Generated
  NetworkPolicies in about 45 namespaces. Kyverno sets the history limits of
  workloads that leave them unset when they are next written. This does not
  restart pods.
- `AGENTS.md`: document the `allow:` list and the history-limit defaults.
- Egress is not restricted. Traffic through Traefik (`*.lab.kvd.studio`) keeps
  working, because Traefik's namespace is trusted.
