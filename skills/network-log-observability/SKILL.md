---
name: network-log-observability
description: "Build network syslog and event pipelines for collection, parsing, enrichment, search, alerting, and audit correlation. Use this skill when device logs or change/security events must be centralized and investigated consistently."
license: MIT
compatibility: Syslog RFC 3164/5424, rsyslog, syslog-ng, Fluent Bit, Grafana Alloy, OpenTelemetry Collector, Loki, Elasticsearch/OpenSearch, Splunk, or vendor SIEM ingestion
---

# Network Log Observability (Intermediate)

Central syslog is often messy before it reaches the collector: mixed formats, UTC assumptions, duplicated relays, vendor-specific headers, and devices that send the right event to the wrong facility. Decide what must be preserved and normalized before indexing.

## Core Engineering Capabilities

- Configure syslog receivers, relays, source allow-lists, and protected transport.
- Parse RFC 3164/5424 headers and vendor message bodies.
- Keep raw or reversibly referenced events while adding normalized fields.
- Enrich events from inventory and change systems with provenance.
- Build ingestion-health checks, searches, detections, and incident timelines.
- Route security, availability, configuration, and compliance events according to policy.

## Architecture & Technical Design Patterns

The usual pipeline is: network device -> relay/collector -> decode -> normalize -> enrich -> route -> search/store/alert.

An event should retain enough context to be independently checked:

```text
source timestamp/offset | ingestion timestamp | source address |
device identity | facility/severity | event code/message |
normalized fields | raw payload reference | enrichment provenance
```

Normalize timestamps to UTC for correlation, but keep the source timestamp and offset where available. Device clocks and ingestion time can differ, and ingestion time alone should not be presented as the event time.

Store the raw event or an auditable reference when the platform and retention policy permit. Normalized fields make queries easier, but a parser change should not destroy the evidence needed to reproduce an old result.

## Strict Engineering Guardrails (Anti-Hallucination & Best Practices)

- UDP syslog has no delivery acknowledgement. TCP improves stream handling but is not proof that an application received or processed every event.
- TLS protects transport, but only if certificates, trust stores, names, and endpoint policy are configured and tested.
- Do not assume every vendor sends RFC 5424 or map facility/severity the same way.
- Redact secrets in the pipeline before logs are copied to less-controlled systems.
- Duplicates are common around relays and HA changes. Count and identify them rather than silently dropping or treating every copy as a separate incident.
- A login or change event can be delayed or incomplete. Do not state that an action occurred solely from a parser's normalized output.

## Step-by-Step Agent Execution Workflow

### Phase 1 (Intake & Scope)

Inventory sources and formats, transport requirements, expected volume, retention, ownership, search/audit needs, and sensitive fields. Identify relays and time sources before choosing a parser.

### Phase 2 (Implementation)

1. Configure source allow-lists and receive controls.
2. Decode headers and vendor prefixes; retain raw payload references.
3. Normalize facility, severity, timestamp, device, and event code fields.
4. Enrich from inventory/change sources and retain provenance.
5. Add receive-health metrics, parser failure handling, routing, and retention.
6. Build searches and detections around actual event codes and tested fields.

### Phase 3 (Verification)

Replay RFC 3164, RFC 5424, malformed, duplicate, vendor-prefixed, and missing-timezone samples. Verify source identity, timestamps, facility/severity, parser fallback, enrichment, redaction, retention, and alert behavior.

## Production Code / Template Example

### Input / Requirement

Device inventory, syslog formats and transports, collector target, normalization schema, retention, sensitive-field handling, and alert criteria.

### Output / Generated Code

Collector configuration, parsers, routing rules, enrichment joins, searches/dashboards, and representative fixtures. Adapt syntax to the selected collector and destination.

```text
Illustrative normalized event:

timestamp_utc=2026-12-18T00:00:00Z
source_address=192.0.2.10
device=edge1.example.net
facility=local7
severity=notice
event_code=CONFIG_I
raw_reference=blob://syslog/20261218/device-edge1/...
```

```yaml
# Conceptual Fluent Bit pipeline; validate syntax for the installed build
inputs:
  - type: syslog
    mode: udp
    port: 514
    parser: rfc5424
outputs:
  - type: loki
    labels:
      - source
      - facility
      - severity
```

## Validation, Linting & Testing Commands

- Parse RFC 3164, RFC 5424, malformed, duplicate, and vendor fixtures.
- Check receive/ingest gaps, parser failures, timestamp skew, and destination health.
- Search by source, event code, change reference, and time.
- Test redaction and deletion/retention behavior.
- Run `python3 scripts/validate_skills.py`.

## Related Skills

- [network-observability-stack](../network-observability-stack/SKILL.md)
- [network-flow-observability](../network-flow-observability/SKILL.md)
- [config-sanitizer](../config-sanitizer/SKILL.md)
