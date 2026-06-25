# Case Study: BuildAI

Status: active product architecture / in progress

## Product Context

BuildAI is a governed AI agent platform for creating, running, deploying, and observing repeatable AI workflows across workspaces.

## Core Problem

Teams can prototype prompts quickly, but they struggle to turn AI workflows into reliable product systems with tenancy, memory, approvals, usage visibility, provider controls, and deployment surfaces.

## System Context

```mermaid
flowchart LR
  User["Workspace user"] --> Frontend["BuildAI frontend"]
  Frontend --> API["Backend API"]
  API --> Auth["Auth and workspace context"]
  API --> DB["PostgreSQL"]
  API --> Queue["Queue"]
  Queue --> Worker["Worker"]
  API --> Runtime["Agent runtime"]
  Runtime --> Retrieval["Knowledge retrieval"]
  Runtime --> Providers["LLM providers"]
  Runtime --> Tools["Approved tools"]
  API --> Billing["Billing and usage"]
  API --> Observability["Logs, metrics, traces"]
```

## Key Capabilities

- Workspace tenancy.
- Agent configuration.
- Memory Hub.
- Workflow templates and task runs.
- Agent runtime and provider routing.
- Human approvals.
- Deployment channels.
- Usage, cost, and billing readiness.

## Key Flow: Workflow Execution

```mermaid
sequenceDiagram
  actor User
  participant Web as Frontend
  participant API as Backend API
  participant Queue
  participant Runtime
  participant LLM as LLM Provider
  User->>Web: Start workflow
  Web->>API: Create task run
  API->>Queue: Enqueue run
  Queue->>Runtime: Execute
  Runtime->>LLM: Model request
  LLM-->>Runtime: Output and usage
  Runtime-->>API: Run result
  API-->>Web: Status and logs
```

## Security Considerations

- Tenant-aware object access.
- Provider secrets server-side only.
- API keys hashed and revealed once.
- Redaction before model calls.
- Approval gates for high-risk actions.
- Audit logs for sensitive state changes.

## Tradeoffs

- Async execution adds UX complexity but improves reliability.
- Multi-provider routing adds flexibility but requires normalized errors and cost reporting.
- Public deployment channels increase reach but require signed execution and abuse controls.

## Roadmap

- Formal approval policy model.
- Provider routing and budget controls.
- Evaluation pipeline for agent outputs.
- Event/webhook model for workflow lifecycle.
