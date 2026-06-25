# Case Study: Identity Platform

Status: reference architecture

## Architecture

```mermaid
flowchart LR
  User["User"] --> IdP["Identity provider"]
  App["Developer app"] --> Auth["OAuth server"]
  Auth --> JWT["JWT access token"]
  JWT --> API["API gateway"]
  API --> Policy["Policy checks"]
  Policy --> Service["Service"]
```

## Requirements

- Human authentication.
- Service-to-service auth.
- OAuth client credentials.
- JWT validation.
- Workspace roles.
- Scope enforcement.
- Credential rotation.

## Design Rules

- Validate issuer, audience, expiry, signature, scopes, and tenant context.
- Keep client secrets server-side.
- Rotate credentials.
- Log sensitive auth changes.
