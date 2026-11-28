# Spec Delta

## Purpose

Defines how hosts are configured from the repository: who runs the configuration and from where, how a run behaves on a host that already exists, what the repository may and may not contain, and how changes to access paths are kept from locking the owner out.

## ADDED Requirements

### Requirement: Configuration runs only from the owner's control seat
Host configuration SHALL be applied only from the owner's own machine, reaching the host over the overlay network. It SHALL NOT be applied from public CI logs or from any machine an agent works on. Agents may write and review configuration code through pull requests, but SHALL NOT run it against a host.

#### Scenario: Owner applies a change
- **WHEN** the owner runs the configuration from the laptop
- **THEN** it reaches the host by its overlay name and uses the owner's own SSH key

#### Scenario: Agent proposes a change
- **WHEN** an agent changes configuration code
- **THEN** the change arrives as a pull request, and it reaches a host only when the owner runs it after merging

#### Scenario: Public CI
- **WHEN** a workflow runs in the repository's public CI
- **THEN** it does not connect to any host and does not print the result of a configuration run against a host

### Requirement: Configuration describes desired state
A configuration run SHALL bring each managed setting to its described state, whatever state the host started from: a stock install, a provider template, or a host configured by hand. A run against a host already in that state SHALL report no changes.

#### Scenario: Second run
- **WHEN** a configuration run is repeated against the same host without other changes in between
- **THEN** it reports no changes

#### Scenario: Host installed from a provider template
- **WHEN** the host was installed from a provider's template that differs from a stock install in a managed setting
- **THEN** the run brings that setting to the described state without provider-specific code in the repository

### Requirement: Existing hosts are adopted before they are changed
Before the first apply against a host that was configured by hand, a check run SHALL show every difference between the host and the described state without changing anything. Each difference SHALL be either intended or fixed in the configuration before the apply.

#### Scenario: First run against a hand-configured host
- **WHEN** configuration is about to be applied to a host for the first time
- **THEN** a check run with a diff is reviewed first, and the host is unchanged by it

#### Scenario: Setting changed by hand later
- **WHEN** someone changes a managed setting on the host by hand
- **THEN** the next check run reports the difference, and the next apply restores the described state

### Requirement: No deployment values or secrets in the repository
The repository SHALL hold no real host names, addresses or secrets of any deployment, including in inventories and variables. Deployment-specific values SHALL be discovered from the host at run time, or read from files on the owner's machine that are not committed.

#### Scenario: Reader clones the repository
- **WHEN** someone reads the configuration code and its example inventory
- **THEN** they find only placeholders, and they can run it against their own host by supplying their own local inventory

#### Scenario: Setting needs the host's public address
- **WHEN** a managed setting needs the host's own public address or node name
- **THEN** the value comes from the host during the run and is never written to the repository

### Requirement: SSH configuration changes are validated before they take effect
A change to the SSH server's configuration SHALL be checked for validity before the server uses it. An invalid configuration SHALL NOT be applied.

#### Scenario: Broken SSH configuration
- **WHEN** a change would produce an SSH configuration that the server rejects
- **THEN** the run fails, the previous configuration stays in effect, and SSH keeps working

### Requirement: Firewall changes roll back unless access is confirmed
A change to a host's input firewall SHALL arm an automatic rollback before it takes effect. The rollback SHALL be cancelled only after a new connection to the host succeeds with the changed rules. Otherwise it fires within a few minutes, so the owner can reach the host again.

#### Scenario: Firewall change locks the owner out
- **WHEN** a firewall change blocks new SSH connections over the overlay network
- **THEN** the rollback fires within the documented time, and the owner can connect again and correct the rule

#### Scenario: Firewall change keeps access
- **WHEN** a firewall change keeps SSH over the overlay network working
- **THEN** a new connection succeeds, the rollback is cancelled, and the run reports the firewall as enabled

#### Scenario: Open session hides a lockout
- **WHEN** the run's own SSH session stays open through a firewall change because the firewall keeps established connections
- **THEN** that session does not count as confirmation; only a new connection does

### Requirement: Toolchain versions are pinned
The version of the configuration tool and of every collection it uses SHALL be pinned in the repository, so that runs from different machines or at different times use the same versions.

#### Scenario: Owner sets up a new laptop
- **WHEN** the owner installs the toolchain on another machine by following the documentation
- **THEN** the installed versions match the pinned ones
