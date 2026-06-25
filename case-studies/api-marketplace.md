# Case Study: API Marketplace

Status: product architecture case study

## Product Context

An API marketplace turns internal capabilities into discoverable, documented, governed, and sometimes monetized products for developers, partners, and internal teams.

## System Context

```mermaid
flowchart LR
  Developer["Developer / partner"] --> Marketplace["API marketplace"]
  Marketplace --> Catalogue["API catalogue"]
  Marketplace --> Docs["Docs and OpenAPI"]
  Marketplace --> Console["Developer console"]
  Console --> Identity["Identity and app registration"]
  Console --> Keys["Credential service"]
  Console --> Usage["Usage analytics"]
  Marketplace --> Gateway["API gateway"]
  Gateway --> Services["Domain APIs"]
  Services --> Events["Events/webhooks"]
```

## Platform Capabilities

- API catalogue and ownership.
- Developer onboarding.
- App registration and credentials.
- Sandbox and production environments.
- API analytics.
- Monetization and partner reporting.
- Lifecycle governance.
- Support and community.

## Key Design Questions

- Which internal capabilities are ready to become external APIs?
- What is the minimum API quality bar?
- How are breaking changes governed?
- What usage metrics matter for product and revenue?
- How do developers get support?

## Tradeoffs

- Strict governance protects quality but can slow API onboarding.
- Open access accelerates ecosystem growth but raises risk.
- Monetization creates business value but requires metering and billing accuracy.
