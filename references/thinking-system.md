# Central Thinking System

Use this before writing any document. It forces the writer to answer
five questions about the subject, then produces a diagram plan. The
output is a list of features → diagram types → count. No decoration.

## Step 1: Identify the subject

Answer these five questions. Each answer is one sentence.

1. What is the single thing this system does?
2. Who calls it, and what do they expect back?
3. What state does it own, and where does it live?
4. What is the one rule that, if broken, causes the most damage?
5. What is the one thing a newcomer will get wrong?

## Step 2: Feature extraction

From the answers above, extract the features that need diagrams.
Each feature must pass the **reader test**:

> Can a reader who has never seen this codebase look at the diagram
> and say "now I understand X" without reading any prose?

If the answer is no, the feature does not need a diagram. Prose is fine.

## Step 3: Diagram assignment

For each feature, pick **exactly one** diagram type from the table below.
Do not add a second diagram unless the feature has two independent concerns
(e.g. a service that both routes requests AND mutates shared state).

| Feature type | Pick this | Why |
|---|---|---|
| "How a request moves through the system" | Sequence diagram | Shows timing, ownership, and the order of calls |
| "What the system is made of (components)" | Flowchart with subgraphs | Shows internal structure without C4 overhead |
| "States and transitions a value goes through" | State diagram | Shows allowed and forbidden transitions |
| "Where files/modules live and what they own" | File map table | Faster than a mindmap for file-level questions |
| "The whole system in one picture" | Mindmap | Anchors Core Memory — the thing a reader carries away |
| "Who owns what state, and what happens on restart" | State ownership table | Answers "where does my data go?" |
| "Error paths and fallbacks" | Decision tree (flowchart) | Shows the one path that matters when things break |
| "Before vs after a change" | Side-by-side flowcharts + comparison table | Shows delta without re-explaining the whole system |

## Step 4: Count and cap

Maximum diagrams per document:

| Document type | Cap | Rationale |
|---|---|---|
| Architecture doc | 7 | Overview, layer map, sequence, state, class, file map, mindmap |
| Workflow / request flow | 4 | One flow, one alternate, one state, one file map |
| State-driven feature | 3 | State diagram, ownership table, one flowchart for entry |
| Code / module explainer | 3 | Entry map, call flow, file map |
| Before/after change | 4 | Before diagram, after diagram, comparison table, one mindmap |

If the feature list exceeds the cap, cut the lowest-priority feature.
The document is done when every remaining feature has a diagram that
passes the reader test.

## Step 5: Ordering

Diagrams in the document must follow this order:

1. Mindmap (Core Memory anchor)
2. One-screen overview flowchart
3. Sequence diagram
4. State diagram
5. Class diagram / data model
6. File map
7. State ownership table
8. Everything else

Section 0 (Core Memory) always uses the mindmap. Section 1 (One-Screen
Overview) always uses the flowchart.

## Anti-patterns

- **Decorative diagrams:** a diagram that teaches nothing the prose does not
  already say. Cut it.
- **Duplicate diagrams:** two diagrams showing the same flow at different
  zoom levels. Keep one.
- **Diagram-only sections:** a section with a diagram and no prose is not
  a section — it is a figure. Merge the prose into the nearest section.
- **Over-capping:** if the document needs more than the cap, the subject is
  too broad. Split into two documents.
