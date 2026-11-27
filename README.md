# Splunk Observability Cloud Dashboard Skill

An agent skill for designing, validating, and optionally publishing Splunk Observability Cloud dashboards from natural-language requests or structured YAML/JSON. It generates Terraform using the `splunk-terraform/signalfx` provider by default, or REST API payloads when requested.

The central rule is **never invent telemetry**. Metrics, dimensions, SignalFlow, units, provider attributes, and API operations must be grounded in evidence. When an implementation cannot be verified, the requested panel remains in the design as `UNVERIFIED` and is omitted from deployable output.

## What it does

- Builds dashboards for SRE, engineering, and executive audiences, choosing visualizations and layouts for the operational questions.
- Covers APM services, Kubernetes, Azure, host infrastructure, and RUM, with guidance for other telemetry when it can be verified.
- Discovers telemetry from an existing authenticated connection when available, or uses a supplied inventory or official documentation.
- Uses Splunk APM Monitoring MetricSets and histogram operations where appropriate; it distinguishes request counts from rates and verifies percentile and unit semantics.
- Prefers the new dashboard experience where the chosen automation path supports it; otherwise uses verified classic-compatible patterns.
- Separates generation, validation, and publication, with explicit confirmation before remote writes.

This repository contains **skill instructions and reference material**, not a standalone dashboard application or a bundled deployment service. Results depend on the agent host, available tools, access permissions, target telemetry, and the evidence gathered for the request.

## Getting started

1. Clone this repository, or copy the complete [skill directory](.github/skills/splunk-o11y-dashboard/) into `.github/skills/splunk-o11y-dashboard/` in your workspace.
2. Open the workspace in a skill-capable agent host, such as GitHub Copilot in VS Code or Copilot CLI. The skill entry point is [SKILL.md](.github/skills/splunk-o11y-dashboard/SKILL.md); keep its `references/` directory alongside it.
3. Ask for a Splunk Observability Cloud dashboard. State the service or resources, environment, dashboard group, desired panels, and whether you want Terraform or REST.

Terraform is the default output and **Generate** is the default mode. No Splunk credentials are needed to read the skill or make a documentation-only request. Live discovery, runtime validation, planning, and publication require appropriate tools, target configuration, connectivity, and permissions. Never put access tokens in prompts, generated artifacts, or logs; use an existing secure connection or environment-based configuration.

## Example requests

### Natural language

```text
Design an SRE dashboard for the payments service in the test environment.
Create a new dashboard group named Payments Observability and a dashboard named
Payments Service Overview. Include request count, error percentage, and p50,
p95, and p99 request latency. Use Terraform in Generate mode; do not apply.
Verify the telemetry and keep unsupported panels in the design.
```

### REST publication

```text
Use the REST API to create a dashboard for the payments service in test.
Show the proposed layout, visualizations, verified metric and dimension mapping,
and any unsupported panels. Validate the queries and ask for confirmation before
creating or changing any Splunk resources.
```

### Structured input

The following describes a request, not an inventory or proof that the service and telemetry exist. Here, `Application Observability` is an existing group to resolve in the target organization.

```yaml
dashboard:
  name: "Payments Service Overview"
  audience: "sre"
  experience: "auto"
  output: "terraform"
  mode: "generate"

target:
  realm: "eu0"
  dashboard_group: "Application Observability"

scope:
  service: "payments"
  environment: "test"

panels:
  - title: "Request Count"
    question: "How many requests is the service receiving?"
    visualization: "single_value"
  - title: "Error Rate"
    question: "What percentage of requests are failing?"
    visualization: "time_chart"
  - title: "P95 Latency"
    question: "What is the p95 request latency?"
    visualization: "time_chart"
    percentile: 95
```

Structured input is authoritative: unrequested windows, intervals, groupings, filters, variables, and dashboard groups are not silently added. Documented skill defaults are reported when applied. See the [input specification](.github/skills/splunk-o11y-dashboard/references/input-spec.md).

## Workflow and safety

| Mode | Behavior | Splunk resource writes |
|---|---|---|
| **Generate** | Produce grounded artifacts and perform reasoning-time checks. Read-only discovery is allowed with an existing connection. No Terraform initialization, plan, or live SignalFlow execution. | Never |
| **Validate** | Generate and, when available, run relevant tooling and read-only runtime checks. Terraform plan requires the appropriate provider, backend, and target context. | Never |
| **Publish** | Validate, show the proposed changes and unresolved risks, and request explicit confirmation before applying or publishing. | Only after explicit confirmation |

Before any dashboard artifact is written, the skill classifies requested semantics and prerequisites. It asks for decisions needed for a correct implementation and excludes unresolved resources from the outset. In particular:

- A dashboard group must be grounded; a missing group is not invented or replaced with an unrequested required variable.
- A dashboard filter or variable requires evidence that it actually constrains the intended charts and telemetry. A known dimension name alone is not enough.
- Documented telemetry is not proof of live availability. APM endpoint dimensions, error values, request-rate calculations, and latency units are verified for the selected source.
- Custom dimensionalized APM MetricSets are excluded from standard default-MetricSet queries where appropriate to avoid double counting.
- Chart types, layouts, provider schemas, REST methods and fields, and source-to-display unit conversions are checked before use.

For existing resources, the skill checks relevant Terraform state and drift or REST resource identity and update semantics before proposing changes. Destructive changes require explicit identification, dependency checks, and separate approval. Failed reads, uncertain write outcomes, stale state, and incomplete searches are not treated as proof that a resource is absent; the skill does not blindly retry creates or delete resources as a workaround. Partial failures are reported with known resource IDs, and cleanup is not automatic.

See the [Terraform rules](.github/skills/splunk-o11y-dashboard/references/terraform.md) and [REST API rules](.github/skills/splunk-o11y-dashboard/references/rest-api.md) for the full gates.

## Verification and lifecycle status

Telemetry evidence is classified as `VERIFIED_LIVE`, `VERIFIED_INVENTORY`, `VERIFIED_DOCS`, or `UNVERIFIED`. Documentation-backed telemetry may still be absent from the target organization.

Generated dashboard responses end with a lifecycle status reflecting what actually happened:

| Terraform | REST | Meaning |
|---|---|---|
| `GENERATED` | `GENERATED` | Artifacts produced, not validated against the target. |
| `STATICALLY_VALIDATED` | `STATICALLY_VALIDATED` | Relevant structure and semantics reviewed; target runtime validation not achieved. |
| `PLAN_VALIDATED` | `RUNTIME_VALIDATED` | Terraform plan succeeded, or relevant read-only REST checks succeeded against the target. |
| `APPLIED` | `PUBLISHED` | The approved Terraform apply or REST publication completed. |

An editor diagnostic or generated payload is not a successful Terraform validation, plan, runtime query, or publication. See the [output contract](.github/skills/splunk-o11y-dashboard/references/output-contract.md).

## Repository guide

| Path | Purpose |
|---|---|
| [SKILL.md](.github/skills/splunk-o11y-dashboard/SKILL.md) | Skill entry point, workflow, and mandatory generation gates. |
| [agents/openai.yaml](.github/skills/splunk-o11y-dashboard/agents/openai.yaml) | ChatGPT-specific agent metadata. |
| [telemetry-discovery.md](.github/skills/splunk-o11y-dashboard/references/telemetry-discovery.md) | Evidence sources, metric and dimension validation. |
| [signalflow.md](.github/skills/splunk-o11y-dashboard/references/signalflow.md) | Histogram operations, grouping, calculations, and units. |
| [dashboard-design.md](.github/skills/splunk-o11y-dashboard/references/dashboard-design.md) | Visualization selection, hierarchy, and layout. |
| [terraform.md](.github/skills/splunk-o11y-dashboard/references/terraform.md) / [rest-api.md](.github/skills/splunk-o11y-dashboard/references/rest-api.md) | Output-specific schema, validation, and publication safeguards. |
| [input-spec.md](.github/skills/splunk-o11y-dashboard/references/input-spec.md) / [output-contract.md](.github/skills/splunk-o11y-dashboard/references/output-contract.md) | Request interpretation and result reporting. |
| [kubernetes.md](.github/skills/splunk-o11y-dashboard/references/kubernetes.md), [azure.md](.github/skills/splunk-o11y-dashboard/references/azure.md), [host-infrastructure.md](.github/skills/splunk-o11y-dashboard/references/host-infrastructure.md), [rum.md](.github/skills/splunk-o11y-dashboard/references/rum.md) | Domain-specific telemetry and dashboard guidance. |
| [acceptance-tests.md](.github/skills/splunk-o11y-dashboard/references/acceptance-tests.md) | Manual regression scenarios, criteria, and recorded results. |

## Testing and contributing

The [acceptance scenarios](.github/skills/splunk-o11y-dashboard/references/acceptance-tests.md) cover dashboard generation and publication, multiple telemetry domains, ambiguous input, large dashboards, credential safety, REST retries and destructive operations, Terraform state and drift, and clean-environment packaging. Run a relevant scenario in an appropriate agent session and compare its output with the stated pass and failure criteria. Recorded results are historical; they do not prove a new run passed or that automatic skill selection occurred.

When contributing, ground changes in official Splunk, OpenTelemetry, or provider documentation; update the relevant reference and entry point; and add or update a focused acceptance scenario. Do not include credentials, Terraform state or plans, caches, or temporary artifacts in a skill package.

## Disclaimer

This community project is not affiliated with or endorsed by Splunk or Cisco. Review generated dashboards and plans before applying them to any environment.
