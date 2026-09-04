# Section rules and labelling

## "Read this first"

3–5 bullets. Prefer: **Purpose**, **Main rule**, **User outcome**, **Safety rule**, **Current risk**.

## Manager summary

Plain language — no implementation jargon. A manager should understand without reading code.

## Main rule

One memorable sentence grounded in implementation or requirements.

Examples:

> The client sends intent. The server decides what gets persisted.

> Validation is synchronous. Writes happen only after confirmation.

## Mental model

Use analogies sparingly; always state the limit:

```markdown
Think of the API as the front desk and the service layer as the back office.
The analogy is only about responsibility — they may live in the same deployable unit.
```

## Easy example

Show `input → decision → preview → approval → result` with realistic values. Label fictional data. Avoid huge JSON unless shape matters.

## What we are changing

Only **confirmed** changes from code, diff, or ticket.

## What we are not changing

Existing behaviour that remains intact — not the same as non-goals.

## Non-goals

Related work intentionally out of scope.

## Risks

| Risk | Impact | Status / mitigation |

Do not hide known architectural limitations.

## Success checklist

Every item must be **observable**.

Good: `A suggestion is never written before user approval.`

Bad: `The flow works well.`

## Before-versus-after accuracy

| Situation | Wording |
|-----------|---------|
| Implemented change | Before / After / Current / New behaviour |
| Proposed change | Current / Proposed / Expected after implementation |
| Partial | Separate implemented now vs planned next |

Status table when useful:

| Capability | Status |
|------------|--------|
| Preview before save | Implemented |
| Durable pending state | Planned |

Do not describe proposed behaviour as already shipped.
