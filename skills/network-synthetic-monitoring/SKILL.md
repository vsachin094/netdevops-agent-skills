---
name: network-synthetic-monitoring
description: "Design active network and application probes with ICMP, TCP, DNS, HTTP/TLS, TWAMP, and agent-based checks. Use this skill when reachability, latency, loss, jitter, or application response needs repeatable SLA evidence."
license: MIT
compatibility: Ping/ICMP, TCP/HTTP/DNS clients, TWAMP/UDP echo when supported, SmokePing, PingPlotter, SaaS or open-source agents, Prometheus Blackbox Exporter
---

# Network Synthetic Monitoring (Advanced)

Synthetic monitoring tests a probe's route and location. It does not test every user path or every application dependency. Define the probe placement and success criteria so the result is meaningful.

## Core Engineering Capabilities

- Place probes for branch, hub, cloud, service, and user-perspective coverage.
- Configure reachability, TCP, DNS, HTTP/TLS, and supported TWAMP/UDP echo checks.
- Record latency, jitter, loss, DNS/TLS response, status, and availability.
- Distinguish service failure from probe, agent, DNS, routing, or collector failure.
- Correlate synthetic results with route state, interface counters, flow, and logs.
- Translate success criteria into an SLO and alert policy.

## Architecture & Technical Design Patterns

Model checks in layers:

```text
reachability -> transport -> DNS -> application -> TLS/content
```

Run from independent locations and retain probe identity and egress context. A scheduled check, timeout, retry, and alert hysteresis are separate settings; retries should not be counted as additional independent observations.

Packet or throughput tests that can affect capacity should be run only in a change window or isolated test path. An RFC 2544-style test is useful for a controlled testbed or maintenance event, not as a normal continuous production check.

## Strict Engineering Guardrails (Anti-Hallucination & Best Practices)

- ICMP can be filtered or treated differently from user traffic. It is reachability evidence, not application availability proof.
- An HTTP 2xx response does not prove that authentication, downstream APIs, or critical content work.
- Agent clocks and scheduling affect latency and availability calculations.
- For SaaS probes, verify measurement methodology and retention before citing vendor data in an internal SLA.
- An SLA needs an observation window, target population, and explicit success rule. "99.9%" by itself is not enough.

## Step-by-Step Agent Execution Workflow

### Phase 1 (Intake & Scope)

List the services and target populations, probe locations, check types, schedule and timeout, success assertions, SLO, change windows, and privacy requirements.

### Phase 2 (Implementation)

1. Deploy or register probes and limit credentials/targets to the minimum needed.
2. Configure layered checks and expected DNS, TLS, status, and content behavior.
3. Record probe, target, egress, and collector health separately.
4. Build path/service views and distinguish probe outage from target outage.
5. Add alerts and runbooks with corroborating evidence.

### Phase 3 (Verification)

Test success and negative cases: timeout, DNS failure, TLS failure, wrong HTTP content, probe loss, and collector outage. Verify that target failure is not inferred when the collector or probe cannot report.

## Production Code / Template Example

### Input / Requirement

Probe locations, targets, check types, schedule/timeouts, success assertions, SLO, alert policy, and target credential handling.

### Output / Generated Code

Probe configuration, assertions, dashboards/queries, alert rules, and evidence collection steps.

```yaml
# Prometheus Blackbox Exporter module: adapt module and output syntax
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

- Validate Blackbox Exporter modules and alert rules with the installed tooling.
- Test success, timeout, DNS failure, TLS failure, and HTTP content mismatch.
- Compare synthetic loss/latency with packet or flow evidence where available.
- Check for probe, schedule, and collector failures separately.
- Run `python3 scripts/validate_skills.py`.

## Related Skills

- [network-observability-stack](../network-observability-stack/SKILL.md)
- [network-testing-framework](../network-testing-framework/SKILL.md)
- [network-flow-observability](../network-flow-observability/SKILL.md)
