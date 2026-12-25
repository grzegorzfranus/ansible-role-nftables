# Ansible Role: NFTables

|Source|Version|CI|License|
|------|-------|--|-------|
|[![Source Code](https://img.shields.io/badge/source-github-blue.svg)](https://github.com/grzegorzfranus/ansible-role-nftables)|[![Version](https://img.shields.io/github/v/release/grzegorzfranus/ansible-role-nftables)](https://github.com/grzegorzfranus/ansible-role-nftables/releases)|[![CI](https://github.com/grzegorzfranus/ansible-role-nftables/actions/workflows/ci.yml/badge.svg)](https://github.com/grzegorzfranus/ansible-role-nftables/actions/workflows/ci.yml)|[![Repository License](https://img.shields.io/badge/license-apache2.0-brightgreen.svg)](LICENSE)|

This Ansible role installs, configures, hardens, and manages NFTables, the modern Linux kernel packet classification framework. It provides a modular, enterprise-grade firewall solution featuring stateful connection tracking, rate-limited logging, anti-spoofing bogon filtering, cluster interconnect policies, user-defined rules, NAT / port forwarding, and automatic conflict mitigation.

## ✨ Features

- 🛡️ **Modular Rule Architecture**: Divides firewall rules into distinct, sequentially loaded configuration files (`00-base` through `40-nat`)
- 🔒 **Stateful Connection Tracking**: Automatic handling of `ct state established,related` with configurable default accept/drop/reject policies
- 🚫 **Anti-Spoofing & Reserved Range Filtering**: Built-in, customizable blocking of IETF/IANA reserved and bogon address spaces on external interfaces
- 👥 **Cluster Interconnect Support**: Dedicated rules for trusted node-to-node communication across distributed cluster systems
- 🔀 **Integrated NAT & Port Forwarding**: Native DNAT (prerouting) and SNAT / Masquerading (postrouting) support
- 📝 **Rate-Limited Logging & Logrotate**: Drop-packet logging with configurable burst/rate limits and automated log rotation
- 🛟 **Automatic Rollback**: Restores the previous ruleset when Ansible cannot open a new connection after a change
- 🔑 **Management Access Rule**: Optional SSH rule that is evaluated before all other custom rules
- 🛑 **Conflict Service Mitigation**: Automatically detects, stops, and disables conflicting firewall daemons (`firewalld`, `iptables`, `ip6tables`, `ufw`, `netfilter-persistent`)
- 🧪 **Molecule Tested**: Multi-distribution testing across Ubuntu 26.04/24.04, Debian 13/12, Rocky Linux 10/9, and Amazon Linux 2023
- 🔄 **Idempotent & Safe Execution**: Validates every rule file and the complete ruleset via `nft -c -f` before loading it

## 🎯 Architecture

The role structures firewall rules into a modular hierarchy inside `/etc/nftables/`. The main configuration file (`/etc/nftables.conf`, or `/etc/sysconfig/nftables.conf` on EL and Amazon Linux) includes these files in strict lexicographical order:

```mermaid
flowchart TD
    A["00-base.rules<br>Base tables (inet filter), chains (input, forward, output),<br>connection tracking, loopback, ICMP/Ping limits,<br>management access, drop logging"] --> B["10-firewall.rules<br>Malformed packet and scan protection &<br>reserved subnet anti-spoofing filters"]
    B --> C["20-cluster.rules<br>Trusted node-to-node communication<br>for multi-host cluster environments"]
    C --> D["30-user-defined.rules<br>Custom user-defined rules for input,<br>forwarding, and outbound traffic"]
    D --> E["40-nat.rules<br>NAT tables (ip nat, or inet nftables_nat in<br>docker-aware mode) with DNAT prerouting,<br>output redirection, and SNAT / Masquerade postrouting"]
```

### Modular Rule Evaluation Sequence

1. **`00-base.rules`**: Establishes the `inet filter` table, sets base chain policies (`drop`/`accept`), allows `established,related` traffic, permits loopback traffic, limits ICMP/ping, holds the management access and DHCPv6 rules, and configures rate-limited drop logging.
2. **`10-firewall.rules`**: Drops malformed packets and scans before any rule for new connections can accept them, and blocks reserved/bogon IPv4 subnets that no cluster or user-defined rule accepted.
3. **`20-cluster.rules`**: Permits bidirectional traffic among explicitly configured cluster node IPs on defined service ports.
4. **`30-user-defined.rules`**: Evaluates custom firewall rules defined by administrators for input, forward, and output chains.
5. **`40-nat.rules`**: Defines the NAT table (`ip nat` by default, or `inet nftables_nat` when [Docker-Aware Mode](#docker-aware-mode) is enabled) for destination NAT (prerouting / port forwarding), output NAT / redirection for local traffic, and source NAT / masquerading (postrouting).

## 🧱 Table & Chain Coverage

The role configures standard Netfilter families, tables, base chains, and user-defined chains:

| Family | Table | Chain | Type / Hook / Priority | Purpose |
| --- | --- | --- | --- | --- |
| `inet` | `filter` | `input` | `filter` / `input` / `0` | Base incoming traffic filtering, loopback, conntrack, ICMP/ICMPv6, jump rules, drop logging |
| `inet` | `filter` | `forward` | `filter` / `forward` / `0` | Base forwarded traffic filtering, docker bridge pass-through, jump rules, drop logging |
| `inet` | `filter` | `output` | `filter` / `output` / `0` | Base outgoing traffic filtering, loopback, conntrack, ICMP/ICMPv6, jump rules, drop logging |
| `inet` | `filter` | `existing` | user-defined | Connection tracking stateful rules (`ct state { established, related } accept`) |
| `inet` | `filter` | `security_protection` | user-defined | Malformed packet drops and TCP invalid flag validation, evaluated before the accept rules |
| `inet` | `filter` | `reserved_ranges` | user-defined | Reserved and bogon source ranges, evaluated after the accept rules |
| `inet` | `filter` | `cluster_input` | user-defined | Whitelisted ingress traffic from trusted cluster node IPs |
| `inet` | `filter` | `cluster_output` | user-defined | Whitelisted egress traffic to trusted cluster node IPs |
| `inet` | `filter` | `user_defined_input` | user-defined | Custom administrator ingress rules |
| `inet` | `filter` | `user_defined_forward` | user-defined | Custom administrator transit/forwarding rules |
| `inet` | `filter` | `user_defined_output` | user-defined | Custom administrator egress rules |
| `ip` | `nat` | `prerouting` | `nat` / `prerouting` / `-100` | Standard IPv4 destination NAT (DNAT) and port forwarding / redirection |
| `ip` | `nat` | `output` | `nat` / `output` / `-100` | Standard IPv4 destination NAT (DNAT) and local traffic redirection |
| `ip` | `nat` | `postrouting` | `nat` / `postrouting` / `100` | Standard IPv4 source NAT (SNAT) and interface masquerading |
| `inet` | `nftables_nat` | `prerouting` | `nat` / `prerouting` / `-100` | Docker-aware destination NAT (DNAT) and port forwarding / redirection |
| `inet` | `nftables_nat` | `output` | `nat` / `output` / `-100` | Docker-aware destination NAT (DNAT) and local traffic redirection |
| `inet` | `nftables_nat` | `postrouting` | `nat` / `postrouting` / `100` | Docker-aware source NAT (SNAT) and interface masquerading |

### Non-Goals

The following features and Netfilter components are explicitly out of scope:

- **IPv6 NAT**: The role intentionally restricts NAT tables and rules to IPv4 via strict input assertions.
- **NAT Input Hook**: Ingress NAT filtering (`type nat hook input`) is not managed.
- **Mangle & Raw Table Equivalents**: Packet alteration hooks (raw at priority `-300`, mangle at priority `-150`, or `type route hook output`).
- **Netdev Family**: Ingress filtering (`family netdev hook ingress`).
- **ARP Family**: Layer 2 ARP filtering (`family arp`).
- **Named Sets, Maps, and Flowtables**: Custom named sets, dictionaries, verdict maps, and flowtables.
- **Conntrack Helpers & Timeouts**: `ct timeout` and `ct helper` policy objects.
- **Named Quotas & Limits**: Standalone named quota and limit objects (inlined limits on individual rules are supported).

## 📋 Requirements

- **Ansible**: 2.15 or higher
- **Python**: 3.9 or higher on target hosts
- **Privileges**: sudo/root access on target hosts

### Supported operating systems

List of officially supported operating systems for this role:

| OS Family | Version | Status |
|-----------|---------|---------|
| Ubuntu | 26.04 (Resolute) | ![✓](https://img.shields.io/badge/✓-brightgreen.svg) |
| Ubuntu | 24.04 (Noble) | ![✓](https://img.shields.io/badge/✓-brightgreen.svg) |
| Debian | 13 (Trixie)   | ![✓](https://img.shields.io/badge/✓-brightgreen.svg) |
| Debian | 12 (Bookworm) | ![✓](https://img.shields.io/badge/✓-brightgreen.svg) |
| EL (RHEL, Rocky, Alma) | 10 | ![✓](https://img.shields.io/badge/✓-brightgreen.svg) |
| EL (RHEL, Rocky, Alma) | 9 | ![✓](https://img.shields.io/badge/✓-brightgreen.svg) |
| Amazon Linux | 2023 | ![✓](https://img.shields.io/badge/✓-brightgreen.svg) |

> [!IMPORTANT]
> The role stops on releases older than the supported ones, for example Ubuntu 22.04, Debian 11, EL 8 or Amazon Linux 2. Upgrade the host first, or stay on version 3.x of the role.

### Setup module

The role relies on facts gathered by Ansible on the remote host (`ansible_facts['os_family']`, `ansible_facts['distribution']`). If you disable the Setup module in your playbook, the role will not function properly.

### Root access

This role requires root privileges to install packages, configure kernel firewall tables, and manage systemd services. Ensure `become: true` is configured at the play or role level.

## 🚀 Quick Start

### 1. Basic Firewall Setup

```yaml
---
- name: Configure NFTables Firewall
  hosts: all
  become: true
  roles:
    - role: grzegorzfranus.nftables
      vars:
        nftables_service_enabled: true
        nftables_configure_logrotate: true
        nftables_input_default_policy: "drop"
        nftables_forward_default_policy: "drop"
        nftables_output_default_policy: "accept"
        nftables_user_defined_input_enabled: true
        nftables_user_defined_input_rules:
          - protocol: "tcp"
            port: "22"
            action: "accept"
            comment: "Allow SSH management"
```

### 2. Run the playbook

```bash
ansible-playbook -i inventory firewall-setup.yml
```

## ⚙️ Configuration

### Default Configuration

The role comes with secure, production-ready defaults:

```yaml
nftables_service_enabled: true
nftables_configure_logrotate: true
nftables_configure_security_rules: false
nftables_docker_aware: false
nftables_docker_aware_bridge_interfaces:
  - "docker0"
nftables_reboot_required: false
nftables_reboot_enabled: true
nftables_management_access_enabled: false
nftables_rollback_enabled: true

nftables_input_default_policy: "drop"
nftables_forward_default_policy: "drop"
nftables_output_default_policy: "drop"

nftables_log_input_dropped: true
nftables_log_forward_dropped: true
nftables_log_output_dropped: true
```

> [!WARNING]
> The defaults accept no new connection, not even SSH, and block outgoing DNS, HTTP and NTP. Enable [management access](#9-management-access--rollback) or add your own rules before the first run. If you forget, the automatic rollback restores the previous state and the role fails.

### Safe Ruleset Changes

The role changes the ruleset in these steps:

1. Saves the current files and the loaded tables of the role.
2. Deploys the new files and validates each of them, then the complete ruleset.
3. Starts a timer on the host and loads the ruleset.
4. Closes its connection and opens a new one. If this works, the timer is stopped and the change is kept. Each host is confirmed on its own.
5. If no new connection is possible within `nftables_rollback_timeout` seconds, the host restores the previous files and tables on its own, and the role fails with an explanation.

A failure in any earlier step restores the previous files as well. The role also loads the ruleset again when the kernel does not hold it, or when an interrupted run left files that were never loaded.

The rollback restores the tables of the role. In the default mode a ruleset change flushes **all** tables, so tables of other software (Docker, Fail2ban, Tailscale) are not restored; use [Docker-aware mode](#docker-aware-mode) on such hosts.

### Docker-Aware Mode

When running on a host with Docker installed, standard firewall reloads can break container networking because `flush ruleset` wipes Docker's iptables-nft translation rules (in kernel tables `ip filter` and `ip nat`).

To resolve this, enable Docker-aware mode:

```yaml
nftables_docker_aware: true
nftables_docker_aware_bridge_interfaces:
  - "docker0"
```

#### What Docker-Aware Mode Changes

1. **Scoped Table Flush**: In the ruleset templates, replaces global `flush ruleset` with scoped table replacement (`table inet filter` declare/delete/define), ensuring the configuration itself only replaces the role's own filter table rather than wiping the entire ruleset.
2. **Dedicated NAT Table**: Relocates the role's NAT rules from `table ip nat` to a dedicated `table inet nftables_nat`. This prevents collision with Docker's native NAT chains (`DOCKER`, `POSTROUTING`).
3. **Container Egress Forwarding**: Automatically allows outbound container traffic from specified container interfaces (examples `docker0`, `cni0`, `flannel.1`) configured in `nftables_docker_aware_bridge_interfaces` (`iifname "docker0" accept`) in the `forward` chain. Return traffic is automatically permitted via existing connection tracking (`ct state established,related`). When `nftables_user_defined_forward_enabled` is `true`, the `user_defined_forward` chain is evaluated **before** these bridge accepts, so a user-defined forward rule can deny selected container traffic; packets that match no user rule fall through to the bridge accepts.

```yaml
nftables_user_defined_forward_enabled: true
nftables_user_defined_forward_rules:
  - in_interface: "docker0"
    out_interface: "wg0"
    protocol: "tcp"
    port: 2202
    state: "new"
    action: "drop"
    comment: "Deny SSH from containers to the WireGuard mesh"
```
4. **Systemd Drop-In for Foreign Table Preservation**: Deploys a systemd drop-in override (`10-preserve-foreign-tables.conf`) to prevent vendor unit commands from flushing foreign tables:
   - On Debian/Ubuntu, overrides vendor `ExecStop=/usr/sbin/nft flush ruleset` with `ExecStop=-/usr/sbin/nft delete table inet filter` (and `table inet nftables_nat` when NAT is enabled).
   - On RHEL/Rocky Linux, overrides vendor `ExecReload=/sbin/nft 'flush ruleset; include "/etc/sysconfig/nftables.conf";'` with `ExecReload=/usr/sbin/nft -f /etc/sysconfig/nftables.conf`, and overrides vendor `ExecStop=/sbin/nft flush ruleset` with scoped table deletion.
   - The role reloads the service instead of restarting it on configuration changes. With the drop-in in place, `systemctl restart nftables` and `systemctl stop nftables` then only remove the role's own tables, preserving foreign tables created by Docker, K3s, or other container engines.

#### Published Ports Consequence (Inbound Container Access)

Because the forward chain policy defaults to `drop`, **inbound traffic to published container ports is not automatically accepted**. Allow all published ports with one switch:

```yaml
nftables_forward_accept_dnat: true
```

User-defined forward rules are evaluated first, so they can still deny selected traffic. To allow only selected ports, leave the switch off and use `nftables_user_defined_forward_rules`. The rule sees the packet after the translation, so `port` is the port of the container:

```yaml
nftables_user_defined_forward_enabled: true
nftables_user_defined_forward_rules:
  - protocol: "tcp"
    port: "80,443"
    action: "accept"
    comment: "Allow inbound HTTP/HTTPS to published containers"
```

#### Migration Notes

- **Legacy → Docker-Aware**: When switching from legacy to Docker-aware mode, the final legacy run already flushed existing tables. After setting `nftables_docker_aware: true` and applying the role, restart the Docker daemon once (`sudo systemctl restart docker`) to recreate Docker's iptables rules if needed. The role removes its old NAT chains from `table ip nat`; chains of other software stay.
- **Docker-Aware → Legacy**: Switching back to legacy mode will issue a `flush ruleset` on next run, removing Docker's rules until the Docker daemon is restarted.
- **Forward rule order**: The `user_defined_forward` chain is evaluated before the Docker-aware bridge accepts. A user-defined forward rule that also matches traffic from a bridge interface (for example a broad `drop` by destination) now applies to container traffic too; scope such rules with `in_interface` if containers must stay unaffected.

## 📊 Variables

### 1. General Settings

| Variable | Description | Default |
|----------|-------------|---------|
| `nftables_state` | `present` manages the firewall, `absent` stops it and removes the managed files (see [Uninstall](#uninstall)) | `"present"` |
| `nftables_service_enabled` | Enable/disable NFTables service on boot. When `false`, rules are deployed and validated, but the service is stopped and nothing is loaded | `true` |
| `nftables_configure_logrotate` | Enable/disable logrotate configuration for NFTables logs | `true` |
| `nftables_backup_enabled` | Enable/disable keeping a timestamped backup before a file is overwritten | `true` |
| `nftables_configure_security_rules` | Enable/disable additional security protection rules | `false` |
| `nftables_docker_aware` | Enable Docker-aware firewall mode to preserve foreign tables (Docker, K3s) across reload/stop/restart and isolate NAT | `false` |
| `nftables_ipv6_enabled` | Enable or disable IPv6 support. When false, emits a blanket `meta nfproto ipv6 drop` in all three base chains and omits the ICMPv6/MLD rules; when true, IPv6 addresses are additionally accepted in rule lists | `false` |
| `nftables_dhcpv6_client_enabled` | Allow DHCPv6 client traffic. Requires `nftables_ipv6_enabled` | `false` |
| `nftables_docker_aware_bridge_interfaces` | List of container interfaces (examples `docker0`, `cni0`, `flannel.1`) allowed for container egress forwarding in Docker-aware mode | `["docker0"]` |
| `nftables_reboot_required` | Whether the system needs a reboot at the end of the role. Applies to every run while it is `true` | `false` |
| `nftables_reboot_enabled` | Reboot automatically when `nftables_reboot_required` is `true`. When `false`, the role ends with a message that a reboot is recommended | `true` |
| `nftables_reboot_message` | Message displayed before system reboot | `"Reboot initialized by Ansible"` |
| `nftables_reboot_wait` | Enable/disable waiting for system after reboot | `true` |
| `nftables_reboot_wait_timeout` | Maximum timeout (seconds) to wait for reboot | `300` |
| `nftables_reboot_connect_timeout` | Connection timeout (seconds) when waiting for reboot | `60` |
| `nftables_reboot_wait_delay` | Pre-reboot delay (seconds) before issuing reboot command | `10` |
| `nftables_reboot_interval` | Enable/disable post-reboot delay interval | `true` |
| `nftables_reboot_interval_seconds` | Duration (seconds) of post-reboot delay interval | `10` |


### 2. Logging Configuration

| Variable | Description | Default |
|----------|-------------|---------|
| `nftables_logrotate_options` | Dictionary of logrotate settings (`dict`) | See below |
| `nftables_logrotate_options.archive_directory_path` | Directory where archived logs will be stored | `"/var/log/nftables"` |
| `nftables_logrotate_options.frequency` | How often to rotate logs. `hourly` needs `logrotate.timer` to run every hour, distributions run it once a day | `"daily"` |
| `nftables_logrotate_options.count` | Number of rotated log files to keep | `90` |
| `nftables_logrotate_options.missingok` | Don't error if log file is missing | `true` |
| `nftables_logrotate_options.compress` | Compress rotated logs using gzip | `true` |
| `nftables_logrotate_options.nocreate` | Don't create new empty log file | `false` |
| `nftables_logrotate_options.dateext` | Add date extension to rotated logs | `true` |
| `nftables_logrotate_options.dateformat` | Date suffix appended to rotated log filenames when dateext is enabled. With `hourly` frequency `-%H` is added when the format has neither `%H` nor `%s` | `".%Y-%m-%d"` |

### 3. Base Filter Chain Policies

| Variable | Description | Default |
|----------|-------------|---------|
| `nftables_input_default_policy` | Default policy for input chain (Options: `'accept'`, `'drop'`, `'reject'`) | `"drop"` |
| `nftables_forward_default_policy` | Default policy for forward chain (Options: `'accept'`, `'drop'`, `'reject'`) | `"drop"` |
| `nftables_output_default_policy` | Default policy for output chain (Options: `'accept'`, `'drop'`, `'reject'`) | `"drop"` |
| `nftables_log_input_dropped` | Enable/disable logging for dropped input packets | `true` |
| `nftables_log_forward_dropped` | Enable/disable logging for dropped forward packets | `true` |
| `nftables_log_output_dropped` | Enable/disable logging for dropped output packets | `true` |
| `nftables_log_input_dropped_rate_limit` | Rate limit for logging dropped input packets | `"10/minute"` |
| `nftables_log_input_dropped_burst` | Burst value for logging dropped input packets | `10` |
| `nftables_log_forward_dropped_rate_limit` | Rate limit for logging dropped forward packets | `"10/minute"` |
| `nftables_log_forward_dropped_burst` | Burst value for logging dropped forward packets | `10` |
| `nftables_log_output_dropped_rate_limit` | Rate limit for logging dropped output packets | `"10/minute"` |
| `nftables_log_output_dropped_burst` | Burst value for logging dropped output packets | `10` |

> [!NOTE]
> nftables has no `reject` chain policy. With `reject` the role sets the `drop` policy and ends the chain with a rule that answers TCP with a reset and other traffic with an ICMP error.

### 4. ICMP/Ping Settings

| Variable | Description | Default |
|----------|-------------|---------|
| `nftables_ping_input` | ICMP/Ping input configuration dictionary | See below |
| `nftables_ping_input.enabled` | Enable/disable ICMP/ping input | `true` |
| `nftables_ping_input.rate_limit` | Rate limit for ICMP/ping input | `"3/second"` |
| `nftables_ping_input.burst` | Burst value for ICMP/ping input | `4` |
| `nftables_ping_input.log` | Enable/disable logging for ICMP/ping input | `false` |
| `nftables_ping_input.comment` | Comment for ICMP/ping input rule | `"Allow limited ICMP/ping input"` |
| `nftables_ping_output` | ICMP/Ping output configuration dictionary | See below |
| `nftables_ping_output.enabled` | Enable/disable ICMP/ping output | `true` |
| `nftables_ping_output.rate_limit` | Rate limit for ICMP/ping output | `"6/second"` |
| `nftables_ping_output.burst` | Burst value for ICMP/ping output | `8` |
| `nftables_ping_output.log` | Enable/disable logging for ICMP/ping output | `false` |
| `nftables_ping_output.comment` | Comment for ICMP/ping output rule | `"Allow limited ICMP/ping output"` |

### 5. Basic Access Control Settings

| Variable | Description | Default |
|----------|-------------|---------|
| `nftables_blocked_reserved_ranges` | List of reserved address spaces to block (anti-spoofing protection) | See below |

> [!NOTE]
> Security protection rules enabled by `nftables_configure_security_rules` (`10-firewall.rules`) apply strictly to IPv4 address filtering (`ip frag-off`, `ip length`, `ip saddr` bogon filtering) and transport layer TCP/UDP flags. IPv6 bogon filtering is not covered.
>
> Checks of malformed packets run before the accept rules. The reserved ranges are checked after them, so with a `drop` policy they only keep this traffic out of the drop log; they matter most with an `accept` policy.

**Reserved address ranges:**
By default, the following address ranges are blocked on external interfaces to prevent spoofing:
```yaml
nftables_blocked_reserved_ranges:
  - "0.0.0.0/8"        # "This" Network
  - "10.0.0.0/8"       # Private-Use Networks
  - "127.0.0.0/8"      # Loopback
  - "169.254.0.0/16"   # Link Local
  - "172.16.0.0/12"    # Private-Use Networks
  - "192.0.0.0/24"     # IETF Protocol Assignments
  - "192.0.2.0/24"     # Documentation (TEST-NET-1)
  - "192.168.0.0/16"   # Private-Use Networks
  - "198.18.0.0/15"    # Network Interconnect Device Benchmark Testing
  - "198.51.100.0/24"  # Documentation (TEST-NET-2)
  - "203.0.113.0/24"   # Reserved for TEST-NET-3
  - "224.0.0.0/3"      # Multicast & Reserved
```

To disable this protection or customize the ranges, modify this variable in your playbook.

### 6. Cluster Communication Settings

| Variable | Description | Default |
|----------|-------------|---------|
| `nftables_cluster_enabled` | Enable/disable cluster communication rules | `false` |
| `nftables_cluster_nodes` | List of IP addresses or CIDRs for cluster nodes | `[]` |
| `nftables_cluster_rules` | Rules for communication between cluster nodes | `[]` |

**Cluster rule fields:**
- `port` (required): Destination port (integer within the `1`-`65535` range, e.g. `5432`)
- `protocol` (optional): Protocol (e.g. `"tcp"`, `"udp"`), defaults to `"tcp"`
- `state` (optional): Connection state match (e.g. `"new,established,related"`), defaults to `"new,established,related"`
- `rate_limit` (optional): Rate limit for cluster traffic (e.g. `"10/second"`, `"100/minute"`)
- `burst` (optional): Burst packet count when `rate_limit` is set (integer e.g. `5`)
- `log` (optional): Enable logging for matched cluster traffic (boolean)
- `counter` (optional): Enable packet/byte counting for the rule (boolean)
- `comment` (optional): Descriptive comment for the rule (string)

> [!NOTE]
> `nftables_cluster_nodes` accepts valid IPv4 addresses and CIDRs by default. When `nftables_ipv6_enabled: true`, IPv6 addresses and CIDRs are also accepted and rendered into `ip6 saddr` / `ip6 daddr` rules. When it is `false`, IPv6 addresses are rejected and all IPv6 traffic except loopback is dropped.

### 7. User-Defined Rules Settings

| Variable | Description | Default |
|----------|-------------|---------|
| `nftables_user_defined_input_enabled` | Enable/disable user-defined input rules | `false` |
| `nftables_user_defined_forward_enabled` | Enable/disable user-defined forward rules | `false` |
| `nftables_user_defined_output_enabled` | Enable/disable user-defined output rules | `false` |
| `nftables_forward_accept_dnat` | Accept forwarded connections that a DNAT rule already translated (port forwarding of this role, published ports of Docker or K3s) | `false` |
| `nftables_user_defined_input_rules` | List of user-defined input rules | `[]` |
| `nftables_user_defined_forward_rules` | List of user-defined forward rules | `[]` |
| `nftables_user_defined_output_rules` | List of user-defined output rules | `[]` |

**User-defined rule fields:**
- `in_interface` (optional): Input interface matching (`iifname`). Valid for `input` and `forward` rules only; specifying on `output` rules will fail validation (string or list of strings, `*` at the end matches a prefix, e.g. `"br-*"`; quotes inside the value, needed up to version 3.x, are ignored)
- `out_interface` (optional): Output interface matching (`oifname`). Valid for `forward` and `output` rules only; specifying on `input` rules will fail validation (string or list of strings)
- `source` (optional): Source IP address/network (string or list of strings for multiple sources)
- `destination` (optional): Destination IP address/network (string or list of strings for multiple destinations)
- `protocol` (optional, required if `port`, `source_port` or `icmp_type` is specified): `"tcp"`, `"udp"`, `"sctp"`, `"icmp"`, `"icmpv6"`, `"igmp"`, `"ipip"`, `"gre"`, `"esp"`, `"ah"`, `"ospf"`, `"vrrp"`
- `port` (optional): Destination port, only for `tcp`, `udp` and `sctp`. Single port (e.g. `22`), range (e.g. `1000-2000`), or comma-separated list (e.g. `22,80,443`) as a string. Every component must fall within the `1`-`65535` range
- `source_port` (optional): Source port in the same format as `port`
- `icmp_type` (optional): Message type or comma-separated list for `icmp` and `icmpv6`, by nftables name (e.g. `"echo-request"`, `"nd-redirect"`) or number
- `state` (optional): Connection state to match (e.g. `"new"`, `"established,related"`) - defaults to `"new"` if not specified
- `rate_limit` (optional): Rate limit in format `"X/period"` where period can be: second, minute, hour, day (e.g. `"10/minute"`)
- `burst` (optional): Burst value for the rate limit (integer)
- `rate_limit_per_source` (optional): Apply `rate_limit` separately to every source address instead of all traffic together (boolean). One rule tracks up to 65535 addresses per address family; when the set is full, new addresses do not match the rule
- `action` (optional): Action to take (`"accept"`, `"drop"`, `"reject"`, `"return"`), defaults to `"accept"`
- `log` (optional): Enable/disable logging (boolean)
- `counter` (optional): Enable/disable packet/byte counting for the rule (boolean)
- `comment` (optional): Description of the rule (string)

> [!NOTE]
> `source` and `destination` fields accept IPv4 addresses and CIDRs by default. When `nftables_ipv6_enabled: true`, IPv6 addresses and CIDRs are also supported (rendered with `ip6 saddr` / `ip6 daddr`). When it is `false`, IPv6 addresses are rejected and all IPv6 traffic except loopback is dropped. Rules with mixed IPv4 and IPv6 addresses split into dedicated IPv4 and IPv6 rules with ` (IPv4)` and ` (IPv6)` comment suffixes.

**Example: Restrict SSH to WireGuard VPN interface (`in_interface`):**
```yaml
nftables_user_defined_input_rules:
  - in_interface: "wg0"
    protocol: "tcp"
    port: "22"
    action: "accept"
    counter: true
    comment: "Allow SSH management exclusively over WireGuard VPN"
```

**Example: Limit new HTTPS connections per source address, allow VRRP and drop ICMP timestamps:**
```yaml
nftables_user_defined_input_rules:
  - in_interface: ["eth0", "eth1"]
    protocol: "tcp"
    port: "443"
    rate_limit: "30/minute"
    burst: 10
    rate_limit_per_source: true
    action: "accept"
    comment: "Allow HTTPS, limited separately for every source address"
  - source: ["192.0.2.2", "192.0.2.3"]
    protocol: "vrrp"
    action: "accept"
    comment: "Allow VRRP between routers"
  - protocol: "icmp"
    icmp_type: "timestamp-request"
    action: "drop"
    comment: "Drop ICMP timestamp requests"
```

**Example with single IP addresses:**
```yaml
nftables_user_defined_output_rules:
  - out_interface: "eth0"
    source: "198.51.100.1"
    destination: "192.0.2.100"
    protocol: "tcp"
    port: "2221,2222"
    state: "new,established"
    rate_limit: "15/minute"
    burst: 8
    action: "accept"
    log: true
    counter: true
    comment: "Full example: output rule with all options"
```

**Example with multiple IP addresses:**
```yaml
nftables_user_defined_input_rules:
  - source: ["198.51.100.1", "198.51.100.2", "198.51.100.3"]
    destination: ["192.0.2.100", "192.0.2.101"]
    protocol: "tcp"
    port: "22"
    state: "new,established"
    action: "accept"
    log: true
    counter: true
    comment: "Allow SSH from multiple source IPs to multiple destination IPs"
```

### 8. NAT Rules Settings

| Variable | Description | Default |
|----------|-------------|---------|
| `nftables_nat_prerouting_enabled` | Enable/disable NAT prerouting rules | `false` |
| `nftables_nat_output_enabled` | Enable/disable NAT output rules (for locally-generated traffic) | `false` |
| `nftables_nat_postrouting_enabled` | Enable/disable NAT postrouting rules | `false` |
| `nftables_nat_prerouting_rules` | List of DNAT (destination NAT) and redirect rules | `[]` |
| `nftables_nat_output_rules` | List of DNAT and redirect rules for locally-generated traffic | `[]` |
| `nftables_nat_postrouting_rules` | List of SNAT (source NAT) and masquerading rules | `[]` |

> [!NOTE]
> NAT rules apply strictly to IPv4 traffic. IPv6 NAT is not supported.
>
> NAT rules only translate addresses. Forwarded traffic must also be accepted in the forward chain, with `nftables_forward_accept_dnat` or user-defined forward rules, and the kernel must route it (`net.ipv4.ip_forward = 1`). The role does not manage sysctl settings.

**NAT rule fields:**
- `nat_action` (required): NAT action (`"dnat"`, `"redirect"` for prerouting/output; `"snat"`, `"masquerade"` for postrouting)
- `in_interface` (optional): Input interface matching. Valid in prerouting rules only (string or list of strings)
- `out_interface` (optional, required for `masquerade`): Output interface matching. Valid in output and postrouting rules only (string or list of strings)
- `source` (optional): Source IPv4 address/network (string or list of strings for multiple sources)
- `destination` (optional): Destination IPv4 address/network (string or list of strings for multiple destinations)
- `protocol` (optional, required if `port` is specified): Protocol (`"tcp"`, `"udp"`)
- `port` (optional): Single port (e.g. `80`), range (e.g. `1000-2000`), or comma-separated list (e.g. `80,443`) as a string. Every component must fall within the `1`-`65535` range
- `nat_to` (required for dnat/snat, optional for redirect): Target IPv4 address with optional port for dnat (e.g. `"192.0.2.100:80"`), or IPv4 address without port for snat (e.g. `"203.0.113.2"`)
- `redirect_port` (required for redirect if `nat_to` is omitted): Target port for redirect (integer or string within the `1`-`65535` range). Note that `redirect` only supports a single port destination; multi-port lists and ranges are not supported by nftables `redirect`.
- `counter` (optional): Enable/disable packet/byte counting for the rule (boolean)
- `log` (optional): Enable/disable logging (boolean)
- `comment` (optional): Description of the rule (string)

**Examples:**
```yaml
nftables_nat_prerouting_rules:
  - in_interface: "eth0"
    protocol: "tcp"
    port: "80"
    nat_action: "dnat"
    nat_to: "192.0.2.100:80"
    counter: true
    log: false
    comment: "Forward HTTP to internal web server"
  - in_interface: "eth0"
    protocol: "tcp"
    port: "5000-5100"
    nat_action: "dnat"
    nat_to: "192.0.2.50"
    counter: true
    log: false
    comment: "Forward port range to DMZ server"
  - in_interface: "eth0"
    source: ["203.0.113.10", "203.0.113.11", "203.0.113.12"]
    protocol: "tcp"
    port: "22"
    nat_action: "dnat"
    nat_to: "192.0.2.50:22"
    counter: true
    log: true
    comment: "Forward SSH from specific external IPs to internal server"

nftables_nat_output_rules:
  - out_interface: "eth0"
    protocol: "tcp"
    port: "8088"
    nat_action: "redirect"
    redirect_port: "8080"
    counter: true
    log: false
    comment: "Transparently redirect outbound traffic on port 8088 to local proxy"

nftables_nat_postrouting_rules:
  - out_interface: "eth0"
    source: "192.0.2.0/24"
    nat_action: "masquerade"
    counter: true
    log: false
    comment: "NAT for LAN clients"
  - out_interface: "eth0"
    source: "198.51.100.0/24"
    nat_action: "snat"
    nat_to: "203.0.113.2"
    counter: true
    log: false
    comment: "SNAT for DMZ subnet"
  - out_interface: "eth0"
    source: ["192.0.2.0/26", "192.0.2.64/26", "192.0.2.128/26"]
    destination: ["198.51.100.0/24", "203.0.113.0/24"]
    nat_action: "snat"
    nat_to: "198.51.100.1"
    counter: true
    log: true
    comment: "SNAT for multiple internal subnets to specific external networks"
```

> [!WARNING]
> Redirecting standard outbound ports (such as HTTP port `80`) via `nftables_nat_output_rules` intercepts all locally-generated outbound traffic to those ports, including system utilities and package managers (`apt`, `dnf`) fetching repository updates over HTTP. When defining output NAT redirection, ensure the target service/proxy is running, or scope the rules to specific destination subnets or custom ports (e.g. `8088`).

### 9. Management Access & Rollback

| Variable | Description | Default |
|----------|-------------|---------|
| `nftables_management_access_enabled` | Accept management connections before cluster and user-defined rules are evaluated | `false` |
| `nftables_management_access_ports` | TCP ports of the management access rule | `[22]` |
| `nftables_management_access_sources` | Addresses or CIDRs allowed to use the rule; an empty list allows every address | `[]` |
| `nftables_rollback_enabled` | Restore the previous ruleset when Ansible cannot open a new connection after a change | `true` |
| `nftables_rollback_timeout` | Seconds to open a new connection before the change is rolled back (at least `30`) | `120` |

```yaml
nftables_management_access_enabled: true
nftables_management_access_ports: [22]
nftables_management_access_sources:
  - "192.0.2.0/24"
```

> [!NOTE]
> The management access rule is off by default, because it would open the port on hosts that already limit SSH in their own rules. Increase `nftables_rollback_timeout` when opening a connection to the host takes long, for example over a proxy.
>
> Every host is confirmed on its own, so a host that blocks the connection does not roll back the others. All hosts of a play load the ruleset together, though, and have to be confirmed within the timeout. For inventories much larger than `forks` use `serial` or a longer timeout.
>
> The timer does not survive a reboot. A host that is rebooted before the change is confirmed starts with the new ruleset.

## 📌 Role Properties

| Property | Value | Description |
|----------|-------|-------------|
| **Idempotent** | ✅ Yes | Running the role multiple times with the same parameters produces the same state. |
| **Atomic** | ⚠️ Ruleset only | A failed or unconfirmed ruleset change is rolled back as a whole. Packages, logging and log rotation are not. |
| **Check Mode** | ✅ Supported | Template rendering and configuration checks run in check mode. Mutating service actions are skipped. |
| **Diff Mode** | ✅ Supported | Rule file template deployments show detailed diffs of changes. |

## 📤 Role Output

This role does not set any public output facts.

## 🔍 Verification

After role execution, verify the firewall status and active rulesets on the target host:

### Check Service Status

```bash
# Check if NFTables systemd service is active
sudo systemctl status nftables
```

### Inspect Active Rulesets

```bash
# View complete active NFTables ruleset
sudo nft list ruleset

# View specific chains in inet filter table
sudo nft list chain inet filter input
sudo nft list chain inet filter forward
sudo nft list chain inet filter output

# View active NAT rules in default mode (if NAT is enabled)
sudo nft list table ip nat

# View active NAT rules in docker-aware mode (if NAT is enabled)
sudo nft list table inet nftables_nat
```

## 🔄 Migration from 3.x

- Ubuntu 22.04 is no longer supported, and the role stops on every release older than the supported ones.
- The first run loads the ruleset once more, because the role starts to track what it applied.
- Every ruleset change is confirmed over a new connection. Set `nftables_rollback_enabled: false` to return to the old behavior.
- With `nftables_service_enabled: false` the ruleset is no longer loaded.
- Empty `source` and `destination` lists are rejected. Until now such a rule was silently left out.
- With `nftables_configure_security_rules: true` malformed packets are dropped before the accept rules. The reserved ranges moved to the chain `reserved_ranges`.
- The reboot (`nftables_reboot_required`) runs at the end of the role.

## 🔄 Migration from 2.x

Cluster rules no longer accept two undocumented aliases that the template used
as fallbacks. Rename them in `nftables_cluster_rules` before upgrading:

| Removed key | Replacement | Notes |
|---|---|---|
| `ct_state` | `state` | Same connection tracking state list; `state` always took precedence when both were set |
| `limit` | `rate_limit` | `rate_limit` is format-checked against `<count>/<period>`; `limit` never was |

Rules that already use `state` and `rate_limit` need no change.

Every rule list now declares its element fields in `meta/argument_specs.yml`, so
Ansible rejects unknown keys in a rule dictionary before the role runs. A typo
such as `protocl` fails immediately with the list of supported field names,
instead of being silently ignored while rendering the ruleset.

## 🔄 Migration from 1.x

In version 2.0.0, execution flow gating via the `nftables_role_action` variable has been removed and replaced with native Ansible tags prefixed with `nftables_`. This ensures proper tag propagation and standard Ansible playbook execution semantics.

### Mapping `nftables_role_action` to Tags

| Version 1.x `nftables_role_action` | Version 2.0.0 Tag Equivalent |
|---|---|
| `all` | *(default execution without `--tags`)* |
| `requirements` | `--tags nftables_requirements` |
| `install` | `--tags nftables_install` |
| `configure` | `--tags nftables_configure` |
| `rules` / `acl` | `--tags nftables_rules` |
| `logrotate` | `--tags nftables_logrotate` |
| `reboot` | `--tags nftables_reboot` |
| `upgrade` | `--tags nftables_upgrade` |

## 🔄 Upgrade Procedure

Package upgrade tasks in `tasks/upgrade.yml` are guarded by the `never` tag to prevent unexpected package upgrades during standard playbook execution.

To upgrade the NFTables package to the latest available distribution release:

```bash
ansible-playbook -i inventory/hosts playbook.yml --tags nftables_upgrade
```

This procedure performs:
1. Package manager cache update (`apt` / `dnf`).
2. Upgrading the `nftables` package to `state: latest`.
3. Notifying the handler to reload the `nftables` service and re-apply the active ruleset.

## 🛡️ Security Features

- ✅ **Atomic Rule Pre-Validation**: Every rendered rule file and the complete ruleset are validated with `nft -c -f` before they are loaded.
- ✅ **Lockout Protection**: A change that blocks new Ansible connections is rolled back by the host itself.
- ✅ **Strict Default-Drop Policies**: Input, forward, and output chains default to `drop` policy to enforce least-privilege traffic flow.
- ✅ **Stateful Connection Tracking**: Explicitly enforces established/related tracking to prevent unsolicited connection hijacking.
- ✅ **Anti-Spoofing Bogon Filters**: Blocks unroutable and reserved private IP subnets from entering external interfaces.
- ✅ **Rate-Limited Logging**: Rate-limits ICMP packets and dropped packet logging to prevent denial-of-service via log disk saturation.
- ✅ **Conflict Daemon Mitigation**: Stops and disables legacy and competing firewall services (`firewalld`, `iptables`, `ip6tables`, `ufw`, `netfilter-persistent`).

### Uninstall

Set `nftables_state` to `absent` to stop the firewall and remove every file the role manages:

```bash
ansible-playbook -i inventory playbook.yml -e nftables_state=absent
```

- Packages, collected logs and backup files (`*~`) are kept.
- The main configuration file is removed, not replaced with the default one of the distribution. On EL the sample files `main.nft`, `nat.nft` and `router.nft` are not restored.
- In the default mode stopping the service flushes all tables. With `nftables_docker_aware: true` only the tables of the role are removed.

> [!CAUTION]
> Removing the ruleset leaves the host without packet filtering. Ensure an
> alternative firewall or a trusted network boundary is in place before doing
> this on an internet-facing system.

### Roll-back Capabilities

A change that fails or blocks the connection is rolled back automatically, see
[Safe Ruleset Changes](#safe-ruleset-changes). To return to an older ruleset by hand,
use the timestamped backups kept next to the active files while
`nftables_backup_enabled` is `true`:

```bash
# List the available backups for a rule file
ls -la /etc/nftables/00-base.rules*
# 00-base.rules.14872.2026-08-28@10:15:42~

# Restore a backup and validate it before activation
sudo cp '/etc/nftables/00-base.rules.14872.2026-08-28@10:15:42~' /etc/nftables/00-base.rules
sudo nft -c -f /etc/nftables.conf    # /etc/sysconfig/nftables.conf on EL
sudo systemctl reload nftables
```

## 🧪 Check Mode Behavior

- Configuration template rendering and file permission checks run normally in Check Mode.
- Mutating package installation and systemd service changes are safely skipped.
- The complete ruleset is not validated and not loaded, so a check mode run does not show the reload.

## 🌐 Network Resilience

- Rule syntax is verified prior to service reload, ensuring existing kernel tables remain active if an invalid configuration is supplied.
- A ruleset that blocks new connections is rolled back after `nftables_rollback_timeout` seconds.
- Established connections are maintained across service reloads thanks to kernel netfilter state persistence.

## 🧰 Repository Management

- The `nftables`, `rsyslog`, and `logrotate` packages are installed from the
  distribution's own package repositories. This role does not add, configure, or
  require any third-party repository or GPG key.
- Package upgrades are opt-in and never run implicitly; see [Upgrade Procedure](#-upgrade-procedure).

## 🔧 Troubleshooting

### Validate Configuration Syntax

```bash
# Test complete configuration syntax
sudo nft -c -f /etc/nftables.conf
```

### View Service Logs

```bash
# View systemd journal for NFTables service
sudo journalctl -u nftables -f --no-pager
```

### View Firewall Drop Logs

```bash
# Inspect dedicated dropped packet logs (if rsyslog/logrotate configured)
sudo tail -f /var/log/nftables/nftables.log
```

## 📁 File Structure

```
ansible-role-nftables/
├── .ansible-lint                   # Ansible-lint configuration (shared profile)
├── .gitignore                      # Git ignore patterns
├── .yamllint                       # Yamllint configuration
├── .release-please-manifest.json   # Release Please version manifest
├── release-please-config.json      # Release Please changelog & release settings
├── CHANGELOG.md                    # Automatically generated changelog
├── LICENSE                         # Apache-2.0 license
├── README.md                       # Role documentation
├── .github/
│   ├── ISSUE_TEMPLATE/             # Issue report templates (bug, feature, task)
│   │   ├── bug_report.yml
│   │   ├── config.yml
│   │   ├── feature_request.yml
│   │   └── task.yml
│   ├── PULL_REQUEST_TEMPLATE/      # Pull request description template
│   │   └── pull_request_template.md
│   ├── workflows/                  # Centralized GitHub Actions CI/CD workflows
│   │   ├── ci.yml                  # CI workflow with reusable ansible-ci
│   │   └── release.yml             # Release Please & Galaxy publication
│   ├── dependabot.yml              # Dependabot configuration for GitHub Actions
│   └── zizmor.yml                  # zizmor policy: @main allowed for github-workflows only
├── defaults/
│   └── main.yml                    # Default configuration variables
├── handlers/
│   └── main.yml                    # Service reload and restart handlers
├── meta/
│   ├── argument_specs.yml          # Declarative argument specifications
│   └── main.yml                    # Role metadata and Galaxy specifications
├── molecule/                       # Molecule testing framework
│   ├── default/                    # Baseline testing scenario
│   │   ├── converge.yml
│   │   ├── molecule.yml
│   │   ├── prepare.yml
│   │   └── verify.yml
│   ├── cluster-and-security/       # Cluster, security and NAT rules scenario
│   │   ├── converge.yml
│   │   ├── molecule.yml
│   │   ├── prepare.yml
│   │   └── verify.yml
│   └── lifecycle/                  # Rollback, failed runs, disabled service and uninstall scenario
│       ├── converge.yml
│       ├── expect_failure.yml
│       ├── molecule.yml
│       ├── prepare.yml
│       ├── vars.yml
│       └── verify.yml
├── tasks/
│   ├── main.yml                    # Main task orchestration dispatcher
│   ├── assert.yml                  # Preflight parameter assertions
│   ├── prerequisites.yml           # Conflict service cleanup & fact gathering
│   ├── install.yml                 # Package installation
│   ├── configure.yml               # Log directory & rsyslog configuration
│   ├── acl.yml                     # Ruleset snapshot, deployment and restore after a failure
│   ├── apply.yml                   # Complete ruleset validation & service state
│   ├── load.yml                    # Ruleset loading, confirmation and rollback timer
│   ├── reset_connection.yml        # Closes the connection before the confirmation
│   ├── logrotate.yml               # Logrotate configuration
│   ├── uninstall.yml               # Removal of the managed configuration
│   ├── reboot.yml                  # System reboot tasks (when required)
│   └── upgrade.yml                 # Package upgrade tasks
├── templates/
│   ├── nftables/
│   │   └── nftables.conf.j2        # Main NFTables configuration loader
│   ├── logrotate/
│   │   └── nftables.j2             # Logrotate configuration template
│   ├── rsyslog/
│   │   └── nftables.conf.j2        # Rsyslog configuration template
│   ├── scripts/
│   │   └── nftables-ansible-rollback.sh.j2 # Snapshot and rollback helper
│   ├── systemd/
│   │   └── 10-preserve-foreign-tables.conf.j2 # Drop-in for docker-aware mode
│   └── rules/
│       ├── base.rules.j2           # 00-base rules template
│       ├── firewall.rules.j2       # 10-firewall rules template
│       ├── cluster.rules.j2        # 20-cluster rules template
│       ├── user_defined.rules.j2   # 30-user-defined rules template
│       └── nat.rules.j2            # 40-nat rules template
└── vars/
    ├── main.yml                    # Global internal variables
    ├── debian.yml                  # Debian-specific variables
    ├── ubuntu.yml                  # Ubuntu-specific variables
    └── redhat.yml                  # RedHat/EL-specific variables
```

## 🏷️ Tags

Use `--tags` to execute specific portions of the role:

| Tag | Description |
|-----|-------------|
| `always` | Tasks that always run (variable loading and assertions) |
| `nftables_setup` | Meta tag covering prerequisites, installation, configuration, and rules |
| `nftables_requirements` | Rsyslog installation and conflicting service cleanup |
| `nftables_reboot` | System reboot tasks (when required), or the message that a reboot is recommended |
| `nftables_uninstall` | Removal tasks (only when `nftables_state` is `absent`) |
| `nftables_install` | Package installation tasks |
| `nftables_configure` | Service configuration, directory structure, ACLs, and logrotate |
| `nftables_rules` | Firewall rule template rendering, deployment, and service state |
| `nftables_logrotate` | Log rotation configuration |
| `nftables_upgrade` | Package upgrade tasks (tagged `never` by default) |

## 🚀 CI/CD Pipeline

This repository uses centralized, reusable GitHub Actions workflows from [grzegorzfranus/github-workflows](https://github.com/grzegorzfranus/github-workflows) for quality assurance, security scanning, and release automation. They are referenced at `@main` on purpose, so the role always runs their latest version; `.github/zizmor.yml` allows `@main` for github-workflows only, and every other action stays pinned to a full commit SHA.

### CI Pipeline (`ci.yml`)

Runs on every pull request. A new push to the same pull request cancels the run in progress.

1. **Branch Name Lint** — enforces naming conventions (`feature/`, `bugfix/`, `fix/`, `hotfix/`, `release/`, `chore/`, `docs/`, `refactor/`, `test/`, `build/`, `ci/`, `perf/`, `revert/`)
2. **PR Title Lint** — enforces [Conventional Commits](https://www.conventionalcommits.org/) format (`feat:`, `fix:`, `ci:`, etc.)
3. **Workflow Lint** — yamllint, actionlint and zizmor on `.github/workflows` (`util-workflow-lint.yml`)
4. **Ansible CI** (`ansible-ci.yml`):
   - **Lint** — `yamllint` and `ansible-lint` with `profile: shared` (`ansible-lint.yml`)
   - **Galaxy Metadata Validation** — verifies `meta/main.yml` schema and requirements (`ansible-meta-validate.yml`)
   - **Security Scanning** — TruffleHog secret detection and Trivy IaC scanning (`ansible-security.yml`)
   - **Molecule Integration Tests** — run after lint, metadata and security pass: a playbook syntax check, then the `default`, `cluster-and-security` and `lifecycle` scenarios on Ubuntu 26.04, Ubuntu 24.04, Debian 13, Debian 12, Rocky Linux 10, Rocky Linux 9 and Amazon Linux 2023 (21 jobs, `ansible-molecule.yml`)
   - **SBOM** — a CycloneDX SBOM generated by Trivy and uploaded as a workflow artifact (`ansible-sbom.yml`)
5. **Merge Check Gate** — single status check required by the repository ruleset; fails when any of the jobs above fails or is cancelled

### Release & Publish Pipeline (`release.yml`)

Automated via [Release Please](https://github.com/googleapis/release-please). Release runs on `main` never overlap; a new run waits for the previous one.

1. **Push to `main`** → Release Please creates or updates a Release PR with automated changelog generation
2. **Release PR Validation** → runs yamllint, actionlint and the Galaxy metadata check on the release branch, then sets the `Merge Check Gate` status on the Release PR: `success`, or `failure` with a link to the run. It also deletes the `CI` runs that GitHub holds for approval on the Release PR because Release Please opens it with `GITHUB_TOKEN`; unapproved, they would fail once the Release PR is merged
3. **Merge Release PR** → creates Git version tag and GitHub Release automatically
4. **Ansible Galaxy Publish** → publishes tagged release to Ansible Galaxy via `ansible-publish.yml` with exponential backoff retry logic

## 📖 Example Playbooks

### Basic Firewall Setup

```yaml
---
- name: Configure Basic NFTables Firewall
  hosts: all
  become: true
  roles:
    - role: grzegorzfranus.nftables
      vars:
        nftables_service_enabled: true
        nftables_configure_logrotate: true
        nftables_input_default_policy: "drop"
        nftables_forward_default_policy: "drop"
        nftables_output_default_policy: "drop"
        nftables_ping_input:
          enabled: true
          rate_limit: "3/second"
          burst: 5
          log: true
          comment: "Allow controlled ICMP input"

        # Keep SSH reachable; limit it to your own addresses
        nftables_management_access_enabled: true
        nftables_management_access_sources:
          - "192.0.2.0/24"

        # Allow DNS, HTTP and NTP from the host
        nftables_user_defined_output_enabled: true
        nftables_user_defined_output_rules:
          - protocol: "udp"
            port: "53,123"
            action: "accept"
            comment: "Allow DNS and NTP"
          - protocol: "tcp"
            port: "53,80,443"
            action: "accept"
            comment: "Allow DNS, HTTP and HTTPS"
```

### Advanced Gateway Configuration with NAT and User Rules

```yaml
---
- name: Configure NFTables with Advanced Features
  hosts: gateway_servers
  become: true
  roles:
    - role: grzegorzfranus.nftables
      vars:
        # Keep SSH reachable
        nftables_management_access_enabled: true
        nftables_management_access_sources:
          - "198.51.100.0/24"

        # Accept the traffic translated by the port forwarding rules below
        nftables_forward_accept_dnat: true

        # Let the LAN clients reach the internet
        nftables_user_defined_forward_enabled: true
        nftables_user_defined_forward_rules:
          - out_interface: "eth0"
            source: "192.0.2.0/24"
            action: "accept"
            comment: "Allow LAN clients to the internet"

        # Enable NAT for routing
        nftables_nat_prerouting_enabled: true
        nftables_nat_postrouting_enabled: true

        # Port forwarding rules
        nftables_nat_prerouting_rules:
          - in_interface: "eth0"
            protocol: "tcp"
            port: "80"
            nat_action: "dnat"
            nat_to: "192.0.2.100:80"
            log: false
            comment: "Forward HTTP to internal web server"
          - in_interface: "eth0"
            protocol: "tcp"
            port: "443"
            nat_action: "dnat"
            nat_to: "192.0.2.100:443"
            log: false
            comment: "Forward HTTPS to internal web server"

        # Masquerade internal network for internet access
        nftables_nat_postrouting_rules:
          - out_interface: "eth0"
            source: "192.0.2.0/24"
            nat_action: "masquerade"
            log: false
            comment: "NAT for LAN clients"

        # Enable user-defined rules
        nftables_user_defined_input_enabled: true
        nftables_user_defined_output_enabled: true

        # Custom input rules
        nftables_user_defined_input_rules:
          - protocol: "tcp"
            port: "80,443"
            state: "new,established"
            rate_limit: "30/minute"
            burst: 15
            action: "accept"
            log: false
            comment: "Allow HTTP and HTTPS traffic"
          - protocol: "udp"
            port: "53"
            state: "new"
            action: "accept"
            log: false
            comment: "Allow DNS queries"

        # Custom output rules
        nftables_user_defined_output_rules:
          - protocol: "udp"
            port: "53"
            state: "new"
            action: "accept"
            log: false
            comment: "Allow DNS resolution"
          - protocol: "tcp"
            port: "80,443"
            state: "new"
            action: "accept"
            log: false
            comment: "Allow HTTP and HTTPS traffic"

        # Customize blocked address ranges
        nftables_blocked_reserved_ranges:
          - "0.0.0.0/8"        # "This" Network
          - "127.0.0.0/8"      # Loopback
          - "169.254.0.0/16"   # Link Local
          - "192.0.0.0/24"     # IETF Protocol Assignments
          - "224.0.0.0/3"      # Multicast & Reserved
```

### Clustered Service Node Configuration

```yaml
---
- name: Configure NFTables for Clustered Nodes
  hosts: cluster_nodes
  become: true
  roles:
    - role: grzegorzfranus.nftables
      vars:
        nftables_management_access_enabled: true
        nftables_cluster_enabled: true
        nftables_cluster_nodes:
          - "192.0.2.10"
          - "192.0.2.11"
          - "192.0.2.12"
        nftables_cluster_rules:
          - port: 5432
            protocol: "tcp"
            log: true
            comment: "PostgreSQL cluster traffic"
          - port: 6379
            protocol: "tcp"
            log: true
            comment: "Redis replication"
          - port: 8301
            protocol: "udp"
            log: false
            comment: "Consul gossip protocol"
```

### Docker Host with Published Services and Outbound Egress

```yaml
---
- name: Configure NFTables on Docker Host
  hosts: docker_hosts
  become: true
  roles:
    - role: grzegorzfranus.nftables
      vars:
        nftables_docker_aware: true
        nftables_docker_aware_bridge_interfaces:
          - "docker0"

        # Base policies
        nftables_input_default_policy: "drop"
        nftables_forward_default_policy: "drop"
        nftables_output_default_policy: "accept"

        # Allow SSH management
        nftables_user_defined_input_enabled: true
        nftables_user_defined_input_rules:
          - protocol: "tcp"
            port: "22"
            action: "accept"
            comment: "Allow SSH management"

        # Allow inbound traffic to published container services
        nftables_user_defined_forward_enabled: true
        nftables_user_defined_forward_rules:
          - protocol: "tcp"
            port: "80,443"
            action: "accept"
            comment: "Allow published web container ports"
```

## 🤝 Contributing


Contributions, bug reports, and feature requests are welcome!

- Fork the repository and create your branch from `main`
- Use [Conventional Commits](https://www.conventionalcommits.org/) for commit messages:
  - `feat:` — new features
  - `fix:` — bug fixes
  - `refactor:` — code refactoring
  - `docs:` — documentation changes
  - `ci:` — CI/CD pipeline updates
  - `build:` — dependency and build configuration updates
  - `chore:` — maintenance tasks
  - `test:` — test additions or corrections
  - `perf:` — performance improvements
  - `revert:` — code reverts
  - `style:` — code formatting and style
- Use branch naming convention: `feature/`, `bugfix/`, `fix/`, `hotfix/`, `release/`, `chore/`, `docs/`, `refactor/`, `test/`, `build/`, `ci/`, `perf/`, `revert/`
- Ensure your code passes all CI checks (workflow lint, YAML lint, Ansible lint, security scans, Molecule tests)
- Centralized workflows from [github-workflows](https://github.com/grzegorzfranus/github-workflows) are used to run CI/CD pipelines
- Submit a pull request describing your changes
- For major changes, please open an issue first to discuss what you would like to change

## 📝 License

This project is licensed under the Apache-2.0 License - see the [LICENSE](LICENSE) file for details.

## 👥 Author Information

This role was created by [Grzegorz Franus](https://github.com/grzegorzfranus).
