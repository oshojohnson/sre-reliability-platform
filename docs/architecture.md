# Architecture and engineering decisions

**Status:** Proposed; subject to validation during implementation.

![Architecture](architecture.svg)

## Component interactions

Instrument services to emit metrics, traces and logs. The collector routes telemetry to appropriate backends. Prometheus evaluates SLOs and alerts; Alertmanager routes alerts to operators and a restricted remediation service. The controller executes only allowlisted actions with cooldown and audit records.

## Components

- **k6 / controlled fault injection**
- **Instrumented microservices**
- **OpenTelemetry Collector**
- **Prometheus
SLIs / burn-rate rules**
- **Loki
Logs**
- **Tempo
Traces**
- **Grafana
SLO dashboards**
- **Alertmanager**
- **Operator
Runbooks / incident response**
- **Restricted remediation
Audit + cooldown**
- **HPA / KEDA**

## Trust boundaries and controls

| Boundary | Intended control |
|---|---|
| Access | Restrict dashboard and backend access using authenticated ingress and namespace RBAC. |
| Telemetry | Use TLS where supported, redact tokens and personal information before storage, configure retention. |
| Remediation | Use a dedicated least-privilege service account, allowlisted targets and actions, cooldown, max attempts and manual approval for destructive actions. |
| Network | Default-deny policies; do not expose metrics/log stores publicly. |
| Testing | Inject faults only in a controlled lab; isolate load and protect production-like resources. |

## Design decisions and constraints

Automation must not hide root causes or restart services indiscriminately. Tune alerting against actual baseline; account for missing telemetry and avoid high-cardinality labels.

Use immutable artifact references, environment-scoped credentials and declarative infrastructure. Prefer managed services where practical. Document any lab-only substitutions and their impact on production readiness.

## Verification plan

| Scenario | Expected outcome |
|---|---|
| Kill application pod | Kubernetes recovers; measure disruption. |
| Inject API latency | Alert fires; trace identifies bottleneck. |
| Increase load | HPA scales within limits. |
| Queue backlog | KEDA scales consumers. |
| Repeated remediation alert | Cooldown prevents action loop. |

Proposed availability SLO 99.9%, p95 latency <300 ms and MTTR <5 minutes for selected lab faults. Report real measured values and observation window; a short demo cannot establish monthly availability.

## Evidence to collect

Record commit SHA, environment, deployment timestamp, relevant pipeline runs, sanitised screenshots, failure timeline and measured outcomes. Do not commit secrets, private keys, customer data, Terraform state or unredacted logs.

## Diagram maintenance

With Graphviz installed, run from the repository root:

```bash
dot -Tsvg docs/architecture.dot -o docs/architecture.svg
```
