# Case Study: Notification Platform

Status: reference architecture

## Architecture

```mermaid
flowchart LR
  Event["Domain event"] --> Notification["Notification service"]
  Notification --> Templates["Templates"]
  Notification --> Email["Email provider"]
  Notification --> Webhook["Webhook delivery"]
  Notification --> Queue["Retry queue"]
  Notification --> Audit["Delivery audit"]
```

## Requirements

- Template management.
- Delivery channels.
- Retry behavior.
- Preferences.
- Auditability.
- Provider failover.

## Tradeoffs

- Centralization improves consistency but creates a critical shared dependency.
- Retries improve reliability but need idempotency and backoff.
