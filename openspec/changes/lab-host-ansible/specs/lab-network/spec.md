# Spec Delta

## MODIFIED Requirements

### Requirement: No inbound exposure of VMs
LAB VMs SHALL NOT be reachable from the internet. The host SHALL NOT forward any port from its public address to a VM. Inbound access to VMs goes only through the overlay network. The host SHALL forward a new connection to a VM only when it arrives from a LAB VNet. Replies to connections that VMs opened SHALL still pass. This SHALL hold for every host interface and every VNet, including ones added later.

#### Scenario: Port scan of the public address
- **WHEN** the host's public address is scanned from the internet
- **THEN** no port leads to a VM

#### Scenario: Neighbour on the provider network routes into a VNet
- **WHEN** a machine on the provider's network segment sends traffic for a VNet subnet to the host
- **THEN** the host forwards to VMs only replies to connections the VMs opened

#### Scenario: New connection from an interface that is not a VNet
- **WHEN** a new connection to a VM arrives at the host on any interface other than a LAB VNet, such as a second network port or a tunnel
- **THEN** the host does not forward it

#### Scenario: VM reaches the internet
- **WHEN** a VM opens a connection to the internet
- **THEN** the connection works, and its replies reach the VM

#### Scenario: Traffic between VNets before zone isolation
- **WHEN** a VM on one LAB VNet opens a connection to a VM on another LAB VNet, and no zone isolation applies to either zone
- **THEN** the host forwards it, as the zone isolation status in the documentation states

#### Scenario: A VNet is added later
- **WHEN** a new LAB VNet is created
- **THEN** the forwarding restriction covers it without a change to the restriction, or the next configuration run fails and names the VNet

#### Scenario: Host reboots or its firewall reloads
- **WHEN** the host reboots, or its firewall or network configuration is reloaded
- **THEN** the forwarding restriction is in effect before any VM starts, and VM egress through NAT still works
