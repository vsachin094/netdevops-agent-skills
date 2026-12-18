# Security Policy

## Supported Versions

The repository provides security fixes for the current release and the `main`
branch. Older releases are not maintained unless a security issue also affects
`main`.

| Version | Supported          |
| ------- | ------------------ |
| main    | :white_check_mark: |
| v1.0    | :white_check_mark: |
| < v1.0  | :x:                |

## Reporting a Vulnerability

Please report suspected vulnerabilities privately through GitHub's private
vulnerability reporting:

**[Report a vulnerability](https://github.com/vsachin094/netdevops-agent-skills/security/advisories/new)**

Include enough detail to reproduce and assess the issue, such as:

- the affected file, skill, script, or workflow;
- the expected and observed behavior;
- a minimal reproduction or proof of concept;
- the potential impact and any suggested remediation; and
- whether the issue exposes credentials, secrets, customer configuration, or
  other sensitive information.

Do not include live credentials or private data in a report. Do not test against
network devices, controllers, or cloud resources unless you have explicit
authorization.

The maintainer will acknowledge the report, investigate it, and coordinate a
fix and disclosure timeline. The maintainer may ask for additional information
or decline a report if it is outside the repository's scope or is not
reproducible.

Please allow coordinated disclosure before publishing details publicly.

## Scope

Relevant reports include vulnerabilities in repository scripts or automation
examples, unsafe or misleading skill guidance that can cause credential
disclosure or unintended network changes, secret or sensitive-data exposure,
supply-chain issues, and failures in repository validation that permit unsafe
content to pass.

Issues requiring a misconfigured or unauthorized live environment, or failures
caused only by running a documented example outside its stated prerequisites,
may be considered out of scope.
