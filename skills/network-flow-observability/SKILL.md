---
name: network-flow-observability
description: "Design network flow telemetry with NetFlow, IPFIX, and sFlow, including exporters, collectors, schemas, aggregation, and traffic analysis. Use this skill when teams need to investigate top talkers, DDoS indicators, application usage, or cross-site traffic."
license: MIT
compatibility: NetFlow v5/v9, IPFIX, sFlow, nfcapd/NFDump, GoFlow2, IPFIXcol, Elasticsearch/OpenSearch, Prometheus, or vendor flow collectors
---

# Network Flow Observability (Intermediate)

Treat flow data as sampled evidence, not packet-perfect accounting. Document the protocol, template/exporter behavior, sampling ratio, time basis, and collector loss budget.

## Core Engineering Capabilities

- Configure NetFlow v9/IPFIX exporter templates and sFlow polling/sampling for supported devices.
- Normalize flow records into a bounded schema with exporter, interface, VRF, address-family, protocol, ports, DSCP, and labels.
- Export aggregate traffic and conversation metrics for dashboards and detections.
- Correlate flows with routing, ACL, BGP, interface, and change data.
- Quantify sampling and collector/exporter loss before using rates or security conclusions.

## Architecture & Technical Design Patterns

**Pipeline:** device exporter -> UDP/TCP flow collector -> template/sequence validation -> normalization -> retention/aggregation -> analyst or SIEM queries.

- Preserve exporter and sequence IDs; use timestamps and `observationDomainId` to avoid ambiguous records.
- Normalize byte/packet counters and sampling metadata; do not present sampled volumes as exact.
- Separate raw, summarized, and enriched retention tiers.
- Bound top-N dimensions and avoid unbounded prefixes or hostnames as metric labels.
- Apply privacy and retention policy before storing addresses or payload-adjacent fields.

## Strict Engineering Guardrails (Anti-Hallucination & Best Practices)

- NetFlow v5 lacks template and IPFIX flexibility; verify field availability and time units rather than assuming v9 behavior.
- sFlow is packet/flow-sampled; estimate traffic only with documented counters and sampling metadata.
- Sequence gaps, template resets, clock skew, and exporter restarts must be visible.
- Do not infer a DDoS or policy violation from a single aggregate; corroborate with counters, logs, and packet evidence.
- Preserve raw evidence needed for investigations according to policy instead of overwriting it with dashboards.

## Step-by-Step Agent Execution Workflow

### Phase 1 (Intake & Scope)

Identify devices, protocols, supported features, sampling policy, expected EPS, time retention, and investigation use cases.

### Phase 2 (Implementation)

1. Configure collectors and exporter targets; isolate and document UDP/TCP ports.
2. Validate templates and normalize fields with explicit units and missing-value handling.
3. Build record freshness, drop, sequence-gap, sampling, top-talkers, and service dashboards.
4. Add data-quality checks and replay fixtures for each protocol.

### Phase 3 (Verification)

Compare collector totals and sequence gaps with exporter counters, test template changes/restarts, and replay known fixtures. Mark live accuracy unverified until measured.

## Production Code / Template Example

### Input / Requirement

Provide exporter inventory, protocol/version, sampling ratios, collector endpoint, schema, and retention requirements.

### Output / Generated Code

Return exporter and collector configuration, normalized schema/queries, data-quality checks, and dashboards or analyst examples.

```text
Flow record (normalized)
observed_at, exporter, observation_domain, source, destination,
source_port, destination_port, protocol, bytes, packets,
input_interface, output_interface, dscp, sampling_ratio
```

```bash
# Example only: syntax and options vary by collector/build
nfcapd -p 2055 -l /var/flows
nfdump -R /var/flows -s srcip/bytes -n 10
```

## Validation, Linting & Testing Commands

- Replay protocol fixtures and verify template parsing and field mappings.
- Alert on collector receive gaps, sequence gaps, template resets, and clock skew.
- Compare sampled estimates against interface counters and document variance.
- Run the repository validator: `python3 scripts/validate_skills.py`.

## Related Skills

- [network-observability-stack](../network-observability-stack/SKILL.md)
- [network-log-observability](../network-log-observability/SKILL.md)
- [network-data-pipelines](../network-data-pipelines/SKILL.md)
