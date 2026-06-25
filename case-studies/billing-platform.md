# Case Study: Billing Platform

Status: reference architecture

## Architecture

```mermaid
flowchart LR
  Workspace["Workspace"] --> Plan["Plan and entitlements"]
  Workspace --> Usage["Usage metering"]
  Usage --> Billing["Billing service"]
  Billing --> Provider["Payment provider"]
  Provider --> Webhooks["Billing webhooks"]
  Webhooks --> Entitlements["Entitlement updates"]
  Billing --> Audit["Audit logs"]
```

## Requirements

- Plans and entitlements.
- Usage metering.
- Checkout.
- Webhook processing.
- Subscription lifecycle.
- Invoice/account visibility.
- Audit logs.

## Tradeoffs

- Usage billing aligns price with value but requires accurate metering.
- Tiered plans are easier to explain but may create entitlement complexity.
