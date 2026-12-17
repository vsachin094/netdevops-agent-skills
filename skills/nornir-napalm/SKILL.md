---
name: nornir-napalm
description: "[Tier: Advanced] Build multi-vendor Nornir automation with NAPALM, Netmiko, Scrapli, and Jinja2 for inventory-driven reads and transactional configuration workflows. Use this skill when a network job must scale beyond a single script while preserving per-host results, diffs, commit controls, and rollback behavior."
license: MIT
compatibility: Python 3.10+; Nornir; NAPALM; nornir_napalm or nornir_netmiko; Jinja2; YAML inventory
---

# Nornir/NAPALM (Advanced)

Nornir is useful for organizing fleet jobs, but it does not make every NAPALM
operation vendor-neutral. Keep inventory, intent, transport, tasks, and reporting
separate, and verify that each platform supports the getter or configuration
workflow used by the job.

## Core Engineering Capabilities

- Maintain `config.yaml`, `hosts.yaml`, `groups.yaml`, and `defaults.yaml`
  inventory with platform-specific connection data separated from intent.
- Run getters, parsed commands, templated configuration, configuration diffs,
  commit/discard workflows, and per-host result aggregation.
- Compose Nornir processors, filters, retries, and structured reporting for
  controlled fleet operations.

## Strict Engineering Guardrails

- Keep secrets outside inventory files; use environment, vault, or an approved
  credential plugin.
- Generate candidate configuration and call `compare_config()` before
  `commit_config()`. A non-empty diff requires explicit change authorization.
- Call `discard_config()` on failure and ensure cleanup in `finally` paths.
- Never let one host exception abort the fleet. Preserve host, task, exception,
  diff, and timing in the result.
- Do not assume every NAPALM getter or replace operation is supported equally;
  use a driver capability matrix and fall back to a tested vendor task.
- Keep inventory groups declarative and avoid embedding environment-specific
  branching in task functions.

## Step-by-Step Agent Execution Workflow

### Phase 1 (Intake & Scope)

Define the inventory schema, platform drivers, groups, credentials source, read-only getters, configuration actions, concurrency, and rollback expectations. Confirm that each device has a usable driver and connection profile.

### Phase 2 (Implementation)

Generate an inventory-driven task with Nornir and NAPALM that separates collection, intended diff, approval, and commit. Aggregate per-host results without discarding exceptions or mixing device output.

### Phase 3 (Verification)

Run against mocked or lab devices with success, unreachable, unsupported getter, diff mismatch, commit failure, and cleanup cases. Verify dry-run output and second-run idempotency where the driver supports it.

1. Validate inventory and filter the intended host set.
2. Run read-only prechecks and collect a baseline.
3. Render candidate configuration, generate per-host diffs, and stop on policy
   violations or unexpected changes.
4. Commit only after approval, then run postchecks and produce an aggregate
   report. Discard candidate state on errors.

## Production Code / Template Example

### Input / Requirement

Provide inventory data, driver names, task parameters, desired configuration or getter set, concurrency limit, and the commit or rollback policy.

### Output / Generated Code

Return the inventory example, task modules, structured result format, mocked fixtures, and commands for linting and dry-run verification.


```python
from nornir import InitNornir
from nornir_napalm.plugins.tasks import napalm_configure
from nornir_napalm.plugins.tasks import napalm_get

nr = InitNornir(config_file="config.yaml")
candidate = nr.run(task=napalm_configure, configuration="interface Loopback100\n description managed", dry_run=True)
for host, result in candidate.items():
    if result.failed:
        continue
    print(host, result.result)
```

The exact task/plugin signature is version-specific; verify it against the
installed Nornir and NAPALM versions and test the dry-run path before commit.

## Validation, Linting & Testing Commands

- Test inventory parsing, host filtering, task failure isolation, diff output,
  discard behavior, and postcheck failures.
- Run a disposable lab or mocked driver before production changes.
- Assert that the number of results equals the number of targeted hosts.
- Run `python3 scripts/validate_skills.py` from the repository root.

## References

- [Nornir documentation](https://nornir.readthedocs.io/)
- [NAPALM documentation](https://napalm.readthedocs.io/)
- [nornir-napalm](https://github.com/danielberkompas/nornir-napalm)

## Offline Execution Contract

Use local inventory fixtures, mocked drivers, and rendered diffs to verify orchestration. Without Nornir/NAPALM or devices, validate task composition and transaction policy but do not claim commit or discard behavior was exercised.

## Architecture & Technical Design Patterns

Use four inventory layers: `config.yaml` selects the runner and processors;
`hosts.yaml` contains identity and host data; `groups.yaml` contains shared
platform/transport data; `defaults.yaml` contains safe defaults. Keep
`hostname`, `platform`, `port`, `username`, and `password` references separate
from service intent. Filter targets before running any task and print the
resolved host list in dry-run mode.

For NAPALM changes, the reliable sequence is `load_merge` or `load_replace`,
`compare_config`, approval, `commit_config`, postcheck; on exception call
`discard_config` and record whether discard itself succeeded. Treat
`result.failed`, `result.exception`, and nested task failures as first-class
data. Use `nr.run()` result aggregation rather than shared mutable globals.
Use vendor-specific Nornir tasks only where the NAPALM driver lacks the needed
getter or operation, and keep that exception documented per platform.

## Driver and Platform Support

Driver coverage varies by NAPALM release, platform, transport, and operation.
Check the official NAPALM documentation and the installed driver's
documentation for the exact getter or configuration method before relying on
it. Test the operation against the target device OS and release; do not
assume that a method supported by one driver or release is available on
another. Record pinned NAPALM, Nornir, plugin, and Python versions with test
results.

## Related Skills

- [netmiko-core](../netmiko-core/SKILL.md) — Underlying transport for NAPALM SSH drivers
- [scrapli-netmiko-threaded](../scrapli-netmiko-threaded/SKILL.md) — Alternative fleet execution
- [async-network-automation](../async-network-automation/SKILL.md) — AsyncIO alternative for high concurrency
- [ansible-resource-modules](../ansible-resource-modules/SKILL.md) — Declarative Ansible alternative
- [network-change-runbooks](../network-change-runbooks/SKILL.md) — Pre/post checks for Nornir changes
- [containerlab-topologies](../containerlab-topologies/SKILL.md) — Lab fixtures for Nornir testing
