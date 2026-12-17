# NetDevOps Agent Skills

<div align="center">

**Production-minded AI skills for transport, automation, validation, observability, operations, and Cisco NSO.**

[![Skills](https://img.shields.io/badge/skills-69-2563eb?style=for-the-badge)](#skills-by-category)
[![Stars](https://img.shields.io/github/stars/vsachin094/netdevops-agent-skills?style=for-the-badge)](https://github.com/vsachin094/netdevops-agent-skills/stargazers)
[![License: MIT](https://img.shields.io/github/license/vsachin094/netdevops-agent-skills?style=for-the-badge)](LICENSE)
[![Forks](https://img.shields.io/github/forks/vsachin094/netdevops-agent-skills?style=for-the-badge)](https://github.com/vsachin094/netdevops-agent-skills/forks)

</div>

Every skill is a focused, reusable playbook that gives coding agents the domain context, guardrails, workflows, examples, and verification steps needed to produce safer network changes.

## ✨ Why this repository

| Build faster | Stay safer | Operate consistently |
|---|---|---|
| Ready-to-use workflows for common NetDevOps tasks | Explicit guardrails, verification, rollback, and anti-hallucination guidance | Shared patterns across vendors, transports, IaC, and controllers |

- **69 focused skills** organized by engineering domain
- **Vendor-neutral foundations** with platform-specific examples
- **Offline-first** documents, fixtures, and validation
- **Agent-friendly** Markdown with predictable structure
- **Security and operations aware**: secrets, change evidence, drift, rollback, and auditability

---

## 🚀 Quick Start

Clone and validate the collection:

```bash
git clone https://github.com/vsachin094/netdevops-agent-skills.git
cd netdevops-agent-skills
python3 scripts/validate_skills.py
```

Install a skill into a project:

```bash
mkdir -p .agents/skills
cp -R skills/gnmi-client .agents/skills/
cp -R skills/network-observability-stack .agents/skills/
```

Reference a skill directly in an agent prompt:

```text
Use skills/gnmi-client/SKILL.md.
Build a Python gNMI client that subscribes to interface counters on SR Linux.
Follow the skill's verification steps and run applicable tests.
```

> [!TIP]
> Start with the skill closest to the task, then follow its **Related Skills** links for adjacent workflows.

---

## 🧭 Explore the Collection

```mermaid
flowchart LR
  A[Network intent] --> B{Domain}

  B --> C[Transport]
  B --> D[Parsing & Modeling]
  B --> E[Automation]
  B --> F[Testing]
  B --> G[Observability]
  B --> H[Operations]
  B --> I[Cisco NSO]
  B --> J[Utilities]

  C --> K[Collect & configure]
  D --> K
  E --> L[Deploy & change]
  F --> M[Verify]
  G --> N[Measure]
  H --> O[Operate & recover]
  I --> P[Orchestrate services]
  J --> Q[Enrich & integrate]

  K --> M
  L --> M
  N --> M
  M --> R[Evidence & rollback]
  O --> R
  P --> R
  Q --> R

  style A fill:#0f172a,stroke:#38bdf8,color:#fff
  style R fill:#14532d,stroke:#22c55e,color:#fff
```

---

## 📚 Skills by Category

### 🔌 Transport · 8

| Skill | Purpose |
|---|---|
| `netmiko-core` | [Open skill ↗](skills/netmiko-core/SKILL.md) — Inventory-driven SSH, per-device results, and guarded config changes |
| `ncclient-restconf` | [Open skill ↗](skills/ncclient-restconf/SKILL.md) — NETCONF/RESTCONF transactions and confirmed commits |
| `paramiko-ssh` | [Open skill ↗](skills/paramiko-ssh/SKILL.md) — Raw SSH/SFTP with strict host-key and timeout controls |
| `async-network-automation` | [Open skill ↗](skills/async-network-automation/SKILL.md) — Bounded concurrent SSH/HTTP automation |
| `scrapli-netmiko-threaded` | [Open skill ↗](skills/scrapli-netmiko-threaded/SKILL.md) — Threaded fleet execution with exception isolation |
| `gnmi-client` | [Open skill ↗](skills/gnmi-client/SKILL.md) — Programmatic gNMI Get/Set/Subscribe |
| `gnmi-snmp-telemetry` | [Open skill ↗](skills/gnmi-snmp-telemetry/SKILL.md) — gNMI/SNMP collection, normalized metrics, and alerts |
| `netconf-automation` | [Open skill ↗](skills/netconf-automation/SKILL.md) — NETCONF capabilities, filters, edits, and validated commits |

### 🧩 Parsing & Modeling · 6

| Skill | Purpose |
|---|---|
| `ntc-textfsm` | [Open skill ↗](skills/ntc-textfsm/SKILL.md) — TextFSM templates and NTC index handling |
| `ttp-parsers` | [Open skill ↗](skills/ttp-parsers/SKILL.md) — Hierarchical TTP parsing |
| `cli-regex` | [Open skill ↗](skills/cli-regex/SKILL.md) — Typed extraction with named regular expressions |
| `pyang-xpath` | [Open skill ↗](skills/pyang-xpath/SKILL.md) — YANG inspection and exact XPath design |
| `yang-model-dev` | [Open skill ↗](skills/yang-model-dev/SKILL.md) — YANG 1.1 module authoring and linting |
| `network-protocols-as-code` | [Open skill ↗](skills/network-protocols-as-code/SKILL.md) — Vendor-neutral network intent and policy |

### ⚙️ Ansible · 10

| Skill | Purpose |
|---|---|
| `ansible-role-creation` | [Open skill ↗](skills/ansible-role-creation/SKILL.md) — Reusable multi-vendor roles |
| `ansible-custom-plugins` | [Open skill ↗](skills/ansible-custom-plugins/SKILL.md) — Modules, filters, and connection plugins |
| `ansible-ee-build` | [Open skill ↗](skills/ansible-ee-build/SKILL.md) — Pinned execution environments |
| `ansible-vault-hygiene` | [Open skill ↗](skills/ansible-vault-hygiene/SKILL.md) — Vault IDs, `no_log`, and secret boundaries |
| `ansible-dynamic-inventory` | [Open skill ↗](skills/ansible-dynamic-inventory/SKILL.md) — NetBox/AWS/Azure/Terraform inventory sources |
| `ansible-resource-modules` | [Open skill ↗](skills/ansible-resource-modules/SKILL.md) — Declarative network resource modules |
| `ansible-linux-networking` | [Open skill ↗](skills/ansible-linux-networking/SKILL.md) — Linux networking, FRR, nftables, and WireGuard |
| `ansible-netcli-playbooks` | [Open skill ↗](skills/ansible-netcli-playbooks/SKILL.md) — Network CLI playbook patterns |
| `ansible-pre-post-checks` | [Open skill ↗](skills/ansible-pre-post-checks/SKILL.md) — Baseline, change, verify, and rollback wrappers |
| `ansible-awx-api` | [Open skill ↗](skills/ansible-awx-api/SKILL.md) — AWX job templates, credentials, and polling |

### 🏗️ Terraform · 8

| Skill | Purpose |
|---|---|
| `tf-vpc-foundations` | [Open skill ↗](skills/tf-vpc-foundations/SKILL.md) — Base VPC/VNet modules and CIDR foundations |
| `tf-aws-networking` | [Open skill ↗](skills/tf-aws-networking/SKILL.md) — AWS VPC, Transit Gateway, DX, and firewall patterns |
| `tf-azure-gcp-networking` | [Open skill ↗](skills/tf-azure-gcp-networking/SKILL.md) — Azure/GCP hub-and-spoke networking |
| `tf-firewall-policies` | [Open skill ↗](skills/tf-firewall-policies/SKILL.md) — Firewall policy-as-code across providers |
| `tf-module-hardening` | [Open skill ↗](skills/tf-module-hardening/SKILL.md) — Secure modules, linting, scanning, and pinned providers |
| `tf-state-surgery` | [Open skill ↗](skills/tf-state-surgery/SKILL.md) — Declarative state migration and imports |
| `tf-aci-sdwan-meraki` | [Open skill ↗](skills/tf-aci-sdwan-meraki/SKILL.md) — Controller-based ACI, SD-WAN, and Meraki automation |
| `tf-to-ansible-inventory` | [Open skill ↗](skills/tf-to-ansible-inventory/SKILL.md) — Terraform outputs to Ansible inventory |

### 🧪 Testing & Validation · 12

| Skill | Purpose |
|---|---|
| `containerlab-topologies` | [Open skill ↗](skills/containerlab-topologies/SKILL.md) — Lab topology-as-code |
| `batfish-validation` | [Open skill ↗](skills/batfish-validation/SKILL.md) — Model-based BGP, ACL, and reachability analysis |
| `network-testing-framework` | [Open skill ↗](skills/network-testing-framework/SKILL.md) — pytest, labs, integration, and contract tests |
| `config-diff-audit` | [Open skill ↗](skills/config-diff-audit/SKILL.md) — Normalized configuration diff audits |
| `config-sanitizer` | [Open skill ↗](skills/config-sanitizer/SKILL.md) — Deterministic config/log redaction |
| `network-config-drift-detection` | [Open skill ↗](skills/network-config-drift-detection/SKILL.md) — Scheduled drift detection and remediation |
| `forwardnetworks-nqe` | [Open skill ↗](skills/forwardnetworks-nqe/SKILL.md) — Snapshot-aware Forward Networks queries |
| `tf-opa-policy` | [Open skill ↗](skills/tf-opa-policy/SKILL.md) — OPA/Conftest policy gates for Terraform |
| `gh-actions-network-ci` | [Open skill ↗](skills/gh-actions-network-ci/SKILL.md) — GitHub Actions network CI |
| `cis-network-compliance` | [Open skill ↗](skills/cis-network-compliance/SKILL.md) — CIS network compliance scans |
| `robot-network-test-automation` | [Open skill ↗](skills/robot-network-test-automation/SKILL.md) — Keyword-driven network tests |
| `networking-concepts` | [Open skill ↗](skills/networking-concepts/SKILL.md) — Core networking concepts reference |

### 📈 Observability · 4

| Skill | Purpose |
|---|---|
| `network-observability-stack` | [Open skill ↗](skills/network-observability-stack/SKILL.md) — Prometheus, Grafana, Loki, Tempo, SNMP, gNMI |
| `network-flow-observability` | [Open skill ↗](skills/network-flow-observability/SKILL.md) — NetFlow/IPFIX/sFlow collection and traffic analysis |
| `network-log-observability` | [Open skill ↗](skills/network-log-observability/SKILL.md) — Syslog parsing, enrichment, search, and detections |
| `network-synthetic-monitoring` | [Open skill ↗](skills/network-synthetic-monitoring/SKILL.md) — Distributed active probes and SLA evidence |

### 🛟 Operations · 4

| Skill | Purpose |
|---|---|
| `gitops-network-automation` | [Open skill ↗](skills/gitops-network-automation/SKILL.md) — ArgoCD/Flux GitOps for network configuration |
| `network-device-onboarding` | [Open skill ↗](skills/network-device-onboarding/SKILL.md) — ZTP and Day-0 device onboarding |
| `network-change-runbooks` | [Open skill ↗](skills/network-change-runbooks/SKILL.md) — Auditable changes, gates, evidence, and rollback |
| `asa-config-backup-restore` | [Open skill ↗](skills/asa-config-backup-restore/SKILL.md) — Cisco ASA backup and restore |

### 🧱 Cisco NSO · 5

| Skill | Purpose |
|---|---|
| `nso-device-onboarding` | [Open skill ↗](skills/nso-device-onboarding/SKILL.md) — NSO authgroups and device onboarding |
| `nso-nano-services` | [Open skill ↗](skills/nso-nano-services/SKILL.md) — Reactive Nano services and plans |
| `nso-python-fastmap` | [Open skill ↗](skills/nso-python-fastmap/SKILL.md) — Python FASTMAP service callbacks |
| `nso-service-package-development` | [Open skill ↗](skills/nso-service-package-development/SKILL.md) — NSO service package design and validation |
| `nso-xml-templates` | [Open skill ↗](skills/nso-xml-templates/SKILL.md) — YANG-backed NSO XML template services |

### 🧰 Utilities · 12

| Skill | Purpose |
|---|---|
| `ipam-subnetting` | [Open skill ↗](skills/ipam-subnetting/SKILL.md) — CIDR allocation and overlap detection |
| `jinja2-network-templates` | [Open skill ↗](skills/jinja2-network-templates/SKILL.md) — Multi-vendor Jinja2 templates |
| `cli-tool-packaging` | [Open skill ↗](skills/cli-tool-packaging/SKILL.md) — Packaged Python CLIs |
| `network-data-pipelines` | [Open skill ↗](skills/network-data-pipelines/SKILL.md) — Normalization and quarantine for network data |
| `network-rest-clients` | [Open skill ↗](skills/network-rest-clients/SKILL.md) — Typed REST clients with retries and pagination |
| `netbox-nautobot-api` | [Open skill ↗](skills/netbox-nautobot-api/SKILL.md) — NetBox/Nautobot GraphQL and REST automation |
| `nornir-napalm` | [Open skill ↗](skills/nornir-napalm/SKILL.md) — Fleet automation with Nornir and NAPALM |
| `netconf-restconf-payloads` | [Open skill ↗](skills/netconf-restconf-payloads/SKILL.md) — XML/JSON payload construction |
| `pysnmp-automation` | [Open skill ↗](skills/pysnmp-automation/SKILL.md) — Async SNMP v1/v2c/v3 and traps |
| `pyats-genie` | [Open skill ↗](skills/pyats-genie/SKILL.md) — Cisco parsers and automated test cases |
| `k8s-network-policy` | [Open skill ↗](skills/k8s-network-policy/SKILL.md) — Kubernetes NetworkPolicy as code |
| `vault-network-secrets` | [Open skill ↗](skills/vault-network-secrets/SKILL.md) — Vault-backed network credentials |

---

## 🗂️ Skill Anatomy

```text
skills/<skill-slug>/
├── SKILL.md          # Guidance, guardrails, workflow, examples, validation
├── scripts/          # Optional runnable helpers or validators
└── references/       # Optional fixtures, schemas, and supporting material
```

Live-device, controller, or vendor examples may require additional tools and environments. Run the shared structural validator:

```bash
python3 scripts/validate_skills.py
```

---

## 🔌 Agent Integration

| Agent | Project location | Typical use |
|---|---|---|
| Claude Code | `.claude/skills/<slug>/SKILL.md` | `/skill <slug>` or natural prompt reference |
| GitHub Copilot | `.github/skills` or `.agents/skills` | `/skill <slug>` or natural language |
| Cursor | Workspace or `@skills/<slug>/SKILL.md` | Workspace skill or `@` reference |
| Continue | Workspace `.continue/rules` | Project rule or attached file |
| Local LLM | Any readable project directory | Paste or reference `SKILL.md` |

The exact skill discovery mechanism depends on the agent runtime. Copying a skill directory and referencing it explicitly works for simple project-local setups.

---

## 📦 Offline Use

Skill documents can be read offline. Examples and deployment checks may require vendor tools, labs, controllers, credentials, or external services.

See [references/open-source-local.md](references/open-source-local.md) for the recommended layout, dependency tiers, and quality gates.

---

## 🤝 Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for adding or updating skills, citing technical claims, validation, and pull requests.

Before submitting:

```bash
python3 scripts/validate_skills.py
git diff --check
```

---

## 📄 License

MIT. Vendor names and product marks remain property of their respective owners.

<div align="center">

**Built for safer, clearer, more repeatable network automation.**

</div>
