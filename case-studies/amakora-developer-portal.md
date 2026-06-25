# Case Study: Amakora Developer Portal

Status: active product architecture / in progress

## Product Context

The Amakora Developer Portal is a developer platform for API discovery, documentation, sandbox testing, app and credential management, MCP-assisted integration, webhooks, usage, billing readiness, and production access.

## System Context

```mermaid
flowchart LR
  Developer["Developer"] --> Portal["Public portal"]
  Developer --> Console["Developer console"]
  Portal --> Catalogue["API catalogue"]
  Portal --> Docs["Docs and OpenAPI"]
  Console --> Backend["Portal backend"]
  Backend --> Auth["Identity"]
  Backend --> DB["PostgreSQL target"]
  Backend --> MCP["MCP endpoint"]
  Backend --> Audit["Audit logs"]
  Backend --> Billing["Billing readiness"]
  Backend --> Webhooks["Webhook service"]
```

## Core Journeys

- Discover APIs.
- Read docs and API reference.
- Create app.
- Create sandbox credentials.
- Test requests.
- Configure MCP support.
- Register webhooks.
- Review usage/errors.
- Request production access.

## Key Flow: Developer Onboarding

```mermaid
sequenceDiagram
  actor Developer
  participant Portal
  participant Backend
  participant Auth
  participant Sandbox
  Developer->>Portal: Browse API catalogue
  Developer->>Portal: Sign in / create workspace
  Portal->>Auth: Authenticate
  Portal->>Backend: Create app
  Backend-->>Portal: App ID
  Portal->>Backend: Create sandbox key
  Backend-->>Portal: One-time secret reveal
  Developer->>Sandbox: Test API request
```

## Security Considerations

- Raw API/MCP secrets are generated server-side.
- Secrets should be revealed once and stored as hashes or secret references.
- Workspace access controls govern apps and credentials.
- MCP tools are scoped and high-risk tools stay disabled until reviewed.
- Audit logs capture credential lifecycle and sandbox operations.

## Tradeoffs

- Public docs improve discovery but must not expose private partner details.
- Self-service keys accelerate activation but require strong sandbox isolation.
- MCP improves integration support but introduces new tool-governance requirements.
