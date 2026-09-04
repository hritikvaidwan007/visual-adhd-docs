# visual-adhd-docs

Agent skill for writing repo docs that you can skim.

The output goes in `docs/adhd-docs/` as Markdown with Mermaid diagrams, short bullets, and tables. The idea is that someone can jump to any section, look at the diagram or table first, and still get the story without reading wall-to-wall prose.

Built for Codex / Claude skills. Works best when the agent can read the codebase before writing.

## Install

Copy the folder into your skills directory:

```bash
cp -r visual-adhd-docs ~/.codex/skills/hritik-documentation-skill
# or ~/.claude/skills/ — same layout
```

Cursor picks it up if the skill path is on your skills list. The trigger name in frontmatter is `visual-adhd-docs`.

## Layout

```
hritik-documentation-skill/
├── SKILL.md              # workflow (read this first when invoking)
├── references/           # templates and diagram rules — loaded on demand
│   ├── document-template.md
│   ├── diagram-guide.md
│   ├── mermaid-quality.md
│   ├── section-rules.md
│   └── visual-rules.md
└── evals/
    └── evals.json        # sample prompts if you run skill-creator evals
```

`SKILL.md` stays short. The long template and Mermaid examples live under `references/` so they are not in context until needed.

## When to use it

Good fits:

- "Explain this flow visually"
- Architecture or request-path docs for a PR
- Before/after write-ups for a migration
- Confluence-bound explainers (Mermaid pastes into most macros)
- Onboarding notes for a subsystem

Skip it when you only want a one-line answer or a code change with no doc file.

## What you get

Typical doc shape:

1. **Read this first** — purpose, main rule, risk
2. **One-screen overview** — single Mermaid diagram
3. Manager summary table
4. Main flow (sequence or flowchart)
5. State / file map if relevant
6. Before vs after, non-goals, risks, checklist

Not every section is required. The template in `references/document-template.md` is the default; sections that do not apply should be dropped, not left empty.

## Example prompts

```
Explain the WM audit read proxy in docs/adhd-docs — diagrams, ADHD-friendly.

Document before/after: testing UI called Python :8120, now goes through WM :8086.

Visual doc for assistant + rule engine: download rules, preview only, no scoring.
```

See `evals/evals.json` for three prompts with pass criteria.

## Rules the skill enforces

- Output only under `docs/adhd-docs/` unless you override in the prompt
- Do not invent endpoints, tables, or behaviour — label assumptions
- Do not modify application code unless you explicitly ask
- Mermaid: small graphs, labelled arrows when the relationship matters, GitHub-compatible syntax

## Origin

Started as a single large `SKILL.md` (June 2026). Split into `references/` + evals to match the skill-creator layout — smaller main file, same behaviour.

## License

MIT — use and fork as you like. No warranty.
