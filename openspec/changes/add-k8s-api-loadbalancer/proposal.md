# Proposal

## Why

Every client reaches the Kubernetes API through one control-plane node:
kubeconfig points at `10.10.10.110:6443`, and the `k8s-server-add` and
`k8s-agent-add` Ansible roles join nodes through `srv-k8s-01.lab:6443`. When
`srv-k8s-01` is down the cluster is unreachable, even though three other
control-plane nodes are healthy.

## What Changes

- Add two load balancer VMs, `srv-lb-01` and `srv-lb-02`, that run HAProxy
  (TCP pass-through on `:6443`, with health checks against every control-plane
  node) and Keepalived (one floating VIP over VRRP).
- Add a `k8s-lb/` docker compose stack. A new GitHub workflow deploys it to
  each LB VM, one VM at a time, through a self-hosted runner on that VM. This
  is the same pattern as `bind9/`.
- Add an explicit `k8s` A record for the VIP in `lab-kvd-studio.zone`, so that
  `k8s.lab.kvd.studio` stops resolving to the node wildcard.
- Point kubeconfig and the `K3S_URL` in the server and agent join roles at
  `https://k8s.lab.kvd.studio:6443`.
- Add `srv-lb-02` to the `[k8s_lb]` inventory group.

## Capabilities

### New Capabilities

- `k8s-api-endpoint`: a single, highly available address for the Kubernetes
  API that survives the loss of any control-plane node or any one load
  balancer.

### Modified Capabilities

None.

## Impact

- New: the `k8s-lb/` directory, `.github/workflows/deploy-k8s-lb.yaml`, and
  two VMs, each with a GitHub runner (labels `lb-1`, `lb-2`).
- Changed: `bind9/config/lab-kvd-studio.zone`,
  `ansible/inventory/hosts.ini`, `ansible/roles/k8s-server-add`,
  `ansible/roles/k8s-agent-add`, `AGENTS.md` (Deploying section), and the
  local kubeconfig.
- No k3s certificate change: `k8s.lab.kvd.studio` is already a SAN on the API
  serving certificate.
- Out of scope: `srv-pi5-01` (`10.10.10.151`) refuses connections on `:6443`.
  It is fixed separately. Until then, HAProxy marks it down.
