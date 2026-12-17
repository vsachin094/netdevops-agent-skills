---
name: ansible-linux-networking
description: "[Tier: Intermediate] Build Ansible roles for Linux server and gateway networking, including sysctl tuning, Netplan/NetworkManager VLANs and bonds, FRRouting, nftables, and WireGuard. Use this skill when Linux networking changes need validation before handlers restart services and must avoid management lockout."
license: MIT
compatibility: Ansible Core and Linux networking stack versions supported by the selected distribution; Netplan or NetworkManager; FRRouting; nftables; WireGuard support where available
---

# Ansible Linux Networking (Intermediate)

Changing Linux networking can disconnect the operator, not just the application. Before touching addresses, routes, bonds, or firewall policy, find out which interface carries Ansible/SSH and make sure the change has a tested rollback path.

## Core Engineering Capabilities

- Configure sysctl, VLANs, LACP bonds, static routes, Netplan, NetworkManager, FRR (OSPF/BGP/ISIS), nftables, and WireGuard through reusable roles.
- Validate generated configuration with `nft -c -f`, `vtysh -C`, `netplan try`, `nmcli connection verify`, or platform-native check commands before notifying restart handlers.
- Model management-interface protection: detect active SSH path, validate post-change reachability, enforce timed rollback on failure.
- Produce idempotent roles with check-mode support, molecule scenarios, and CI-validated test matrices across Ubuntu, Debian, RHEL/Fedora.

## Strict Engineering Guardrails

- Identify the active SSH path before changing addresses, routes, firewall rules, or bond membership. `ip route get <ansible_host>` and an established SSH socket check can show the interface and next-hop. Fail if the change may affect that path unless the run has an explicit recovery plan.
- Validate syntax and configuration before restarting networking, FRR, or the firewall. Handlers should run only after a real change has passed its platform check.
- Do not assume Netplan, NetworkManager, or systemd-networkd is installed. Detect the backend and keep distribution/backend task paths separate.
- Keep nftables default-deny rules and rollback rules explicit. A live flush is not a safe "first test" operation.
- Keep WireGuard private keys out of the role and source data. Restrict key files to root and the intended mode.
- Run `vtysh -C` or the supported FRR syntax check before reload. A daemon with stale configuration is not the result a change should leave behind.
- Treat Netplan `try` and `netplan generate` as separate checks. Confirmation and rollback behavior depends on the installed release and timeout.
- Check parent links before creating VLANs or bonds. Choose link monitoring and LACP timers from the failure-detection requirement and peer/platform support, not from a copied example.

## Step-by-Step Agent Execution Workflow

### Phase 1 (Intake & Scope)

Collect: target distribution/version, active network backend (`networkmanager` or `systemd-networkd`), interface names, current IP/routes, SSH source IP/interface, existing firewall policy, FRR/nftables/WireGuard service state, maintenance window, and rollback SLA. Reject any request that cannot identify a recovery path for a remote host.

### Phase 2 (Implementation)

1. **Backend detection** — tasks/`detect_backend.yml` sets `linux_network_backend` fact.
2. **Pre-flight** — `assert` that management interface is not in the change set, or that a secondary path exists.
3. **Render candidate config** to `/tmp/<role>-<timestamp>/` using backend-specific templates.
4. **Native validation** — run the platform check command (`nft -c -f`, `vtysh -C`, `netplan generate`, `nmcli connection verify`) on the candidate.
5. **Atomic install** — copy validated candidate to final location, notify handler.
6. **Post-check** — handler runs service restart, then role runs reachability/adjacency/firewall/FRR/WG verification tasks.
7. **Rollback trigger** — any post-check failure fires a rollback handler that restores the previous config and restarts services.

### Phase 3 (Verification)

Run in Molecule with multiple scenarios: `ubuntu22-netplan`, `ubuntu24-netplan`, `debian12-networkmanager`, `rhel9-networkmanager`, `rocky9-networkmanager`. Test: clean install, second run (idempotence), invalid syntax (handler not fired), management interface change (pre-flight blocks), bond/VLAN creation, FRR config with BGP/OSPF, nftables default-deny with allow-list, WireGuard peer add/remove. Exercise rollback by injecting a post-check failure.

## Production Code / Template Example

### Input / Requirement

Provide: target distribution and version, active network backend, interface and route facts, desired network state (interfaces, VLANs, bonds, routes, FRR config, nftables rules, WireGuard peers), SSH management path, recovery constraints (max downtime, rollback SLA).

### Output / Generated Code

Return an idempotent role with: `tasks/main.yml`, backend-specific task files, handlers, templates, `vars/` per distro, `defaults/main.yml`, Molecule scenarios, pre-flight and post-check tasks, rollback handler, and exact native validation commands for the selected distribution.

Timeouts, release names, package versions, and rollback behavior in examples
must be confirmed against the selected distribution and its installed tools;
they are not universal defaults.

```yaml
# tasks/preflight.yml
- name: Identify SSH management path
  ansible.builtin.shell: |
    ip route get {{ ansible_host }} | awk '{for(i=1;i<=NF;i++) if($i=="dev") print $(i+1)}'
  register: mgmt_iface
  changed_when: false
  check_mode: false

- name: Fail if management interface is targeted for change
  ansible.builtin.assert:
    that:
      - mgmt_iface.stdout not in linux_network_interfaces_to_change
    fail_msg: "Change targets management interface {{ mgmt_iface.stdout }}. Define a secondary path or set linux_network_allow_mgmt_disrupt: true."
    quiet: true

- name: Capture current configs for rollback
  ansible.builtin.command: "{{ item.cmd }}"
  register: linux_network_backup
  loop:
    - { cmd: "nft list ruleset", dest: "/tmp/net-rollback/nftables.rules" }
    - { cmd: "vtysh -c 'show running-config'", dest: "/tmp/net-rollback/frr.conf" }
    - { cmd: "cat /etc/netplan/*.yaml", dest: "/tmp/net-rollback/netplan.yaml" }
    - { cmd: "nmcli -t -f all connection show", dest: "/tmp/net-rollback/nm-connections.txt" }
  changed_when: false
  check_mode: false
  delegate_to: localhost
  become: true
```

```yaml
# tasks/validate_nftables.yml
- name: Validate nftables candidate
  ansible.builtin.command: nft -c -f {{ linux_network_nftables_candidate }}
  register: nft_validate
  changed_when: false
  failed_when: nft_validate.rc != 0
  check_mode: false

- name: Install validated nftables ruleset
  ansible.builtin.copy:
    src: "{{ linux_network_nftables_candidate }}"
    dest: /etc/nftables.conf
    mode: "0640"
    backup: true
  notify: restart nftables
```

```yaml
# handlers/main.yml
- name: restart nftables
  ansible.builtin.systemd:
    name: nftables
    state: restarted
  listen: "restart nftables"

- name: rollback network config
  ansible.builtin.block:
    - name: Restore nftables
      ansible.builtin.copy:
        src: /tmp/net-rollback/nftables.rules
        dest: /etc/nftables.conf
        mode: "0640"
      notify: restart nftables
    - name: Restore FRR
      ansible.builtin.copy:
        src: /tmp/net-rollback/frr.conf
        dest: /etc/frr/frr.conf
        mode: "0640"
      notify: restart frr
    - name: Restore Netplan
      ansible.builtin.copy:
        src: /tmp/net-rollback/netplan.yaml
        dest: /etc/netplan/01-netcfg.yaml
        mode: "0640"
      notify: netplan apply
    - name: Restore NetworkManager
      ansible.builtin.shell: |
        while read -r line; do
          nmcli connection up "$(echo "$line" | cut -d: -f1)"
        done < /tmp/net-rollback/nm-connections.txt
      notify: restart NetworkManager
  listen: "rollback network config"
```

```jinja2
# templates/nftables.conf.j2
{% set mgmt_iface = linux_network_mgmt_interface %}
{% set mgmt_cidr = linux_network_mgmt_cidr %}
table inet filter {
  chain input {
    type filter hook input priority 0; policy drop;
    iifname "lo" accept
    ct state established,related accept
    iifname "{{ mgmt_iface }}" ip saddr {{ mgmt_cidr }} tcp dport 22 accept
    icmp type echo-request limit rate 5/second accept
    counter drop
  }
  chain forward {
    type filter hook forward priority 0; policy drop;
  }
  chain output {
    type filter hook output priority 0; policy accept;
  }
}
```

## Validation, Linting & Testing Commands

- **Syntax and style:** `ansible-lint`, `yamllint .`
- **Molecule test matrix:** `molecule test -s ubuntu22-netplan && molecule test -s ubuntu24-netplan && molecule test -s debian12-nm && molecule test -s rhel9-nm`
- **Native validators:** `nft -c -f /etc/nftables.conf`, `vtysh -C`, `netplan generate`, `nmcli connection verify <name>`
- **Idempotence:** Run playbook twice; second run must show `changed=0` for all tasks.
- **Lockout test:** Target the management interface in a VM; verify pre-flight blocks the change.
- **Rollback test:** Inject a post-check failure (e.g., bad FRR config); verify rollback handler restores previous config and services recover.
- **CI gate:** `python3 scripts/validate_skills.py` from repository root.

## References

- [Ansible handlers](https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_handlers.html)
- [nftables wiki](https://wiki.nftables.org/)
- [FRRouting documentation](https://docs.frrouting.org/)
- [Netplan reference](https://netplan.io/reference)
- [NetworkManager CLI](https://developer-old.gnome.org/NetworkManager/stable/nmcli.html)

## Offline Execution Contract

Render and validate candidate Linux configs against local fixture commands or containers. Without a target host, do not claim route, firewall, FRR, WireGuard, or management reachability success. Molecule with `delegated` driver against local VMs/containers is the minimum validation.

## Architecture & Technical Design Patterns

Gather `ansible_distribution`, `ansible_distribution_version`, network facts, default route, SSH source/path, active connection manager, and service state before changing anything. Select one backend — Netplan/networkd or NetworkManager — and fail if the requested backend is absent. Render to a temporary path, validate with native tool, install atomically, then notify a handler.

**Validation commands per backend:**
- nftables: `nft -c -f <candidate>`
- FRR: `vtysh -C -f <candidate>` (or `vtysh -c "configure terminal" -c "load <candidate>"` for partial)
- Netplan: `netplan generate` (dry-run), `netplan try --timeout 30` (with timeout)
- NetworkManager: `nmcli connection verify <connection-name>`
- systemd-networkd: `networkctl reload` (validates .network files)

**Management protection pattern:**
```yaml
- name: Verify post-change reachability
  ansible.builtin.wait_for:
    host: "{{ ansible_host }}"
    port: 22
    timeout: 30
    state: started
  delegate_to: localhost
  become: false
  ignore_errors: true
  register: ssh_check

- name: Trigger rollback on reachability loss
  ansible.builtin.meta: flush_handlers
  when: ssh_check.failed
  notify: rollback network config
```

**FRR config generation:** Use `frr.conf.j2` with structured data (not raw CLI lines). Validate each protocol section (OSPF, BGP, ISIS) independently before assembling. BGP peers must have explicit `update-source`, `password` (reference only), `ebgp-multihop` where needed, and `bfd` profile.

**WireGuard:** Keys via `ansible.builtin.slurp` from a secrets path or `lookup('env', 'WG_PRIVATE_KEY')`. Never generate in-role. `PostUp`/`PostDown` scripts for routing adjustments must be idempotent and tested.

**Bond/LACP:** Use `mode: 802.3ad` only when the peer is configured compatibly. Select link-monitoring and LACP timing from the requirements and the documentation for both endpoints; a configured timer alone does not guarantee a specific failover time.

## Platform and Package Compatibility

Distribution package versions vary by release, repository, and enabled
backports. Confirm the installed Ansible, Netplan/NetworkManager,
systemd-networkd, FRR, nftables, kernel, and WireGuard versions from the
actual target and check the corresponding distribution and upstream
maintainer documentation before using features or syntax. The distribution
names in test scenarios are examples, not a certification matrix.

## Related Skills

- [netmiko-core](../netmiko-core/SKILL.md) — SSH transport for device push when Ansible connection fails
- [containerlab-topologies](../containerlab-topologies/SKILL.md) — Lab validation for Linux network configs
- [ansible-vault-hygiene](../ansible-vault-hygiene/SKILL.md) — Secure WireGuard key management
- [network-change-runbooks](../network-change-runbooks/SKILL.md) — Pre/post checks for Linux network changes
- [config-diff-audit](../config-diff-audit/SKILL.md) — Drift detection for managed Linux hosts