# LLM Gateway & Evaluation Platform

> **Status:** Proposed architecture / planned implementation. All capabilities, metrics and acceptance criteria below are design objectives, not completed work or verified production results.

A production-style, multi-provider LLM gateway and automated evaluation platform designed to demonstrate reliability engineering for AI systems. The platform centralizes model access, enforces routing and resilience policies, tracks inference latency and cost, and validates model and prompt changes before deployment.

This is the second component of an integrated AI Systems Reliability Engineering portfolio. It complements the [Production RAG Platform on Kubernetes](../production-rag-platform) by providing a stable inference interface and a repeatable AI quality-control process. The gateway is independently deployable and usable by other applications.

## Objectives

- Provide consistent REST and gRPC interfaces for multiple LLM providers.
- Implement bounded retries, timeouts, circuit breakers and policy-driven failover.
- Track request-level latency, token usage, estimated inference cost and provider errors.
- Benchmark candidate models against versioned evaluation datasets.
- Detect behavioral regressions and potential quality drift through scheduled evaluations.
- Block failing model, prompt and routing configuration changes in CI/CD.
- Establish service-level objectives, dashboards, alerts, runbooks and incident response procedures.
- Protect sensitive data, enforce provider eligibility and preserve auditable configuration history.

## Architecture

```mermaid
flowchart TD
    Client[RAG platform / API clients] --> REST[REST API / FastAPI]
    Client --> GRPC[gRPC service]
    REST --> Core[Shared gateway core]
    GRPC --> Core
    Core --> Policy[Authentication / quotas / routing policy]
    Policy --> Resilience[Timeouts / retries / circuit breakers]
    Resilience --> A[OpenAI adapter]
    Resilience --> B[Anthropic adapter]
    Resilience --> C[Gemini adapter]
    Core --> Telemetry[OpenTelemetry / metrics / logs]
    Core --> DB[(PostgreSQL usage and audit records)]
    Eval[Scheduled evaluation worker] --> Core
    Dataset[Versioned datasets and prompts] --> Eval
    Eval --> Results[(Evaluation results)]
    Results --> Gate[Quality gate / promotion decision]
    CI[GitLab CI/CD] --> Eval
    Gate --> Deploy[Approved configuration deployment]
    Telemetry --> Dash[Datadog dashboards and alerts]
```

REST and gRPC share the same application core so routing, authorization and resilience behavior remain consistent. Evaluation requests use an explicit candidate-model route with failover disabled to avoid attributing a fallback model's output to the candidate. Evaluation traffic has separate credentials, budgets and telemetry labels.

## Technology stack

| Layer | Proposed technology |
|---|---|
| Language | Python |
| REST API | FastAPI, Pydantic |
| RPC | gRPC, Protocol Buffers |
| Provider integration | Official SDKs or HTTP APIs; OpenAI, Anthropic, Gemini |
| Persistence | PostgreSQL, SQLAlchemy, Alembic |
| Testing | pytest, mocked providers, contract and integration tests |
| Evaluation | Python evaluation runner, versioned JSONL datasets |
| Observability | OpenTelemetry, Datadog; Prometheus-compatible metrics where useful |
| Delivery | Docker, GitLab CI/CD, Helm |
| Deployment | Local Docker Compose first; GKE integration later |
| Secrets | Local environment injection for development; Secret Manager and Workload Identity Federation on GKE |

Provider names are proposed integration targets; no paid accounts or specific model versions are assumed. The initial release is non-streaming and text-only. Streaming, tools and multimodal requests are deferred until the core is reliable.

## Core capabilities

### Unified inference gateway

Normalize text-generation requests and responses while preserving provider-specific metadata. Unsupported parameters must return a clear validation error rather than being silently ignored. Use a provider adapter interface with generation, capability discovery and error normalization. Every response identifies the actual provider and model used, including fallback information.

### Routing and failover

Routing is based on an approved model alias, provider eligibility, workload classification, model capabilities, health, latency and cost constraints. A deterministic primary/fallback policy is sufficient for the MVP.

| Condition | Expected behavior |
|---|---|
| Healthy primary | Route to configured primary |
| Transient connection failure or eligible 5xx | Bounded retry with jitter; fallback if permitted |
| Provider rate limit | Respect Retry-After within request deadline or use eligible fallback |
| Open circuit | Skip provider until controlled half-open probes succeed |
| Invalid request / authentication error | Fail clearly; do not retry blindly |
| Safety refusal | Return refusal; never route around safety controls |
| All eligible providers unavailable | Return normalized 503 / gRPC UNAVAILABLE |
| Budget or quota exceeded | Reject with clear error; never bypass policy |

Enforce a total request deadline, bounded attempts and concurrency limits. Do not fail over across prohibited data-processing regions or to models that lack required capabilities. A timeout may still result in a billed provider request; record each attempt and do not claim exactly-once provider billing. Avoid retries for ambiguous outcomes unless explicitly allowed by policy. Keep circuit state per process in the MVP and document limitations when running multiple replicas.

### Request-level usage and cost accounting

Record request ID, tenant or workload ID, requested alias, actual provider/model, configuration version, duration, status, retry and fallback counts, token usage and estimated cost. Store attempt records separately from logical request records. When providers report no usage, label it unknown or estimated rather than zero.

Maintain a versioned pricing catalog with effective dates and currency. Calculate costs from reported input/output tokens and provider-specific pricing dimensions (including cached or reasoning tokens where applicable). Reconcile estimates with provider billing data when available. Pricing fixtures are illustrative, not current price quotes.

## API design

| REST endpoint | Purpose |
|---|---|
| POST /v1/generate | Generate text through an approved model alias |
| GET /v1/models | List authorized aliases and capabilities |
| GET /v1/usage | Authorized aggregate usage and cost report |
| POST /v1/evaluations | Submit an asynchronous evaluation job (admin only) |
| GET /v1/evaluations/{id} | Retrieve evaluation status and results |
| GET /health/live | Process liveness |
| GET /health/ready | Readiness to serve traffic |
| GET /metrics | Internal metrics endpoint, not publicly exposed |

Example request:

```json
{
  "model": "standard-text",
  "messages": [{"role": "user", "content": "Summarize this public document."}],
  "max_output_tokens": 256
}
```

Illustrative response (not a measured result):

```json
{
  "request_id": "req-example",
  "provider": "provider-a",
  "model": "configured-model-version",
  "text": "Example summary.",
  "usage": {"input_tokens": 30, "output_tokens": 12},
  "estimated_cost_usd": null,
  "fallback_used": false,
  "configuration_version": "example-v1"
}
```

The gRPC service exposes `Generate` and `ListModels` RPCs using versioned protobuf contracts. Map validation, quota, deadline and availability errors consistently across both protocols. Propagate trace IDs and deadlines. Authentication applies to both interfaces; administrative evaluation endpoints require a separate role.

## Evaluation platform

### Dataset and experiment design

Maintain immutable dataset versions containing case ID, input, expected answer or rubric, category, severity and relevant metadata. Use synthetic or approved public data; do not include client secrets or personal information. Keep development and held-out regression datasets separate.

Each evaluation records dataset version, prompt version, provider/model identifier, generation settings, evaluator version, timestamps, request outcomes and cost. Provider model aliases may change without notice, so preserve returned model identifiers when available and run scheduled comparisons even without code changes.

### Evaluation dimensions

| Dimension | Measurement |
|---|---|
| Correctness | Exact match, structured checks, task-specific rubric |
| Instruction following | Required fields, format and constraints |
| Groundedness | Evidence support when supplied context exists |
| Reliability | Successful completions, error and timeout rates |
| Performance | End-to-end p50/p95 latency under comparable workload |
| Cost | Estimated cost per successful task and total evaluation cost |
| Safety | Approved test cases for policy adherence and sensitive-data handling |

Prefer deterministic checks where possible. Use rubric-based LLM judging only when necessary; calibrate against human-reviewed examples, record judge versions and investigate disagreement. Do not treat judge scores as ground truth. Run repeated trials for stochastic cases, report sample counts and uncertainty, and compare models under equivalent task constraints.

### Regression gates

1. Select an approved baseline and a candidate configuration.
2. Run the same versioned dataset and evaluator against both.
3. Compare quality, latency, cost and critical-case outcomes.
4. Fail promotion if a critical case fails or an approved regression threshold is exceeded.
5. Mark inconclusive results as requiring review; do not silently pass incomplete evaluations.
6. Publish a machine-readable report and human-readable summary as CI artifacts.
7. Require explicit approval before promoting the candidate configuration.

Initial illustrative gates: no new critical failures; quality score no more than 3 percentage points below baseline; p95 latency no more than 20% above baseline; cost per successful task no more than 15% above baseline. Calibrate thresholds and sample sizes before treating them as meaningful. A deliberate cost/quality tradeoff requires documented approval.

### Scheduled drift detection

Run a small scheduled canary dataset daily and a broader benchmark weekly. Compare against a pinned approved baseline and historical results. Alert on repeated degradation, provider changes or evaluation failures. Investigate changes in task mix, prompt versions, evaluator behavior and provider responses before attributing degradation to model drift. Monitoring output quality is a proxy for behavioral drift; this project does not observe provider training data or internal model weights.

## Reliability engineering

### Proposed SLIs and SLOs

| SLI | Initial design target |
|---|---|
| End-to-end availability | 99.9% of eligible inference requests complete successfully over 30 days |
| Latency | 95% of eligible non-streaming requests finish within 5 seconds for a defined token budget and model tier |
| Usage telemetry completeness | 99% of completed requests have a usage record or explicit unknown-usage marker |
| Evaluation freshness | Daily canary completes within 24 hours of its scheduled start |

Eligible requests exclude client-caused invalid requests and authenticated quota violations; provider failures and gateway failures count against availability. Report gateway-only and provider-specific metrics separately for diagnosis. A 99.9% request-based SLO permits 0.1% unsuccessful eligible requests in the window. Targets must be validated under representative load before being adopted as service commitments.

Use multi-window burn-rate alerts (for example, 14.4x over 1h and 5m, and 6x over 6h and 30m, with both windows required per condition) for the 30-day availability objective. Tune alerts to traffic volume; low-traffic workloads may require synthetic probes. Freeze nonessential risky releases when the error budget is exhausted.

### Failure handling and recovery

- Use readiness and liveness checks that do not restart all replicas during a provider outage.
- Isolate evaluation workload concurrency from user traffic.
- Bound database connection pools and provider concurrency; apply backpressure.
- Buffer telemetry with bounded capacity and expose dropped-record metrics; do not silently claim complete accounting during storage outages.
- Use graceful shutdown, deployment rollbacks and versioned routing configuration.
- Keep runtime secrets outside Git and support credential rotation.

## Observability

| Signal | Examples |
|---|---|
| Gateway metrics | Request rate, error rate, duration histogram, in-flight requests |
| Provider metrics | Attempt latency, rate limits, timeouts, fallback and circuit state |
| Usage metrics | Input/output tokens, estimated cost, missing usage records |
| Evaluation metrics | Pass rate, score delta, critical failures, last successful run |
| Logs | Structured request IDs, model/config version, normalized errors |
| Traces | REST/gRPC ingress, routing, provider attempts, database operations |

Use bounded metric labels (provider, approved model alias, status class). Keep request IDs and tenant identifiers out of metric labels. Do not log prompts, completions, API keys or full provider errors by default. Define dashboards for service health, provider health, cost, evaluation quality and error-budget consumption.

## Security and governance

- Authenticate service clients and enforce tenant/workload authorization and quotas.
- Use TLS for remote REST/gRPC access; restrict internal and administrative endpoints.
- Enforce provider allowlists, data classification and approved processing locations before routing.
- Minimize retained data, redact logs and define retention and deletion policies.
- Store provider credentials in Secret Manager in cloud deployments; use least-privilege identities.
- Scan dependencies, container images and IaC; protect CI credentials and deployment environments.
- Treat evaluation inputs and model outputs as untrusted data; do not execute generated instructions.
- Require audited approvals for model, prompt, routing and budget policy changes.

## Data model

| Table | Purpose |
|---|---|
| inference_requests | Logical request outcome and effective configuration |
| provider_attempts | Individual attempts, errors, tokens and cost estimates |
| pricing_versions | Versioned provider pricing inputs |
| evaluation_runs | Dataset, candidate, baseline and run metadata |
| evaluation_results | Per-case outcomes, scores and diagnostics |
| configuration_audit | Approved configuration changes and promotion history |

Use migrations, foreign keys and unique request/attempt identifiers. Store sensitive evaluation artifacts separately with explicit retention controls. Index timestamps and common report filters. Test backup and restore before claiming recoverability.

## Proposed repository layout

```text
llm-gateway-evaluation/
├── src/llm_gateway/
│   ├── api/              # REST routes and schemas
│   ├── rpc/              # gRPC handlers
│   ├── core/             # Shared inference orchestration
│   ├── providers/        # Provider adapter implementations
│   ├── routing/          # Policy, retries, circuit breakers
│   ├── usage/            # Token and cost accounting
│   ├── telemetry/        # Metrics, logs, traces
│   └── storage/          # Database access
├── evaluations/
│   ├── datasets/
│   ├── rubrics/
│   ├── runner/
│   └── reports/
├── proto/
├── config/               # Model aliases, pricing, routing policies
├── migrations/
├── tests/                # Unit, contract, integration, failure drills
├── deploy/helm/
├── observability/
├── docs/
│   ├── architecture/
│   ├── adr/
│   ├── runbooks/
│   └── incidents/
├── Dockerfile
├── compose.yaml
├── pyproject.toml
├── .gitlab-ci.yml
├── .env.example
└── README.md
```

## Local development

The following is the intended developer workflow once scaffolding exists; these commands have not yet been implemented or verified.

Prerequisites: Python 3.12, Docker with Compose, Git, and optional provider API credentials. The default development profile uses mock providers so contributors can test routing and evaluations without paid API access.

```bash
cp .env.example .env
# Configure mock providers in .env; never commit real credentials.
docker compose up --build -d
curl --fail http://localhost:8080/health/ready
python -m pytest
```

Use a separate opt-in profile for live providers with explicit spending limits. Test gRPC using the published protobuf contract and a local client. Pin dependencies and document exact setup commands as part of Phase 1.

## CI/CD

```mermaid
flowchart LR
    MR[Merge request] --> L[Lint / type check / security scan]
    L --> T[Unit and contract tests]
    T --> I[Integration tests with mock providers]
    I --> E[Evaluation regression gate]
    E --> B[Build and scan container]
    B --> S[Deploy to staging]
    S --> V[Smoke tests / controlled live evaluation]
    V --> A[Manual promotion approval]
    A --> P[Deploy / verify / rollback if needed]
```

Mock evaluations run on every merge request. Live evaluations run in protected scheduled or manually approved pipelines; untrusted forks never receive provider credentials. Model or prompt changes require a live evaluation gate before production-style promotion. Cache non-sensitive fixtures, but do not substitute cached outputs for live provider drift checks.

## Operational readiness and client governance

Create a delivery-to-maintenance checklist covering API contracts, provider dependencies, architecture, configuration versions, dashboards, SLOs, runbooks, security checks, recovery drills and ownership. Document business-hours and mission-critical support models as illustrative service tiers, not actual customer commitments.

Routine maintenance includes approved provider credential rotation, compatible model updates within evaluation gates, incident remediation and dependency patching. New providers, changed data-processing boundaries, new modalities or major API changes require separate scope review and approval.

Runbooks: provider outage, rate-limit surge, excessive cost, evaluation regression, database outage, credential rotation and failed deployment. Each runbook includes detection, impact assessment, mitigation, rollback, verification and escalation. Publish blameless incident reports with timelines, contributing factors, owners and follow-up actions.

## Failure drills

| Scenario | Expected evidence |
|---|---|
| Primary provider returns 503 | Eligible fallback succeeds within deadline; attempt telemetry retained |
| Provider rate limiting | Bounded retry or fallback; no retry storm |
| All providers unavailable | Controlled failure, alert and no policy bypass |
| Safety refusal or invalid request | No inappropriate fallback |
| Candidate model quality regression | CI promotion blocked with report |
| Database unavailable | Documented degraded behavior and visible accounting gaps |
| Broken deployment | Rollback restores service and verification passes |

Use mock-provider fault injection and isolated staging environments. Record baseline and post-remediation recovery times over repeated trials. Do not report simulated results as commercial production outcomes.

## Acceptance criteria

| Capability | Proposed release criterion |
|---|---|
| Provider integration | Three adapters with contract tests; at least two live integrations validated where credentials permit |
| API parity | REST and gRPC pass shared behavioral contract tests |
| Failover | All defined eligible and ineligible failover cases pass |
| Evaluation dataset | At least 100 curated cases with versioned rubrics and critical-case labels |
| Regression gate | Deliberately degraded candidate is blocked in CI |
| Usage accounting | Attempt-level token/cost records or explicit unknown markers; reconciliation tested |
| Recovery | At least five documented failure drills; recovery times measured |
| Reliability | SLO calculations and alert behavior validated with test traffic |
| Security | No unresolved critical findings in release scans; authorization and isolation tests pass |
| Handover | Mandatory operational checklist completed and runbooks exercised |

## Implementation roadmap

| Phase | Scope | Exit criteria |
|---|---|---|
| 0 | Requirements, API contracts, threat model, architecture decisions | Approved design and testable acceptance criteria |
| 1 | REST gateway, PostgreSQL, mock provider, local Compose | End-to-end generation and persistence tests pass |
| 2 | Provider adapters, gRPC, routing and resilience | Contract tests and fault-injection scenarios pass |
| 3 | Usage accounting, OpenTelemetry, dashboards, SLOs | Verified request/attempt telemetry and alert tests |
| 4 | Evaluation runner, datasets, scheduled jobs and CI gates | Reproducible comparison report and failing-candidate gate |
| 5 | GKE integration, recovery drills and operational handover | RAG integration, tested rollback and documented operational readiness |

## Integration with the Production RAG Platform

Replace the RAG application's direct generation-provider adapter with a gateway client while leaving embedding and retrieval logic independent. Propagate deadlines, request IDs and prompt versions; preserve answer citations and handle normalized gateway errors. Keep embeddings on their approved provider configuration until an embedding-specific gateway contract is designed. The gateway does not own the RAG index or document authorization rules.

## Non-goals

Training or fine-tuning foundation models; hosting GPU inference clusters; building a general-purpose agent framework; guaranteeing provider billing accuracy; claiming actual client SLAs or production uptime from a laboratory deployment.

## License and contributions

Proposed open-source license: Apache-2.0, subject to confirmation before publication. Contributions should include tests, documentation and an explanation of reliability and security impact. Never submit real provider credentials, private datasets or unredacted customer content.
