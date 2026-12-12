# Spec Delta

## Purpose

Keeps the cluster free of dead pods and bounds the history that CronJobs and
workload controllers retain, without overriding values a resource sets itself.

## ADDED Requirements

### Requirement: Failed and unknown pods are removed

Pods in phase `Failed` or `Unknown` SHALL be deleted within one hour, in every
namespace. Evicted pods are in phase `Failed` and are included.

#### Scenario: Evicted pod is removed

- **WHEN** a pod is evicted for node pressure
- **THEN** it is deleted within one hour

#### Scenario: Healthy pods are kept

- **WHEN** a pod is `Running`, `Pending` or `Succeeded`
- **THEN** the cleanup does not delete it

### Requirement: CronJobs keep five successful Jobs by default

A CronJob applied from Git (client-side or server-side apply) that does not set
`successfulJobsHistoryLimit` SHALL get `5`. A CronJob that sets it, to any
value, SHALL keep its own value. A CronJob written with no applied config (Helm
CLI, operators) SHALL be left alone.

#### Scenario: CronJob without the field

- **WHEN** a CronJob is applied without `successfulJobsHistoryLimit`
- **THEN** the live CronJob has `successfulJobsHistoryLimit: 5`

#### Scenario: CronJob that sets the field

- **WHEN** a CronJob is applied with `successfulJobsHistoryLimit: 3`
- **THEN** the live CronJob keeps `3` and ArgoCD reports it Synced

### Requirement: Workloads keep five revisions by default

A Deployment, StatefulSet, DaemonSet or Argo Rollout applied from Git that does
not set `revisionHistoryLimit` SHALL get `5`. One that sets it SHALL keep its
own value. A Deployment, StatefulSet or DaemonSet written with no applied config
(Helm CLI, operators) SHALL be left alone. A Rollout without the field always
gets `5`, because the Rollout CRD has no default.

#### Scenario: Deployment without the field

- **WHEN** a Deployment is applied without `revisionHistoryLimit`
- **THEN** the live Deployment has `revisionHistoryLimit: 5`

#### Scenario: Operator-managed workload

- **WHEN** an operator writes a StatefulSet with no last-applied annotation and
  no `Apply` field manager
- **THEN** Kyverno does not change its `revisionHistoryLimit`

#### Scenario: Chart that sets the field

- **WHEN** a Helm chart renders a Deployment with `revisionHistoryLimit: 10`
- **THEN** the live Deployment keeps `10` and ArgoCD reports it Synced

### Requirement: Defaults apply to existing resources

The history-limit defaults SHALL also apply to resources that existed before the
policy, on their next create or update, with no change to those resources in
the repo.

#### Scenario: Existing Deployment is updated

- **WHEN** the policy is installed and an existing Deployment that leaves
  `revisionHistoryLimit` unset is next synced or restarted
- **THEN** its live `revisionHistoryLimit` becomes `5`

### Requirement: History defaults never block deploys

If the policy engine is unavailable, creating or updating workloads SHALL still
succeed, without the defaults.

#### Scenario: Kyverno is down

- **WHEN** Kyverno's admission controller is unavailable and ArgoCD applies a
  Deployment
- **THEN** the apply succeeds
