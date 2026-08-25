# Enterprise AI Architecture Portfolio

A curated collection of production-grade reference architectures demonstrating enterprise agentic AI, integration patterns, and governance frameworks.

Built for the Workday Principal Partner Enterprise Architect role and designed to showcase deep platform architecture skills to CTO-level audiences.

---

## Projects

### 1. Enterprise Agent Orchestrator
**Repo:** [enterprise-agent-orchestrator](https://github.com/mmoideen/enterprise-agent-orchestrator)

A production-ready reference architecture for orchestrating specialized AI agents (HR, Finance, IT, Compliance) across an enterprise with explicit governance layers.

**Key capabilities:**
- Agent registry with approval workflows and version pinning
- Temporal workflow orchestration with automatic rollback
- MCP and A2A cross-platform agent integration patterns
- Policy-as-code governance engine with PII detection
- Risk scoring and audit trails for compliance

**Tech stack:** Python 3.12, FastAPI, Temporal, PostgreSQL, Redis, Docker, Terraform

**Status:** Complete

---

### 2. Unified Data Cloud Integration Playbook
**Repo:** [unified-data-cloud-playbook](https://github.com/mmoideen/unified-data-cloud-playbook)

An open-source technical playbook and reference implementation for building a Workday-like unified data cloud. It demonstrates how HCM, Finance, and AI data flows through a single connected model, exposed via MCP servers to agents.

**Key capabilities:**
- Canonical data model with dbt transformations and SCD Type 2 support
- 3 MCP servers (Employee, Finance, Analytics) with JSON Schema validation
- ETL/ELT pipelines with Pydantic validation and data quality gates
- Graph-based data lineage tracking
- Partner accelerator template system (clone, customize, deploy)
- Terraform modules for AWS RDS deployment

**Tech stack:** Python 3.12, dbt, PostgreSQL, MCP SDK, Pydantic, Docker, Terraform

**Status:** Complete

---

### 3. Field Service Agent Platform
**Repo:** [field-service-agent-platform](https://github.com/mmoideen/field-service-agent-platform)

An agentic platform for workforce management and field service operations. Demonstrates domain-specific AI agents optimizing dispatch, warranty triage, technician scheduling, and parts procurement with human-in-the-loop governance.

**Key capabilities:**
- 4 specialized agents: Dispatch Optimizer, Warranty Triage, Parts Procurement, Technician Scheduler
- React operations dashboard with real-time WebSocket updates
- Human-in-the-loop override on every agent decision with reason tracking
- Agent confidence scoring and plain-language reasoning
- MCP integration architecture for external systems (CRM, inventory, calendar)
- Dark theme, responsive UI with Tailwind CSS

**Tech stack:** Python 3.12, FastAPI, React 18 + TypeScript, Tailwind CSS, PostgreSQL, Redis, Docker, Terraform

**Status:** Complete

---

### 4. Enterprise Agentic AI Platform Suite
**Repo:** [enterprise-agentic-ai-suite](https://github.com/mmoideen/enterprise-agentic-ai-suite)

Three modules answering the three questions enterprises ask before letting agents near a system of record: a governed MCP server (trust), a deterministic multi-agent orchestrator with a human approval gate (process), and a telemetry-driven cost forecaster (economics).

**Key capabilities:**
- Zero-trust enforcement at the tool layer: JWT to role to scope to row to field, with per-role redaction and audit trails
- Typed A2A envelopes routed between specialist Claude agents, with a persisted human-in-the-loop approval gate
- Seat-scaled spend forecasts, cache scenarios, and rate-limit analysis from recorded run telemetry, every figure provenance-tagged
- Committed real-run artifacts (approved and denied paths) so every test and forecast runs offline

**Tech stack:** Python 3.12, MCP SDK, Claude Agent SDK, Starlette, Pydantic, PyJWT, uv

**Status:** Complete

---

### 5. AI Compliance & Risk Governance Framework
**Repo:** *planned*

A comprehensive framework for governing AI agents in regulated enterprise environments.

**Key capabilities:**
- Policy-as-code engine for agent behavior constraints
- Automated compliance checkpoints (PII, bias, output validation)
- Risk scoring matrix for agent deployments
- SIEM and audit system integration hooks
- Sample policies for HR, Finance, and IT use cases

**Tech stack:** Python, Open Policy Agent, PostgreSQL, Docker

**Status:** Planned

---

### 6. Partner Solution Accelerator Template System
**Repo:** *planned*

A meta-project. The infrastructure of infrastructure for rapidly spinning up enterprise-grade, partner-owned solutions.

**Key capabilities:**
- Terraform / AWS CDK modules for compliant multi-tenant deployments
- CI/CD pipeline templates with security scanning and compliance gates
- Demo environment provisioning with seeded data
- Architecture diagram generation from code (C4 model, Mermaid)
- Example solution built on top of the accelerator

**Tech stack:** Terraform, AWS CDK, Python, Docker, GitHub Actions

**Status:** Planned

---

## About This Portfolio

Each project in this portfolio is designed to be:

1. **Production-grade.** Not a toy demo. Real error handling, observability, and security patterns.
2. **Referenceable.** Clear architecture decisions documented with ADRs.
3. **Runnable.** `docker compose up` gets you a working local stack.
4. **CTO-readable.** READMEs focus on outcomes, risk posture, and architectural implications, not feature lists.

## Architecture Themes Across All Projects

| Theme | How It Shows Up |
|-------|----------------|
| **Agent Orchestration** | Temporal workflows, MCP adapters, cross-agent coordination |
| **Governance by Design** | Policy engines, audit trails, RBAC, PII detection |
| **Integration Authority** | MCP servers, A2A patterns, canonical data models |
| **Partner-Ready IP** | Reusable templates, Terraform modules, CI/CD pipelines |
| **Enterprise Discipline** | Type safety, test coverage, ADRs, runbooks |

## Quick Start

```bash
# Clone any project
git clone https://github.com/mmoideen/enterprise-agent-orchestrator.git
cd enterprise-agent-orchestrator
make dev-setup
make test
make run
```

## Contact

Built by Manish Moideen.

If you are evaluating this portfolio for a role, start with Project 1. It contains the most complete demonstration of enterprise architecture thinking.
