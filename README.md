# System Design Portfolio

Status: technical product portfolio / architecture case studies

Last updated: 11 August 2026.

This repository contains system design case studies across my product and platform work. It is written for technical hiring managers, platform leaders, and product leaders reviewing my judgment across AI products, APIs, developer platforms, integrations, and systems architecture.

## Latest Case-Study Context

The current work behind these case studies includes BuildAI evaluation and governed-execution boundaries, Nexra's authenticated developer-console product stories, and Synaptiq's workspace-scoped engineering control plane. The source systems distinguish implementation, setup-gated provider capability, deployment candidate, and live production evidence; this portfolio preserves that distinction.

## Positioning

**Head of Platforms | AI Product Leader | APIs, Developer Platforms & AI Infrastructure**

## Case Study Map

| Case study | What it demonstrates |
| --- | --- |
| BuildAI | Governed AI agent platform, workflows, memory, approvals, multi-provider routing, usage and deployment |
| Amakora Developer Portal | API discovery, developer console, sandbox, API keys, MCP, webhooks, usage, billing readiness |
| API Marketplace | API productization, governance, monetization, partner onboarding, lifecycle management |
| AI Agent Platform | Runtime orchestration, tool calling, approvals, RAG, memory, auditability |
| Multi-Tenant SaaS | Workspace model, tenant boundaries, RBAC, billing, usage, audit logs |
| Developer Portal | Developer onboarding, docs, API Explorer, production access, support |
| Banking API Platform | Identity, consent, payments/data APIs, auditability, partner risk controls |
| Identity Platform | OAuth/JWT, workspace roles, app credentials, service auth |
| MCP-Enabled Developer Platform | MCP server, resources, tools, prompts, governed AI-assisted integration |
| Billing Platform | Plans, entitlements, usage metering, checkout, webhooks |
| Notification Platform | Email/events/webhooks, retries, templates, audit logs |
| Event Bus | Domain events, integration events, idempotency, delivery monitoring |

## Repository Structure

```text
case-studies/
  buildai.md
  amakora-developer-portal.md
  api-marketplace.md
  ai-agent-platform.md
  multi-tenant-saas.md
  developer-portal.md
  banking-api-platform.md
  identity-platform.md
  mcp-enabled-developer-platform.md
  billing-platform.md
  notification-platform.md
  event-bus.md
templates/
  system-design-template.md
diagrams/
  *.mmd
docs/
  publication-review.md
```

## Architecture Lens

Each case study covers:

- Product context.
- Users and jobs to be done.
- Functional and non-functional requirements.
- System context.
- Key flows.
- API and integration boundaries.
- Data and tenancy model.
- Security considerations.
- Reliability and observability.
- Deployment considerations.
- Tradeoffs and roadmap.

## Portfolio Context

Some case studies are based on active product work. Some are reference architecture patterns extracted from product experience. They intentionally avoid secrets, customer data, and unsupported production claims.

## How To Review

Start here:

1. `case-studies/buildai.md`
2. `case-studies/amakora-developer-portal.md`
3. `case-studies/api-marketplace.md`
4. `case-studies/mcp-enabled-developer-platform.md`
5. `case-studies/multi-tenant-saas.md`
