---
name: network-log-observability
description: "Build network syslog and event observability pipelines for collection, parsing, enrichment, search, alerting, and audit correlation. Use this skill when device logs, security events, or operational changes must be centralized and investigated reliably."
license: MIT
compatibility: Syslog RFC 3164/5424, rsyslog, syslog-ng, Fluent Bit, OpenTelemetry Collector, Loki, Elasticsearch/OpenSearch, Splunk, or vendor SIEM ingestion
---

# Network Log Observability (Intermediate)

Standardize event identity, time, source, facility/severity, and device metadata before indexing. Preserve the original record and make normalization transformations auditable.

## Core Engineering Capabilities

- Configure UDP/TCP/TLS syslog receivers and source allow-listing.
- Parse RFC 3164/5424 headers and vendor-specific message bodies without destructive transformations.
- Normalize to ECS/OpenTelemetry-style fields or an explicitly documented internal schema.
- Enrich from inventory and change systems while preserving source-of-truth provenance.
- Create searchable dashboards, detections, audit queries, and alert runbooks.

## Architecture & Technical Design Patterns

**Pipeline:** network device -> relay/collector -> decode -> normalize -> enrich -> route -> store/alert.

- Store raw payload or a reversible reference, normalized fields, ingestion time, and source address.
- Normalize timestamps to UTC and preserve the source-reported timestamp plus offset when available.
- Use bounded labels/tags; do not use full messages or route prefixes as metric labels.
- Treat vendor facility/severity mappings as vendor/configuration dependent.
- Route security, availability, configuration, and compliance events separately when policy requires.

## Strict Engineering Guardrails (Anti-Hallucination & Best Practices)

- UDP syslog has no delivery guarantee; TCP or a reliable relay does not guarantee application correctness and TLS is not guaranteed by plain syslog.
- Validate clock/NTP configuration; ingestion time alone may misrepresent event time.
- Redact secrets and credentials according to policy before copying logs to broader systems.
- Avoid assuming RFC 5424 when devices emit RFC 3164 or vendor-prefixed formats.
- Do not claim a change, login, or incident occurred solely from a possibly delayed or duplicated event.

## Step-by-Step Agent Execution Workflow

### Phase 1 (Intake & Scope)

Inventory sources, formats, transport/TLS needs, volume, retention, ownership, and security/audit requirements.

### Phase 2 (Implementation)

1. Configure source allow-lists and collectors with receive/authentication controls.
2. Parse headers and vendor messages; retain raw data and mapping provenance.
3. Enrich from inventory/change data and add bounded device/site/role fields.
4. Build ingestion-health checks, searches, dashboards, detections, and runbooks.

### Phase 3 (Verification)

Replay RFC 3164, RFC 5424, malformed, duplicate, and vendor fixtures. Verify timestamp, source, severity, parsing, enrichment, retention, and alert behavior.

## Production Code / Template Example

### Input / Requirement

Provide device inventory, syslog formats/transports, collector target, normalization schema, retention, and alert criteria.

### Output / Generated Code

Return collector configuration, parsers, routing rules, enrichment joins, dashboards, and validation fixtures.

```yaml
# Fluent Bit-style conceptual pipeline (adapt names/options to the chosen build)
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

```text
Normalized event:
timestamp_utc | source_address | device | facility | severity |
event_code | vendor_message | raw_reference
```

## Validation, Linting & Testing Commands

- Parse sample RFC 3164, RFC 5424, malformed, and vendor-specific records.
- Verify receive/ingest gaps, duplicate counts, timestamp skew, and destination health.
- Search by device, event code, change ID, and time; test redaction and retention.
- Run the repository validator: `python3 scripts/validate_skills.py`.

## Related Skills

- [network-observability-stack](../network-observability-stack/SKILL.md)
- [network-flow-observability](../network-flow-observability/SKILL.md)
- [config-sanitizer](../config-sanitizer/SKILL.md)
