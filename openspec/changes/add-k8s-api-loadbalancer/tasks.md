# Tasks

## 1. Allocate addresses and provision VMs (manual)

- [ ] 1.1 Pick static IPs for `<VIP>`, `<LB1_IP>` and `<LB2_IP>` on
      `10.10.10.0/24` outside the DHCP range, and replace the placeholders in
      `design.md`; verify with
      `grep -rn '<VIP>\|<LB[12]_IP>' openspec/changes/add-k8s-api-loadbalancer`
      returning nothing
- [ ] 1.2 Create `srv-lb-01` and `srv-lb-02` VMs (on different hypervisor hosts
      if available) with those IPs; verify each answers `ping` and SSH
- [ ] 1.3 Add `srv-lb-02` to `[k8s_lb]` in `ansible/inventory/hosts.ini` and
      both hosts to `~/.ssh/config`; verify `ansible k8s_lb -m ping` succeeds
      for both
- [ ] 1.4 Run `ansible-playbook setup-vm.yml --limit k8s_lb` from `ansible/`;
      verify `docker compose version` works on both VMs
- [ ] 1.5 Register a self-hosted GitHub runner on each VM with labels `lb-1` and
      `lb-2`; verify both show Idle under the repo's Actions runners
- [ ] 1.6 Create a GitHub environment `k8s-lb` with secret
      `KEEPALIVED_AUTH_PASS`; verify it is listed under the repo's environments

## 2. Load balancer stack

- [ ] 2.1 Add `k8s-lb/haproxy.cfg`: TCP frontend on `:6443`, backends
      `10.10.10.110/111/112/151:6443` with `check inter 2s fall 3 rise 2`;
      verify with
      `docker run --rm -v $PWD/k8s-lb:/usr/local/etc/haproxy:ro haproxy:<pinned> haproxy -c -f /usr/local/etc/haproxy/haproxy.cfg`
- [ ] 2.2 Add `k8s-lb/keepalived.conf.tmpl` with unicast VRRP (`${STATE}`,
      `${PRIORITY}`, `${SRC_IP}`, `${PEER_IP}`, `${KEEPALIVED_AUTH_PASS}`, VIP
      `<VIP>`), and a `vrrp_script` that checks `:6443` and lowers priority on
      failure; verify that `envsubst` output for each node has no unresolved
      `${...}`
- [ ] 2.3 Add `k8s-lb/docker-compose.yaml` with `haproxy` and `keepalived`
      services on `network_mode: host`, with keepalived
      `cap_add: [NET_ADMIN, NET_BROADCAST, NET_RAW]`, images pinned to concrete
      versions, and `restart: unless-stopped`; verify with
      `docker compose -f k8s-lb/docker-compose.yaml config`
- [ ] 2.4 Add `k8s-lb/.gitignore` for the rendered `keepalived.conf`; verify
      `git check-ignore k8s-lb/keepalived.conf` matches
- [ ] 2.5 Run `prek run --all-files`; verify it passes

## 3. Deploy workflow

- [ ] 3.1 Add `.github/workflows/deploy-k8s-lb.yaml`, modeled on
      `deploy-bind.yaml`: trigger on `k8s-lb/**` and `workflow_dispatch`,
      concurrency group `k8s-lb`, matrix over `lb-1`/`lb-2` with
      `STATE`/`PRIORITY`/`SRC_IP`/`PEER_IP`, `max-parallel: 1`,
      `fail-fast: true`, `runs-on: ${{ matrix.runner }}`, environment `k8s-lb`;
      steps render `keepalived.conf` with `envsubst` and then run
      `docker compose pull && docker compose up --wait --remove-orphans`; verify
      `actionlint` passes or the `prek` hooks accept it
- [ ] 3.2 Add a "k8s API load balancer" entry to the Deploying section of
      `AGENTS.md` describing `k8s-lb/`, its workflow, the runner labels, and the
      secret; verify the section reads correctly next to the `bind9/` entry

## 4. Verify the VIP before cutting over DNS

- [ ] 4.1 Land groups 2–3 on `main` and watch the workflow; verify both matrix
      jobs succeed in order (lb-1, then lb-2)
- [ ] 4.2 Check that exactly one VM holds the VIP: `ip -br addr | grep <VIP>` on
      both
- [ ] 4.3 Run
      `kubectl --server https://<VIP>:6443 --tls-server-name k8s.lab.kvd.studio get nodes`;
      verify it succeeds
- [ ] 4.4 Stop haproxy on the VIP holder; verify the VIP moves to the peer
      within 5 s and 4.3 still succeeds, then start it again
- [ ] 4.5 Power off the VIP holder VM; verify the VIP moves within 5 s and 4.3
      still succeeds, then power it back on

## 5. DNS cutover and clients

- [ ] 5.1 In `bind9/config/lab-kvd-studio.zone`, add `k8s IN A <VIP>`,
      `srv-lb-01`/`srv-lb-02` records, and bump the serial; land on `main`, then
      verify `dig +short k8s.lab.kvd.studio` returns only `<VIP>`
- [ ] 5.2 Set local kubeconfig `server:` to `https://k8s.lab.kvd.studio:6443`
      and add a break-glass context pointing at `https://10.10.10.111:6443`;
      verify `kubectl get nodes` works in both contexts
- [ ] 5.3 Change `K3S_URL` in `ansible/roles/k8s-server-add/tasks/main.yml` and
      `ansible/roles/k8s-agent-add/tasks/main.yml` to
      `https://k8s.lab.kvd.studio:6443`; verify with
      `grep -rn K3S_URL ansible/roles` showing only the new URL

## 6. End-to-end failover check

- [ ] 6.1 With `srv-k8s-01` stopped (`systemctl stop k3s` on it), verify
      `kubectl get nodes` through `k8s.lab.kvd.studio` succeeds within 10 s;
      then restart k3s and verify `srv-k8s-01` shows as Ready
