# Mermaid quality rules

## Readability

- 3–7 primary nodes per diagram
- Left-to-right for short processes; top-to-bottom for hierarchies
- Short labels; explicit decision labels
- One concern per diagram — split when mixing architecture, control flow, persistence, and errors

## Consistent grammar

- Rectangles = components or actions
- Diamonds = decisions
- Database shapes = persistent stores
- Dotted arrows = optional, metadata, or non-primary paths

Use the same shapes and arrow meanings throughout the document.

## Label important arrows

```mermaid
flowchart LR
    User -->|provides field value| Preview
    Preview -->|requires approval| Save
    Save -->|patches draft| Backend
```

Label when the relationship itself matters; skip trivial arrows.

## Avoid failures

- Quote labels containing punctuation
- Avoid unsupported styling and HTML inside nodes
- Simple node IDs; no duplicate IDs
- Unique participant names in sequence diagrams
- Balanced code fences
- GitHub-compatible Mermaid syntax

## Limitations

When simplifying, say so:

```markdown
This diagram shows control flow only. It does not show logging, tracing, or dependency injection.
```
