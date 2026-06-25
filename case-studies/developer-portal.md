# Case Study: Developer Portal

Status: reference architecture

## Context

A developer portal is the primary interface between a platform and its developer ecosystem.

## Architecture

```mermaid
flowchart LR
  Developer --> Portal["Portal"]
  Portal --> Docs["Docs"]
  Portal --> Catalogue["Catalogue"]
  Portal --> Console["Console"]
  Console --> Apps["Apps"]
  Console --> Keys["Keys"]
  Console --> Sandbox["Sandbox"]
  Console --> Usage["Usage"]
  Console --> Support["Support"]
```

## Success Metrics

- Time to first successful API call.
- Docs search success.
- Sandbox-to-production conversion.
- Support tickets per integration.
- Active apps.

## Tradeoffs

- Too much content overwhelms developers.
- Too little governance creates brittle integrations.
- Great portals balance discovery, speed, and trust.
