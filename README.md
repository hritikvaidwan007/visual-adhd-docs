# visual-adhd-docs

Agent skill for writing repository documentation you can skim.

Output is Markdown with Mermaid diagrams, short bullets, and tables — under `docs/adhd-docs/` by default. Someone should be able to open any section, read the diagram or table first, and still follow the story.

Works with **Cursor**, **Codex**, and **Claude Code** (same folder layout everywhere).

## Install

Clone or copy this repo into the skills folder for your tool:

| Tool | Personal skills path |
|------|----------------------|
| **Cursor** | `~/.cursor/skills/visual-adhd-docs/` |
| **Codex** | `~/.codex/skills/visual-adhd-docs/` |
| **Claude Code** | `~/.claude/skills/visual-adhd-docs/` |

```bash
git clone https://github.com/hritikvaidwan007/visual-adhd-docs.git ~/.cursor/skills/visual-adhd-docs
# repeat or symlink for ~/.codex/skills/ and ~/.claude/skills/ if you use multiple tools
```

**Project-scoped (Cursor only):** copy into `.cursor/skills/visual-adhd-docs/` at the repo root so teammates get it with the project.

After install, invoke by asking for a visual / ADHD-friendly explainer, or attach the skill manually. Trigger name in frontmatter: `visual-adhd-docs`.

## Layout

```
visual-adhd-docs/
├── SKILL.md
├── references/       # loaded on demand — keeps the main skill small
└── evals/evals.json  # optional test prompts (skill-creator format)
```

## When to use it

- Explain a feature, module, or API path visually
- Before/after docs for a refactor or migration
- Onboarding notes for a subsystem
- PR or design explainers with diagrams
- Confluence/wiki drafts (Mermaid pastes into most renderers)

Skip it for one-line answers or when you only want code changes.

## Example prompts

```
Explain the payment webhook flow in docs/adhd-docs — diagrams, ADHD-friendly.

Before/after visual doc: we moved from sync jobs to a queue worker.

Architecture doc for the caching layer — easy to skim.
```

## Defaults the skill enforces

- **Output:** `docs/adhd-docs/<name>.md` (override in the prompt if your repo uses another path)
- **Evidence:** read the codebase; label assumptions; do not invent APIs or tables
- **Scope:** documentation only — no source edits unless you ask
- **Mermaid:** small graphs, GitHub-compatible syntax

## Origin

Grew out of a single large `SKILL.md` (June 2026), then split into `references/` for the skill-creator pattern.

## License

MIT
