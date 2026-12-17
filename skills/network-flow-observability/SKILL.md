---
name: network-flow-observability
description: "Design NetFlow, IPFIX, and sFlow collection for traffic investigations, capacity analysis, and security triage. Use this skill when flow data must be exported, collected, normalized, sampled correctly, and compared with packet or interface evidence."
license: MIT
compatibility: NetFlow v5/v9, IPFIX, sFlow, nfcapd/NFDump, GoFlow2, IPFIXcol, Elasticsearch/OpenSearch, Prometheus, or vendor flow collectors
---

# Network Flow Observability (Intermediate)

Flow records are useful for narrowing down traffic patterns, but they are not packet captures. Sampling, exporter behavior, templates, sequence gaps, and clock settings determine what the data can support. Check those points before drawing conclusions.

## Core Engineering Capabilities

- Enable exporters and collectors for NetFlow v9/IPFIX or sFlow.
- Match collector destinations and ports to device export configuration.
- Preserve template, exporter, sequence, timestamp, and sampling context.
- Normalize records across vendors without losing units or missing-field information.
- Build top-talkers, conversation, service, and data-quality views.
- Compare flow estimates with interface counters and packet evidence.

## Architecture & Technical Design Patterns

A typical path is: network device -> flow collector -> template/sequence checks -> normalization -> enrichment and retention -> search or dashboards.

Keep the normalized record small enough to operate and explicit enough to investigate:

```text
observed_at, exporter, observation_domain,
source, destination, source_port, destination_port, protocol,
bytes, packets, input_interface, output_interface, dscp,
sampling_ratio, template_id
```

Use separate tables or stores for raw records and aggregated summaries when raw traffic data is expected to remain available for investigations. Document how long each tier is kept and who can access address, tenant, or application information.

Sequence numbers and observation domains are useful for distinguishing exporter restarts, packet loss, and collision-prone aggregations. Do not rely on a received record count alone to decide that a collector is healthy.

## Strict Engineering Guardrails (Anti-Hallucination & Best Practices)

- NetFlow v5 has a fixed record format. Confirm its field and time semantics rather than assuming a v9/IPFIX exporter's template behavior.
- sFlow and sampled NetFlow do not provide exact accounting unless the exporter's counters and sampling metadata are understood.
- A template cache miss or restart can invalidate a batch even if packets continue arriving.
- Clock skew makes traffic bursts, security events, and change records hard to correlate.
- Do not label a suspected DDoS or policy violation from a flow aggregate alone. Correlate with counters, device logs, routing state, and packet evidence where appropriate.
- Limit top-N dimensions and avoid putting interface descriptions, full prefixes, or unbounded hostnames into Prometheus labels.

## Step-by-Step Agent Execution Workflow

### Phase 1 (Intake & Scope)

Find out which devices can export, which protocol and version are in use, whether sampling is enabled, what traffic questions need answering, and how long records must be retained. Record expected record rates and collector capacity rather than treating defaults as sizing guidance.

### Phase 2 (Implementation)

1. Configure exporter destinations, source addresses, protocol/transport, and supported fields.
2. Configure the collector and verify template handling, UDP/TCP receive state, and storage.
3. Normalize fields and units. Keep unknown or missing fields identifiable.
4. Add data-quality checks for stale exporters, template resets, sequence gaps, clock skew, and receive drops.
5. Build a few useful views: top talkers, top conversations, application/port distribution, interface traffic, and exporter health.

### Phase 3 (Verification)

Replay a known protocol fixture, then test live export from a small device set. Compare observed volume and interface identity with device counters. Repeat after exporter or collector restart, template change, and clock adjustment. Mark sampled estimates as estimates in dashboards and reports.

## Production Code / Template Example

### Input / Requirement

Exporter inventory, export protocol/version, sampling ratios, collector address and transport, record fields, retention, and the investigation use case.

### Output / Generated Code

Exporter and collector configuration, normalized field mapping, data-quality checks, and a short set of queries or dashboards. Adapt syntax to the installed collector release.

```bash
# NFDump example: syntax and build options vary
nfcapd -p 2055 -l /var/flows
nfdump -R /var/flows -s srcip/bytes -n 10
```

```text
Example data-quality result:
exporter | protocol | last_record | sequence_gap_count |
template_reset_count | receive_drop_count | clock_skew
```

## Validation, Linting & Testing Commands

- Replay NetFlow/IPFIX/sFlow fixtures and verify field mappings.
- Check template parsing and handling of missing or unknown fields.
- Verify sequence gaps, stale exporters, and collector receive drops.
- Compare live sampled totals with interface counters and document the difference.
- Run `python3 scripts/validate_skills.py`.

## Related Skills

- [network-observability-stack](../network-observability-stack/SKILL.md)
- [network-log-observability](../network-log-observability/SKILL.md)
- [network-data-pipelines](../network-data-pipelines/SKILL.md)
