# Tasks

Markers:
- **Owner** tasks run on the live host or on the laptop against it, with owner credentials. Agents guide and review these steps but never execute them.
- **Owner writes** tasks produce infrastructure code. While learning, the owner writes it, and agents explain and review it.
- All other tasks are documentation work.

Every role is applied in the same order: `--check --diff`, review, apply, then a second run that reports `changed=0`.

## 1. Framing: roadmap and architecture

- [ ] 1.1 Update `docs/roadmap.md`:
  - add the status `deferred` to the legend;
  - L0b-2 and P0: status `deferred`;
  - L1: status `proposed`, change `lab-host-ansible`, depends on L0b-1. Reword its text so that recovery practice is no longer a prerequisite, and point to design D1;
  - WIP rule: deferred changes do not count against the limit;
  - rewrite "Current Parallelism" for the new order: L1, then L2; P0 and L0b-2 deferred;
  - bump "Last updated".

  *Verify:* the ladder and PROD tables render, the active changes that count against WIP are exactly `lab-host-ansible` and `lab-dev-vm`, and the L1 row names its change and dependency.
- [ ] 1.2 Update `docs/architecture.md`:
  - IaC Tooling: Ansible runs from the owner's laptop over the overlay network, never from CI or agent machines;
  - Open Questions → Resolved: provider-specific Ansible code is not needed, because roles converge from any start and adapters document the start (design D4). Where OpenTofu provider modules live stays open for L3;
  - the "known gap until L1" note in the LAB host section: closed by the forwarding filter, which accepts new connections into a VNet only from a VNet;
  - bump "Last updated".

  *Verify:* the provider-name search (see 9.1) finds nothing in the file, and a reader can tell from the architecture alone where Ansible runs and why VMs are not reachable from the provider network.

## 2. Reconnaissance (read-only)

- [ ] 2.1 **Owner:** on the host, record the facts that design D7 and D8 depend on:

  ```bash
  iptables -V
  ```

  ```bash
  nft --version
  ```

  ```bash
  nft list tables
  ```

  ```bash
  systemctl is-enabled nftables; head -3 /etc/nftables.conf
  ```

  ```bash
  sysctl net.ipv4.ip_forward net.bridge.bridge-nf-call-iptables
  ```

  ```bash
  pvesh get /cluster/sdn/vnets --output-format json
  ```

  ```bash
  pve-firewall status
  ```

  *Verify:* the results are written into design D7 under a dated "Observed on the host" note with no deployment values. The note covers the iptables variant, whether `destroy table` is supported, whether `nftables.service` is enabled, and that every VNet ID starts with `vn`. If `nftables.service` is enabled with `flush ruleset`, stop and decide with the owner before group 7.

## 3. Toolchain and project skeleton

- [ ] 3.1 **Owner writes:**
  - `ansible/requirements.txt` with an exact `ansible-core` version;
  - `ansible/requirements.yml` with an exact `ansible.posix` version;
  - `ansible/ansible.cfg`: inventory `inventory.local.yml`, collections path `./collections`, pipelining on, short `ControlPersist`.

  Then install with `uv tool install` at the pinned version, and the collection with `ansible-galaxy collection install -r requirements.yml -p collections`.

  *Verify:* `ansible --version` prints the pinned version, and `ansible-galaxy collection list -p collections` shows the pinned `ansible.posix`.
- [ ] 3.2 **Owner writes:**
  - `ansible/inventory.example.yml` with group `lab_hosts` and the host `<lab-host>`;
  - the local `ansible/inventory.local.yml` with the real overlay name;
  - a root `.gitignore` ignoring `ansible/inventory.local.yml`, `ansible/collections/` and `*.retry`;
  - `group_vars/lab_hosts.yml` with the generic variables from design D2;
  - an empty `site.yml` play for `lab_hosts`.

  *Verify:*
  - `ansible lab_hosts -m ping` succeeds over the overlay name;
  - `git status` does not list `inventory.local.yml` or `collections/`;
  - `git grep` finds the overlay name nowhere.
- [ ] 3.3 Write `ansible/README.md`: why this exists, installing the toolchain, creating the local inventory, the check-then-apply rhythm, and a roles table to be filled by later groups.

  *Verify:* following the README on the laptop from scratch reproduces 3.1–3.2.

## 4. Low-risk roles and adoption

- [ ] 4.1 **Owner writes:** `pve_repos` and `cloud_init_off` (design D4).

  *Verify:*
  - the check run's diff is reviewed: no change, or only normalisation of the deb822 file layout;
  - after the apply, `apt update` shows no `401` and no enterprise source;
  - `/etc/cloud/cloud-init.disabled` exists;
  - a second run reports `changed=0`.
- [ ] 4.2 **Owner writes:** `pve_base`: the required packages, `dnsmasq`'s default instance disabled, and the ARC cap with an initramfs handler that also sets the live value under `/sys/module/zfs/parameters/`.

  *Verify:*
  - `cat /sys/module/zfs/parameters/zfs_arc_max` shows the configured value;
  - `systemctl is-enabled dnsmasq` is `disabled`, while the SDN DHCP instances still serve a throwaway VM;
  - a second run reports `changed=0`.
- [ ] 4.3 **Owner writes:** `unattended`.

  *Verify:* `unattended-upgrades --dry-run --debug 2>&1 | grep -i 'allowed origins'` lists only security origins, and a second run reports `changed=0`.
- [ ] 4.4 **Owner writes:** `tailscale`: the vendor's repository with its signing key, the package, and `tailscaled` enabled, without running `tailscale up`.

  *Verify:* the host stays connected to the overlay throughout, `tailscale status` shows the same node, and a second run reports `changed=0`.
- [ ] 4.5 **Owner:** run the whole `site.yml` twice.

  *Verify:* the second run reports `changed=0` for every role so far. Fill in their rows in the README's roles table.

## 5. SSH lockdown

- [ ] 5.1 **Owner writes:** `sshd_lockdown`: the drop-in from runbook step 5 with `validate`, a reload handler that runs `sshd -t` first, and the owner's public key ensured present in root's `authorized_keys`, non-exclusively (design D5, D8).

  *Verify:*
  - the check diff shows no change to the existing drop-in;
  - `ssh -o PubkeyAuthentication=no root@<lab-host>` is refused without a password prompt;
  - the node's own key is still in `authorized_keys`;
  - a second run reports `changed=0`.
- [ ] 5.2 **Owner:** on a scratch branch, add an invalid directive to the drop-in template and run the role.

  *Verify:* the run fails at validation, the file on the host is unchanged, and a new SSH session still works. Discard the branch.

## 6. Host firewall with rollback

- [ ] 6.1 **Owner writes:** `pve_firewall`: templates for `cluster.fw` and `host.fw` matching runbook step 5, with `local_network` from `ansible_default_ipv4.address` and the node path from `ansible_hostname`. Add the five-step safeguard from design D8, armed only when a file changes and not in check mode, and a final assert that `pve-firewall status` is `enabled/running`.

  *Verify:*
  - the check diff against the hand-made files is empty, or only whitespace and ordering that the owner accepts;
  - after the apply, `pve-firewall localnet` shows only the host's address;
  - `atq` is empty after a successful run;
  - a second run reports `changed=0` and arms no rollback.
- [ ] 6.2 **Owner:** lockout test (design D9). On a scratch branch, change the template so that TCP 22 on `tailscale0` is not accepted, and run the role. Keep the out-of-band console open.

  *Verify:*
  - the run fails at the new-connection step;
  - within the rollback delay, `pve-firewall status` (seen on the console) shows the firewall stopped;
  - SSH over the overlay works again;
  - re-running the correct role restores `enabled/running` and leaves `atq` empty.

  Record the actual time to rollback in design D8. Discard the branch.
- [ ] 6.3 **Owner:** from outside the overlay network, repeat the runbook's external check (`nmap -Pn -p 22,8006 <lab-host-ip>`).

  *Verify:* both ports are `filtered` or `closed`, as before L1.

## 7. Forwarding filter

- [ ] 7.1 **Owner writes:** `fwd_filter`:
  - `/etc/lab/forward.nft` as in design D7, using `destroy table`, or the fallback idiom if 2.1 found it unsupported;
  - the `lab-forward.service` oneshot unit, enabled;
  - a handler that re-applies the file when it changes;
  - the VNet naming assert.

  *Verify:*
  - `nft list table inet lab_forward` shows the chain;
  - `nft list tables` still shows the tables recorded in 2.1;
  - the SDN SNAT rules are still present (`iptables -t nat -S | grep SNAT`);
  - a second run reports `changed=0`.
- [ ] 7.2 **Owner:** namespace test with a throwaway VM on `vntest` (design D9):
  - from netns `fwtest`, the connection to the VM times out, and the table's drop counter rises;
  - negative control: with the table deleted, the same connection succeeds. Then re-run the role;
  - the VM fetches a page from the internet;
  - a second throwaway VM on `vndev` connects to the first one across VNets;
  - repeat the first check with the test VM's NIC firewall on.

  Remove the namespace, the veth pair and both VMs.

  *Verify:* every check behaves as listed, and the results map to the `lab-network` "No inbound exposure of VMs" scenarios.
- [ ] 7.3 **Owner:** persistence. Reboot the host, then separately run `pve-firewall restart` and an SDN *Apply*.

  *Verify:* after each one, `nft list table inet lab_forward` shows the chain and the namespace check still times out. After the reboot, `systemctl show -p ActiveEnterTimestamp lab-forward pve-guests` shows the filter loaded first.
- [ ] 7.4 **Owner:** create a VNet named without the `vn` prefix in a scratch zone or in `lab` (no subnet needed), then run the play.

  *Verify:* the run fails and names the VNet. Delete the VNet and *Apply*, and the next run passes.

## 8. Drift test and documentation

- [ ] 8.1 **Owner:** drift test (design D9). Add an origin line to `50unattended-upgrades` by hand, then check, apply and check again.

  *Verify:* the first check reports the line, the apply removes it, and the last check reports `changed=0`.
- [ ] 8.2 Update `docs/runbooks/lab-host.md`:
  - a new "Automation" section after bootstrap step 5, with the roles that now apply steps 2, 4 (package only) and 5, and the manual list from the `lab-host` delta;
  - the "Known gap until L1" note becomes a short description of the forwarding filter (allowlist, own table, never `flush ruleset`) and its namespace test;
  - the step 3 note on zone isolation says that the `dev` zone is isolated in L2 and the others later;
  - the contents list is updated.

  *Verify:* the runbook has no provider names and no deployment values, and every role name matches `ansible/roles/`.
- [ ] 8.3 Update `providers/ovh/lab-host.md`:
  - the decisions table row on extra admin and container tools: kept, per design D4;
  - the IPv6 `<prefix>::1` tidying: no longer "left to L1", but a backlog item, with a short reason (network config is out of L1's scope).

  *Verify:* every slot heading is still present, and the date notes are unchanged except where the text changed.
- [ ] 8.4 Complete `ansible/README.md`: the roles table, the safeguards and how to recover from a fired rollback, and the forwarding test as a copyable block.

  *Verify:* every command in the README runs as written on the laptop or the host.

## 9. Integration checks

- [ ] 9.1 Run the neutrality and secrets search across `docs/`, `providers/` and `ansible/`:
  - provider names appear only under `providers/`;
  - no public IPv4 literal outside the documentation ranges, no hostname, tailnet name or node name of the deployment appears anywhere. Use the same patterns as the `lab-host-bootstrap` change, extended to `ansible/`.

  *Verify:* both searches find nothing that is not allowed.
- [ ] 9.2 **Owner:** a final `ansible-playbook site.yml --check --diff` from a fresh shell.

  *Verify:* `changed=0`, and `atq` on the host is empty.
- [ ] 9.3 Run `openspec validate lab-host-ansible --strict`.

  *Verify:* it passes.
- [ ] 9.4 **Owner:** read `ansible/README.md` and the runbook's Automation section top to bottom as a newcomer would.

  *Verify:* every role and safeguard can be explained without this change's design notes. Fix any gaps before archiving.
