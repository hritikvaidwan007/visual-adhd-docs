# Visual rules and density

## Opening (Rule 1)

First screen must contain:

1. Title
2. Short "Read this first" summary (3–5 bullets)
3. One-screen overview diagram
4. Short explanation of the diagram

```markdown
# <Title>

Read this first:

- **Purpose:** <why this exists>
- **Main rule:** <most important boundary>
- **User outcome:** <what the user gets>
- **Current risk:** <risk or "No major risk identified">

## 1. One-Screen Overview

<One sentence introducing the diagram.>

```mermaid
flowchart LR
    A[Start] --> B[Main system]
    B --> C[Outcome]
```

What this means:

- <takeaway>
- <takeaway>
```

## Visual anchors (Rule 2)

Every major section should start with one of: Mermaid diagram, comparison table, responsibility table, state table, example, checklist, or callout.

No long prose-only sections in a row.

## Short text around diagrams (Rule 3)

- Before: one sentence on what the reader will see
- After: two to five bullets on takeaway
- Do not narrate every node and arrow

## Progressive detail (Rule 4)

Layers: overview → manager summary → main rule → main flow → specialised flows → state → validation/errors → file map → risks/verification.

## Core memory (Rule 4.5)

After reading the first screen, the reader should be able to:

- **Redraw** the system in one diagram (mindmap or one-screen overview)
- **State** the main rule verbatim
- **Name** the biggest pitfall

This is the retention test, not just a comprehension test. A doc that fails this layer wastes the reader's working memory on details they will forget before they reach the next tab.

## Low working-memory load (Rule 5)

- One idea per section; short labels; consistent names
- Paragraphs ≤ 4 sentences
- 3–7 primary nodes per diagram
- No unexplained acronyms

## File map (Rule 6)

Every architecture doc must have a file map table in the first 200 lines
or linked from the first screen. Format:

| File | Owns |
|------|------|
| `path/to/file.py` | one verb phrase |

Rules:
- One file per row — never group.
- Owns column = one verb phrase (validates, routes, caches, renders).
- Every file referenced in the document must appear here.
- Symlinks and generated files are omitted unless the reader must touch them.

## Visual density targets

| Complexity | Typical visuals | Target blocks |
|------------|-----------------|---------------|
| Simple | overview, before/after table, main flow, one example | 2–4 |
| Medium | overview, sequence, state/decision, file map, risks | 4–7 |
| Complex architecture | architecture, routing, mutation flow, validation, errors, file map | 7–12 |

A "visual block" = Mermaid diagram, table, structured example, checklist, or decision matrix.

Every visual must answer a **distinct** question — no decorative diagrams.

## Quality gate

Before finishing, every answer should be "yes":

- Can the reader understand the system from the first diagram?
- Can a manager read the summary table?
- Is the main rule memorable?
- Is request flow visible?
- Is state ownership visible when state exists?
- Is the mutation boundary visible?
- Are risks explicit?
- Can someone resume from any section?
- Does every diagram teach something new?
- Is the document grounded in real repository behaviour?

If any answer is "no", revise.
