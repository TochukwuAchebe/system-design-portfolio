# Case Study: Multi-Tenant SaaS

Status: reference architecture

## System Context

```mermaid
flowchart TB
  User["User"] --> Workspace["Workspace"]
  Workspace --> Membership["Membership and role"]
  Workspace --> Resources["Tenant-scoped resources"]
  Resources --> Apps["Apps"]
  Resources --> Agents["Agents"]
  Resources --> APIKeys["API keys"]
  Resources --> Usage["Usage"]
  Resources --> Billing["Billing"]
  Resources --> Audit["Audit logs"]
```

## Core Requirements

- Tenant-scoped data.
- Role-based access.
- Billing boundaries.
- Usage metering.
- Audit logs.
- Admin controls.
- Data export and deletion rules.

## Security Rules

- Every tenant-scoped object has a workspace or tenant identifier.
- Every access path checks membership and role.
- Background jobs carry tenant context.
- Admin access is audited.
- Secrets are never stored raw.

## Tradeoffs

- Shared database with tenant IDs is operationally simpler but requires strong authorization discipline.
- Separate databases improve isolation but add operational complexity.
