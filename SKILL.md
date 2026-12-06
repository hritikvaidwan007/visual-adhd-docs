---
name: visual-adhd-docs
description: Create or update visual-first, ADHD-friendly Markdown explainers with Mermaid diagrams, tables, and file maps. Default output is docs/adhd-docs/ in the current repo. Use whenever the user asks to explain something visually, document architecture or request flow, simplify a complex topic, show before/after, or create an easy-to-scan explainer — even if they only say "draw a diagram" or "ADHD-friendly". Works in any codebase. Compatible with Cursor, Codex, and Claude Code. Prioritize Mermaid over prose. Do not use for code-only tasks or brief answers with no doc file.
---

# Visual-First ADHD Documentation

Create a Markdown document understood mainly by **looking at it**.

> **Visuals carry the explanation. Text supports the visuals.**

Default output path:

```text
docs/adhd-docs/<descriptive-kebab-case>.md
```

If the user names a different folder or file, follow their path. Create `docs/adhd-docs/` when using the default.

---

## When to load references

Read bundled files **before writing** — do not guess templates from memory:

| Reference | Read when |
|-----------|-----------|
| [references/visual-rules.md](references/visual-rules.md) | Choosing diagram density, opening structure, skim-friendly layout |
| [references/diagram-guide.md](references/diagram-guide.md) | Picking flowchart vs sequence vs state vs file map |
| [references/mermaid-quality.md](references/mermaid-quality.md) | Writing or reviewing Mermaid blocks |
| [references/document-template.md](references/document-template.md) | Assembling the final document (default skeleton) |
| [references/section-rules.md](references/section-rules.md) | Manager summary, risks, before/after labelling, non-goals |

---

## Workflow

### 1. Resolve repo root

```bash
git rev-parse --show-toplevel
```

If not a git repo, use the current working directory.

### 2. Read local context

- Applicable `AGENTS.md`, root `README.md`, existing `docs/adhd-docs/`
- Preserve repository terminology — do not rename established components

### 3. Identify the subject

May be: Jira ticket, feature, PR, diff, workflow, subsystem, migration, bug fix, or concept.

For code changes:

```bash
git status --short
git diff --stat
git diff -- <relevant-paths>
rg "<important-term>"
```

Read enough code for end-to-end behaviour. Do not scan unrelated areas.

### 4. Run the central thinking system

Load [references/thinking-system.md](references/thinking-system.md) and complete
all five steps before choosing diagram types. Its output is the feature list →
diagram assignment → count cap. Do not skip this step.

### 5. Build a mental model (internal)

Identify: caller, entry point, services, state owners, persistence, validation, approval, side effects, failure paths, key files.

Use this to choose diagrams — see [diagram-guide.md](references/diagram-guide.md).

### 6. Classify document type

| Type | Primary visuals |
|------|-----------------|
| Architecture | overview, sequence, responsibility map, file map |
| Workflow / request flow | flowchart, sequence, decision tree |
| State-driven feature | state diagram, transition table |
| Before/after change | separate before & after diagrams + comparison table |
| Jira / product feature | user journey, success checklist, non-goals |
| Code / module | entry map, call flow, file map, example trace |
| Concept | mental model, comparison table, misconception fix |

### 7. Write the document

1. Read [document-template.md](references/document-template.md) — use as default skeleton; skip sections that genuinely do not apply.
2. Apply [visual-rules.md](references/visual-rules.md) and [mermaid-quality.md](references/mermaid-quality.md).
3. Update an existing file for the same subject instead of creating a duplicate.

---

## Source-of-truth order

1. User prompt
2. Pasted ticket, design, or acceptance criteria
3. Referenced files, diffs, PRs
4. Repository code and tests
5. Existing docs
6. Clearly labelled assumptions

Do not invent endpoints, tables, events, or implementation status. Label uncertainty:

```markdown
> **Assumption:** Session state is in-memory only; production config was not verified.
```

---

## Scope and safety

**Do:** read files, search, inspect diffs, run safe verification commands, create/update the Markdown file.

**Do not** (unless explicitly asked): modify source, tests, APIs, schemas, commit, push, or destructive commands.

---

## Quality validation

After writing, confirm:

1. File is under `docs/adhd-docs/`
2. First screen has summary + overview diagram
3. Each major section has a visual anchor
4. Before/after labels are accurate (implemented vs proposed)
5. State ownership and mutation boundaries are visible when relevant
6. Success checklist items are observable
7. File paths referenced are real

Run when available:

```bash
git diff --check
```

Full checklist: [visual-rules.md § Quality gate](references/visual-rules.md#quality-gate).

---

## Insufficient context

Do not ask immediately. First: inspect repo, search, read tests/diff/docs, infer smallest safe model, label gaps.

Ask the user only when the subject cannot be identified or the doc would be materially wrong.

---

## Final response (keep short)

```text
Created: docs/adhd-docs/<filename>.md

Visuals included:
- <list main diagram types>

Also covered:
- <before/after, risks, checklist, etc.>

Validation:
- Markdown reviewed
- Mermaid reviewed
- git diff --check passed (if run)

No application code was changed.
```

Say `Updated` when editing an existing file. Do not paste the full document unless asked.
