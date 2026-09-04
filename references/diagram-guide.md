# Diagram selection guide

Generic patterns — rename nodes to match the project (services, modules, classes, jobs).

## Flowchart

Use for: processing steps, decisions, routing, happy/fallback paths.

```mermaid
flowchart LR
    Client[Client] --> API[API]
    API --> Validate{Valid?}
    Validate -->|yes| Process[Process]
    Validate -->|no| Error[Return error]
    Process --> Store[(Database)]
```

## Sequence diagram

Use when timing and ownership matter: HTTP calls, message queues, RPC, CLI to server.

```mermaid
sequenceDiagram
    participant Client
    participant API
    participant Service
    participant DB
    Client->>API: Request
    API->>Service: Handle
    Service->>DB: Read / write
    DB-->>Service: Result
    Service-->>API: Response
    API-->>Client: Response
```

## State diagram

Use for modes or lifecycle: draft, pending, approved, failed, retry.

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Processing: Request received
    Processing --> Done: Success
    Processing --> Failed: Error
    Failed --> Idle: Retry
    Done --> [*]
```

## Responsibility map

Who owns what (layers, teams, or runtime boundaries):

```mermaid
flowchart TB
    UI[UI layer] -->|user actions| API[API layer]
    API -->|business rules| Domain[Domain layer]
    Domain -->|persistence| Data[Data layer]
```

Follow with a memorable rule, e.g.:

> The API validates shape. The domain layer decides business outcomes.

## State ownership map

When multiple stores or caches exist:

```mermaid
flowchart LR
    Session[Session] --> Cache[(Cache)]
    Record[Record] --> DB[(Database)]
    Job[Job status] --> Queue[Queue]
```

Always add a table:

| State | Owner | Persistence | Risk |
|-------|-------|-------------|------|
| Session | API gateway | TTL in cache | Lost on eviction |
| Record | Service | Durable DB | Migration drift |
| Job status | Worker | Queue | Duplicate processing |

## File map

Only files directly involved:

```mermaid
flowchart TB
    Entry[main.ts] --> Router[router.ts]
    Router --> Handler[handler.ts]
    Handler --> Repo[repository.ts]
```

Follow with a responsibility table — not a full directory listing.

## Before and after

Separate diagrams when the change is architectural.

| Area | Before | After | Why it matters |
|------|--------|-------|----------------|
| Data path | Direct DB write | Queue then worker | Decouples peak load |
