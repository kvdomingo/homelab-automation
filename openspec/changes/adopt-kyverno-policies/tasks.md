# Tasks

## 1. Kyverno

- [ ] 1.1 Add `core/apps/templates/kyverno.yaml`: Application wrapped in
      `{{- if not .Values.disableKyverno }}`, chart `kyverno` from
      `https://kyverno.github.io/kyverno/` at `3.10.0`, namespace `kyverno`,
      `admissionController.replicas: 3`, the background and cleanup RBAC from
      design.md, sync options `CreateNamespace=true` and
      `ServerSideApply=true`; verify `helm template core/apps` renders it and
      `helm template kyverno --repo https://kyverno.github.io/kyverno --version 3.10.0 -f <its valuesObject>`
      succeeds

## 2. Policies chart

- [ ] 2.1 Create `kyverno-policies/` (`Chart.yaml`, `values.yaml`) with
      `podCIDR: 10.42.0.0/16`,
      `trustedNamespaces: [kube-system, traefik, monitoring]`, the excluded
      namespaces from design.md, `allow: {banyuhay: [cloudflare]}` and
      `historyLimits` (`successfulJobs: 5`, `revisions: 5`); verify
      `helm lint kyverno-policies` passes
- [ ] 2.2 Add `templates/default-deny.yaml`: `ClusterPolicy`
      `default-deny-cross-namespace` with a Namespace-matching generate rule,
      `synchronize: true`, `generateExisting: true` and the Helm-escaped
      `{{request.object.metadata.name}}`; verify
      `helm template kyverno-policies` output contains the literal
      `{{request.object.metadata.name}}` and the excluded list
- [ ] 2.3 Add `templates/allow.yaml`: one `allow-cross-namespace` NetworkPolicy
      per `allow:` key; verify `helm template kyverno-policies` renders exactly
      one policy in `banyuhay` with `cloudflare` in its `namespaceSelector`
- [ ] 2.4 Add `templates/delete-failed-pods.yaml`: `ClusterCleanupPolicy`
      (`kyverno.io/v2`) on `0 * * * *` matching pods in phase `Failed` or
      `Unknown`; verify `helm template kyverno-policies` renders it with the
      literal `{{ target.status.phase }}`
- [ ] 2.5 Add `templates/default-history-limits.yaml`: `ClusterPolicy` with
      `failurePolicy: Ignore`, the admission and mutate-existing rules for
      CronJob, Deployment/StatefulSet/DaemonSet and Rollout, and the
      `managedFields` preconditions from design.md; verify
      `helm template kyverno-policies` renders it and
      `kyverno apply` (CLI, via `mise exec` if pinned, else a pinned
      `ghcr.io/kyverno/kyverno-cli` image) against a test Deployment with and
      without `revisionHistoryLimit` gives `5` and the original value
- [ ] 2.6 Test the `managedFields` assumption on the cluster with a server-side
      dry run:
      `kubectl create deploy t --image=nginx --dry-run=server -o yaml` shows no
      `f:revisionHistoryLimit` in `managedFields`, and the same with
      `revisionHistoryLimit: 10` set in a manifest applied with
      `kubectl apply --dry-run=server` shows one; if not, switch 2.5 to the
      fallback in design.md and add the ArgoCD `ignoreDifferences`
- [ ] 2.7 Add `core/apps/templates/kyverno-policies.yaml`: Application wrapped
      in `{{- if not .Values.disableKyvernoPolicies }}`, path
      `kyverno-policies`, sync options `ServerSideApply=true` and
      `SkipDryRunOnMissingResource=true`, automated `retry` (limit 5,
      exponential backoff); verify `helm template core/apps` renders it
- [ ] 2.8 Document in `AGENTS.md` (Conventions and Adding an app) that pods
      cannot reach other app namespaces by default, that new cross-namespace
      paths go in `allow:` in `kyverno-policies/values.yaml`, and that CronJob
      and revision history default to 5; verify `prek run --all-files` passes

## 3. Rollout and verification

- [ ] 3.1 Land the branch on `main` (after approval); verify the `kyverno`
      and `kyverno-policies` Applications are Synced and Healthy,
      `kubectl -n kyverno get deploy` shows all four controllers ready, and
      `kubectl get netpol -A -l generate.kyverno.io/policy-name=default-deny-cross-namespace`
      lists every non-excluded namespace and none of the excluded ones
- [ ] 3.2 Verify isolation: from a throwaway pod in `nocodb`, `curl` a Service
      in `umami` (expect timeout), and from a throwaway pod in `umami`, `curl`
      the umami Service (expect a response)
- [ ] 3.3 Verify infra paths: load several `*.lab.kvd.studio` apps (200s),
      confirm Prometheus targets in covered namespaces are `up`, confirm
      `banyuhay` loads through its tunnel hostname, and confirm all ArgoCD
      Applications are Healthy
- [ ] 3.4 Verify self-healing: delete the generated policy in one namespace;
      verify Kyverno recreates it within a minute
- [ ] 3.5 Verify new-namespace coverage: create a test namespace, verify the
      policy appears in it, then delete the namespace
- [ ] 3.6 Verify cleanup: within an hour of rollout, verify
      `kubectl get pods -A --field-selector=status.phase=Failed` returns
      nothing, including the evicted `tandoor` pod
- [ ] 3.7 Verify history defaults: `renovate/renovate` and
      `firefly/firefly-firefly-iii-cronjob` keep `successfulJobsHistoryLimit: 3`;
      a Deployment that leaves `revisionHistoryLimit` unset now shows `5`;
      `primerdriver/primerdriver` Rollout shows `5`; all ArgoCD Applications
      stay Synced

## Workflow follow-up

- Archive the change once group 3 passes.
