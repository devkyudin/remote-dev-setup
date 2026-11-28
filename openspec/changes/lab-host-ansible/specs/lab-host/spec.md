# Spec Delta

## ADDED Requirements

### Requirement: Host configuration is applied from the repository
The LAB host's OS-level configuration SHALL be applied from the repository. This covers the hypervisor package repositories, the ZFS ARC cap, security-only unattended upgrades, cloud-init being disabled, the overlay client package, SSH lockdown, the host firewall and the VM forwarding filter. The generic runbook SHALL list every setting that stays manual.

#### Scenario: Reader asks what is automated
- **WHEN** a reader wants to know which bootstrap settings are applied by code and which by hand
- **THEN** the runbook lists the settings that stay manual (second-factor enrollment, joining the overlay network, the network interfaces, SDN and VM storage), and says that code applies everything else from its bootstrap steps

#### Scenario: Host is reinstalled
- **WHEN** the host is reinstalled from scratch
- **THEN** after the manual steps the runbook lists, one configuration run brings it to the same OS-level configuration as before

#### Scenario: Proxmox packages need an upgrade
- **WHEN** a new Proxmox VE version or kernel is available
- **THEN** the configuration run does not install it, and the owner upgrades by hand while watching, as the runbook describes
