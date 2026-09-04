# Diagram selection guide

## Flowchart

Use for: processing steps, decisions, routing, happy/fallback paths.

```mermaid
flowchart LR
    User[User] --> Agent[Assistant]
    Agent --> Preview[Preview value]
    Preview --> Approval{Approved?}
    Approval -->|yes| Save[Save draft]
    Approval -->|no| Edit[Edit value]
```

## Sequence diagram

Use when timing and ownership matter: request routing, service calls, tool invocation.

```mermaid
sequenceDiagram
    participant User
    participant Agent
    participant Tool
    participant Backend
    User->>Agent: Provide value
    Agent->>Tool: Preview update
    Tool-->>User: Ask for approval
    User->>Agent: Approve
    Agent->>Tool: Save approved preview
    Tool->>Backend: Patch draft
```

## State diagram

Use for modes or lifecycle: pending preview, approval, cancellation, retries.

```mermaid
stateDiagram-v2
    [*] --> Active
    Active --> PendingPreview: Value provided
    PendingPreview --> Completed: Approved
    PendingPreview --> Active: Edited
    Completed --> [*]
```

## Responsibility map

Who owns what:

```mermaid
flowchart TB
    LLM[LLM] -->|wording and tool choice| Conversation[Conversation]
    Code[Code] -->|schema, state, validation| FormState[Form state]
    FormState --> Backend[Backend draft]
```

Follow with a memorable rule, e.g.:

> The LLM chooses how to communicate. Code decides what the system state means.

## State ownership map

When multiple stores exist:

```mermaid
flowchart LR
    Messages[Conversation] --> Checkpointer[Checkpointer]
    Draft[Saved draft] --> Backend[Backend]
    Preview[Pending preview] --> Store[Controller store]
    Store -. process-local .-> Memory[(Memory)]
```

Always add a table:

| State | Owner | Persistence | Risk |
|-------|-------|-------------|------|
| Conversation | Checkpointer | Durable when configured | Env dependent |
| Draft | Backend | Durable | Backend availability |
| Pending preview | Controller store | Process-local | Lost on restart |

## File map

Only files directly involved:

```mermaid
flowchart TB
    Agent[agent.py] --> Graph[graph.py]
    Graph --> Tools[tools.py]
    Tools --> Store[controller_store.py]
```

Follow with a responsibility table — not a full directory listing.

## Before and after

Separate diagrams when the change is architectural.

| Area | Before | After | Why it matters |
|------|--------|-------|----------------|
| Writes | Direct | Preview then approval | Prevents accidental changes |
