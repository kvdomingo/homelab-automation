# Spec Delta

## Purpose

Defines the cluster's baseline for pod-to-pod traffic: pods may not reach pods
in another namespace unless the repo declares that path explicitly.

## ADDED Requirements

### Requirement: Cross-namespace ingress is denied by default

Every namespace outside the infra exclusion list SHALL deny ingress from pods in
other namespaces. This SHALL also apply to namespaces created after the policy
is installed, with no per-namespace change in the repo.

#### Scenario: Pod in another app namespace is blocked

- **WHEN** a pod in `dagster` connects to a Service in `nocodb`
- **THEN** the connection fails

#### Scenario: New namespace is covered automatically

- **WHEN** a new app namespace is created
- **THEN** it gets the default-deny policy without a repo change

#### Scenario: Policy is restored after tampering

- **WHEN** someone deletes or edits a namespace's default-deny policy
- **THEN** the original policy is restored

### Requirement: Same-namespace traffic is allowed

The default-deny policy SHALL allow ingress from pods in the same namespace.

#### Scenario: App reaches its own database

- **WHEN** an app pod connects to a database Service in its own namespace
- **THEN** the connection succeeds

### Requirement: Shared infra namespaces can reach all covered namespaces

The default-deny policy SHALL allow ingress from `traefik`, `monitoring` and
`kube-system`.

#### Scenario: Ingress still routes

- **WHEN** a client requests `https://<app>.lab.kvd.studio`
- **THEN** Traefik reaches the app's pods and the request succeeds

#### Scenario: Metrics are still scraped

- **WHEN** Prometheus scrapes a target in a covered namespace
- **THEN** the scrape succeeds

### Requirement: Traffic from outside the pod network is allowed

The default-deny policy SHALL allow ingress from addresses outside the cluster
pod CIDR, such as nodes and LAN clients.

#### Scenario: Kubelet probes pass

- **WHEN** the kubelet runs a liveness or readiness probe against a pod in a
  covered namespace
- **THEN** the probe reaches the pod

### Requirement: Cross-namespace exceptions are declared in one list

Cross-namespace traffic between covered namespaces SHALL be allowed only through
entries in the `allow:` list of the `kyverno-policies` chart's `values.yaml`.
Each entry SHALL name one target namespace and its source namespaces.

#### Scenario: Declared path works

- **WHEN** `allow:` lists `cloudflare` as a source for `banyuhay`
- **THEN** cloudflared pods reach banyuhay's Services

#### Scenario: Removing an entry blocks the path

- **WHEN** an entry is removed from `allow:` and ArgoCD syncs
- **THEN** that source namespace can no longer reach the target namespace

### Requirement: Infra namespaces are excluded

Namespaces that serve admission webhooks or aggregated APIs, and the GitOps
control plane, SHALL NOT get the default-deny policy. These are `kube-system`,
`kube-public`, `kube-node-lease`, `kyverno`, `argocd`, `cert-manager`,
`longhorn-system`, `monitoring` and `traefik`.

#### Scenario: Webhooks keep working

- **WHEN** the API server calls cert-manager's or Longhorn's admission webhook
- **THEN** the call succeeds

### Requirement: Egress is not restricted

The default-deny policy SHALL restrict only ingress. Pods SHALL keep their
egress to DNS, the internet and the LAN.

#### Scenario: App calls an external API

- **WHEN** a pod in a covered namespace calls an internet API
- **THEN** the call succeeds
