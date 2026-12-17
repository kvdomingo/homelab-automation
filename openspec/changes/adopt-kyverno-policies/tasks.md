# Tasks

## 1. Kyverno

- [x] 1.1 Add `core/apps/templates/kyverno.yaml`: Application wrapped in
      `{{- if not .Values.disableKyverno }}`, chart `kyverno` from
      `https://kyverno.github.io/kyverno/` at `3.10.0`, namespace `kyverno`,
      `admissionController.replicas: 3`, cleanup-controller RBAC on pods,
      sync options `CreateNamespace=true` and `ServerSideApply=true`; verify
      `helm template core/apps` renders it and the chart renders with its
      `valuesObject`

## 2. Policies chart

- [x] 2.1 Create `kyverno-policies/` (`Chart.yaml`, `values.yaml`) with
      `podCIDR: 10.42.0.0/16`,
      `trustedNamespaces: [kube-system, traefik, monitoring]`, the excluded
      namespaces from design.md, `allow: {banyuhay: [cloudflare]}` and
      `historyLimits` (`successfulJobs: 5`, `revisions: 5`); verify
      `helm lint kyverno-policies` passes
- [x] 2.2 Add `templates/default-deny.yaml`: `GeneratingPolicy`
      `default-deny-cross-namespace` with synchronize and generateExisting
      enabled and the excluded list in `excludeResourceRules`; verify with the
      Kyverno 1.20 CLI that a Namespace `umami` gets the NetworkPolicy and
      `argocd` does not
- [x] 2.3 Add `templates/allow.yaml`: one `allow-cross-namespace` NetworkPolicy
      per `allow:` key; verify `helm template kyverno-policies` renders exactly
      one policy in `banyuhay` with `cloudflare` in its `namespaceSelector`
- [x] 2.4 Add `templates/delete-failed-pods.yaml`: `DeletingPolicy` on
      `0 * * * *` matching pods in phase `Failed` or `Unknown`; verify with the
      CLI that a `Failed` pod matches and a `Running` pod does not
- [x] 2.5 Add `templates/default-history-limits.yaml`: `MutatingPolicy` with
      `failurePolicy: Ignore` that defaults the fields only when the applied
      config (last-applied annotation or `Apply` managedFields) does not set
      them; verify with the CLI: unset under client-side or server-side apply →
      `5`; set to `10`/`3` → kept; no applied config → kept; Rollout unset →
      `5`, set → kept
- [x] 2.6 Test the `managedFields` assumption on the cluster with server-side
      dry runs (result: defaulted fields are owned under update-style writes,
      so 2.5 uses the applied config instead; `Apply` entries own only applied
      fields)
- [x] 2.7 Add `core/apps/templates/kyverno-policies.yaml`: Application wrapped
      in `{{- if not .Values.disableKyvernoPolicies }}`, path
      `kyverno-policies`, sync options `ServerSideApply=true` and
      `SkipDryRunOnMissingResource=true`, automated `retry` (limit 5,
      exponential backoff); verify `helm template core/apps` renders it
- [x] 2.8 Document in `AGENTS.md` (Conventions and Adding an app) that pods
      cannot reach other app namespaces by default, that new cross-namespace
      paths go in `allow:` in `kyverno-policies/values.yaml`, and that CronJob
      and revision history default to 5; verify `prek run --all-files` passes

## 3. Rollout and verification

- [ ] 3.1 Land the branch on `main` (after approval); verify the `kyverno` and
      `kyverno-policies` Applications are Synced and Healthy,
      `kubectl -n kyverno get deploy` shows all four controllers ready, and
      `kubectl get netpol -A --field-selector metadata.name=default-deny-cross-namespace`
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
      `firefly/firefly-firefly-iii-cronjob` keep
      `successfulJobsHistoryLimit: 3`; a Deployment that leaves
      `revisionHistoryLimit` unset shows `5` after its next sync;
      `primerdriver/primerdriver` Rollout shows `5`; all ArgoCD Applications
      stay Synced

## Workflow follow-up

- Archive the change once group 3 passes.
