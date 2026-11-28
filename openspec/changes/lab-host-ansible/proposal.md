# Proposal

## Why

L0b-1 installed and locked down the LAB host by hand, so its configuration now exists only on the host and in the runbook. Rebuilding it means replaying the runbook step by step, and a setting changed by mistake goes unnoticed. L1 moves that configuration into code that the owner runs from the laptop. It also closes the one known security gap: forwarded traffic from the public bridge into VNets is not filtered yet. L2 cannot place its dev VM on LAB until that gap is closed.

Exploration changed the order of the LAB ladder. L0b-2 (`lab-host-recovery`) and P0 (`prod-offsite-backups`) are deferred, and L1 now depends on L0b-1 only:

- The roadmap put L0b-2 first so that recovery would be practised before automating the firewall. The way back after a lockout is already verified: L0b-1 step 1 tested the out-of-band console and the rescue system. This change also adds automatic rollback around every firewall change. If the host breaks badly, the fallback is to reinstall it, and with L1 a reinstall is short.
- P0 is deferred at the owner's decision. Its risk to production data stays as described in its proposal.

## What Changes

- **An Ansible project in the repository** (`ansible/`), run from the owner's laptop over the overlay network. The Ansible version and the collections it uses are pinned. Real host names stay in a local inventory that git ignores, and the repository holds only an example with placeholders.
- **Roles that describe the host's desired state** for everything L0b-1 configured by hand at OS level:
  - Proxmox package repositories;
  - the ZFS ARC cap;
  - security-only unattended upgrades;
  - cloud-init disabled;
  - the overlay network client package;
  - SSH lockdown;
  - the Proxmox host firewall, including the `local_network` override.

  The roles converge from any starting point, whether a stock install or a provider template, so the repository gets no provider-specific code.
- **Adoption, not recreation.** The first run against the live host is a check run with a diff. Every difference is either intended or fixed in the role before anything is applied. After the apply, a second run reports no changes.
- **Forwarding filter (new behavior).** A new connection into a VNet is accepted only if it comes from a VNet. Replies to connections that VMs opened still pass, and traffic between VNets stays routed until zone isolation. The filter lives in its own nftables table, so it does not depend on the Proxmox firewall's backend and cannot affect the host's input rules.
- **Safeguards for access paths.** An SSH configuration change is validated before it takes effect. A host firewall change arms an automatic rollback. The rollback is cancelled only when a fresh connection to the host succeeds after the change.
- **Verification:**
  - a drift test: change a managed setting by hand, see the check run report it, and see the apply restore it;
  - a forwarding test from a network namespace on the host, with a negative control.
- **Documentation:**
  - `ansible/README.md`: installing the toolchain, running check and apply, and how the safeguards work;
  - `docs/runbooks/lab-host.md`: a section that says which bootstrap settings Ansible now applies and which steps stay manual. The "known gap until L1" note becomes the description of the filter;
  - `providers/ovh/lab-host.md`: L1's decision on the template's extra packages, and the IPv6 address tidying moved to the backlog;
  - `docs/architecture.md`: provider-specific Ansible code resolved as "none needed", Ansible runs from the owner's laptop, and the forwarding gap closed;
  - `docs/roadmap.md`: L1 status and dependency, L0b-2 and P0 marked deferred, and the WIP rule updated so that deferred changes do not count.

Out of scope:
- `/etc/network/interfaces`, including moving the host's IPv6 address, because a mistake there cuts off the host;
- SDN zones, VNets and subnets, and the `local-zfs` storage. They belong to the "what exists" layer (OpenTofu, L3 or later) and stay manual and documented;
- second-factor enrollment and joining the overlay network, which are one-time steps with a secret;
- Proxmox package upgrades, which stay manual by design (runbook step 2);
- a rebuild exam on a reinstalled host (L0b-2);
- SOPS and secrets in the repository (L3). This change needs no secrets;
- isolation between zones (L2 for `dev`, later steps for the others);
- an `ansible-lint` or gitleaks CI setup (L3 repository hygiene).

## Capabilities

### New Capabilities
- `config-management`: how hosts are configured from the repository. It covers runs from the owner's control seat only, desired-state and idempotent roles, check-mode adoption of hand-configured hosts, no deployment values or secrets in the repository, safeguards for changes to access paths, and a pinned toolchain. P1 reuses it for the prod host.

### Modified Capabilities
- `lab-host`: adds a requirement that the host's OS-level configuration is applied from the repository, with the remaining manual steps listed.
- `lab-network`: "No inbound exposure of VMs" now requires the forwarding filter as enforced behavior. New connections into a VNet are accepted only from a VNet. The requirement also covers every interface, not only the public bridge, and every VNet created later.

## Impact

- **LAB host:** a new nftables table and the systemd unit that loads it, the `at` package for the firewall rollback, and small corrections where the check run finds drift. No reboot is required, except to apply the ARC cap from the initramfs if it differs.
- **Laptop:** `ansible-core` and its collections, installed with `uv`.
- **Repository:** the first code in the project (`ansible/`), a minimal `.gitignore`, documentation and specs. While learning, the owner writes the roles, and agents explain and review them.
- **Order and WIP:** active changes become `lab-host-ansible` and `lab-dev-vm`. `prod-offsite-backups` stays in `openspec/changes/` but is deferred and does not count against the limit. `lab-dev-vm` can start once this change is done.
- **Secrets:** none. The host's public address and node name come from Ansible facts at run time. The owner's public SSH key is read from the laptop.
- **Accepted risks:**
  - between the firewall rollback and the next fixed run, the host has no input firewall. The rollback window is short, the management services still need keys and the second factor, and the next run re-enables the firewall;
  - convergence from a fresh template is shown by design and by the drift test, not by a reinstall. L0b-2's rebuild exam proves it later;
  - the forwarding filter relies on the VNet naming convention (`vn` prefix). A configuration run fails if a VNet breaks it.
