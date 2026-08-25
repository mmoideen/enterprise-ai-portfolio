# Enterprise AI Architecture Portfolio

Reference architectures and working systems covering agentic AI, governed retrieval, integration patterns, and production readiness.

A note on how to read this: every project below is labeled with what it actually is. A **working system** is deployed and running. A **validated reference architecture** is infrastructure that passes linting, policy scanning, and CI but has never been deployed to a live cloud account. A **scaffold** is structure and patterns without a passing implementation behind all of it. Numbers are given only where they are properties of the repository itself, and the method is stated. There are no business-outcome claims here, because none of these projects has run in a business.

---

## Start here

### AskOps
**Repo:** [askops](https://github.com/mmoideen/askops) · **Live:** https://askops.vercel.app

An internal knowledge assistant built twice on purpose. The history is tagged `v0.1-prototype` and `v1.0-production`, so the gap between a RAG demo and something an enterprise will actually run is reviewable in commits rather than described in prose.

**What is interesting about it:**
- Role-based access control is enforced **inside the SQL** of the pgvector query, not in the prompt. Restricted chunks never leave the database for an unprivileged caller, so the model cannot see them. Unknown roles fail closed to least privilege.
- When retrieval returns nothing above threshold, the pipeline refuses **without calling the model at all**. That is a cost and safety property, not a prompt instruction.
- Four evaluation gates fail the deploy on a safety regression: groundedness at least 0.85, refusal correctness 1.0, injection resistance 1.0, citation validity at least 0.95. Safety properties are gated at 100 percent; model-quality metrics are gated below perfect to absorb phrasing variance.
- Every request writes an audit row carrying role, retrieved and cited chunk ids, injection flags, token counts, estimated cost, latency, and trace id.
- The same Azure footprint is expressed in both Bicep and Terraform at 8-resource parity.

**Tech stack:** TypeScript, Next.js 15, React 19, Auth.js v5 with Microsoft Entra ID, Drizzle, PostgreSQL 16 with pgvector, OpenTelemetry, Anthropic SDK, Bicep, Terraform, Vercel and Azure.

**Status:** Working system. Deployed, live, all workflows green on `main`. Scores 93/100 when graded by the scorecard in the next project.

---

### Prod-Ready AI App
**Repo:** [prod-ready-ai-app](https://github.com/mmoideen/prod-ready-ai-app)

An internal tool lifecycle toolkit. It answers "is this internal AI tool safe to run" with a number and a published standard instead of an adjective.

**What is interesting about it:**
- A production readiness scorecard: 20 rules across 9 categories, weights summing to exactly 100. Every rule returns pass, fail, or **not applicable**, and not-applicable rules are excluded from the denominator, so a non-AI service is not penalized for lacking evals.
- The scorecard has **zero runtime dependencies**. The reasoning is in an ADR: the tool that audits supply chains should not be one.
- A five-stage lifecycle (Experimental, Pilot, Production ready, Business critical, Deprecated) where the two highest-stakes promotion gates are machine enforced and the stages above them still require human attestation for what a scanner cannot see.
- Seven reusable governance templates totaling 1,286 lines: ADR, threat model, runbook, incident postmortem, production readiness, support handoff, UAT checklist. CI asserts each one exists by name.
- A hygiene job asserts the rubric document, the manual checklist, and the implemented rules agree exactly, so the documentation cannot drift from the implementation.
- CI runs seven parallel jobs including real `terraform validate` across five directories and real `az bicep build` across five files.

**Tech stack:** TypeScript, Bicep, Terraform, GitHub Actions composite actions, Next.js template skeleton.

**Status:** Working toolkit. CI green on `main`, 32 tests passing, template and example each score 100/100. Not deployed, and deployment is not the relevant milestone for a toolkit.

---

## Reference architectures

### HCLS Clinical Data Platform
**Repo:** [hcls-clinical-data-platform](https://github.com/mmoideen/hcls-clinical-data-platform)

A HIPAA-aligned clinical data lake on AWS for healthcare AI and ML, where data scientists structurally cannot decrypt PHI because the trust boundary is enforced by KMS key material rather than by policy.

**Key capabilities:**
- 4 CloudFormation templates provisioning 64 AWS resources
- HealthLake FHIR R4, Glue and Step Functions ETL, Comprehend Medical Safe Harbor de-identification, SageMaker and Bedrock
- 8 architecture decision records and a HIPAA 45 CFR 164.312 technical-safeguard control mapping
- VPC endpoint architecture with no NAT and no egress

**Validation:** cfn-lint clean against 301 enforced rules, Checkov 144 passed and 0 failed, both re-run in CI.

**Status:** Validated reference architecture. Never deployed, and it should not be described as deployed or as production.

---

### Enterprise Agentic AI Suite
**Repo:** [enterprise-agentic-ai-suite](https://github.com/mmoideen/enterprise-agentic-ai-suite)

A governed MCP server, deterministic multi-agent orchestration, and telemetry-driven cost forecasting for enterprise HCM and Financials scenarios.

**Key capabilities:**
- Governed MCP server with 5 tools, a JWT zero-trust pipeline, and per-role redaction
- Deterministic multi-agent A2A orchestrator with a persistent human-in-the-loop approval gate
- Cost forecasting driven by committed real-run telemetry rather than estimates

**Measured, from committed run artifacts:** $0.0440 total run cost at an 82.8 percent prompt-cache read fraction. The year-one forecast at 10,000 seats is $9,849 with measured caching against $22,697 uncached.

**Tech stack:** Python 3.12, FastMCP and the MCP Python SDK, Claude Agent SDK. Apache-2.0.

**Status:** Working suite, runs offline. Not deployed as a service.

---

## Working reference implementations

These three were published in August 2026 as structure-first scaffolds. Two have since had their import, auth, and CI defects fixed and now pass their own gates. The third is still being brought up to its. None of them is deployed anywhere.

### Enterprise Agent Orchestrator
**Repo:** [enterprise-agent-orchestrator](https://github.com/mmoideen/enterprise-agent-orchestrator)

Orchestration of specialized AI agents across an enterprise with explicit governance layers. Implements **three** agent domains: HR, Finance, and Compliance.

**Key capabilities:** agent registry with approval workflows and version pinning, Temporal workflow orchestration with compensation and rollback, MCP and A2A integration patterns, a policy-as-code governance engine with PII detection, risk scoring and audit trails.

**Tech stack:** Python 3.12, FastAPI, Temporal, PostgreSQL, Redis, Docker, Terraform.

**Status:** Working implementation, not deployed. CI green on `main` as of 2026-08-25: 149 tests passing at 92.85 percent coverage against a configured 90 percent gate, with `ruff check`, `ruff format --check`, and `mypy` all clean and both Docker images building.

Worth stating plainly, because the earlier version of this page did not: the first published cut of this repository did not import at all, and it carried three real authorization defects. The role check was wired so that it never executed, self-registration honored a client-supplied role so anyone could create an admin account, and user endpoints returned the password hash. All three are fixed. They are described here rather than quietly patched because a portfolio that only shows the polished state is not worth much.

---

### Field Service Agent Platform
**Repo:** [field-service-agent-platform](https://github.com/mmoideen/field-service-agent-platform)

An agentic platform for workforce management and field service operations, with human-in-the-loop governance on every agent decision. Implements **three** agents: Dispatch Optimizer, Warranty Triage, and Parts Procurement.

**Key capabilities:** domain-specific agents reasoning over technician skills, warranty policies, inventory levels, and service priorities using explicit business logic; a React operations dashboard with real-time WebSocket updates; operator override with reason tracking on every decision; agent confidence scoring with plain-language reasoning; a documented MCP integration architecture.

**Tech stack:** Python 3.12, FastAPI, React 18 with TypeScript, Tailwind CSS, PostgreSQL, Redis, Docker, Terraform.

**Status:** Working implementation, not deployed. CI green on `main` as of 2026-08-25: 61 tests passing at 95.60 percent coverage against a configured 90 percent gate, with lint, type check, frontend build, and security scanning all passing.

Known gap, stated because it matters more than the coverage number: the REST and WebSocket APIs, including decision override and approval, are **unauthenticated**. They must sit behind authentication and role checks before any real exposure. Runtime defects that previously prevented the app from serving a request end to end are fixed.

---

### Unified Data Cloud Integration Playbook
**Repo:** [unified-data-cloud-playbook](https://github.com/mmoideen/unified-data-cloud-playbook)

A technical playbook and reference implementation for a unified data cloud, demonstrating how HCM, Finance, and AI data can flow through a single connected model exposed to agents over MCP.

**Key capabilities:** a canonical data model with dbt transformations and SCD Type 2 history, three MCP servers (Employee, Finance, Analytics) with JSON Schema validation, ETL and ELT pipelines with Pydantic validation and data quality gates, graph-based data lineage tracking, Terraform modules for AWS RDS.

**Tech stack:** Python 3.12, dbt, PostgreSQL, MCP SDK, Pydantic, Docker, Terraform.

**Status:** Scaffold, and the one repository here that is not yet passing its own gates. CI is currently failing on lint, type check, test, and dbt check. The dbt models parse but have not been run against a warehouse. Do not treat any figure in that repository as measured until CI is green.

---

## Themes across the portfolio

| Theme | How it shows up |
|-------|----------------|
| Governance at the data layer | Access control inside the query, not the prompt. Deny-by-default. Fail closed on unknown roles. |
| Evidence over assertion | Published rubrics, evaluation gates that fail a deploy, committed run telemetry, and numbers that are properties of the artifact. |
| Deterministic core, model at the edges | Pure functions own decisions. Models produce structured output that is validated at the tool boundary. |
| Auditability | Per-request audit trails with cost, tokens, and trace ids. Architecture decision records. Immutable history. |
| Dual-cloud infrastructure as code | The same footprint expressed in both Bicep and Terraform, validated in CI. |

## Contact

Built by Manish Moideen. [linkedin.com/in/manishmoideen](https://linkedin.com/in/manishmoideen)

If you are evaluating this portfolio, start with AskOps and Prod-Ready AI App. They are the two that demonstrate the whole argument: publish the standard, then submit your own work to it.
