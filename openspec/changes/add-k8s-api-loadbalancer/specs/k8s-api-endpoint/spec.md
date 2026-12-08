# Spec Delta

## Purpose

Gives clients one stable, highly available address for the Kubernetes API, so
losing a single control-plane node or load balancer does not cut off access to
the cluster.

## ADDED Requirements

### Requirement: The API is served at one stable name

`k8s.lab.kvd.studio` SHALL resolve to a single virtual IP. That IP SHALL
accept TLS connections on port 6443 and forward them unmodified to a healthy
control-plane node. The certificate presented SHALL be valid for
`k8s.lab.kvd.studio`.

#### Scenario: Client connects by name

- **WHEN** a client runs `kubectl get nodes` against
  `https://k8s.lab.kvd.studio:6443` with a valid kubeconfig
- **THEN** the command succeeds without TLS verification errors

#### Scenario: Name resolves to the VIP only

- **WHEN** `k8s.lab.kvd.studio` is resolved against the lab DNS servers
- **THEN** the answer contains exactly one A record, the VIP

### Requirement: The API survives control-plane node loss

The endpoint SHALL keep serving requests while at least one control-plane node
is healthy. It SHALL stop routing to an unreachable control-plane node within
10 seconds.

#### Scenario: One control-plane node goes down

- **WHEN** `srv-k8s-01` is powered off
- **THEN** `kubectl get nodes` through `k8s.lab.kvd.studio` succeeds within 10
  seconds of the shutdown

#### Scenario: Node returns

- **WHEN** a control-plane node that was down comes back and serves on 6443
- **THEN** the load balancer routes to it again within 10 seconds

### Requirement: The API survives load balancer loss

The endpoint SHALL keep serving requests when either load balancer VM, or the
proxy process on it, is down. The VIP SHALL move to the surviving load
balancer within 5 seconds.

#### Scenario: Active load balancer VM goes down

- **WHEN** the load balancer holding the VIP is powered off
- **THEN** the other load balancer holds the VIP within 5 seconds
- **AND** `kubectl get nodes` through `k8s.lab.kvd.studio` succeeds

#### Scenario: Proxy dies but the VM stays up

- **WHEN** the proxy on the load balancer holding the VIP is stopped
- **THEN** the VIP moves to the other load balancer within 5 seconds

### Requirement: The VIP has exactly one holder

At most one load balancer SHALL hold the VIP at any time while the two can
reach each other.

#### Scenario: Both load balancers healthy

- **WHEN** both load balancers are running and can reach each other
- **THEN** exactly one of them has the VIP assigned to an interface

### Requirement: Load balancer config deploys from git

A push to `main` that changes the load balancer configuration SHALL deploy it
to both load balancers, one at a time. A failed deploy on the first SHALL NOT
proceed to the second.

#### Scenario: Config change rolls out

- **WHEN** a commit changing `k8s-lb/` is pushed to `main`
- **THEN** the deploy workflow updates the first load balancer, then the second
- **AND** the endpoint serves requests throughout

#### Scenario: Broken config

- **WHEN** a pushed config fails to start on the first load balancer
- **THEN** the workflow fails and the second load balancer is not touched

### Requirement: Nodes join through the stable name

New k3s servers and agents provisioned by the Ansible roles SHALL register
through `https://k8s.lab.kvd.studio:6443`, not a specific node's address.

#### Scenario: Join while srv-k8s-01 is down

- **WHEN** a node is provisioned with `setup-k8s-agents.yml` while `srv-k8s-01`
  is down
- **THEN** the node joins the cluster and reports Ready
