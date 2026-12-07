# Design

## Context

See proposal.md for the motivation. The four control-plane nodes are
`10.10.10.110`, `.111`, `.112` and `.151`. `k8s.lab.kvd.studio` currently
resolves through the `*.lab.kvd.studio` wildcard to all four, and it is
already a SAN on the API serving certificate. The VMs are created by hand.
`bind9/` sets the precedent for host-level services: a docker compose stack
that a workflow deploys through a self-hosted runner on the target host.

Addresses are placeholders until they are allocated:

| Name | Placeholder |
|---|---|
| VIP (`k8s.lab.kvd.studio`) | `<VIP>` |
| `srv-lb-01` | `<LB1_IP>` |
| `srv-lb-02` | `<LB2_IP>` |

All three must be static addresses on `10.10.10.0/24`, outside the DHCP range.

## Goals / Non-Goals

**Goals:**

- The API stays reachable through one name when any single LB VM or any subset
  of control-plane nodes is down, as long as at least one control-plane node is
  healthy.
- The LB configuration lives in git and deploys on push to `main`.

**Non-Goals:**

- Load balancing ingress traffic. `*.lab.kvd.studio` keeps resolving to the
  nodes.
- Automated VM creation.
- Fixing `srv-pi5-01`'s refused port.

## Decisions

### HAProxy in TCP mode, not TLS termination

HAProxy forwards raw TCP on `:6443`. Clients see the k3s certificate directly,
so client-certificate authentication keeps working and the LB holds no key
material. Each backend gets `check` (TCP connect, `inter 2s fall 3 rise 2`).
Health-checking `/readyz` over TLS was considered, but it needs extra
configuration for anonymous access, and TCP checks are enough to drop a dead
node.

### Keepalived with unicast VRRP and an HAProxy health track

Each node lists the other as a `unicast_peer`. Multicast is avoided because
hypervisor bridges can drop it. A `vrrp_script` checks that HAProxy is
listening on `:6443` and lowers the node's priority on failure, so the VIP
moves away from a node whose HAProxy died even though Keepalived itself is
still running. `srv-lb-01` starts as `MASTER` with the higher priority, and
`srv-lb-02` as `BACKUP`. VRRP authentication uses a shared password from the
workflow's environment secrets, never from git.

### Docker compose with host networking

Both services use `network_mode: host`. HAProxy has to bind the VIP's port on
the host. Keepalived has to manage interface addresses and send VRRP, so it
needs `cap_add: [NET_ADMIN, NET_BROADCAST, NET_RAW]`. Images are pinned to
concrete versions with Renovate comments, per repo convention. HAProxy binds
`*:6443`, so it does not need `net.ipv4.ip_nonlocal_bind`.

The alternative was an Ansible role that installs `haproxy` and `keepalived`
from apt. It was rejected in favour of matching the `bind9/` push-to-deploy
pattern.

### Per-node Keepalived config is rendered from matrix variables

`haproxy.cfg` is identical on both nodes. `keepalived.conf` is checked in as
a template, and the workflow renders it with `envsubst` from the matrix entry
(`STATE`, `PRIORITY`, `SRC_IP`, `PEER_IP`) plus the VRRP secret, before it runs
`docker compose up`. This keeps a single source file instead of two
near-duplicates.

### One-at-a-time rollout

`deploy-k8s-lb.yaml` runs a matrix over `[lb-1, lb-2]` with `max-parallel: 1`
and `fail-fast: true`, so both LBs are never restarted at once, and a broken
config stops after the first node. Its concurrency group is `k8s-lb`, with
`cancel-in-progress: false`.

### DNS: an explicit record beats the wildcard

`k8s  IN  A  <VIP>` goes in `lab-kvd-studio.zone`, along with A records for
`srv-lb-01` and `srv-lb-02`, and a serial bump. A specific name always wins
over `*`, so nothing else changes.

## Risks / Trade-offs

- [Both LB VMs on the same hypervisor host] → One host failure takes both
  down. Place them on different hosts if more than one exists.
- [Split brain if VRRP traffic is blocked between the VMs] → Both nodes claim
  the VIP. Use unicast peers on the same L2 segment, and confirm during
  verification that only one node holds the VIP.
- [The LB path is down while the DNS change is live] → Keep a kubeconfig context
  that points directly at a node IP (e.g. `10.10.10.111`) for break-glass
  access.
- [Rendered config is not visible in git] → The template and the matrix values
  are both in git. The rendered file is reproducible.

## Migration Plan

1. Create the VMs, run `setup-vm.yml`, and register their runners.
2. Merge `k8s-lb/` and the workflow. Verify that the VIP answers on `:6443`
   before you change DNS.
3. Change DNS. Point kubeconfig at the name and keep the break-glass context.
4. Change `K3S_URL` in the join roles. Only future joins use it.

Rollback: revert the zone record. `k8s.lab.kvd.studio` then falls back to the
wildcard, which still works through round-robin.

## Open Questions

- The actual IP addresses for `<VIP>`, `<LB1_IP>` and `<LB2_IP>`.
