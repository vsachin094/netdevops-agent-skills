---
name: batfish-validation
description: "Write pybatfish validation for routing, ACL reachability, BGP session compatibility, undefined references, differential behavior, and forwarding loops before network changes reach production. Use this skill when offline mathematical analysis of a snapshot can provide stronger evidence than syntax checks alone."
license: MIT
compatibility: Batfish service; pybatfish; sanitized vendor configs and supplemental topology data; Python 3.10+
---

# Batfish Validation (Expert)

The useful Batfish workflow starts with a reference snapshot and a candidate snapshot, then asks narrowly defined questions about routing, reachability, ACL behavior, and policy differences. A Batfish answer is evidence for the parsed model, not proof that live traffic will behave the same way.

## Core Engineering Capabilities

- Upload snapshots and query BGP sessions, routes, forwarding, ACLs, defined structures, reachability, loops, and differential behavior.
- Assert zero undefined/unused references, compatible BGP sessions, expected reachability, no forwarding loops, and approved policy deltas.

## Strict Engineering Guardrails

- Check parse status and vendor coverage before interpreting a query. A parse warning that affects interfaces, routes, ACLs, or topology should fail or be called out explicitly.
- Compare the candidate with a known-good reference and encode intended changes as assertions. Empty answer tables are not automatically a pass.
- Keep sanitized configs and supplemental topology, ISP, and BGP data in the same reviewed snapshot set.
- Scope reachability checks by source, destination, protocol, ports, VRF, and where relevant ingress interface. Broad queries can hide the wrong outcome.
- Include the Batfish version, snapshot IDs, query parameters, and answer tables in change evidence.

## Step-by-Step Agent Execution Workflow

### Phase 1 (Intake & Scope)

Collect the vendor configs, topology links, interface addresses, snapshots, and intended reachability or policy assertions. Normalize filenames and topology assumptions before asking Batfish to answer a question.

### Phase 2 (Implementation)

Build a reproducible snapshot and a focused Batfish question set for reachability, ACL acceptance, BGP session health, loops, and undefined references. Keep expected failures explicit rather than treating an empty answer as success.

### Phase 3 (Verification)

Run the questions against a known-good and intentionally broken snapshot. Archive the answer tables, identify parser warnings, and distinguish a proven property from a property Batfish could not model.

1. Build reference and candidate snapshots from reviewed artifacts.
2. Validate parsing/topology, run structural and protocol queries.
3. Run differential reachability and loop checks.
4. Fail the change on unexpected results and publish query evidence.

## Production Code / Template Example

### Input / Requirement

Provide sanitized device configurations, topology metadata, snapshot name, required protocols, and the reachability or compliance assertions to prove.

### Output / Generated Code

Return the snapshot layout, Batfish questions, expected answer criteria, and a CI-friendly report that links each failure to a device or topology input.

```python
from pybatfish.client.session import Session
from pybatfish.question import bf

bf = Session(host="localhost")
bf.init_snapshot("candidate", network_name="net")

# Structural checks
assert len(bf.q.bgpSessionCompatibility().answer().frame()) == 0
assert len(bf.q.undefinedReferences().answer().frame()) == 0

# Reachability
reach = bf.q.reachable(
    headers=bf.q.headers(),
    path=bf.q.path(startLocation="/device1/interface1", endLocation="/device2/interface2")
).answer().frame()
assert len(reach) > 0, "Expected reachability lost"

# Differential
diff = bf.q.differentialReachability(
    headers=bf.q.headers(),
    snapshot="candidate",
    reference_snapshot="reference"
).answer().frame()
assert len(diff) == 0, f"Unexpected reachability change: {diff}"
```

```python
# scripts/validate_batfish_snapshot.py
from pybatfish.client.session import Session
import sys

bf = Session(host="localhost")
bf.init_snapshot("candidate", network_name="net")

parse_warnings = bf.q.parseWarning().answer().frame()
if len(parse_warnings) > 0:
    print(f"WARN: {len(parse_warnings)} parse warnings")
    for _, row in parse_warnings.iterrows():
        print(f"  {row['filename']}: {row['warning']}")
    sys.exit(1)
```

## Validation, Linting & Testing Commands

- Test malformed config, unsupported syntax, missing supplemental data, undefined references, BGP incompatibility, ACL deny/permit, and differential reachability cases.
- Review traces for every critical assertion and retain snapshot metadata.
- Run `python3 scripts/validate_skills.py`.

## References

- [pybatfish documentation](https://batfish.readthedocs.io/en/latest/)
- [pybatfish GitHub](https://github.com/batfish/pybatfish)

## Offline Execution Contract

Use local Batfish snapshots and supplied configs whenever possible. Without Batfish or complete vendor parsing support, validate snapshot structure and query intent but do not claim reachability, BGP, ACL, or loop proofs.

## Architecture & Technical Design Patterns

Build a reference snapshot and a candidate snapshot with identical device names, vendor/version metadata, topology, and supplemental data. Before policy queries, assert that all configs parse and that the topology contains expected interfaces/links. Useful proof categories are:

```python
bf.q.bgpSessionCompatibility()
bf.q.undefinedReferences()
bf.q.reachable(// parameters="..." //)
bf.q.forwardingDetail()
```

Use the exact query syntax supported by the installed pybatfish version and assert returned rows, not merely that a query ran. Differential tests should encode expected changes and reject new reachability, missing routes, changed next hops, incompatible BGP sessions, undefined references, ACL violations, and forwarding loops. Store snapshot name, Batfish version, query parameters, and evidence traces with the review; a parser warning affecting a query is a failed validation prerequisite, not a harmless warning.

## Version and Vendor Support

Do not infer vendor or feature support from Batfish version numbers alone.
Check Batfish documentation and release notes for the installed engine and
pybatfish client, then confirm support for the exact configuration syntax and
question being used. Record the tested versions and parser warnings with the
validation evidence. A vendor name in a support list does not establish that
every feature or release is modeled.

**Parser limitations:** Consult the installed Batfish release documentation
for the exact vendor syntax and features under test. Treat parser warnings as
evidence that must be investigated; do not generalize a limitation from one
device release or configuration feature to every release of that vendor.

## Related Skills

- [containerlab-topologies](../containerlab-topologies/SKILL.md) — Snapshot source for lab configs
- [network-protocols-as-code](../network-protocols-as-code/SKILL.md) — Intent model for candidate snapshots
- [network-change-runbooks](../network-change-runbooks/SKILL.md) — Pre/post validation in change workflow
- [tf-aci-sdwan-meraki](../tf-aci-sdwan-meraki/SKILL.md) — Controller config as snapshot input
- [ansible-pre-post-checks](../ansible-pre-post-checks/SKILL.md) — Ansible-native alternative for simpler checks
- [config-diff-audit](../config-diff-audit/SKILL.md) — Text-based diff alternative