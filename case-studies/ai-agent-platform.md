# Case Study: AI Agent Platform

Status: reference architecture

## System Context

```mermaid
flowchart TB
  User["User"] --> Product["Product surface"]
  Product --> Orchestrator["Agent orchestrator"]
  Orchestrator --> Memory["Memory/context"]
  Orchestrator --> Retrieval["RAG/retrieval"]
  Orchestrator --> ModelRouter["Model router"]
  ModelRouter --> Providers["LLM providers"]
  Orchestrator --> ToolRegistry["Tool registry"]
  ToolRegistry --> Tools["Tools"]
  Orchestrator --> Approval["Human approval"]
  Orchestrator --> Audit["Audit log"]
```

## Key Requirements

- Tool boundaries.
- Memory and retrieval.
- Multi-provider routing.
- Evaluation.
- Human approval.
- Auditability.
- Redaction and safety.

## Approval Flow

```mermaid
sequenceDiagram
  participant Agent
  participant Policy
  participant User
  participant Tool
  Agent->>Policy: Request tool action
  Policy-->>Agent: Approval required
  Agent->>User: Ask for approval
  User-->>Agent: Approve
  Agent->>Tool: Execute action
  Tool-->>Agent: Result
```

## Tradeoffs

- More autonomy increases leverage but raises risk.
- Rich memory improves usefulness but requires governance.
- Provider routing improves resilience but makes evaluation and observability more important.
