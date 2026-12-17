---
name: network-synthetic-monitoring
description: "Design active network and application synthetic monitoring using ICMP, TCP/HTTP/DNS probes, TWAMP/UDP echo, and agent-based service checks. Use this skill when availability, latency, jitter, packet loss, or path quality need measurable SLA evidence."
license: MIT
compatibility: Ping/ICMP, TCP/HTTP/DNS clients, TWAMP/UDP echo when supported, SmokePing, PingPlotter, ThousandEyes-style SaaS or open-source agents, Prometheus Blackbox Exporter
---

# Network Synthetic Monitoring (Advanced)

Synthetic checks measure the probe path and location, not every device or application path. Define probe geometry, schedule, success criteria, and failure correlation explicitly.

## Core Engineering Capabilities

- Place distributed probes for user, branch, hub, cloud, and service perspectives.
- Configure ICMP, TCP, DNS, HTTP/TLS, and supported TWAMP/UDP echo checks.
- Record latency, jitter, loss, DNS response, TLS, status, and availability evidence.
- Correlate synthetic failures with routes, interface counters, flow, and logs.
- Define SLOs and alerts that distinguish a probe outage from service or path degradation.

## Architecture & Technical Design Patterns

**Test layers:** reachability -> transport -> DNS -> application -> TLS/content.

- Run from independent probe locations and record probe identity and egress path.
- Separate schedule, timeout, retries, and hysteresis; retries are not independent observations.
- Use RFC 2544-like controlled tests only in maintenance or isolated paths; do not disrupt production.
- Store probe metadata and targets outside metric labels if cardinality or privacy is a concern.
- Link probe failures to a runbook and corroborating data.

## Strict Engineering Guardrails (Anti-Hallucination & Best Practices)

- ICMP may be filtered or de-prioritized and is not proof of application availability.
- HTTP success can mask degraded dependencies unless critical assertions are included.
- Agent clocks and schedule skew affect latency and availability calculations.
- Vendor and SaaS probe claims require documented methodology and retention.
- An SLA percentage needs a defined observation window, target population, and success definition.

## Step-by-Step Agent Execution Workflow

### Phase 1 (Intake & Scope)

Identify services and target populations, probe locations, measurement interval, success criteria, SLOs, change windows, and privacy constraints.

### Phase 2 (Implementation)

1. Deploy or register probes with secure target and credential handling.
2. Configure layered checks and expected DNS/TLS/application responses.
3. Normalize measurements and create path, service, and probe-health dashboards.
4. Build alerts with independent corroboration and runbook links.

### Phase 3 (Verification)

Perform positive and negative tests, loss/jitter scenarios, DNS/TLS failure, and probe outage. Verify target results are not inferred from an unavailable collector.

## Production Code / Template Example

### Input / Requirement

Provide probe locations, targets, test types, schedule/timeouts, success assertions, SLOs, and alert policy.

### Output / Generated Code

Return probe configuration, check assertions, dashboard queries, alert rules, and evidence collection procedures.

```yaml
# Prometheus Blackbox Exporter module concept
modules:
  http_2xx_tls:
    prober: http
    timeout: 5s
    http:
      preferred_ip_protocol: ip4
      tls_config:
        insecure_skip_verify: false
      valid_status_codes: [200, 204]
```

```text
Probe result:
probe_location | target | check_type | success | rtt_ms |
jitter_ms | loss_pct | dns_ms | tls_valid | timestamp
```

## Validation, Linting & Testing Commands

- Verify Blackbox Exporter/modules and alert rules with the collector's available lint/test tooling.
- Test success, timeout, DNS failure, TLS failure, and HTTP content mismatch.
- Compare synthetic loss/latency with packet or flow evidence and distinguish probe and collector failures.
- Run the repository validator: `python3 scripts/validate_skills.py`.

## Related Skills

- [network-observability-stack](../network-observability-stack/SKILL.md)
- [network-testing-framework](../network-testing-framework/SKILL.md)
- [network-flow-observability](../network-flow-observability/SKILL.md)
