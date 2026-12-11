# Self-Healing SRE & Observability Platform

> SLO-driven monitoring, incident response and bounded remediation

**Status: Design blueprint — implementation, deployment and test evidence pending.** This repository documents intended architecture and engineering acceptance criteria. No running infrastructure or validated results are claimed.

## Problem and objectives

Operate an instrumented distributed application, detect and investigate faults, and demonstrate recovery through safe automation and measured incident exercises.

## Architecture

![Proposed architecture](docs/architecture.svg)

Instrument services to emit metrics, traces and logs. The collector routes telemetry to appropriate backends. Prometheus evaluates SLOs and alerts; Alertmanager routes alerts to operators and a restricted remediation service. The controller executes only allowlisted actions with cooldown and audit records.

See [architecture notes](docs/architecture.md) and [editable Graphviz source](docs/architecture.dot).

## Technology stack

Kubernetes, OpenTelemetry Demo or small microservices, OpenTelemetry Collector, Prometheus, Loki, Tempo, Grafana, Alertmanager, HPA, KEDA, k6 and Python.

## Security controls

| Control | Planned implementation |
|---|---|
| Access | Restrict dashboard and backend access using authenticated ingress and namespace RBAC. |
| Telemetry | Use TLS where supported, redact tokens and personal information before storage, configure retention. |
| Remediation | Use a dedicated least-privilege service account, allowlisted targets and actions, cooldown, max attempts and manual approval for destructive actions. |
| Network | Default-deny policies; do not expose metrics/log stores publicly. |
| Testing | Inject faults only in a controlled lab; isolate load and protect production-like resources. |

## Delivery roadmap

1. [ ] Deploy demo app and observability stack with persistent storage sized for lab.
2. [ ] Instrument request rate, errors, duration, dependency spans and structured logs.
3. [ ] Define availability and latency SLIs, SLOs, recording rules and multi-window burn-rate alerts.
4. [ ] Configure HPA/KEDA and a bounded remediation service; add runbooks and notifications.
5. [ ] Use k6 and controlled faults; capture dashboards, incident timelines and postmortems.

## Validation and acceptance criteria

All scenarios below are planned tests, not completed results.

| Scenario | Expected outcome |
|---|---|
| Kill application pod | Kubernetes recovers; measure disruption. |
| Inject API latency | Alert fires; trace identifies bottleneck. |
| Increase load | HPA scales within limits. |
| Queue backlog | KEDA scales consumers. |
| Repeated remediation alert | Cooldown prevents action loop. |

### Operational targets

Proposed availability SLO 99.9%, p95 latency <300 ms and MTTR <5 minutes for selected lab faults. Report real measured values and observation window; a short demo cannot establish monthly availability.

## Planned repository layout

```text
.github/workflows/      CI, security checks, releases
applications/           Application or demo service
infrastructure/         Terraform modules and environment configuration
kubernetes/              Helm charts and manifests
gitops/                  Desired-state delivery configuration
security/                Threat model and policies
observability/           Dashboards, SLOs and alerts
tests/                   Integration, security and failure tests
scripts/                 Bootstrap, validation and teardown
docs/                    Architecture, ADRs and runbooks
evidence/                Redacted deployment and test results
```

Only documentation and diagrams are included at this stage. Add implementation directories as work progresses.

## Deployment plan

Use a dedicated sandbox cloud project and billing budget; configure a remote Terraform state backend, short-lived deployment identity and separate staging/production configuration. Validate Terraform plans, apply only to approved environments, then bootstrap GitOps and verify application health. Record actual deployment commands and outputs after implementation. Run destructive tests only on isolated resources; tear down billable resources when the demo ends.

## Trade-offs and limitations

Automation must not hide root causes or restart services indiscriminately. Tune alerting against actual baseline; account for missing telemetry and avoid high-cardinality labels.

## Definition of done

- [ ] Repeatable provisioning and working cloud endpoint
- [ ] Automated CI/CD and security controls with negative tests
- [ ] Observability, actionable alerts and operational runbooks
- [ ] Measured failure recovery and redacted evidence
- [ ] Cost estimate, teardown procedure and documented trade-offs
- [ ] Recorded demo with reproducible setup instructions

## References for implementation

- https://opentelemetry.io/docs/demo/
- https://sre.google/workbook/alerting-on-slos/
