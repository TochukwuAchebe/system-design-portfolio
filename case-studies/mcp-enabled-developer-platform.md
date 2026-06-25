# Case Study: MCP-Enabled Developer Platform

Status: reference architecture

## Context

MCP can expose platform docs, tools, prompts, and resources to AI assistants. For developer platforms, this can improve integration support, sandbox testing, and API discovery.

## Architecture

```mermaid
flowchart LR
  Assistant["AI assistant"] --> Client["MCP client"]
  Client --> Server["Developer Portal MCP server"]
  Server --> Resources["API docs and catalogue"]
  Server --> Prompts["Guided prompts"]
  Server --> Tools["Governed tools"]
  Tools --> Sandbox["Sandbox APIs"]
  Server --> Audit["Audit logs"]
```

## Safe Tools

- Search docs.
- Explain error codes.
- Generate sandbox payload.
- List API versions.
- Retrieve changelog entries.

## High-Risk Tools

- Create production credentials.
- Change billing.
- Delete apps.
- Send external production webhook tests.

## Tradeoffs

- MCP makes platforms more useful inside AI tools.
- MCP also creates a new integration boundary that needs auth, logging, and tool governance.
