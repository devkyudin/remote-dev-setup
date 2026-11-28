# Design

## Context

- The LAB host runs Proxmox VE 9 from the provider's template. The provider adapter's `install` slot records how the template differs from a stock install. Runbook step 2 describes the manual changes made on top of it: repositories, ARC cap, security-only unattended upgrades, cloud-init disabled, and `local-zfs`.
- VM networking is a Proxmox SDN Simple zone with the VNets `vndev` and `vntest`. Each VNet's SNAT is a `post-up iptables -t nat` line that SDN writes to `/etc/network/interfaces.d/sdn`.
- The host firewall is `pve-firewall` with its default iptables backend at datacenter and node level. Its input policy is DROP, the rules are in `/etc/pve/firewall/cluster.fw` and `/etc/pve/nodes/<node>/host.fw`, and the `local_network` alias is overridden with the host's own address. This backend does not filter forwarded traffic on the SDN path, which is the known gap that this change closes.
- The host is a tagged overlay node and is reached by its overlay name. SSH is key-only for `root`, and the web UI requires a second factor.
- No code exists in the repository yet, and there is no `.gitignore`.
- `lab-dev-vm` (L2) expects this change's Ansible project to hold its `dev_vm` role. Its design D7 names this change's forwarding filter as the fallback for dev zone isolation.

## Goals / Non-Goals

**Goals:**
- Meet the `config-management`, `lab-host` and `lab-network` deltas on the live host without recreating it.
- Leave a project layout that L2's `dev_vm` role and P1's prod inventory can join without restructuring.
- Keep every role small enough that the owner can read and explain each task before running it.

**Non-Goals:**
- Reusable roles published for other people (for example on Ansible Galaxy). The roles serve this repository's runbooks.
- Managing Proxmox objects through its API: SDN, storage, VMs, users and permissions.
- Testing roles in CI or with Molecule. Verification is on the live host, in check mode first.

## Decisions

### D1. Order: L1 directly after L0b-1, with safeguards instead of a recovery drill
- The roadmap put L0b-2 before L1 so that an Ansible mistake in the firewall would not be the first recovery ever done. Three things replace that ordering:
  - the out-of-band console and the rescue system were already verified in L0b-1 step 1, and the runbook documents `pve-firewall stop` from the console;
  - firewall changes roll back automatically (D8);
  - the forwarding filter does not touch input rules, so it cannot lock the owner out (D7).
- L0b-2 stays on the roadmap as deferred. Its rebuild exam later proves that the roles converge from a fresh template.

*Alternative:* keep L0b-2 first. Recovery would be practised before automating, but the next LAB value (L2) moves further away, and the owner accepted a reinstall as the worst case.

### D2. Project layout
```
ansible/
  README.md
  ansible.cfg              inventory = inventory.local.yml, collections path, SSH settings
  requirements.txt         ansible-core pin
  requirements.yml         collection pins (ansible.posix)
  inventory.example.yml    group lab_hosts with <lab-host>, committed
  inventory.local.yml      the real overlay name, ignored by git
  group_vars/lab_hosts.yml generic values: ARC size, rollback delay, owner key path
  site.yml                 the lab_hosts play, roles in order
  roles/
    pve_repos/  pve_base/  unattended/  cloud_init_off/  tailscale/
    sshd_lockdown/  pve_firewall/  fwd_filter/
```
- One play per host group. L2 adds a `dev_vms` group and its role. P1 adds a `prod_hosts` group that runs in check mode only.
- `.gitignore` at the repository root ignores `ansible/inventory.local.yml`, `ansible/collections/` and `*.retry`. Broader repository hygiene (gitleaks, secret scanning) stays in L3.

*Alternatives:*
- *A separate repository for infrastructure code:* cleaner access control later, but too early for a single owner, and it would split the runbooks from the code they describe.
- *Community roles (for example a generic SSH hardening role):* less code to write, but large roles hide the few settings this host needs, and the owner is learning the basics.

### D3. Toolchain on the laptop
- `ansible-core` is installed as a `uv` tool, at the version pinned in `ansible/requirements.txt`. The only collection is `ansible.posix`, for the `at` module. It is pinned in `requirements.yml` and installed into `ansible/collections/`, which git ignores.
- `ansible.cfg` turns on SSH pipelining and keeps `ControlPersist` short (D8 explains why that matters).

*Alternatives:*
- *Homebrew's `ansible`:* simple, but it is the full community bundle at whatever version brew ships, so it is not pinned.
- *pipx:* equivalent to `uv tool`. `uv` is chosen because one tool also covers Python versions.

### D4. Desired-state roles, no provider code
Each role states an end state and reaches it from any start.

| Role | End state | Template start (adapter) |
|---|---|---|
| `pve_repos` | `pve-no-subscription` enabled; every enterprise source absent or `Enabled: false` (deb822). Debian sources are left as the installer set them | enterprise commented out: no change, or a normalised file |
| `pve_base` | required packages present (`at`, `nftables`, `dnsmasq` with its default instance disabled); ARC cap in `/etc/modprobe.d/zfs.conf` and in the initramfs | ARC not capped before step 2 |
| `unattended` | `unattended-upgrades` installed; origins only `Debian-Security`; no automatic reboot | point releases also allowed |
| `cloud_init_off` | if cloud-init is installed, `/etc/cloud/cloud-init.disabled` exists | enabled |
| `tailscale` | the vendor's apt repository with its signing key, the package installed, `tailscaled` enabled. Joining stays manual | not installed |
| `sshd_lockdown` | `/etc/ssh/sshd_config.d/10-lockdown.conf` as in runbook step 5; the owner's public key in root's `authorized_keys` | password login possible |
| `pve_firewall` | `cluster.fw` and `host.fw` as in runbook step 5, with input policy DROP and `local_network` set to the host's address | firewall off |
| `fwd_filter` | D7 | none |

- The roles do **not** remove the template's extra admin and container tools. They are harmless, and removing packages a provider added can break its rescue tooling. This settles the open point in the adapter's decisions table.
- The roles do **not** upgrade packages beyond installing missing ones. Proxmox packages stay manual (runbook step 2).
- So the adapter only documents the starting point. It needs no Ansible variables, which answers the architecture's open question for Ansible. OpenTofu modules (L3) remain open.

*Alternative:* per-provider `group_vars` (for example "cloud-init present: yes"). This would only encode facts that the roles can discover on the host.

### D5. Connect as root with the owner's key; no separate admin user
- Ansible connects as `root` over the overlay network with the owner's existing key, as the owner does by hand.
- The roadmap item "users" means root's `authorized_keys` here. The owner's public key is ensured present, read from a path on the laptop (`~/.ssh/<key>.pub`, set in `group_vars`). The list is **not** managed exclusively, because Proxmox adds the node's own key and needs it.

*Alternative:* an admin user with `sudo`. Proxmox tooling and `root@pam` assume root, so a second privileged account adds a path without reducing privilege.

### D6. Deployment values come from facts and local files
- The node name for `host.fw` comes from `ansible_hostname`, and the public address for `local_network` from `ansible_default_ipv4.address`.
- The overlay name lives only in `inventory.local.yml`.
- The owner's public key is read from the laptop at run time and is not copied into the repository.
- Nothing in this change needs a secret, so SOPS is not introduced (L3).

### D7. Forwarding filter: an own nftables table, allowlist form
The rules live in `/etc/lab/forward.nft`:
```
destroy table inet lab_forward
table inet lab_forward {
  chain forward {
    type filter hook forward priority filter; policy accept;
    oifname "vn*" ct state established,related accept
    oifname "vn*" iifname "vn*" accept
    oifname "vn*" counter drop
  }
}
```
- **Why an own table:** in netfilter a drop in any base chain at a hook is final. So this table restricts forwarding whatever `pve-firewall` and SDN do, on either the nft or the legacy iptables variant. It never touches the input hook, so it cannot lock the owner out.
- **Why allowlist:** it closes every path into a VNet that is not a VNet, including ones that do not exist yet: the second network port, a tunnel for a second node, or the overlay interface if the host ever routes it. It also matches the spec's wording ("only replies to connections the VMs opened") and can be tested without a neighbour on the provider network (D9).
- **Host-originated traffic is unaffected.** Connections the host opens to VMs, such as L2's `ProxyJump`, pass the output hook, not forward.
- **Bridge netfilter.** `pve-firewall` enables bridge netfilter, so frames bridged inside a VNet, or through a VM's firewall bridge (`fwbr*`), also pass this hook. Within a VNet both interfaces match `vn*` and the frame is accepted. Firewall bridges do not match `oifname "vn*"`, so the chain leaves them alone. The tests in D9 include a VM with its NIC firewall on, because L2 D7 turns it on for the dev VM.
- **Loading.** A oneshot unit `lab-forward.service` runs `nft -f /etc/lab/forward.nft`. It has `Before=pve-guests.service` and `WantedBy=multi-user.target`, and it re-applies on every role run when the file changes. `destroy table` replaces only this table. The stock `nftables.service` is **not** used, because Debian's default `/etc/nftables.conf` starts with `flush ruleset`. That would also wipe the SDN SNAT rules and, on the nft variant, the Proxmox firewall's tables, leaving the host open without any visible error.
- **Naming convention as a checked contract.** The role reads the SDN VNets (`pvesh get /cluster/sdn/vnets --output-format json`) and fails if any VNet ID does not start with `vn`. VNet IDs are limited to 8 characters, and the runbook already uses the prefix.

*Alternatives:*
- *`pve-firewall` with the default backend:* it does not filter forwarded traffic on this path (L0b-1).
- *The Proxmox nftables backend with VNet forward rules:* visible in the web UI and probably the long-term home. But it is a tech preview in Proxmox VE 9, and switching to it replaces every host rule at once, which is the lockout risk D8 tries to keep small. Revisit when it leaves tech preview, together with zone isolation in L6/L8.
- *Denylist on the public bridge (`iifname "vmbr0" ... drop`):* it fails open for any new interface, and a namespace test cannot prove it, because the test traffic does not enter on `vmbr0`.
- *Forward policy drop with an accept for traffic from VNets:* it fails closed, which is attractive, but it also drops bridged frames through VM firewall bridges and breaks VMs in a way that is hard to diagnose.

### D8. Safeguards for access paths
- **SSH:** the drop-in is written with `validate: /usr/sbin/sshd -t -f %s`. A handler runs `sshd -t` on the full configuration before `systemctl reload ssh`. A failure leaves the old configuration running.
- **Host firewall:** the `pve_firewall` role runs these steps in order:
  1. only when a firewall file is about to change and not in check mode, schedule `pve-firewall stop` with `at now + <rollback_minutes> minutes` (default 5) and record the job number;
  2. write `cluster.fw` and `host.fw`, then run `pve-firewall compile` to catch syntax errors;
  3. wait until `pve-firewall` has loaded the new rules (it re-reads `/etc/pve` on its own) and `pve-firewall status` shows `enabled/running`;
  4. `meta: reset_connection`, then a trivial task over a **new** SSH connection;
  5. remove the `at` job.

  If step 4 fails, the play stops, the job fires, and the owner reconnects to fix the rule.
- **Why a new connection:** the firewall keeps established connections, and SSH multiplexing (`ControlPersist`) reuses one. Without the reset, a lockout would look like success. The spec's "open session hides a lockout" scenario tests this.
- **Why `stop` and not "restore the previous files":** stop is one command that works even when the previous files were the problem, or when this is the first run. The cost is a host without input rules until the next run. The management services still require keys and the second factor, and the provider's edge is not involved.

*Alternative:* keep firewall files manual and have Ansible only assert them. The owner rejected it, because a rebuild would again need hand steps.

### D9. Verification on the live host
- **Adoption (spec "Existing hosts are adopted"):** the first run is `ansible-playbook site.yml --check --diff`. The diff is expected to be only new things (`at`, `nftables`, `fwd_filter`, the `tailscale` repository file if it is laid out differently) and normalisation of files the owner wrote by hand. Every other diff is fixed in the role until it disappears.
- **Drift test:** change one managed setting by hand (an extra origin in `50unattended-upgrades`), then run check (it reports the line), apply (it restores the line) and check again (no changes).
- **Forwarding test, from a network namespace on the host:**
  ```
  netns fwtest:  veth peer, address 192.0.2.2/30 (documentation range)
  host side:     fwtest0, 192.0.2.1/30
  netns route:   10.42.90.0/24 via 192.0.2.1
  ```
  A throwaway VM on `vntest` listens on a TCP port:
  - from the namespace, the connection times out, and the table's drop counter rises;
  - **negative control:** with the table removed (`nft delete table inet lab_forward`), the same connection succeeds. This proves the test can fail. Then re-run the role;
  - the VM still reaches the internet, and a second throwaway VM on `vndev` reaches it across VNets;
  - repeat once with the test VM's NIC firewall on, to cover the `fwbr*` path.

  The veth pair is never attached to `vmbr0`, so no foreign MAC address reaches the provider network.
- **Persistence:** reboot the host, and separately run `pve-firewall restart` and an SDN *Apply*. After each one the table exists, and the namespace test still times out.
- **Lockout safeguard test:** on a deliberate branch, add a rule that drops SSH on `tailscale0` and run the role. It fails at step 4, the owner waits for the rollback, reconnects and re-runs with the correct rules. *Optional but recommended:* it is the only way to know the safeguard works before it is needed.

### D10. Documentation
- `ansible/README.md`: installing with `uv`, the local inventory, check then apply, what each role does in one line, and the safeguards.
- `docs/runbooks/lab-host.md`:
  - a new "Automation" section after the bootstrap steps: which steps the roles now apply, and the manual list from the `lab-host` delta;
  - the step 2 and step 5 texts stay as the manual path, which a learner reads first;
  - the "known gap until L1" note becomes a short description of the filter and its test.

  The runbook shows no Ansible code, only role names.
- `providers/ovh/lab-host.md`:
  - in the decisions table, "L1 decides what the host's package set should be" becomes the D4 decision;
  - the IPv6 address tidying moves to the roadmap backlog, outside L1.
- `docs/architecture.md`:
  - under Resolved, provider-specific Ansible code is not needed (D4);
  - in IaC Tooling, Ansible runs from the owner's laptop;
  - the known gap note is closed.
- `docs/roadmap.md`:
  - L1 row: `proposed`, change `lab-host-ansible`, depends on L0b-1;
  - L0b-2 and P0: status `deferred`, a new status in the legend;
  - the WIP rule: deferred changes do not count;
  - Current Parallelism rewritten;
  - "Last updated" bumped.

## Risks / Trade-offs

- [A role normalises a hand-written file in a way that changes behavior] → The adoption check shows every diff before anything is applied, and roles are applied one at a time on the first run (Migration Plan).
- [Rollback leaves the host without input rules] → Short window, keys and the second factor still required, and the next run re-enables the firewall. The play's final task asserts `enabled/running`, so a successful run never ends with the firewall off.
- [`pve-firewall` takes longer than expected to load new rules, so step 4 runs against the old rules] → Step 3 waits until the compiled rules match the files before testing. The rollback delay leaves margin.
- [The forwarding filter breaks VM egress] → The namespace test and the egress check run immediately after the first apply. Removing the table is one command from SSH or the console.
- [A VNet is created without the `vn` prefix and stays unfiltered] → The role fails on the next run and names it (D7). The runbook's SDN walkthrough already uses the prefix.
- [`destroy table` is not supported by the host's `nft` version] → Fall back to the `add table` + `delete table` idiom, which every version supports. The reconnaissance task records the version.
- [Ansible or `ansible.posix` changes behavior between versions] → Both are pinned (D3), and upgrades are a deliberate commit followed by a check run.
- [Convergence from a fresh template is untested until L0b-2] → The roles state end states rather than steps. The adapter records the starting point, and the drift test exercises the path from a wrong state.

## Migration Plan

The host already exists and is only adopted, so nothing is recreated.
- **Session 1:**
  - read-only reconnaissance on the host;
  - toolchain on the laptop;
  - project skeleton and inventory;
  - low-risk roles (`pve_repos`, `pve_base`, `unattended`, `cloud_init_off`, `tailscale`): check, review the diff, apply one by one, then run the whole play twice.
- **Session 2:**
  - `sshd_lockdown`;
  - `pve_firewall` with the safeguard and its lockout test;
  - `fwd_filter` with the namespace, egress, cross-VNet and persistence tests.
- **Session 3, if needed:** documentation, the drift test, integration checks and the owner's read-through.
- **Rollback:**
  - for `fwd_filter`: disable `lab-forward.service`, delete the table and remove `/etc/lab/forward.nft`;
  - for every other role: the adoption check made the end state equal to the hand-made state, so stop running Ansible and leave the host as it is;
  - revert the repository commits.

## Open Questions

- The ARC size (8 GiB) is revisited once real workloads exist (runbook step 2). It is a variable in `group_vars`, so changing it does not change the design.
- The rollback delay (5 minutes) may need tuning after the lockout test.
