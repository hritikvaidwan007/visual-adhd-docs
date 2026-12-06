# Diagram selection guide

## Quick diagram picker

| I need to show... | Pick this |
|---|---|
| How a request moves through the system | Sequence diagram |
| What the system is made of (components) | Flowchart with subgraphs |
| States and transitions | State diagram |
| Where files/modules live and what they own | File map table |
| The whole system in one picture | **Mindmap** |
| Error paths and fallbacks | Decision tree (flowchart) |
| Who owns what state | State ownership table |

If unsure, start with a flowchart — split later if it mixes concerns.

## Mindmap

Use for: the whole system in one picture, "what calls what", where things live in the repo. Best in the opening section as the first visual the reader sees.

```mermaid
mindmap
  root((your-service))
    Entry
      HTTP server
      Auth / gateway
    Agent
      prompt + tools
      hooks + memory
    State
      in-process cache
      conversation history
    External
      LLM provider
      Data store
      Rule engine
```

**Rules:**
- Root = service name. 2–4 top-level branches. 2–4 children per branch.
- Keep labels to 1–3 words. Long labels belong in a file map table, not the mindmap.
- One mindmap per doc — it anchors the Core Memory section, not the whole doc.
- If the system has more than ~12 leaf nodes, split into two mindmaps (e.g. "internal" vs "external").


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
