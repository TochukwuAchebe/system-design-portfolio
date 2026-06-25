# Case Study: Event Bus

Status: reference architecture

## Architecture

```mermaid
flowchart LR
  Producer["Producer service"] --> Bus["Event bus"]
  Bus --> ConsumerA["Consumer A"]
  Bus --> ConsumerB["Consumer B"]
  Bus --> Webhooks["Webhook delivery"]
  Bus --> Analytics["Analytics"]
  Bus --> Audit["Audit log"]
```

## Requirements

- Event contracts.
- Stable event IDs.
- Idempotent consumers.
- Replay strategy.
- Dead-letter handling.
- Observability.

## Tradeoffs

- Events reduce coupling but increase debugging complexity.
- Public events need stronger compatibility guarantees than internal events.
